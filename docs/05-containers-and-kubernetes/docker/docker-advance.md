# Docker Advance with Go
**Deep Dive: From `docker run` to Kernel Structures**

**A first-principles guide to Docker, containerd, runc, the OCI specs and the Linux kernel features underneath them, with working Go code.**

---

## About this guide

**Audience.** Backend and systems engineers who run containers in production and want to know exactly what happens between `docker run` and a process on a CPU: which syscalls, which kernel objects, which files, which daemons.

**Method.** Every chapter goes *surface to core*: a plain-English mental model and an analogy first, then the real mechanics, then how it breaks in production. Diagrams are ASCII so they survive any renderer. Code is Go, stdlib only, progressing from a naive baseline to a hardened version.

**Reference anchoring.** There is no single canonical source; the guide is anchored on the primary ones: the OCI runtime and image specifications, the `runc`/`containerd`/`moby` source trees, and the kernel documentation (`namespaces(7)`, `cgroups` v2 documentation, `overlayfs.rst`). See [References](#references).

### Version baseline

| Component | Baseline used in this guide |
|---|---|
| Linux kernel | 6.x (features are tagged with the kernel version that introduced them) |
| Docker Engine | 29.x line (CLI observed: 29.9.3) |
| containerd | 2.x (observed: 2.4.2) |
| runc | 1.x (observed: 1.5.3, implementing OCI runtime-spec 1.3.0) |
| Go | 1.24 toolchain for the examples; Go 1.25+ features are called out and not required |
| cgroups | v2 (unified hierarchy) |

> **How to read version claims.** Facts about the kernel and about stable interfaces (namespaces, cgroup files, OCI formats) are stable. Release-specific behaviour of Docker, containerd and runc (defaults that changed, features still marked experimental) moves fast: where I am less than certain, the text says **verify** and tells you where to check (`docker info`, `docker version`, release notes).

### How the code in this guide was verified

| Code | What was done |
|---|---|
| `initproc`, `miniinit`, `minirun0`, `minirun` (rootless and root mode) | Built with `CGO_ENABLED=0`, **executed**: namespaces, `pivot_root`, capability dropping, signal forwarding, exit-code mirroring and zombie reaping were observed. Outputs shown below are real. |
| cgroup v2 limit code inside `minirun` | Compiled. `CLONE_INTO_CGROUP` placement via `UseCgroupFD` was executed against a mounted cgroup2 hierarchy. **Limit enforcement was not exercised**: the build host exposes cpu/memory/pids through cgroup v1. |
| `layerid` | Executed; ChainIDs cross-checked against an independent Python computation. |
| `layerfs` (Root-confined layer applier) | Unit tests with the race detector, including traversal, absolute path, planted symlink and oversize cases. |
| `dockerapi` | Unit tests against a fake daemon on a unix socket (framing, errors, headers). **Not run against a real Docker daemon** (none available on the build host). |
| `cgstat` | Unit tests on sample `cpu.stat` and PSI text. |
| Shell transcripts marked *illustrative* | Representative of the format, not captured. |

---

## Table of contents

**Part 0:** The map
**Part I: Linux kernel primitives**
1. What a container actually is
2. Namespaces
3. Control groups v2
4. Privilege reduction: capabilities, seccomp, LSMs, user namespaces
5. OverlayFS

**Part II: The runtime stack and the standards**
6. The execution chain: `docker run` end to end
7. OCI runtime specification and `runc` internals
8. OCI image specification, digests and layers
9. BuildKit

**Part III: Networking and storage plumbing**
10. Bridge networking, `veth`, NAT and published ports
11. Embedded DNS and `conntrack`
12. Volumes, bind mounts, propagation and `tmpfs`

**Part IV: Building and driving containers in Go**
13. A container runtime in Go: naive to hardened
14. PID 1: init duties in Go
15. The Engine API: wire format and a Go client

**Part V: Production playbook**
16. Failure scenarios, diagnostics and fixes

**Part VI: Version evolution**
17. Myths retired and behaviour that changed

[References](#references)

---

# Part 0: The map

**Analogy.** Think of a shipping port. The *kernel* is the port authority: it alone can move cranes, assign berths and enforce limits. *Docker* is the logistics company with a friendly front desk: it takes your order (`docker run`), finds the cargo (images), fills out the paperwork (OCI config) and asks the port authority to do the actual lifting. The "container" is not a thing the port authority knows about; it is a *bundle of restrictions and assignments* attached to ordinary workers (processes).

```
 you ──► docker CLI ──HTTP/JSON over unix socket──► dockerd
                                                      │  API, networks (libnetwork), volumes,
                                                      │  build frontend, plugins, image UX
                                                      ▼
                                       gRPC over unix socket
                                                  containerd
                                                      │  images, content store, snapshotters,
                                                      │  containers + tasks, events
                                                      ▼
                                         ttrpc over unix socket
                                   containerd-shim-runc-v2   (one per container, long-lived)
                                                      │  parent of the container process,
                                                      │  holds stdio, collects exit + OOM
                                                      ▼
                                              fork/exec (short-lived)
                                                    runc
                                                      │  reads config.json: namespaces, cgroups,
                                                      │  mounts, pivot_root, caps, seccomp, exec
                                                      ▼
                                  ┌────────────────────────────────────────┐
                                  │  your process (PID 1 of the container) │
                                  └────────────────────────────────────────┘
 ═════════════════════════════════ kernel ═══════════════════════════════════
   namespaces · cgroups v2 · overlayfs · netfilter · veth/bridge · seccomp · LSM · capabilities
```

| Piece | Process lifetime | Owns | State location |
|---|---|---|---|
| `docker` CLI | per command | nothing | none |
| `dockerd` | daemon | API, networks, volumes, build orchestration, image UX | `/var/lib/docker` |
| `containerd` | daemon | images, snapshots, containers, tasks, events | `/var/lib/containerd`, `/run/containerd` |
| `containerd-shim-runc-v2` | one per container | stdio, exit status, OOM events, container's parent process | `/run/containerd/...` |
| `runc` | seconds | creating the sandbox, then `exec` | `/run/docker/runtime-runc/moby/<id>/state.json` |
| kernel | always | the only real enforcement | in-memory objects |

The central design decision to remember: **the daemons are control plane; the container process is data plane.** A well-built setup lets `dockerd` and `containerd` restart without killing containers, because the *shim* (not the daemon) is the container's parent.

---

# Part I: Linux kernel primitives

# Chapter 1: What a container actually is

**Analogy.** A container is an *apartment*, not a *house*. Every apartment shares the building's foundation, plumbing and electrical mains (the kernel). What differs is what each tenant is allowed to *see* (their own door number and mailbox: namespaces), how much they may *consume* (the sub-meters on water and power: cgroups), what they may *do* (house rules: capabilities, seccomp, LSMs) and what *furniture* they start with (a layered root filesystem: overlayfs).

A virtual machine is a *house*: its own foundation (kernel) on virtualised hardware. That is why containers start in milliseconds and share kernel vulnerabilities, while VMs start in seconds and isolate more strongly.

## 1.1 The kernel has no "container" object

There is no `struct container` in Linux. A "container" is a *convention*: a process (and its descendants) whose kernel attributes were set up in a particular way.

```
                       one Linux process (task_struct)
 ┌──────────────────────────────────────────────────────────────────────┐
 │  VIEW (namespaces)      what it can see        ── nsproxy ──► 6 ns   │
 │                                                ── cred ─────► user ns│
 │  BUDGET (cgroups)       what it can consume    ── css_set ──► cgroup │
 │  PRIVILEGE              what it may do         ── cred: caps, uid    │
 │                                                ── seccomp filter     │
 │                                                ── LSM label          │
 │  ROOT (mount ns)        what files exist       ── fs/ mnt_ns: overlay│
 └──────────────────────────────────────────────────────────────────────┘
```

```c
/* include/linux/sched.h (abridged to what makes a "container") */
struct task_struct {
	/* ... */
	struct nsproxy        *nsproxy;      /* pointers to uts/ipc/mnt/pid(children)/net/time/cgroup namespaces */
	const struct cred     *cred;         /* uid/gid, capability sets, AND the user_namespace that owns them */
	struct css_set __rcu  *cgroups;      /* which cgroup this task belongs to, per controller hierarchy */
	struct pid            *thread_pid;   /* one PID number per PID-namespace level (see Chapter 2) */
	struct seccomp         seccomp;      /* attached BPF filter(s), checked on every syscall entry */
	/* ... */
};

struct nsproxy {                         /* shared by all tasks that share the same set of namespaces */
	refcount_t              count;
	struct uts_namespace   *uts_ns;
	struct ipc_namespace   *ipc_ns;
	struct mnt_namespace   *mnt_ns;
	struct pid_namespace   *pid_ns_for_children;  /* applies to FUTURE children, not to the task itself */
	struct net             *net_ns;
	struct time_namespace  *time_ns;
	struct time_namespace  *time_ns_for_children;
	struct cgroup_namespace*cgroup_ns;
};                                        /* the user namespace hangs off cred, not nsproxy */
```

Why it is laid out this way: namespaces are *shared by pointer*. `fork()` copies the `nsproxy` pointer (cheap); only when you ask for a new namespace does the kernel allocate a new object and a new `nsproxy`.

## 1.2 Proving it: a container is a process

Illustrative transcript on a host running `docker run -d --name web nginx`:

```bash
$ PID=$(docker inspect -f '{{.State.Pid}}' web)    # the HOST pid of the container's PID 1
$ ls -l /proc/$PID/ns                               # its namespaces, as symlinks with inode numbers
lrwxrwxrwx ... cgroup -> 'cgroup:[4026532539]'
lrwxrwxrwx ... ipc    -> 'ipc:[4026532452]'
lrwxrwxrwx ... mnt    -> 'mnt:[4026532450]'
lrwxrwxrwx ... net    -> 'net:[4026532455]'
lrwxrwxrwx ... pid    -> 'pid:[4026532453]'
lrwxrwxrwx ... user   -> 'user:[4026531837]'        # same as host: no user namespace (default Docker)
lrwxrwxrwx ... uts    -> 'uts:[4026532451]'
$ cat /proc/$PID/cgroup
0::/system.slice/docker-<64-hex-id>.scope           # cgroup v2: ONE line, the unified hierarchy
$ ps -o pid,ppid,comm -p $PID $(pgrep -f 'containerd-shim.*<id>' | head -1)
    PID    PPID COMM
   4182    4160 nginx                                # parent 4160 is the shim, not dockerd
   4160       1 containerd-shim
```

Every fact in that output maps to an object in the diagram above. Nothing is hidden inside Docker.

## 1.3 What is *not* shared with the host's view, and what always is

| Isolated by default | Shared with the host (the part that surprises people) |
|---|---|
| process IDs, hostnames, mounts, network stack, IPC objects, cgroup root view | the **kernel itself** and its bugs |
| user IDs (only if you enable user namespaces) | `/proc/sys` sysctls that are not namespaced, kernel modules, `dmesg` ring buffer (unless restricted) |
| files (separate root) | time (before the time namespace), entropy pool, CPU microarchitecture (side channels) |

> **Modern note.** "Container = lightweight VM" is a myth that causes real security mistakes: a container escape is a kernel (or runtime) bug, not a hypervisor bug. Where tenants are mutually hostile, add a VM boundary (Firecracker, Kata, gVisor) instead of tuning flags.

---

# Chapter 2: Namespaces

**Analogy.** Imagine a hotel where each guest gets a *different building directory*. Guest A's directory lists "Room 1: Alice"; Guest B's lists "Room 1: Bob". Same building, different views of what exists. Namespaces rename and hide global resources per group of processes. They do **not** limit consumption (that is cgroups) and they are **not**, by themselves, a security boundary.

## 2.1 The eight namespaces

| Namespace | `clone` flag | Virtualises | Since | Notes |
|---|---|---|---|---|
| Mount | `CLONE_NEWNS` (0x00020000) | the mount table | 2.4.19 | first namespace ever; hence the odd name |
| UTS | `CLONE_NEWUTS` (0x04000000) | hostname, domainname | 2.6.19 | |
| IPC | `CLONE_NEWIPC` (0x08000000) | SysV IPC, POSIX message queues | 2.6.19 | |
| PID | `CLONE_NEWPID` (0x20000000) | process ID numbers | 2.6.24 | the only one that applies to *children* only |
| Network | `CLONE_NEWNET` (0x40000000) | interfaces, routes, netfilter, sockets | 2.6.29 | |
| User | `CLONE_NEWUSER` (0x10000000) | uid/gid and capability scope | 3.8 | enables unprivileged creation of the others |
| Cgroup | `CLONE_NEWCGROUP` (0x02000000) | the view of the cgroup tree root | 4.6 | |
| Time | `CLONE_NEWTIME` (0x00000080) | `CLOCK_MONOTONIC`/`BOOTTIME` offsets | 5.6 | not part of Docker's default set |

## 2.2 The three syscalls and the lifetime rule

```
 clone(flags)  ── create a NEW process already inside new namespaces
 unshare(flags)── move the CALLING THREAD into new namespaces
 setns(fd, 0)  ── join an EXISTING namespace referenced by an fd
                  (fd from open("/proc/<pid>/ns/net") or a bind-mounted ns file)

 A namespace lives while ANY of these reference it:
     • a task inside it        • an open fd to /proc/<pid>/ns/*
     • a bind mount of that ns file (how `ip netns add` keeps an empty netns alive)
```

This is how `docker exec` and `nsenter` work: open `/proc/<pid>/ns/*` of the container's PID 1, `setns()` into each, then `exec`.

```
 State machine of one namespace object
   ┌────────┐ clone/unshare ┌──────────┐ last task exits and ┌──────────┐
   │ absent ├──────────────►│  alive   ├────────────────────►│ pending  │
   └────────┘               │ (refs>0) │ no fd/bind refs     │ free     │
                            └────┬─────┘                     └──────────┘
                                 │ open("/proc/PID/ns/x") or bind mount keeps refs>0 even with zero tasks
```

## 2.3 PID namespaces: why PID 1 is special

**Analogy.** A company with an org chart per department. The department head ("PID 1") adopts any employee whose manager leaves, and if the head leaves, the whole department is dissolved.

A process has one PID *per namespace level*:

```c
/* include/linux/pid.h (abridged) */
struct upid {
	int                 nr;      /* the number as seen from THIS namespace */
	struct pid_namespace *ns;
};
struct pid {
	refcount_t   count;
	unsigned int level;          /* depth of the namespace this task was created in */
	struct upid  numbers[];      /* numbers[0] = in the root ns ... numbers[level] = in its own ns */
};
```

```
        host (level 0)                     container pid ns (level 1)
   PID 4182  ─────────────────────────────  PID 1   (nginx master)
   PID 4199  ─────────────────────────────  PID 7   (nginx worker)
   a task sees only the numbers for its own level and the levels BELOW (its descendants' view is hidden upward)
```

Rules the kernel enforces for the namespace's PID 1 (the *init*):

1. **Signals:** a signal sent from *inside* the namespace to init is dropped unless init installed a handler for it. This is why `SIGTERM` is ignored by a program that never registered a handler when it runs as PID 1. `SIGKILL` and `SIGSTOP` from inside are always ignored; from the *parent* namespace they work.
2. **Orphans:** any process whose parent dies is reparented to init (or the nearest *subreaper*). If init never calls `wait()`, those children stay as zombies forever.
3. **Death:** if init exits, the kernel sends `SIGKILL` to every process in the namespace.

Rules 1 and 2 are the entire reason `docker run --init` and tools like `tini` exist (Chapter 14).

> **Observation from the verified code.** Inside the container created by `minirun` (Chapter 13) the workload printed `pid=10 ppid=1`, not `pid=2`. Threads consume PID numbers too: the Go runtime in init had started several OS threads, each taking a number from the namespace's counter. Do not assume "the first child gets PID 2" in Go programs.

## 2.4 Mount namespaces: the root filesystem and propagation

**Analogy.** Each tenant gets a photocopy of the building's floor plan. Changes they make to their copy are private, unless the plan was marked *shared*, in which case a change on one copy is mirrored onto the others.

When `clone(CLONE_NEWNS)` runs, the child gets a *copy* of the parent's mount tree. Whether later mounts propagate between copies depends on each mount's **propagation type**:

```
   type         events from this mount propagate…        events from peers arrive…
   ───────────  ───────────────────────────────────────  ─────────────────────────
   shared       to every peer in its peer group          yes
   slave        nowhere                                  yes (one-way receive)
   private      nowhere                                  no
   unbindable   nowhere; also cannot be bind-mounted     no

   systemd makes "/" shared on most distros. A new mount ns therefore starts as a PEER of the host.
   Mount something inside it without making "/" private first, and it can appear on the HOST.
```

That is why every runtime starts with `mount("", "/", "", MS_REC|MS_PRIVATE, "")` (you will see it in `minirun0`). The format of `/proc/<pid>/mountinfo` exposes the relationship:

```
 36 35 98:0 /mnt1 /mnt2 rw,noatime master:1 - ext3 /dev/root rw,errors=continue
 │  │  │    │     │     │          │          │  │    │         └ super options
 │  │  │    │     │     │          │          │  │    └ source
 │  │  │    │     │     │          │          │  └ fs type
 │  │  │    │     │     │          │          └ "-" separates optional fields from the rest
 │  │  │    │     │     │          └ propagation: shared:N / master:N / (none = private)
 │  │  │    │     │     └ mount options        
 │  │  │    │     └ mount point (relative to the process root)
 │  │  │    └ root of the mount inside its filesystem (non-"/" means a bind mount of a subdirectory)
 │  │  └ major:minor of the backing device
 │  └ parent mount ID
 └ mount ID
```

### `chroot` versus `pivot_root`

| | `chroot(2)` | `pivot_root(2)` |
|---|---|---|
| What it changes | the calling process's root *directory pointer* | the root **mount** of the mount namespace |
| Old root | still reachable (via a held fd, or `chdir("..")` tricks while root) | can be unmounted and is gone |
| Escape resistance | weak; documented as not a security mechanism | strong, when paired with detaching the old root |
| Requirement | none | new root must be a mount point; cannot be the initramfs rootfs |

The standard sequence (and exactly what `minirun` does) is the `pivot_root(".", ".")` idiom: stack the old root on top of the new one in the same directory, then detach it.

```
   before                            after pivot_root(".", ".")           after umount2(".", MNT_DETACH)
   / (host root)                     / (new root, old root stacked on it)  / (new root only)
   └── var/lib/.../rootfs  (bound)   cwd == "/" ; old root hidden under it   old root unreachable
```

## 2.5 Network namespaces

A new network namespace contains **only a loopback interface, and it is down**. Everything else (a `veth` pair, a bridge port, a routing entry) must be plumbed in. Chapter 10 builds on this.

## 2.6 User namespaces: root that is not root

**Analogy.** Being "king" inside a board game: your power is absolute within the game, and zero outside it.

A user namespace maps uids inside to uids outside through `/proc/<pid>/uid_map` (`inside  outside  count`):

```
   $ cat /proc/<pid>/uid_map
            0       1000          1        ← uid 0 inside == uid 1000 outside, range of 1
```

Properties that matter in practice:

- A process has full capabilities *in its user namespace*, but a capability is only effective **over resources owned by that namespace**. Root inside a user namespace cannot load kernel modules or write to the host's `/proc/sys`.
- Mounts created before entering a user namespace are *locked*: flags such as `nosuid,nodev,noexec` cannot be removed, and a remount that omits them fails with `EPERM`. (`minirun` repeats the locked flags when remounting `/proc/sys` read-only; a very common stumbling block.)
- Writing `uid_map` requires a helper (`newuidmap`) for any mapping larger than your own uid, which is why rootless Docker depends on `/etc/subuid` and `/etc/subgid`.
- `setgroups` must be set to `deny` before an unprivileged process writes a `gid_map`; Go's `SysProcAttr` does this when `GidMappingsEnableSetgroups` is false.

> **Modern note.** Since Ubuntu 23.10/24.04, AppArmor can restrict unprivileged user namespace creation (`kernel.apparmor_restrict_unprivileged_userns=1`). Rootless tooling then needs a profile that grants the `userns` permission, or the first `clone(CLONE_NEWUSER)` fails with `EPERM` even though the kernel supports it. Idmapped mounts (5.12, with overlayfs support from 5.19) let container filesystems be shared across different user-namespace mappings without recursive `chown`.

## 2.7 Walkthrough: what `clone(CLONE_NEWPID|CLONE_NEWNS|…)` does

```
 user space                              kernel
 ──────────                              ──────
 clone(flags)  ───────────────────────►  copy_process()
                                            └─ copy_namespaces(flags, tsk)
                                                 ├─ no NEW* flag?  share parent's nsproxy (refcount++)  ← fork() fast path
                                                 └─ else create_new_namespaces():
                                                      ├─ copy_mnt_ns()   duplicate mount tree (propagation applies!)
                                                      ├─ copy_utsname()  copy hostname
                                                      ├─ copy_ipcs()     fresh IPC tables
                                                      ├─ copy_pid_ns()   new pid_namespace, level+1
                                                      ├─ copy_net_ns()   new net: empty, lo down
                                                      └─ allocate new nsproxy, attach to child
                                            └─ alloc_pid(): assign a number at EVERY level (host: 4182, ns: 1)
 child runs with PID 1 in its namespace and a private view; parent receives the HOST pid.
```

## 2.8 The Go trap: namespaces are per thread, Go is multi-threaded

`unshare(2)` and `setns(2)` act on **one OS thread**, while the Go scheduler runs your goroutines across many. Calling `syscall.Unshare` from Go changes a random thread's view and later goroutines may or may not run on it. Two correct approaches exist:

1. **Let `clone` create the process in the namespaces** (`SysProcAttr.Cloneflags`) and re-exec your own binary as the child: used by `minirun0`/`minirun`.
2. **Do it before the Go runtime starts threads:** this is why `runc` has a C constructor (`nsexec.c`) that runs *before* the Go runtime initialises, performs `clone`/`setns`, and only then lets Go code run.

If you must call `unshare`/`setns` from Go, `runtime.LockOSThread()` first, and never return that goroutine to the pool carelessly: a locked thread that exits with a goroutine still locked is destroyed rather than reused, which is the safe outcome here.

---

# Chapter 3: Control groups v2

**Analogy.** Namespaces decide what a tenant can *see*. Cgroups are the **sub-meters and circuit breakers** on their unit: how many amps of CPU, how many litres of water (memory), how many simultaneous guests (pids), how much hallway traffic (I/O). A cgroup is a node in a tree; limits and accounting are inherited down the tree.

## 3.1 The unified hierarchy and its rules

```
 /sys/fs/cgroup                         (root; mounted as type cgroup2)
 ├── cgroup.controllers                 controllers AVAILABLE here
 ├── cgroup.subtree_control             controllers ENABLED for children
 ├── system.slice/
 │   ├── docker.service
 │   └── docker-<id>.scope/            ← one container (systemd cgroup driver)
 │        ├── cgroup.procs              pids in this cgroup (leaf: processes live here)
 │        ├── cpu.max  cpu.weight  cpu.stat  cpu.pressure
 │        ├── memory.max  memory.high  memory.low  memory.min  memory.events  memory.current
 │        ├── pids.max  pids.current
 │        ├── io.max  io.weight  io.stat
 │        └── cgroup.kill  cgroup.freeze
 └── user.slice/
```

| Rule | Meaning | Consequence |
|---|---|---|
| **No internal processes** | A non-root cgroup that has controllers enabled for children cannot also hold processes | Create leaves; `minirun` creates a fresh empty parent before enabling controllers |
| **Top-down enabling** | A controller is usable in a child only if the parent lists it in `cgroup.subtree_control` | "Why is `cpu.max` missing?" is almost always this |
| **Delegation** | A cgroup subtree can be handed to an unprivileged user by chown of the directory and a few files | The basis of rootless limits via systemd user sessions |
| **One hierarchy** | v1's per-controller trees are gone | A process has exactly one cgroup path |

Two drivers create these paths. With the **systemd driver** (the norm on v2 hosts) dockerd asks systemd for a transient scope `docker-<id>.scope`; with the **cgroupfs driver** it writes the directories itself under `docker/<id>`. Mixing drivers between the container runtime and the orchestrator produces double accounting and flapping; keep both on `systemd`.

## 3.2 Kernel structures

```c
/* include/linux/cgroup-defs.h (abridged) */
struct cgroup {
	struct cgroup_subsys_state self;             /* the cgroup's own state node */
	struct kernfs_node        *kn;               /* the directory you see in /sys/fs/cgroup */
	struct cgroup             *parent;
	u16                        subtree_control;  /* bitmask: controllers enabled for children */
	struct cgroup_subsys_state *subsys[CGROUP_SUBSYS_COUNT]; /* per-controller state (cpu, memory, ...) */
	/* ... */
};

struct css_set {                                  /* what a TASK points at: one css per controller */
	struct cgroup_subsys_state *subsys[CGROUP_SUBSYS_COUNT];
	/* tasks that share exactly this combination share the css_set (cheap fork) */
};

/* kernel/sched/sched.h (abridged): the CFS bandwidth controller behind cpu.max */
struct cfs_bandwidth {
	ktime_t period;          /* cpu.max period, default 100 000 us */
	u64     quota;           /* cpu.max quota; RUNTIME_INF when "max" */
	u64     runtime;         /* budget remaining in the CURRENT period, shared pool */
	u64     burst;           /* cpu.max.burst (5.14+): unused budget that may be banked */
	struct hrtimer period_timer;   /* refills `runtime` every period */
	int     nr_periods, nr_throttled;    /* -> cpu.stat */
	u64     throttled_time;              /* -> cpu.stat throttled_usec */
};

/* include/linux/page_counter.h (abridged): the heart of memory.max */
struct page_counter {
	atomic_long_t usage;                      /* pages currently charged */
	unsigned long min, low, high, max;        /* memory.min / .low / .high / .max in pages */
	unsigned long watermark, failcnt;
};
```

A task's charge flows up: every page the container allocates is *charged* to its memory cgroup and each ancestor, so a parent's `memory.max` caps the sum of its children.

## 3.3 CPU: weight is relative, `max` is a hard ceiling

| File | Semantics | Docker flag |
|---|---|---|
| `cpu.weight` (1–10000, default 100) | share of CPU **only under contention**; idle CPU is free | `--cpu-shares` (runc converts the 2–262144 range to weight) |
| `cpu.max` `"quota period"` | **hard ceiling** per period, even if the machine is idle | `--cpus=1.5` → `150000 100000` |
| `cpu.max.burst` | bank unused quota for later periods (5.14+) | not exposed by Docker flags |
| `cpuset.cpus` / `cpuset.mems` | which CPUs/NUMA nodes | `--cpuset-cpus`, `--cpuset-mems` |

### Throttling, step by step

**Analogy.** A prepaid phone plan that refills every 100 ms. Eight people (threads) share one plan of 200 ms credit. They burn it in 25 ms of wall time, then every one of them is put on hold for the remaining 75 ms, no matter how idle the rest of the building is.

```
 period = 100 ms, quota = 200 ms  (cpu.max = "200000 100000" → "2 CPUs")
 8 runnable threads on an 8-core host:

 wall time ► 0ms        25ms                                  100ms      125ms
 thread 1    ██████████ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ ██████████ ░░░░
 thread 2    ██████████ ░░░░░░  (throttled until period_timer) ██████████ ░░░░
   …         (8 threads × 25 ms = 200 ms consumed → quota exhausted)
 runtime pool: 200ms ─────────► 0 ───────────────── refill (hrtimer) ► 200ms ► 0
 cpu.stat:                          nr_throttled += 1                 (once per period)
```

The user-visible symptom is **tail latency**: a request that arrives while the cgroup is throttled waits up to the remainder of the period, while average CPU looks fine ("we use 30% of our limit"). Averages over minutes hide 75 ms stalls.

Per-CPU run-queues take budget from the shared pool in slices (`sched_cfs_bandwidth_slice_us`, 5 ms by default). Before kernel 5.4 unused slice time expired and caused throttling at low utilisation; this was fixed in 5.4, so very old kernels (and old distro images) behave worse.

### The Go interaction

Before Go 1.25, `GOMAXPROCS` defaulted to the host's CPU count regardless of `cpu.max`. A service limited to 2 CPUs on a 64-core node ran 64 Ps, burned the quota in a few milliseconds and was throttled hard.

```
   GOMAXPROCS=64, limit=2 CPUs                GOMAXPROCS=2 (limit-aware)
   64 Ps run in parallel                       2 Ps run continuously
   quota gone in ~3 ms                         quota lasts the whole 100 ms
   stall ≈ 97 ms every period                 no throttling, smoother latency
```

> **Modern note (Go 1.25+).** The runtime sets the default `GOMAXPROCS` from the cgroup CPU *bandwidth* limit (`cpu.max`) and updates it if the limit changes. It does **not** react to `cpu.weight`/`--cpu-shares`. For older toolchains use `go.uber.org/automaxprocs` or set `GOMAXPROCS` explicitly in the container spec (and check it with `GODEBUG` settings documented in the runtime release notes).

### Measuring it: `throttlewatch`

```go
// cgstat/cgstat.go
// Package cgstat parses the flat-keyed and pressure files of cgroup v2.
package cgstat

import (
	"bufio"
	"fmt"
	"strconv"
	"strings"
)

// Flat parses files made of "key value" lines: cpu.stat, memory.events, memory.stat, io.stat (per-device).
func Flat(s string) (map[string]uint64, error) {
	out := map[string]uint64{}
	sc := bufio.NewScanner(strings.NewReader(s))
	for sc.Scan() {
		f := strings.Fields(sc.Text())
		if len(f) != 2 {
			continue
		}
		v, err := strconv.ParseUint(f[1], 10, 64)
		if err != nil {
			return nil, fmt.Errorf("%s: %w", f[0], err)
		}
		out[f[0]] = v
	}
	return out, sc.Err()
}

// ThrottleRatio is the fraction of CFS periods in which the cgroup ran out of quota
// between two cpu.stat samples. 0.0 = never throttled, 1.0 = throttled every period.
func ThrottleRatio(prev, cur map[string]uint64) float64 {
	dp := cur["nr_periods"] - prev["nr_periods"]
	if dp == 0 || cur["nr_periods"] < prev["nr_periods"] {
		return 0
	}
	return float64(cur["nr_throttled"]-prev["nr_throttled"]) / float64(dp)
}

// Pressure holds one line of a PSI file: "some avg10=0.12 avg60=0.05 avg300=0.01 total=12345".
type Pressure struct {
	Kind                 string // "some" or "full"
	Avg10, Avg60, Avg300 float64
	TotalMicros          uint64
}

func ParsePressure(s string) ([]Pressure, error) {
	var out []Pressure
	for _, line := range strings.Split(strings.TrimSpace(s), "\n") {
		f := strings.Fields(line)
		if len(f) != 5 {
			return nil, fmt.Errorf("bad PSI line %q", line)
		}
		p := Pressure{Kind: f[0]}
		for _, kv := range f[1:] {
			k, v, _ := strings.Cut(kv, "=")
			var err error
			switch k {
			case "avg10":
				p.Avg10, err = strconv.ParseFloat(v, 64)
			case "avg60":
				p.Avg60, err = strconv.ParseFloat(v, 64)
			case "avg300":
				p.Avg300, err = strconv.ParseFloat(v, 64)
			case "total":
				p.TotalMicros, err = strconv.ParseUint(v, 10, 64)
			}
			if err != nil {
				return nil, fmt.Errorf("PSI %q: %w", kv, err)
			}
		}
		out = append(out, p)
	}
	return out, nil
}
```

```go
// cmd/throttlewatch/main.go
//go:build linux

// throttlewatch prints the CFS throttle ratio and memory pressure of a cgroup v2 directory.
//
//	throttlewatch /sys/fs/cgroup/system.slice/docker-<id>.scope 2s
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"time"

	"dockerdeep/cgstat"
)

func main() {
	if len(os.Args) < 2 {
		fmt.Fprintln(os.Stderr, "usage: throttlewatch CGROUP_DIR [interval]")
		os.Exit(2)
	}
	dir := os.Args[1]
	iv := 2 * time.Second
	if len(os.Args) > 2 {
		if d, err := time.ParseDuration(os.Args[2]); err == nil {
			iv = d
		}
	}
	read := func() map[string]uint64 {
		b, err := os.ReadFile(filepath.Join(dir, "cpu.stat"))
		if err != nil {
			fmt.Fprintln(os.Stderr, "throttlewatch:", err)
			os.Exit(1)
		}
		m, err := cgstat.Flat(string(b))
		if err != nil {
			fmt.Fprintln(os.Stderr, "throttlewatch:", err)
			os.Exit(1)
		}
		return m
	}
	prev := read()
	for range time.Tick(iv) {
		cur := read()
		line := fmt.Sprintf("throttled %5.1f%% of periods, +%d ms throttled",
			100*cgstat.ThrottleRatio(prev, cur), (cur["throttled_usec"]-prev["throttled_usec"])/1000)
		if b, err := os.ReadFile(filepath.Join(dir, "memory.pressure")); err == nil {
			if ps, err := cgstat.ParsePressure(string(b)); err == nil && len(ps) > 0 {
				line += fmt.Sprintf(" | mem some avg10=%.2f", ps[0].Avg10)
			}
		}
		fmt.Println(line)
		prev = cur
	}
}
```

```
 $ throttlewatch /sys/fs/cgroup/system.slice/docker-<id>.scope 2s       (illustrative)
 throttled   0.0% of periods, +0 ms throttled | mem some avg10=0.00
 throttled  62.5% of periods, +4810 ms throttled | mem some avg10=0.00     ← latency incident
```

Alert on the *ratio* of throttled periods to total periods (cAdvisor: `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`), not on CPU utilisation.

## 3.4 Memory: four thresholds, one OOM killer

```
 bytes ►  0 ─────── memory.min ───── memory.low ───── memory.high ───── memory.max
          │ protected: never        │ best-effort       │ throttle:        │ HARD LIMIT:
          │ reclaimed (if           │ protection        │ allocator is     │ reclaim; if that fails
          │ parents allow)          │ under pressure    │ slowed, reclaim  │ → cgroup OOM killer
          │                         │                   │ is forced        │
 Docker:  (not exposed)        --memory-reservation        (not exposed)        --memory
```

What counts against the limit is broader than the heap: **anonymous memory, page cache for files the cgroup touched, kernel memory (slab, page tables, socket buffers), and tmpfs**. A container that reads a 4 GiB file can show 4 GiB of "usage" that is mostly reclaimable cache; the kernel reclaims it before killing anything, so high `memory.current` is not by itself a leak.

| File | Meaning |
|---|---|
| `memory.current` | bytes charged now |
| `memory.events` | counters: `low`, `high`, `max` (times the limit was hit), `oom`, `oom_kill` |
| `memory.swap.max` | swap ceiling; Docker sets `swap = memory-swap − memory` (so `--memory-swap` = `--memory` disables swap) |
| `memory.oom.group` (4.19+) | kill the whole cgroup instead of one victim task |
| `memory.pressure` | PSI stall time (below) |

### The OOM kill path, step by step

```
 app: malloc/page fault ──► page charged to memcg ──► usage + request > memory.max ?
                                                          │ no  → success
                                                          ▼ yes
                                          try_charge: direct reclaim (drop cache, swap if allowed)
                                                          │ freed enough → success (you only saw latency)
                                                          ▼ still over
                                          mem_cgroup_out_of_memory(): pick victim by oom_score
                                          (scoped to THIS cgroup subtree, not the machine)
                                                          │
                                          SIGKILL to victim → memory.events: oom_kill += 1
                                                          │
 shim watches memory.events (inotify on v2) ──► containerd event TaskOOM ──► dockerd sets
 State.OOMKilled=true; process exit code 137 (= 128 + SIGKILL 9)
```

Two consequences. **Exit code 137 alone does not prove an OOM kill:** `docker kill`, a liveness probe or an orchestrator's `SIGKILL` produce the same code; `State.OOMKilled` and `memory.events` do. And a container can be OOM-killed while the *host* has gigabytes free, because its own limit is what triggered the kill.

### Go and the memory limit

The Go GC sizes the heap from `GOGC` (a ratio to live heap) and knows nothing about `memory.max` unless told. A service limited to 512 MiB with a 400 MiB live heap and the default `GOGC=100` wants to grow toward 800 MiB and gets killed.

```
 set GOMEMLIMIT a little below the cgroup limit (soft limit for the whole Go runtime, Go 1.19+):
   limit 512 MiB  →  GOMEMLIMIT=450MiB     (headroom for stacks, cgo, page cache, kernel memory)
 Too tight a GOMEMLIMIT with a real working set larger than it causes a GC death spiral
 (the collector runs continuously trying to meet an impossible target): size the limit, don't just set it.
```

## 3.5 pids, I/O and pressure

- `pids.max` (`--pids-limit`) stops fork bombs; counts **threads** as well as processes, so a thread-hungry runtime can hit it unexpectedly ("fork: retry: Resource temporarily unavailable").
- `io.max` `"MAJ:MIN rbps=… wbps=… riops=… wiops=…"` throttles block I/O. On v2 it also covers *buffered* writes because writeback is cgroup-aware (v1's blkio throttling did not).
- **PSI** (4.20+): `cpu.pressure`, `memory.pressure`, `io.pressure`. `some` = at least one task stalled; `full` = *all* non-idle tasks stalled. This is the metric closest to "is my workload suffering", unlike utilisation.

```
 some avg10=12.50 avg60=4.10 avg300=1.00 total=88331244     ← microseconds stalled, with moving averages
 full avg10=3.00  avg60=0.80 avg300=0.20 total=12009122
```

## 3.6 Lifecycle operations worth knowing

| Operation | File | Since |
|---|---|---|
| Freeze all tasks atomically | `cgroup.freeze` | 5.2 |
| Kill all tasks atomically (no fork races) | `cgroup.kill` | 5.14 |
| Start a process directly inside a cgroup | `clone3(CLONE_INTO_CGROUP)` | 5.7 |

`CLONE_INTO_CGROUP` removes the window in which a freshly forked process runs *outside* its limits before the runtime moves it. Go exposes it as `SysProcAttr.UseCgroupFD` and `CgroupFD` (Go 1.20+); `minirun` uses it, and the placement was verified (the child's PID appeared in the new cgroup's `cgroup.procs` immediately).

---

# Chapter 4: Privilege reduction: capabilities, seccomp, LSMs, user namespaces

**Analogy.** A bank vault door with five independent locks. Each lock is cheap alone and individually bypassable; the security comes from needing all of them to fail at once.

```
 syscall from a container process
      │
      ▼  1. seccomp-BPF filter      "is this syscall number/argument allowed at all?"   → ERRNO / KILL / TRAP / NOTIFY
      │
      ▼  2. DAC + capabilities      "uid/gid permissions; does the process hold CAP_X in the right user ns?"
      │
      ▼  3. LSM (AppArmor/SELinux)  "does the label/profile allow this object access?"
      │
      ▼  4. namespace + mount view  "can the object even be named from here?"  (masked paths, read-only /proc/sys)
      │
      ▼  5. cgroup limits           "even if allowed, within budget?"
      ▼
   kernel does the work
```

## 4.1 Capabilities

Root's power is split into ~40 capabilities (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, …). A process carries five sets:

```
 permitted    ceiling for effective; what the process MAY use
 effective    what is checked NOW on each privileged operation
 inheritable  what may be passed across exec (together with the file's inheritable set)
 bounding     absolute limit: a capability not in it can never be (re)gained via exec
 ambient      survives exec for non-privileged programs
```

Across `execve`, roughly: `P'(permitted) = (P(inheritable) & F(inheritable)) | (F(permitted) & P(bounding)) | P'(ambient)`. For a root-owned binary the "file" sets are all-ones, so the new permitted set **equals the bounding set**. That is why dropping from the *bounding* set (what `minirun` does) reliably limits the workload.

Verified output from `minirun0` versus `minirun` running the same payload:

```
 minirun0 (no hardening)               minirun (hardened)
 CapEff: 000001ffffffffff              CapEff: 00000000000004eb
 CapBnd: 000001ffffffffff              CapBnd: 00000000000004eb
 NoNewPrivs: 0                         NoNewPrivs: 1
 0x4eb = bits 0,1,3,5,6,7,10 = CHOWN, DAC_OVERRIDE, FOWNER, KILL, SETGID, SETUID, NET_BIND_SERVICE
```

Decode any container's set with `capsh --decode=<hex>` from `libcap`. Docker's default set is a short allowlist (about 14 capabilities; check with `docker run --rm alpine grep Cap /proc/1/status`). Prefer `--cap-drop=ALL --cap-add=…` over `--privileged`, which grants all capabilities, disables seccomp and LSM confinement and exposes host devices.

> **Go trap (verified in `minirun`).** `prctl(PR_CAPBSET_DROP)`, `capset` and `PR_SET_NO_NEW_PRIVS` are **per-thread** attributes. A Go process has many threads, and a child forked from a thread you did not modify inherits the *old* privileges. Use `syscall.AllThreadsSyscall` (Go 1.16+, Linux, not with cgo) to apply to every thread, or `runtime.LockOSThread()` and fork from that same thread.

## 4.2 seccomp-BPF

**Analogy.** A bouncer who reads the *name of every request* (syscall number) and its first arguments before it reaches the kernel's front desk.

```c
/* include/uapi/linux/seccomp.h */
struct seccomp_data {
	int   nr;                    /* syscall number (architecture specific) */
	__u32 arch;                  /* AUDIT_ARCH_X86_64, ...; ALWAYS check it first */
	__u64 instruction_pointer;
	__u64 args[6];               /* raw register values: pointers are NOT dereferenced */
};
/* return values, highest priority wins when several filters are stacked:
   SECCOMP_RET_KILL_PROCESS > _KILL_THREAD > _TRAP > _ERRNO > _USER_NOTIF > _TRACE > _LOG > _ALLOW */
```

Key limitations that explain real incidents: filters see **register values, not memory** (a pointer argument cannot be inspected, which is why path-based policy belongs in an LSM), a filter cannot be removed once installed, and `NO_NEW_PRIVS` (or `CAP_SYS_ADMIN`) is required to install one.

Docker's default profile is an *allowlist* of a few hundred syscalls with conditional rules (for example, `clone` is blocked when the flags include namespace creation). Practical rules:

- Debug a denied syscall with `strace -f` and `dmesg | grep -i seccomp` (audit records), then add the minimum.
- `seccomp=unconfined` should never be a fix; it is a diagnosis step.
- **`io_uring`:** it widens the kernel attack surface, and several runtimes' default profiles block `io_uring_setup`/`enter`/`register`. If a workload needs it, test under the real profile rather than assuming. **Verify** what your runtime version does.
- `SECCOMP_RET_USER_NOTIF` lets a supervisor process make the decision for selected syscalls, used by tools that emulate `mount` for unprivileged containers.

## 4.3 LSMs and masked paths

AppArmor (path-based, Debian/Ubuntu) or SELinux (label-based, RHEL/Fedora) enforce mandatory policy that even root inside the container cannot change. On top of that, the runtime *masks* dangerous procfs/sysfs entries and mounts others read-only. Real output of `runc spec` (runc 1.5.3) shows the defaults:

```
 maskedPaths   (bind-mounted over with /dev/null, or an empty read-only tmpfs for directories)
   /proc/acpi /proc/asound /proc/kcore /proc/keys /proc/latency_stats /proc/timer_list
   /proc/timer_stats /proc/sched_debug /sys/firmware /proc/scsi
 readonlyPaths (re-mounted read-only)
   /proc/bus /proc/fs /proc/irq /proc/sys /proc/sysrq-trigger
```

`minirun` replicates both mechanisms; its probe shows the effect: writing `/proc/sys/kernel/hostname` fails with `read-only file system`.

## 4.4 User namespaces and rootless mode

User-namespace remapping (`dockerd --userns-remap`) and **rootless Docker** both make "root in the container" an unprivileged uid on the host, so an escape lands with no privileges. The costs are real: ports below 1024 need `net.ipv4.ip_unprivileged_port_start`, networking goes through a user-space stack (`slirp4netns`, or `pasta` in newer setups; check your version), overlay support needs kernel 5.11+ (`userxattr`) or `fuse-overlayfs`, and cgroup limits need systemd delegation.

## 4.5 Lessons from runtime vulnerabilities

| Incident class | Mechanism | What it teaches |
|---|---|---|
| CVE-2019-5736 | A container process overwrote the host's `runc` binary through `/proc/self/exe` while runc was executing inside the container's namespaces | The re-exec pattern (`/proc/self/exe`, used in this guide's examples) is dangerous; runc now runs from a sealed copy (memfd or equivalent) |
| CVE-2024-21626 | A file descriptor opened by runc leaked into the container; a working directory pointing at the host filesystem gave host access | `O_CLOEXEC` everywhere, close-all before exec, never trust inherited fds or cwd |
| Mount-race advisories (further ones were published in 2025: check the runc security advisories) | Races between creating mount points and following symlinks in the container's rootfs | Resolve paths relative to a *rooted* handle (`openat2` with `RESOLVE_IN_ROOT`, Go's `os.Root`), never by string concatenation |

Operational rule: keep `runc`, `containerd` and the kernel patched; most "container escapes" are runtime or kernel bugs, not configuration mistakes.

### A defensible default for a Go service

```bash
docker run --rm \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL --security-opt no-new-privileges \
  --pids-limit 256 --memory 512m --memory-swap 512m --cpus 2 \
  --init \
  -u 10001:10001 \
  myservice:1.4.2
```

---

# Chapter 5: OverlayFS

**Analogy.** A stack of transparent overhead-projector sheets. The bottom sheets are printed (read-only image layers); you draw on the top sheet (the container's writable layer). Looking from above you see the merged picture. To "erase" something printed on a lower sheet you cannot touch it, so you stick a **blank patch** (a *whiteout*) on your sheet.

## 5.1 The mount and the on-disk layout

```
 mount -t overlay overlay -o lowerdir=L3:L2:L1,upperdir=U,workdir=W  /merged
                              │ leftmost = TOP lower layer; all lowers are read-only
                              │            upperdir: all writes land here (same filesystem as workdir)
                              │                                  workdir: scratch for atomic copy-up, must be empty
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  /merged (what the container sees)                                           │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │  upperdir  U   ◄── writes, new files, whiteouts, opaque markers              │ read-write
 │  lowerdir  L3  ◄── image layer N  (topmost image layer)                      │
 │  lowerdir  L2                                                                │ read-only,
 │  lowerdir  L1  ◄── image layer 0 (base OS)                                   │ shared by every
 └──────────────────────────────────────────────────────────────────────────────┘ container using it
```

The classic Docker `overlay2` graph driver lays it out like this (the containerd snapshotter uses a similar structure under `/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/<n>/`):

```
 /var/lib/docker/overlay2/
 ├── <layer-id>/diff       ← the layer's files
 │   ├── link              ← a short name, e.g. "XYZ...", pointing back at this layer
 │   ├── lower             ← "l/ABC:l/DEF"   the short names of layers below
 │   ├── merged            ← mount point (containers only)
 │   └── work              ← overlayfs workdir (containers only)
 └── l/                    ← directory of short symlinks: l/ABC -> ../<layer-id>/diff
```

The `l/` indirection exists because `mount(2)` passes options in a single page-sized buffer: a deep stack with 64-character layer paths would not fit. Layer-stack depth is limited (a kernel limit plus the mount-option size), so images with hundreds of layers fail to run.

## 5.2 How the kernel encodes deletions and replacements

| Event | What overlayfs writes into `upperdir` | Observed |
|---|---|---|
| Delete a file that exists in a lower layer | **whiteout**: a character device with device number 0/0, same name | `c--------- 2 root root 0, 0 … b.txt` |
| Replace a lower directory with a new one of the same name | **opaque directory**: xattr `trusted.overlay.opaque="y"` (`user.overlay.opaque` in unprivileged mounts) so lower contents are hidden | `user.overlay.opaque = b'y'` |
| Modify a lower file | **copy-up**: whole file copied to `upperdir`, then modified | new inode in `up/`, lower untouched |

Real output from this build host (unprivileged user namespace, `-o userxattr`):

```
 $ mount -t overlay overlay -o lowerdir=l2:l1,upperdir=up,workdir=work,userxattr m
 $ echo more >> m/a.txt          # a.txt exists only in lower layer l1
 $ ls -li l1/a.txt up/a.txt      # the lower inode is untouched; a new copy exists in upper
 $ rm m/b.txt ; ls -l up/
 -rw-r--r-- 1 root root   10 …  a.txt        ← copied-up, modified
 c--------- 2 root root 0, 0 …  b.txt        ← WHITEOUT (char device 0/0)
 $ rm -r m/d && mkdir m/d && touch m/d/new   # d existed in lower layer l1 with a file x
 $ python3 -c 'import os;print(os.getxattr("up/d","user.overlay.opaque"))'
 b'y'                                        ← OPAQUE directory; l1/d/x still exists but is hidden
```

> **Observed gotcha.** The same `rm -r m/d` run *without* `userxattr` in an unprivileged user namespace failed with `Input/output error`: overlayfs could not write the `trusted.overlay.opaque` xattr, which requires privilege in the initial namespace. This is the exact failure behind many "rootless overlay" reports on kernels that support it but are not given the option.

The OCI/Docker **image** representation of the same ideas in layer tarballs is different: a deleted file is a zero-byte entry named `.wh.<name>` and an opaque directory is `.wh..wh..opq` inside the directory. A snapshotter translates between the two (see `layerfs` in Chapter 8).

## 5.3 Lookup, read, write: step by step

```
 open("/merged/etc/hosts", O_RDWR)
   1. ovl_lookup(): search upper, then L3, L2, L1 in order; first hit wins.
        - whiteout found first?   → ENOENT  (it hides everything below)
        - opaque dir found?       → stop descending into lower layers for this directory
   2. file is in L1 only, and opened for writing → ovl_open → ovl_copy_up():
        a. create a temp file in workdir (same filesystem as upperdir → rename is atomic)
        b. copy data + metadata + xattrs from the lower file
        c. rename temp → upperdir path; from now on the upper copy is the file
   3. read/write go to the upper copy. The lower layer is unchanged and still shared with other containers.
```

```
 readdir of a merged directory: kernel merges entries from every layer's copy of the dir,
 drops names hidden by whiteouts, and caches the result per open directory
   → large directories spanning many layers are slow to list (cost ~ layers × entries).
```

## 5.4 Properties and traps

| Topic | Behaviour | Consequence |
|---|---|---|
| **Page cache sharing** | Unmodified files in lower layers are the *same inode* for every container | Hundreds of containers from one image share one cached copy of `/usr/lib/...` |
| **Copy-up is whole-file** | Appending one byte to a 5 GB lower-layer file copies 5 GB first (unless `metacopy=on` for metadata-only changes) | Never keep a database file in the image layer; put data on a volume |
| **Rename of a lower directory** | Without `redirect_dir`, `rename()` returns `EXDEV` and tools fall back to copy | `mv` of big directories can be slow or fail in containers |
| **`d_type` support required** | The backing filesystem (ext4, XFS with `ftype=1`) must return directory entry types | XFS created with `ftype=0` breaks overlay2 (a classic install-time failure) |
| **Backing filesystem and inodes** | The writable layer lives on `/var/lib/docker`'s filesystem | `df -i` inode exhaustion looks like "no space left on device" with free blocks |
| **Not POSIX-complete** | Some `rename`, hardlink-across-layers and `st_dev`/`st_ino` behaviours differ | Do not use inode numbers as identity across layers |

Kernel features worth knowing: `metacopy=on` (4.19), `volatile` (5.10, skips `sync`, safe for disposable build layers only), `userxattr` (5.11, unprivileged mounts), idmapped layers (5.19).

> **Modern note.** With the containerd image store (Chapter 8) the layer directories are managed by containerd's snapshotter instead of the `overlay2` graph driver, and other snapshotters exist: `native`, `btrfs`, `zfs`, lazy-pulling ones (`stargz`, `SOCI`) that start a container before all layers are downloaded, and EROFS/composefs-based approaches that give integrity-checked read-only layers. The kernel feature is the same; the bookkeeping moved.

---

# Part II: The runtime stack and the standards

# Chapter 6: The execution chain: `docker run` end to end

**Analogy.** Ordering a custom sofa. The front desk (`docker` CLI) writes the order; the sales office (`dockerd`) checks stock, reserves a delivery slot and drafts the build sheet; the warehouse (`containerd`) holds inventory and schedules a crew; the crew leader (the *shim*) stays on site for the whole job; the carpenter (`runc`) does the one-time assembly and leaves. The sofa (your process) outlives the carpenter, and the crew leader keeps the keys.

## 6.1 Who talks to whom

```
 docker CLI ─ HTTP/1.1 + JSON ─► dockerd         /var/run/docker.sock
 dockerd    ─ gRPC ────────────► containerd      /run/docker/containerd/containerd.sock (dockerd-managed)
 containerd ─ ttrpc ───────────► shim            a per-container unix socket, address printed by `shim start`
 shim       ─ fork/exec ───────► runc            a CLI, spoken to via command line + files (bundle, pid file, console socket)
 runc       ─ clone/setns/mount/pivot_root/execve ─► kernel
```

containerd's *task* API (abridged) is what dockerd actually calls to run something:

```
 Containers.Create{ id, image, runtime="io.containerd.runc.v2", spec (the OCI config as Any), snapshotter, snapshot_key }
 Tasks.Create   { container_id, rootfs[] (mount specs), stdin/stdout/stderr (fifo paths), terminal, options }
 Tasks.Start    { container_id }
 Tasks.Kill     { container_id, signal, all }
 Tasks.Wait     { container_id }                       → exit_status, exited_at
 Tasks.Delete   { container_id }
 events:  /tasks/create  /tasks/start  /tasks/exit{pid, exit_status}  /tasks/oom  /tasks/delete
```

**Why a shim per container?** Three duties that must survive daemon restarts: (1) be the container's **parent** (`PR_SET_CHILD_SUBREAPER`), so exit statuses can be collected after `dockerd`/`containerd` die and restart; (2) hold the **stdio** pipes open so output is not lost during a daemon upgrade; (3) stay small and stable (a few MB, no network, no image logic) so it is not the thing that crashes. This is the mechanism behind `live-restore`.

## 6.2 Happy path: sequence

```
 CLI            dockerd                     containerd           shim                 runc            kernel
  │ POST /containers/create                      │                  │                   │               │
  ├──────────────►│ validate flags, resolve image │                  │                   │               │
  │               │ create RW layer (snapshot)    │                  │                   │               │
  │               │ write config.v2.json,         │                  │                   │               │
  │               │   hostconfig.json             │                  │                   │               │
  │◄──── 201 {Id} ┤                               │                  │                   │               │
  │ POST /containers/<id>/start                   │                  │                   │               │
  ├──────────────►│ prepare network sandbox       │                  │                   │               │
  │               │  (netns, veth, bridge, NAT,   │                  │                   │               │
  │               │   port mappings, DNS)         │                  │                   │               │
  │               │ build OCI spec (namespaces,   │                  │                   │               │
  │               │  cgroupsPath, mounts, caps,   │                  │                   │               │
  │               │  seccomp, apparmor, limits)   │                  │                   │               │
  │               ├──► Containers.Create ────────►│                  │                   │               │
  │               ├──► Tasks.Create ─────────────►│ exec shim ──────►│                   │               │
  │               │                               │                  ├─ runc create ────►│ nsexec: clone │
  │               │                               │                  │                   ├──────────────►│ new ns, cgroup,
  │               │                               │                  │                   │ pivot_root,   │ mounts, caps,
  │               │                               │                  │                   │ seccomp       │ seccomp
  │               │                               │                  │                   │ init blocks   │ on exec.fifo
  │               ├──► Tasks.Start ──────────────►│                  ├─ runc start ─────►│ opens fifo ──►│ init: execve(app)
  │               │                               │◄── TaskStart ────┤  (runc exits)     │               │ app runs as PID 1
  │◄── attach streams (stdio fifos) ──────────────┴──────────────────┘                   │               │
  │               │                               │                  │ wait4(pid)        │               │
  │               │◄── TaskExit{exit_status} ─────┤◄─────────────────┤ (app exits)       │               │
  │               │ teardown: network, unmount, remove if --rm, apply restart policy                      │
```

Steps in prose, with the file or syscall that proves each:

1. **Create.** `dockerd` stores `/var/lib/docker/containers/<id>/config.v2.json` and `hostconfig.json`; the writable layer is prepared by the storage backend (an `overlay2` "init" layer holding `/etc/hosts`, `/etc/resolv.conf` mount points, or a containerd snapshot).
2. **Network sandbox.** libnetwork allocates an IP from the network's IPAM pool, creates a `veth` pair, attaches the host end to the bridge, programs NAT and port mappings (Chapter 10). In older releases this finished through an OCI hook (`libnetwork-setkey`) after runc created the namespaces; newer releases create the network namespace first and pass its path in the spec. **Verify** for your release.
3. **Spec.** `dockerd` translates your flags into an OCI runtime `config.json` (Chapter 7): `--memory` → `linux.resources.memory.limit`, `--cap-drop` → `process.capabilities`, `--read-only` → `root.readonly`, and so on.
4. **Task.** containerd mounts the snapshot (the overlay `mount` call happens here, with the `lowerdir=…` list), writes the bundle, starts the shim, and the shim runs `runc create`.
5. **Create/start split.** `runc create` builds the entire sandbox and then *blocks* the container's init on a FIFO (`exec.fifo`). `runc start` opens the FIFO, init unblocks and calls `execve` on your entrypoint. The split exists so that `create` can fail *before* user code runs, and so orchestrators can attach network or run hooks between the two phases.
6. **Exit.** The process exits, the shim's `wait4` collects the status and publishes `TaskExit`; `dockerd` records `State.ExitCode`, tears down networking, removes the container if `--rm`, and consults the restart policy.

`docker run` exit codes come from this chain: **125** the daemon failed to run the container, **126** the command could not be invoked (permissions, not executable), **127** command not found, otherwise the container's own exit code (**137** = killed by `SIGKILL`, **143** = `SIGTERM`).

## 6.3 Contention paths

| Contention | Where it happens | Visible result |
|---|---|---|
| Host port already used | during network setup in `start` (port allocator, iptables rule, or the `docker-proxy` bind) | `Bind for 0.0.0.0:8080 failed: port is already allocated`; the container stays in `Created` |
| Two `docker run --name x` | name reservation in `create` | `Conflict. The container name "/x" is already in use` |
| `docker stop` racing `docker rm` | per-container lock in `dockerd` serialises them | second command waits, or reports "removal already in progress" |
| Same layer pulled by two concurrent pulls | content-store ingest lock keyed by digest | one downloads, the other waits and reuses; total concurrency capped by `max-concurrent-downloads` (3 by default) |
| Starting hundreds of containers at once | `dockerd` network setup, iptables rule insertion and `runc` forks are serial-ish | start latency grows nonlinearly; spread starts or reduce rules per container |

## 6.4 Error and recovery paths

```
 failure                          what survives                                   what recovers it
 ───────────────────────────────  ──────────────────────────────────────────────  ───────────────────────────
 runc create fails                nothing started; bundle left behind             dockerd cleans up, exit 125/126
 (bad mount, bad seccomp JSON)    container record in "Created"/"Exited"
 app crashes                      shim collects exit status                       restart policy (below)
 dockerd crashes / restarts       containers + shims keep running IF live-restore  on startup dockerd restores state
                                  is enabled; otherwise dockerd stops them        from /var/lib/docker + containerd
 containerd restarts              shims keep running (they are separate processes) containerd reconnects to each shim
 a shim is killed                 the container process normally keeps running     task state is "unknown"; nothing
                                  but nothing collects its exit or serves its I/O  collects its exit: restart the container
 host reboot                      nothing; restart policy starts containers again  dockerd at boot
```

**Restart policy backoff.** `--restart on-failure|always|unless-stopped`: the delay before a restart starts at **100 ms and doubles on each consecutive failure up to a cap of one minute**, and is reset when the container ran for at least ten seconds. A crash-looping container therefore settles to about one attempt per minute. (Verify constants in `restartmanager` for your version; they have been stable for years.)

> **Modern note.** `live-restore` is off by default: restarting `dockerd` (for example during a package upgrade) *stops every container* unless `"live-restore": true` is set in `daemon.json`. It does not cover everything (some changes, such as the network or storage driver, still require a restart that drops containers). Test the upgrade path rather than assuming.

---

# Chapter 7: OCI runtime specification and `runc` internals

**Analogy.** The OCI runtime spec is the *standard form* (like a building permit). It contains everything an inspector (runtime) needs to build the unit: which walls (namespaces), which meters (cgroups), which fixtures (mounts), which rules (caps, seccomp). Docker fills in the form; `runc` reads it and builds; any compliant builder (crun, youki, gVisor's `runsc`, Kata) accepts the same form.

## 7.1 The bundle and `config.json` (real output)

A bundle is a directory with `config.json` and the root filesystem directory it names. This is real, abridged output of `runc spec` (runc 1.5.3, `ociVersion: 1.3.0`), annotated:

```jsonc
{
 "ociVersion": "1.3.0",
 "process": {
  "terminal": true,                       // allocate a pty and hand the master fd to the caller
  "user": { "uid": 0, "gid": 0 },
  "args": ["sh"],                         // the command: becomes PID 1 in the pid namespace
  "env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin", "TERM=xterm"],
  "cwd": "/",
  "capabilities": {                       // each is a SET (see Chapter 4); runc's template is minimal
   "bounding":  ["CAP_AUDIT_WRITE", "CAP_KILL", "CAP_NET_BIND_SERVICE"],
   "effective": ["CAP_AUDIT_WRITE", "CAP_KILL", "CAP_NET_BIND_SERVICE"],
   "permitted": ["CAP_AUDIT_WRITE", "CAP_KILL", "CAP_NET_BIND_SERVICE"]
  },
  "rlimits": [{ "type": "RLIMIT_NOFILE", "hard": 1024, "soft": 1024 }],
  "noNewPrivileges": true                  // PR_SET_NO_NEW_PRIVS
 },
 "root": { "path": "rootfs", "readonly": true },
 "hostname": "runc",                       // sethostname() inside the UTS namespace
 "mounts": [                               // performed in order, inside the new mount namespace
  { "destination": "/proc",          "type": "proc" },
  { "destination": "/dev",           "type": "tmpfs" },
  { "destination": "/dev/pts",       "type": "devpts" },
  { "destination": "/dev/shm",       "type": "tmpfs" },
  { "destination": "/dev/mqueue",    "type": "mqueue" },
  { "destination": "/sys",           "type": "sysfs" },
  { "destination": "/sys/fs/cgroup", "type": "cgroup" }
 ],
 "linux": {
  "resources": { "devices": [{ "allow": false, "access": "rwm" }] },   // device cgroup: deny all by default
  "namespaces": [ {"type":"pid"}, {"type":"network"}, {"type":"ipc"}, {"type":"uts"}, {"type":"mount"} ],
  // adding "path": "/proc/1234/ns/net" to an entry JOINS that namespace instead of creating one
  "maskedPaths":   ["/proc/acpi", "/proc/asound", "/proc/kcore", "/proc/keys", "/proc/latency_stats",
                    "/proc/timer_list", "/proc/timer_stats", "/proc/sched_debug", "/sys/firmware", "/proc/scsi"],
  "readonlyPaths": ["/proc/bus", "/proc/fs", "/proc/irq", "/proc/sys", "/proc/sysrq-trigger"]
 }
}
```

Fields Docker adds that the bare template lacks: `linux.cgroupsPath` (where to create the cgroup), `linux.resources.memory/cpu/pids/blockIO`, `linux.seccomp` (the profile), `process.apparmorProfile`, `process.oomScoreAdj`, `linux.uidMappings`/`gidMappings` (user namespaces), `hooks`, and the container's bind mounts for volumes, `/etc/hosts`, `/etc/resolv.conf`.

**Hooks** (run by the *runtime*, in a stated namespace): `createRuntime` (runtime namespace, after namespaces exist, before `pivot_root`: where network plumbing historically happened), `createContainer`, `startContainer`, `poststart`, `poststop`. The legacy `prestart` hook is deprecated. Hooks are a classic place for startup latency and failures.

## 7.2 Lifecycle

```
              runc create                 runc start               process exits / runc kill
 (none) ────────────────► creating ──► created ─────────────► running ─────────────────► stopped ──► runc delete ──► (none)
                              │            ▲                     │
                         fails here:       │ init is blocked on   │ runc state reports: "status": one of the four
                         nothing ran       │ exec.fifo            │
```

## 7.3 What `runc create` does inside

```
 runc (parent, Go)                                    "runc init" processes                   kernel
 ───────────────────                                  ──────────────────────                 ───────
 read bundle/config.json, validate
 create state dir /run/…/<id>, exec.fifo
 fork /proc/self/exe "init"  (a sealed copy of the binary: CVE-2019-5736 mitigation)
      │ the new process starts in C (nsexec.c, a constructor) BEFORE the Go runtime:
      │   stage 0 : read the config bundle from a pipe (netlink-style message), setns()/unshare()
      │             into the requested namespaces; double-clone so the final process is
      │             a CHILD of the pid namespace, not its creator
      │   stage 1 : (user ns) map uids/gids; then clone again
      │   stage 2 : final process, already inside all namespaces, becomes the Go init
 parent: create cgroup, write the init pid into it (cgroup.procs) ───────────────────────────► charged + limited
 parent ◄──► init: JSON messages over a sync pipe: procReady / procHooks / procResume
 Go init (inside the container):
     mount rootfs, mounts[] (propagation, then each mount in order)
     create device nodes / bind host devices   (or none in rootless)
     pivot_root, detach old root                                                      ← Chapter 2
     mask + read-only paths, sysctls, hostname
     drop capabilities, set no_new_privs, load seccomp filter  (LAST, so setup can use privileged syscalls)
     open exec.fifo for write   ── blocks here until `runc start` ──
 runc start: open exec.fifo for read ──► init unblocks ──► execve(process.args) 
```

Why `nsexec` is written in C: as Chapter 2 showed, namespace operations are per-thread and Go runtimes start threads immediately; the only race-free place to enter namespaces is before the Go runtime exists.

The on-disk state file lets later `runc` invocations (a different process, possibly minutes later) find the container:

```json
{
  "id": "e3b0c4429...",
  "init_process_pid": 4182,
  "init_process_start": 1234567,      // start time from /proc/<pid>/stat: guards against PID reuse
  "created": "2026-12-06T08:00:00Z",
  "rootless": false,
  "cgroup_paths": { "": "/sys/fs/cgroup/system.slice/docker-e3b0c4429.scope" },
  "namespace_paths": { "NEWNET": "/proc/4182/ns/net", "NEWNS": "/proc/4182/ns/mnt" },
  "config": { "...": "the full translated container config" }
}
```

`init_process_start` is a small but important design: a PID number can be recycled, but the pair (PID, start time) identifies one process uniquely.

---

# Chapter 8: OCI image specification, digests and layers

**Analogy.** Sealed shipping crates. The **manifest** is the packing list: it names each crate by a *tamper-evident seal* (a SHA-256 of its contents). The **config** describes how to assemble and run the contents. If any crate or the list changes by one bit, the seal changes, so everyone can verify they received exactly what was published.

## 8.1 Content addressing: three artefacts, three kinds of ID

```
   registry                                           local content store
   ────────                                           ───────────────────
   image reference  nginx:1.27   (mutable tag!)  ──►  index/manifest digest   sha256:aaa…  (immutable)
                                                         │
        platform pick (os/arch/variant)                  ▼
   ┌─ image index ────────────────────────┐        ┌─ manifest ─────────────────────────────────┐
   │ manifests: [                          │        │ config:  { digest: sha256:ccc…, size }     │
   │   {digest: sha256:aaa, platform: amd64}│  ───►  │ layers:  [ {digest sha256:l0, size, type}, │
   │   {digest: sha256:bbb, platform: arm64}│        │            {digest sha256:l1, …}, … ]      │
   │ ]                                      │        │ subject: {…}   artifactType: …  (spec 1.1) │
   └────────────────────────────────────────┘        └──────────────┬──────────────────────────┘
                                                                     ▼
                                                  ┌─ image config (JSON blob, digest = image ID) ───┐
                                                  │ architecture, os                                 │
                                                  │ config: { Env, Entrypoint, Cmd, User, WorkingDir,│
                                                  │           ExposedPorts, Volumes, StopSignal, … } │
                                                  │ rootfs: { type: "layers",                        │
                                                  │           diff_ids: [ sha256:d0, sha256:d1, … ] }│
                                                  │ history: [ {created_by: "RUN …", empty_layer?} ] │
                                                  └──────────────────────────────────────────────────┘
```

Three different hashes for each layer, each answering a different question:

| Identity | Hash of | Appears in | Why it exists |
|---|---|---|---|
| **digest** | the blob **as stored/transferred** (usually compressed) | `manifest.layers[].digest` | verify what you downloaded; dedupe on the wire |
| **DiffID** | the **uncompressed** tar stream | `config.rootfs.diff_ids[]` | identity of the *filesystem change*, independent of compression (gzip output is not canonical: recompressing changes the digest but not the DiffID) |
| **ChainID** | `sha256(parentChainID + " " + DiffID)`; `ChainID(0) = DiffID(0)` | snapshotter keys, layer store | identity of a *stack*: the same top layer over a different base is a different filesystem |

```
 ChainID(L0) = DiffID(L0)
 ChainID(L1) = sha256( "<ChainID(L0)> <DiffID(L1)>" )     ← ASCII text: both values keep their "sha256:" prefix, one space between
 ChainID(L2) = sha256( "<ChainID(L1)> <DiffID(L2)>" )
 two images sharing L0..L1 share the same ChainID(L1) → the same snapshot on disk, stored once.
```

### `layerid`: compute all three

```go
// cmd/layerid/main.go
// layerid computes the three identities every image layer has:
//
//	digest   sha256 of the blob exactly as stored/transferred (compressed bytes)  -> manifest.layers[].digest
//	DiffID   sha256 of the UNcompressed tar stream                               -> config.rootfs.diff_ids[]
//	ChainID  sha256(parentChainID + " " + DiffID), ChainID(0) = DiffID(0)        -> snapshotter keys
//
// usage: layerid layer0.tar.gz layer1.tar.gz ...   (bottom layer first)
package main

import (
	"compress/gzip"
	"crypto/sha256"
	"encoding/hex"
	"fmt"
	"io"
	"os"
)

func main() {
	if len(os.Args) < 2 {
		fmt.Fprintln(os.Stderr, "usage: layerid LAYER_FILE...")
		os.Exit(2)
	}
	var chain string
	fmt.Printf("%-3s %-71s %-71s %s\n", "#", "digest (compressed)", "diffID (uncompressed)", "chainID")
	for i, path := range os.Args[1:] {
		digest, diffID, size, err := identify(path)
		if err != nil {
			fmt.Fprintf(os.Stderr, "layerid: %s: %v\n", path, err)
			os.Exit(1)
		}
		if i == 0 {
			chain = diffID
		} else {
			h := sha256.Sum256([]byte(chain + " " + diffID))
			chain = "sha256:" + hex.EncodeToString(h[:])
		}
		fmt.Printf("%-3d %-71s %-71s %s  (%d bytes)\n", i, digest, diffID, chain, size)
	}
}

// identify streams the file twice through hashers; nothing is held in memory,
// so a multi-gigabyte layer costs a few KB of RAM.
func identify(path string) (digest, diffID string, size int64, err error) {
	f, err := os.Open(path)
	if err != nil {
		return "", "", 0, err
	}
	defer f.Close()

	var magic [2]byte
	if _, err = io.ReadFull(f, magic[:]); err != nil {
		return "", "", 0, err
	}
	if _, err = f.Seek(0, io.SeekStart); err != nil {
		return "", "", 0, err
	}

	h := sha256.New()
	if size, err = io.Copy(h, f); err != nil {
		return "", "", 0, err
	}
	digest = "sha256:" + hex.EncodeToString(h.Sum(nil))

	if magic != [2]byte{0x1f, 0x8b} { // not gzip: blob already is the tar, DiffID == digest
		return digest, digest, size, nil
	}
	if _, err = f.Seek(0, io.SeekStart); err != nil {
		return "", "", 0, err
	}
	zr, err := gzip.NewReader(f)
	if err != nil {
		return "", "", 0, err
	}
	defer zr.Close()
	d := sha256.New()
	if _, err = io.Copy(d, zr); err != nil { // multistream gzip is handled by default
		return "", "", 0, err
	}
	return digest, "sha256:" + hex.EncodeToString(d.Sum(nil)), size, nil
}
```

Real output for three synthetic layers (columns trimmed; the ChainIDs were cross-checked against an independent Python implementation and matched):

```
 #   digest (compressed)        diffID (uncompressed)       chainID
 0   sha256:33411b4f…15be857e   sha256:6de9a2c5…9a2efbaf    sha256:6de9a2c5…9a2efbaf     ← equals its own DiffID
 1   sha256:3a344063…5fb47a9a2  sha256:8f8acd42…1db383      sha256:8f845f47…2b8a16        ← new hash: parent chain + diffID
 2   sha256:6cce17b2…e549495    sha256:6505fca9…096513      sha256:34d30adf…3241c92
```

Memory behaviour worth noting: both hashes are computed by *streaming* the file; a 5 GiB layer costs kilobytes of RAM. `io.ReadAll` on a layer is a classic way to turn a pull into an OOM.

## 8.2 Media types

| Media type | Meaning |
|---|---|
| `application/vnd.oci.image.index.v1+json` | multi-platform index (Docker legacy: `…manifest.list.v2+json`) |
| `application/vnd.oci.image.manifest.v1+json` | single-platform manifest (Docker legacy: `…distribution.manifest.v2+json`) |
| `application/vnd.oci.image.config.v1+json` | image config |
| `application/vnd.oci.image.layer.v1.tar+gzip` / `+zstd` / plain `.tar` | layer blobs |

> **Modern note (image-spec 1.1, 2024).** Manifests may carry `artifactType` and a `subject` pointing at another manifest, which is how signatures (cosign/Notation), SBOMs and attestations attach to an image without changing its digest. Registries that implement the distribution-spec 1.1 **referrers API** (`GET /v2/<name>/referrers/<digest>`) list them. `zstd` layers decompress faster than gzip at similar ratios and are supported by recent BuildKit/containerd; confirm your registries and scanners accept them before switching.

## 8.3 What `docker pull` does on the wire

```
 1. GET /v2/                                  → 401 + "WWW-Authenticate: Bearer realm=…,service=…,scope=repository:library/nginx:pull"
 2. GET <realm>?service=…&scope=…             → short-lived token
 3. GET /v2/library/nginx/manifests/1.27      (Accept: index, manifest, legacy types)  → index
 4. pick the entry matching this host's os/arch/variant → GET /v2/…/manifests/sha256:<that digest>
 5. GET /v2/…/blobs/sha256:<config>           → image config; read rootfs.diff_ids
 6. for each layer NOT already present (checked by digest, HEAD or local store):
       GET /v2/…/blobs/sha256:<layer>         → often 307 redirect to object storage/CDN; resumable with Range
       verify sha256 while streaming; store in the content store under that digest
 7. decompress + apply layers in order → snapshots keyed by ChainID
 Tags are mutable pointers; digests are immutable. Production deploys should pin `image@sha256:…`.
```

## 8.4 Where images live: graph drivers vs the containerd image store

| | Classic graph driver (`overlay2`) | containerd image store |
|---|---|---|
| Blobs | extracted layers only (compressed blobs are discarded) | compressed blobs **kept** in a content store by digest, plus snapshots |
| Path | `/var/lib/docker/overlay2`, `image/overlay2/` | `/var/lib/containerd/io.containerd.content.v1.content`, `…snapshotter.v1.overlayfs` |
| Multi-platform | single platform per local image | full index stored; attestations and referrers preserved |
| Lazy pull | no | possible with remote snapshotters |

> **Modern note.** In the Docker Engine 29 line the containerd image store became the default for *fresh* installations, while existing hosts keep their current graph driver until migrated (**verify** in the release notes for your exact version; `docker info` shows `Storage Driver` and, with the containerd store, `driver-type: io.containerd.snapshotter.v1`). Disk accounting, `docker system df` numbers and path layouts differ between the two, which matters for the disk-full playbook in Chapter 16.

## 8.5 Applying an untrusted layer safely (`layerfs`)

**Analogy.** Unpacking a delivery of crates from an unknown shipper: you open each crate on a table *inside a locked room*, never in the lobby. A crate whose label says "deliver to ../../vault" is rejected on sight.

A layer is a tar produced by someone else. The "zip-slip" family of bugs (entry named `../../etc/cron.d/x`, or a symlink entry followed by a write *through* it) has hit many unpackers. Pre-1.24 Go code had to sanitise strings and still race against symlinks. `os.Root` (Go 1.24) opens a directory and resolves every subsequent path *relative to it with the kernel enforcing containment* (symlinks and `..` that would leave the root are refused).

```go
// layerfs/apply.go
// Package layerfs applies an OCI/Docker layer tar onto a directory without trusting it.
// All file system access goes through *os.Root (Go 1.24+), which the runtime resolves with
// openat2/O_NOFOLLOW-style checks so that neither ".." nor a symlink can leave the root,
// even if a symlink was planted by an earlier layer.
package layerfs

import (
	"archive/tar"
	"errors"
	"fmt"
	"io"
	"io/fs"
	"os"
	"path"
	"strings"
)

const (
	whiteoutPrefix = ".wh."
	opaqueMarker   = ".wh..wh..opq"
)

// Limits bounds what an untrusted layer may consume (decompression bombs, inode exhaustion).
type Limits struct {
	MaxEntries  int
	MaxFileSize int64
}

// Apply unpacks one layer. Teaching scope: regular files, directories and whiteouts only;
// symlinks, hardlinks and device nodes are rejected (production appliers must support them,
// ideally with the same Root-confined access).
func Apply(root *os.Root, r io.Reader, lim Limits) error {
	tr := tar.NewReader(r)
	seen := map[string]bool{} // paths materialised by THIS layer (needed for opaque dirs)
	for n := 0; ; n++ {
		hdr, err := tr.Next()
		if errors.Is(err, io.EOF) {
			return nil
		}
		if err != nil {
			return err
		}
		if lim.MaxEntries > 0 && n >= lim.MaxEntries {
			return fmt.Errorf("layer has more than %d entries", lim.MaxEntries)
		}
		name, err := cleanName(hdr.Name)
		if err != nil {
			return err
		}
		if name == "." {
			continue
		}
		dir, base := path.Split(name)
		dir = strings.TrimSuffix(dir, "/")
		if dir == "" {
			dir = "."
		}

		switch {
		case base == opaqueMarker:
			// "hide everything that the lower layers put in dir", but keep what this layer added.
			if err := clearDir(root, dir, seen); err != nil {
				return err
			}
		case strings.HasPrefix(base, whiteoutPrefix):
			target := path.Join(dir, strings.TrimPrefix(base, whiteoutPrefix))
			if err := removeTree(root, target); err != nil && !errors.Is(err, fs.ErrNotExist) {
				return fmt.Errorf("whiteout %s: %w", target, err)
			}
		case hdr.Typeflag == tar.TypeDir:
			if err := mkdirAll(root, name); err != nil {
				return err
			}
			seen[name] = true
		case hdr.Typeflag == tar.TypeReg:
			if lim.MaxFileSize > 0 && hdr.Size > lim.MaxFileSize {
				return fmt.Errorf("%s: declared size %d exceeds limit", name, hdr.Size)
			}
			if err := mkdirAll(root, dir); err != nil {
				return err
			}
			// O_EXCL is wrong here (a layer legitimately replaces lower files); O_TRUNC is right.
			// Permission bits only: setuid/setgid/sticky from the tar are NOT applied in this sketch.
			f, err := root.OpenFile(name, os.O_CREATE|os.O_WRONLY|os.O_TRUNC, hdr.FileInfo().Mode().Perm())
			if err != nil {
				return fmt.Errorf("create %s: %w", name, err)
			}
			// Never trust hdr.Size: bound the copy by reading one byte past the limit.
			max := lim.MaxFileSize
			if max <= 0 {
				max = 1 << 40
			}
			written, err := io.Copy(f, io.LimitReader(tr, max+1))
			cerr := f.Close()
			if err != nil || cerr != nil {
				return fmt.Errorf("write %s: %w", name, errors.Join(err, cerr))
			}
			if written > max {
				return fmt.Errorf("%s: content exceeds limit", name)
			}
			seen[name] = true
		default:
			return fmt.Errorf("%s: unsupported entry type %q", name, hdr.Typeflag)
		}
	}
}

// cleanName rejects instead of silently "fixing" hostile names: a layer containing ".." or
// an absolute path is evidence of tampering, and failing loudly is the useful behaviour.
func cleanName(name string) (string, error) {
	if strings.HasPrefix(name, "/") {
		return "", fmt.Errorf("absolute path in layer: %q", name)
	}
	for _, el := range strings.Split(name, "/") {
		if el == ".." {
			return "", fmt.Errorf("path traversal in layer: %q", name)
		}
	}
	return path.Clean(name), nil
}

// os.Root (1.24) has Mkdir but no MkdirAll; build it from components.
func mkdirAll(root *os.Root, dir string) error {
	if dir == "." || dir == "" {
		return nil
	}
	cur := ""
	for _, el := range strings.Split(dir, "/") {
		cur = path.Join(cur, el)
		if err := root.Mkdir(cur, 0o755); err != nil && !errors.Is(err, fs.ErrExist) {
			return fmt.Errorf("mkdir %s: %w", cur, err)
		}
	}
	return nil
}

func removeTree(root *os.Root, name string) error {
	fi, err := root.Lstat(name)
	if err != nil {
		return err
	}
	if fi.IsDir() {
		d, err := root.Open(name)
		if err != nil {
			return err
		}
		names, err := d.Readdirnames(-1)
		d.Close()
		if err != nil {
			return err
		}
		for _, n := range names {
			if err := removeTree(root, path.Join(name, n)); err != nil {
				return err
			}
		}
	}
	return root.Remove(name)
}

func clearDir(root *os.Root, dir string, keep map[string]bool) error {
	d, err := root.Open(dir)
	if errors.Is(err, fs.ErrNotExist) {
		return nil
	}
	if err != nil {
		return err
	}
	names, err := d.Readdirnames(-1)
	d.Close()
	if err != nil {
		return err
	}
	for _, n := range names {
		p := path.Join(dir, n)
		if keep[p] {
			continue
		}
		if err := removeTree(root, p); err != nil {
			return err
		}
	}
	return nil
}
```

Test cases that passed under the race detector (output of the real test run):

```
 dotdot       rejected: path traversal in layer: "../evil"
 absolute     rejected: absolute path in layer: "/abs"
 symlink-esc  rejected: create link/pwn: openat link/pwn: path escapes from parent    ← planted symlink to outside
 too-big      rejected: big: declared size 64 exceeds limit
 whiteout + opaque: old.txt removed; opaque dir d kept only z (the file added by the SAME layer)
```

Subtleties the code handles on purpose:

- **Opaque markers are order-independent.** Tar order is not guaranteed: `d/.wh..wh..opq` can appear *after* `d/z` in the same layer. The applier tracks what *this layer* created (`seen`) and clears only what came from below.
- **Never trust `hdr.Size`.** The copy is bounded by `LimitReader(max+1)` so a lying header cannot write past the limit.
- **Permission bits only.** setuid/setgid bits from the archive are dropped in this teaching version; production appliers (containerd's `archive` package) must preserve them while still confining paths, and must also handle symlinks, hardlinks, devices and extended attributes.

---

# Chapter 9: BuildKit

**Analogy.** A kitchen run by a head chef who has memorised every recipe step *and exactly which ingredients went into each dish*. When you re-order, she checks the fridge for any prepared item whose recipe and inputs are byte-identical and only cooks what changed. She also cooks independent dishes in parallel and never prepares dishes nobody ordered.

## 9.1 Pipeline

```
 Dockerfile ──► FRONTEND (dockerfile.v0, runs as a container image) ──► LLB  (a protobuf DAG, "assembly language for builds")
                                                                           │ ops: source (image/git/local/http), exec (RUN), file (COPY/mkdir), merge, diff, build
                                                                           ▼
                                                                       SOLVER
                                                                           │ for every vertex: compute cache key
                                                                           │   key = digest(op definition) + cache keys of its inputs
                                                                           │   COPY adds a checksum of the actual file contents
                                                                           │ cache hit?  reuse the stored snapshot : schedule on a worker
                                                                           ▼
                                                              WORKER / EXECUTOR (runc or containerd) runs RUN steps in a sandbox
                                                                           ▼
                                                              EXPORTER: image (docker/containerd store), OCI tar, local dir, registry push
```

```
 Multi-stage build as a graph (independent branches run in parallel; unused stages are never built):
        FROM golang AS build          FROM node AS web          FROM scratch AS unused
              │                              │                         (not reachable from the target → skipped)
        RUN go mod download            RUN npm ci
              │  ← cache key depends on go.mod/go.sum only (COPY go.mod go.sum first)
        COPY . .                        RUN npm run build
              │  ← key depends on ALL source files
        RUN go build ──────┐               │
                           ▼               ▼
                       FROM distroless  COPY --from=build … ; COPY --from=web …   → final image
```

The practical rule of "put rarely-changing steps first" is nothing more than this key derivation: **a changed vertex invalidates every vertex downstream of it**.

## 9.2 Features that change how you build

| Feature | Syntax | Mechanism |
|---|---|---|
| Cache mounts | `RUN --mount=type=cache,target=/go/pkg/mod …` | a persistent directory attached to the step; **not** part of the cache key and **not** in the image |
| Secrets | `RUN --mount=type=secret,id=npmrc …` | tmpfs-mounted for that step only; never stored in a layer |
| SSH agent | `RUN --mount=type=ssh …` | forwards the agent socket |
| Heredocs | `RUN <<EOF … EOF` | multi-line scripts without `&&` chains |
| Remote cache | `--cache-to/--cache-from type=registry,…` (also `gha`, `s3`, `azblob`, `local`, `inline`) | export cache blobs so CI runners share work |
| Multi-platform | `--platform linux/amd64,linux/arm64` | one build per platform, assembled into an index; emulation via QEMU `binfmt_misc` is **slow**; prefer native builders or cross-compilation (`FROM --platform=$BUILDPLATFORM`, `TARGETARCH`) |
| Attestations | `--provenance`, `--sbom` | extra manifests attached to the image (below) |

A hardened Go build that uses these:

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.24 AS build
ARG TARGETOS TARGETARCH
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags='-s -w' -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

## 9.3 Gotchas that cost hours

- **Attestation manifests surprise registries and scanners.** With attestations enabled (provenance is added by default in recent Buildx when pushing with a BuildKit driver; SBOMs are opt-in), the pushed *index* contains extra entries whose platform shows as `unknown/unknown`. Some registries' UIs, garbage collectors and older scanners mishandle them. If you do not consume the attestations, disable them (`--provenance=false`) or adopt tooling that understands referrers.
- **Timestamps break reproducibility.** Layer tars embed file mtimes; set `SOURCE_DATE_EPOCH` and use the build's timestamp-rewrite options where available so identical inputs yield identical digests. Without that, every build produces a new digest even if nothing changed.
- **`COPY . .` before dependency install** busts the dependency cache on every edit. Use `.dockerignore` (also keeps secrets and `.git` out of the build context, which is uploaded to the builder).
- **Cache-mount contents are per-builder.** On ephemeral CI runners they start empty unless you also export/import them.
- **`RUN apt-get update` in its own layer** goes stale; combine with the install in one `RUN`, and pin versions where reproducibility matters.

> **Modern note.** BuildKit has been the default builder for the Docker CLI on Linux since Engine 23.0; the legacy builder is deprecated. `docker build` is now `docker buildx build` under the hood, and the builder can run inside the daemon, in a container (`docker-container` driver), in Kubernetes, or remotely.

---

# Part III: Networking and storage plumbing

# Chapter 10: Bridge networking, `veth`, NAT and published ports

**Analogy.** An apartment building. Each apartment (container) has a private cable to the lobby switchboard (the **bridge**, `docker0`). Calls *out* to the city leave through the building's single public phone number (**masquerade**), and the doorman (**DNAT**) forwards calls arriving on extension 8080 to the right apartment. A mailroom clerk (`docker-proxy`) handles the awkward cases where the doorman's rules do not apply.

## 10.1 Topology

```
 ┌──────────────────────────────────── host network namespace ─────────────────────────────────────┐
 │                                                                                                  │
 │  eth0 203.0.113.10 ──── routing / netfilter ────┐                                                │
 │                                                  │                                                │
 │                                         ┌────────┴────────┐                                       │
 │                                         │  docker0 bridge │  172.17.0.1/16   (L2 switch + L3 gw) │
 │                                         └──┬───────────┬──┘                                       │
 │                                  vethA1B2 ─┘           └─ vethC3D4                                │
 └────────────────────────────────────┼───────────────────────┼────────────────────────────────────┘
                                      │ (veth pair: a virtual patch cable, two ends, one wire)
 ┌──────── container 1 netns ─────────┼──────┐   ┌──────── container 2 netns ─────────────────────┐
 │   eth0 172.17.0.2/16   ◄───────────┘      │   │   eth0 172.17.0.3/16                           │
 │   default via 172.17.0.1                    │   │   default via 172.17.0.1                       │
 │   lo (127.0.0.1)                            │   │   lo                                           │
 └─────────────────────────────────────────────┘   └────────────────────────────────────────────────┘
```

The same plumbing done by hand (illustrative; needs `iproute2` and root):

```bash
ip netns add c1                                          # new, empty network namespace (lo is down)
ip link add veth-h type veth peer name veth-c            # create the virtual cable
ip link set veth-c netns c1                              # move one end into the namespace
ip link set veth-h master docker0 && ip link set veth-h up   # plug the other end into the bridge
ip -n c1 link set lo up
ip -n c1 link set veth-c name eth0
ip -n c1 addr add 172.17.0.50/16 dev eth0 && ip -n c1 link set eth0 up
ip -n c1 route add default via 172.17.0.1
iptables -t nat -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE   # what Docker installs once per network
```

That is essentially the whole of libnetwork's bridge driver; the rest is IPAM (address allocation), rule bookkeeping and cleanup.

## 10.2 Drivers at a glance

| Driver | Mechanism | Use |
|---|---|---|
| `bridge` | veth + Linux bridge + NAT | default single-host networking |
| `host` | shares the host's network namespace (no isolation, no NAT) | highest throughput, port collisions are yours to manage |
| `none` | loopback only | untrusted batch work, or custom plumbing |
| `macvlan` / `ipvlan` | container gets an address on the physical L2/L3 network | legacy integration; needs switch cooperation |
| `overlay` | VXLAN between hosts (Swarm) | multi-host in Swarm; Kubernetes uses CNI plugins instead |

## 10.3 Packet walks

**Outbound** (`curl https://example.org` inside container 1):

```
 container eth0 ──veth──► docker0 (bridge forwards at L2 to the gateway MAC, which is the host)
   ► host routing table: not local → forward via eth0
   ► netfilter FORWARD chain  (DOCKER-USER, then Docker's ISOLATION/FORWARD chains ACCEPT established + outbound)
   ► nat POSTROUTING: MASQUERADE rewrites src 172.17.0.2 → 203.0.113.10 and records the flow in conntrack
   ► eth0 out.   Reply: conntrack matches the 5-tuple, un-NATs dst back to 172.17.0.2, forwards to docker0.
```

**Inbound** (`docker run -p 8080:80`, client connects to host:8080):

```
 eth0 in ► nat PREROUTING ► DOCKER chain:  -p tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
   ► routing: dst is now 172.17.0.2 → forward   ► FORWARD: allowed by the per-container ACCEPT rule
   ► docker0 ► veth ► container:80.      The reply is un-DNATed by conntrack automatically.
```

Representative rules (exact chain names and layout change between releases; always read the live ruleset with `iptables-save` or `nft list ruleset`):

```
 *nat
 -A PREROUTING -m addrtype --dst-type LOCAL -j DOCKER
 -A DOCKER ! -i docker0 -p tcp -m tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
 -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE
 *filter
 -A FORWARD -j DOCKER-USER                                  ← YOUR rules go here; Docker never rewrites this chain
 -A FORWARD -o docker0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
 -A DOCKER -d 172.17.0.2/32 ! -i docker0 -o docker0 -p tcp -m tcp --dport 80 -j ACCEPT
```

## 10.4 Why the userland proxy exists

DNAT in `PREROUTING` only applies to packets that **arrive on an interface**. Traffic from the host itself to `localhost:8080` leaves via the `OUTPUT` chain and never traverses `PREROUTING`, and a container reaching its own published port via the host address needs *hairpin* NAT. Docker's historical answer is `docker-proxy`, a small process per published port that accepts and copies bytes to the container. Setting `"userland-proxy": false` instead uses `route_localnet` plus extra NAT rules and removes the per-port process (lower overhead at thousands of ports), at the cost of subtle behaviour differences. Choose it deliberately and test `localhost` and hairpin access.

## 10.5 Gotchas

- **Published ports bypass your host firewall.** Docker inserts DNAT in `PREROUTING` and ACCEPT rules in `FORWARD` *before* `ufw`/`firewalld` `INPUT` rules ever see the traffic, so `-p 8080:80` exposes the port on every interface even when the firewall says "deny incoming". Fixes: publish to loopback or a specific address (`-p 127.0.0.1:8080:80`), filter in the `DOCKER-USER` chain, or put an authenticated reverse proxy in front. Recent Engine releases tightened some of these defaults (for example, unpublished container ports are no longer directly reachable from other hosts); **verify** behaviour on your version with `nmap` from another machine rather than reading the docs.
- **MTU mismatch.** `docker0` defaults to MTU 1500. On clouds with encapsulation (1450, or 8951 jumbo frames) or behind VPNs, large packets are silently dropped when `DF` is set and ICMP "fragmentation needed" is filtered: small requests work, large responses hang. Set the network MTU (`--opt com.docker.network.driver.mtu=…` or `"mtu"` in `daemon.json`).
- **Which firewall backend.** `iptables --version` printing `(nf_tables)` means iptables is a compatibility layer over nftables; rules created through it are visible with `nft list ruleset` but may conflict with native nft tooling. Recent Engine releases added a native nftables backend (initially experimental; **verify** its status in your release notes).
- **Name collisions between bridges:** the default `172.17.0.0/16` often overlaps corporate VPN ranges; set `"default-address-pools"` in `daemon.json` before the first network is created.
- **IPv6** is off by default on the default bridge; enabling it needs a prefix and `ip6tables` handling, and forgetting to filter it makes containers reachable over v6 when v4 is firewalled.

---

# Chapter 11: Embedded DNS and `conntrack`

**Analogy.** The building's *receptionist* (embedded DNS) knows every resident by name and answers instantly; for outside numbers she calls the city directory (upstream resolvers). The *visitor log* (conntrack) records every conversation in progress so replies can be routed back; when the log book is full, new visitors are turned away while existing conversations carry on.

## 11.1 Embedded DNS at `127.0.0.11`

On **user-defined** networks (not the default `bridge`), the container's `/etc/resolv.conf` contains `nameserver 127.0.0.11`. There is no process listening on that address in the container: `dockerd` enters the container's network namespace, opens a UDP and a TCP socket on random ports and installs NAT rules *inside that namespace* that redirect `127.0.0.11:53` to them.

```
 container app ── getaddrinfo("db") ──► 127.0.0.11:53 (in container netns)
        │  iptables (nat, container netns) DNAT 127.0.0.11:53 → 127.0.0.11:<random>
        ▼
 dockerd resolver (listening inside that netns)
        ├─ name is a container/alias on a network this container is attached to → answer from libnetwork's table
        └─ otherwise forward to the host's upstream resolvers (from the host's resolv.conf;
           loopback stubs such as systemd-resolved's 127.0.0.53 are replaced by the real upstreams
           when available; otherwise a public default is used: verify with `docker run --rm alpine cat /etc/resolv.conf`)
```

The default `bridge` network has **no** embedded DNS; containers get a *copy* of the host's resolver config and legacy `--link` entries. This is the most common reason "it resolves on my compose network but not with `docker run`".

## 11.2 `conntrack`

Netfilter's connection tracker keeps one entry per flow, keyed by a **tuple**:

```c
/* include/net/netfilter/nf_conntrack_tuple.h (abridged) */
struct nf_conntrack_tuple {
	struct nf_conntrack_man src;     /* source address + port (or ICMP id) */
	struct {
		union nf_inet_addr u3;       /* destination address */
		union { __be16 all; struct { __be16 port; } tcp, udp; } u;
		u_int8_t protonum;           /* IPPROTO_TCP / UDP / ICMP */
		u_int8_t dir;                /* which direction this tuple describes */
	} dst;
};
/* each flow has TWO tuples (original and reply); NAT works by changing the reply tuple's expectations */
```

Entry lifetimes are protocol and state dependent (values are tunable; defaults shown are typical): TCP established is **five days** unless FIN/RST seen (a connection that vanishes without a FIN holds its entry), TCP `TIME_WAIT` 120 s, UDP unreplied 30 s, UDP stream 120 s.

When the table reaches `nf_conntrack_max`, **new** flows are dropped (existing flows continue), the kernel logs `nf_conntrack: table full, dropping packet`, and the symptom is intermittent connect timeouts with healthy CPU and bandwidth. Container hosts hit this because (a) NAT *requires* tracking, (b) a busy host runs many short-lived connections (HTTP clients without keep-alive, DNS), and (c) the limit is host-wide in practice, so one chatty container can exhaust it for all neighbours.

### DNS timeouts of exactly five seconds

A resolver sending the A and AAAA queries in parallel from the same UDP socket can race at conntrack insertion; one packet is dropped and the stub resolver retries after its 5 s default timeout. Kernel fixes reduced the window but did not remove every variant. Mitigations: `options single-request-reopen` (or `use-vc` for TCP) in the container's `resolv.conf` (`--dns-opt`), and, for Go programs, check which resolver is in use with `GODEBUG=netdns=go+1` or `cgo+1` (the pure-Go resolver and glibc's behave differently under the same network).

---

# Chapter 12: Volumes, bind mounts, propagation and `tmpfs`

**Analogy.** The container's writable layer is a *hotel room closet*: everything left in it is thrown out when the guest checks out. A **volume** is a *storage unit* rented separately: it persists, and can be attached to a different room. A **bind mount** is a *door cut into the host's own house*: whatever the container does there happens to the host's real files.

## 12.1 The three mount types

| Type | Backing | Lifetime | Notes |
|---|---|---|---|
| Named **volume** | `/var/lib/docker/volumes/<name>/_data` (local driver), or a plugin (NFS, cloud block) | until `docker volume rm` | initialised from the image's content at that path on first use; survives `docker rm` |
| **Bind mount** | any host path | the host's | `-v /host:/ctr` **creates a missing host directory as root, silently**; `--mount type=bind,…` fails instead (prefer it) |
| **tmpfs** | RAM (and swap) | container | counts against the container's `memory.max`; `--tmpfs /tmp:rw,noexec,nosuid,size=64m` |

`-v` anonymous volumes (`-v /data`) are created on every `docker run` without `--rm`/`-v` cleanup and pile up in `/var/lib/docker/volumes`; `docker volume prune` removes *unreferenced* ones, so a stopped-but-not-removed container's data is safe until you remove the container and then prune.

## 12.2 How `runc` mounts them

```
 for each entry of config.json "mounts", in order, inside the NEW mount namespace (before pivot_root):
   bind mount:   1. mount(src, dst, MS_BIND [| MS_REC])
                 2. if read-only or other flags requested: mount("", dst, MS_BIND|MS_REMOUNT|MS_RDONLY|…)   ← TWO calls
                    (the kernel ignores MS_RDONLY on the initial bind call; read-only bind mounts need the remount)
                 3. set propagation: mount("", dst, MS_<PRIVATE|SLAVE|SHARED>|MS_REC)
   volume:       same as a bind mount of /var/lib/docker/volumes/<n>/_data
   tmpfs:        mount("tmpfs", dst, "tmpfs", flags, "size=…,mode=…")
   dst is resolved INSIDE the container root with symlink-safe lookups (the source of several runc CVEs)
```

## 12.3 Propagation for bind mounts

Default is `rprivate`: mounts made later under the source on the host (or inside the container) are **not** visible on the other side.

```
 -v /mnt/data:/data:rprivate   (default)   host later mounts NFS at /mnt/data/nfs → container does NOT see it
 -v /mnt/data:/data:rslave                 host mounts propagate INTO the container (one way): use for host-managed mounts
 -v /mnt/data:/data:rshared                two-way: a mount made INSIDE the container appears on the host
                                           (requires the source to be on a shared mount; privileged tools like CSI drivers use it)
```

`rshared` is the cause of one of the nastiest production problems: mounts created by a container leak into the host's mount namespace and into *other* containers' namespaces; when the container exits they are not always cleanly unmounted, and later `docker rm` reports `device or resource busy` (Chapter 16).

## 12.4 Choosing where state lives

| Data | Put it on | Why |
|---|---|---|
| Databases, queues, anything written heavily | a **volume** (ideally a dedicated block device) | avoids overlay copy-up and double write amplification; survives container replacement |
| Scratch and temp files | `tmpfs` with a `size=` | fast, bounded, wiped on exit; remember it is charged to memory |
| Config and secrets | read-only bind mounts or orchestrator secrets | explicit, auditable; do not bake into layers |
| Build output, caches | BuildKit cache mounts | not in the image, not in the layer cache key |

SELinux hosts need relabelling for bind mounts (`:z` shared, `:Z` private) or access is denied despite correct file modes; rootless setups see uid mapping surprises on bind mounts (files owned by "root" in the container appear as your uid on the host).

---

# Part IV: Building and driving containers in Go

# Chapter 13: A container runtime in Go: naive to hardened

**Analogy.** First you build a *lean-to shelter* that keeps the rain off (`minirun0`: it works until the first storm). Then you add a foundation, locks, meters and a night watchman (`minirun`).

Run these as shown; both need only the Go toolchain and a Linux kernel with user namespaces. The payload `probe` is a static binary that prints what the container looks like from the inside.

```bash
export CGO_ENABLED=0                      # static binaries: no libc needed inside the rootfs
go build -o bin/ ./cmd/...
mkdir -p rootfs/{proc,dev,tmp} && cp bin/probe bin/miniinit rootfs/
./bin/minirun0 run ./rootfs /probe                       # baseline
./bin/minirun --rootless --rootfs ./rootfs -- /probe     # hardened, no root needed
sudo ./bin/minirun --rootfs ./rootfs --mem 64M --pids 64 --cpus 0.5 -- /probe   # + cgroup v2 limits
```

## 13.1 Level 1: the shortest thing that deserves the name

```go
// cmd/minirun0/main.go
//go:build linux

// minirun0: the smallest thing that deserves the word "container".
// It is deliberately naive; see cmd/minirun for what is missing.
//
//	./minirun0 run /path/to/rootfs /bin/sh
package main

import (
	"fmt"
	"os"
	"os/exec"
	"syscall"
)

func main() {
	if len(os.Args) < 4 {
		fmt.Fprintln(os.Stderr, "usage: minirun0 run ROOTFS CMD [ARGS...]")
		os.Exit(2)
	}
	switch os.Args[1] {
	case "run":
		parent()
	case "child":
		child()
	}
}

// parent re-executes this very binary inside new namespaces. We cannot "enter" namespaces
// after the Go runtime has started (it is multi-threaded and unshare/setns act on ONE thread),
// so we let clone(2) create the child already inside them.
func parent() {
	cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
	cmd.Stdin, cmd.Stdout, cmd.Stderr = os.Stdin, os.Stdout, os.Stderr
	cmd.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWUSER | syscall.CLONE_NEWUTS | syscall.CLONE_NEWPID | syscall.CLONE_NEWNS,
		// Map container root (0) to the invoking user: no real privilege is granted.
		UidMappings: []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getuid(), Size: 1}},
		GidMappings: []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getgid(), Size: 1}},
	}
	if err := cmd.Run(); err != nil {
		fmt.Fprintln(os.Stderr, "run:", err)
		os.Exit(1)
	}
}

func child() {
	rootfs, argv := os.Args[2], os.Args[3:]
	must("hostname", syscall.Sethostname([]byte("minirun0")))
	// Without this, mounts we make below may propagate to the host's mount namespace
	// when "/" is a shared mount (the systemd default).
	must("make-private", syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, ""))
	must("chroot", syscall.Chroot(rootfs)) // NOT a security boundary: see Chapter 2.
	must("chdir", os.Chdir("/"))
	must("proc", syscall.Mount("proc", "/proc", "proc", 0, ""))
	must("exec", syscall.Exec(argv[0], argv, []string{"PATH=/bin:/usr/bin", "TERM=xterm"}))
}

func must(what string, err error) {
	if err != nil {
		fmt.Fprintf(os.Stderr, "minirun0: %s: %v\n", what, err)
		os.Exit(1)
	}
}
```

Design points:

1. **Re-exec self.** The parent runs `/proc/self/exe child …` with `Cloneflags`; the kernel creates the child *already inside* the namespaces (Chapter 2.8).
2. **User namespace + mapping `0 → your uid`.** "Root" inside, unprivileged outside: no sudo needed.
3. **`MS_PRIVATE` before anything else** (Chapter 2.4).
4. **`chroot`.** This is the weak part, replaced in level 2.

Real output of the baseline:

```
 pid=1 ppid=0 uid=0 hostname=minirun0
 rootfs entries: dev miniinit probe proc tmp
 CapEff: 000001ffffffffff          ← every capability the user namespace can grant
 CapBnd: 000001ffffffffff
 NoNewPrivs: 0
```

What is missing, and what each omission allows:

| Missing | Consequence |
|---|---|
| `pivot_root` | a held fd or `chdir` trick can reach the old root |
| capability and `no_new_privs` handling | the workload holds every capability its user namespace can give (and setuid binaries can elevate) |
| masked/read-only `/proc` | sysctls and kernel info exposed |
| cgroups | no CPU/memory/pids limits: one bad container takes the machine |
| a real PID 1 | the workload *is* PID 1 and ignores `SIGTERM`; zombies pile up |
| seccomp | no syscall filtering |
| network | no loopback (the namespace is not even created) |

## 13.2 Level 2: hardened

```go
// cmd/minirun/main.go
//go:build linux

// minirun: a hardened teaching runtime. Features over minirun0:
//   - pivot_root (not chroot) with the old root detached
//   - private mount propagation, masked and read-only /proc paths
//   - capability bounding set + no_new_privs applied to ALL OS threads
//   - cgroup v2 limits, and the child is born inside the cgroup (CLONE_INTO_CGROUP)
//   - PID 1 supervisor: reaping + signal forwarding + exit-code mirroring
//   - Pdeathsig + LockOSThread so the container dies with its supervisor
//
// usage: minirun [flags] -- CMD [ARGS...]
package main

import (
	"errors"
	"flag"
	"fmt"
	"os"
	"os/exec"
	"os/signal"
	"path/filepath"
	"runtime"
	"strconv"
	"strings"
	"syscall"
	"unsafe"

	"dockerdeep/initproc"
)

const (
	prCapbsetDrop    = 24 // PR_CAPBSET_DROP
	prSetNoNewPrivs  = 38 // PR_SET_NO_NEW_PRIVS
	capSetVersion3   = 0x20080522
	defaultCgroupDir = "/sys/fs/cgroup/minirun"
)

// capabilities kept (a subset of Docker's default set), by number from linux/capability.h
var keepCaps = []uint{0 /*CHOWN*/, 1 /*DAC_OVERRIDE*/, 3 /*FOWNER*/, 5 /*KILL*/, 6 /*SETGID*/, 7 /*SETUID*/, 10 /*NET_BIND_SERVICE*/}

func main() {
	if len(os.Args) > 1 && os.Args[1] == "init" {
		os.Exit(initMain(os.Args[2:]))
	}
	os.Exit(runMain(os.Args[1:]))
}

// ---------------------------------------------------------------- supervisor side (host)

func runMain(args []string) int {
	// Pdeathsig is delivered when the *thread* that forked the child exits, not the process.
	// The Go scheduler may retire any OS thread; pinning the forking goroutine to its thread
	// for the whole life of the program makes "die with my parent" reliable.
	runtime.LockOSThread()

	fs := flag.NewFlagSet("minirun", flag.ExitOnError)
	rootfs := fs.String("rootfs", "", "directory containing the container root filesystem (required)")
	hostname := fs.String("hostname", "minirun", "UTS hostname inside the container")
	mem := fs.String("mem", "", "memory.max, e.g. 64M (cgroup v2, needs root)")
	pids := fs.Int("pids", 0, "pids.max (cgroup v2, needs root)")
	cpus := fs.Float64("cpus", 0, "CPU limit, e.g. 0.5 (cpu.max; cgroup v2, needs root)")
	rootless := fs.Bool("rootless", false, "use a user namespace instead of real root")
	cgparent := fs.String("cgroup-parent", defaultCgroupDir, "parent cgroup directory")
	_ = fs.Parse(args)
	argv := fs.Args()
	if *rootfs == "" || len(argv) == 0 {
		fmt.Fprintln(os.Stderr, "usage: minirun --rootfs DIR [flags] -- CMD [ARGS...]")
		return 2
	}
	abs, err := filepath.Abs(*rootfs)
	if err != nil {
		return fail("rootfs", err)
	}

	sys := &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWUTS | syscall.CLONE_NEWIPC | syscall.CLONE_NEWPID |
			syscall.CLONE_NEWNS | syscall.CLONE_NEWNET,
		Pdeathsig: syscall.SIGKILL,
	}
	if *rootless {
		sys.Cloneflags |= syscall.CLONE_NEWUSER
		sys.UidMappings = []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getuid(), Size: 1}}
		sys.GidMappings = []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getgid(), Size: 1}}
	}

	// --- cgroup v2: create, configure, then fork the child INTO it (no window where the
	// process runs outside its limits; Go 1.20+ SysProcAttr.UseCgroupFD -> CLONE_INTO_CGROUP).
	var cg string
	wantLimits := *mem != "" || *pids > 0 || *cpus > 0
	switch {
	case wantLimits && *rootless:
		fmt.Fprintln(os.Stderr, "minirun: warning: limits ignored with --rootless (no delegated cgroup)")
	case wantLimits:
		if _, err := os.Stat("/sys/fs/cgroup/cgroup.controllers"); err != nil {
			fmt.Fprintln(os.Stderr, "minirun: warning: cgroup v2 not mounted; running WITHOUT limits")
			break
		}
		cg, err = makeCgroup(*cgparent, *mem, *pids, *cpus)
		if err != nil {
			return fail("cgroup", err)
		}
		dir, err := os.Open(cg)
		if err != nil {
			return fail("open cgroup", err)
		}
		defer dir.Close()
		sys.UseCgroupFD, sys.CgroupFD = true, int(dir.Fd())
		defer cleanupCgroup(cg)
	}

	self, _ := os.Executable()
	cmd := exec.Command(self, append([]string{"init", "--rootfs", abs, "--hostname", *hostname, "--"}, argv...)...)
	cmd.Stdin, cmd.Stdout, cmd.Stderr = os.Stdin, os.Stdout, os.Stderr
	cmd.SysProcAttr = sys

	sigs := make(chan os.Signal, 8)
	signal.Notify(sigs, syscall.SIGINT, syscall.SIGTERM)
	if err := cmd.Start(); err != nil {
		return fail("start", err)
	}
	go func() { // forward to the container's PID 1, which forwards to the workload
		for s := range sigs {
			_ = cmd.Process.Signal(s)
		}
	}()

	err = cmd.Wait()
	signal.Stop(sigs)
	close(sigs)
	code := 0
	var ee *exec.ExitError
	if errors.As(err, &ee) {
		code = ee.ExitCode() // -1 when killed by a signal
		if ws, ok := ee.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			code = 128 + int(ws.Signal())
		}
	} else if err != nil {
		return fail("wait", err)
	}
	if cg != "" {
		if ev, _ := os.ReadFile(filepath.Join(cg, "memory.events")); strings.Contains(string(ev), "oom_kill ") && !strings.Contains(string(ev), "oom_kill 0") {
			fmt.Fprintln(os.Stderr, "minirun: container was OOM-killed (memory.events):", strings.ReplaceAll(strings.TrimSpace(string(ev)), "\n", " "))
		}
	}
	return code
}

func makeCgroup(parent, mem string, pids int, cpus float64) (string, error) {
	// Enabling controllers for children is only allowed on a cgroup with no processes of its own
	// ("no internal process" rule), which is why we use a fresh parent directory.
	if err := os.MkdirAll(parent, 0o755); err != nil {
		return "", err
	}
	_ = os.WriteFile("/sys/fs/cgroup/cgroup.subtree_control", []byte("+cpu +memory +pids"), 0o644) // best effort
	if err := os.WriteFile(filepath.Join(parent, "cgroup.subtree_control"), []byte("+cpu +memory +pids"), 0o644); err != nil {
		return "", fmt.Errorf("enable controllers: %w", err)
	}
	cg := filepath.Join(parent, "c"+strconv.Itoa(os.Getpid()))
	if err := os.Mkdir(cg, 0o755); err != nil {
		return "", err
	}
	w := func(file, val string) error { return os.WriteFile(filepath.Join(cg, file), []byte(val), 0o644) }
	if mem != "" {
		if err := w("memory.max", mem); err != nil {
			return cg, err
		}
		_ = w("memory.swap.max", "0") // otherwise the "limit" can be silently extended into swap
	}
	if pids > 0 {
		if err := w("pids.max", strconv.Itoa(pids)); err != nil {
			return cg, err
		}
	}
	if cpus > 0 { // "quota period" in microseconds: 0.5 CPU => "50000 100000"
		if err := w("cpu.max", fmt.Sprintf("%d 100000", int(cpus*100000))); err != nil {
			return cg, err
		}
	}
	return cg, nil
}

func cleanupCgroup(cg string) {
	_ = os.WriteFile(filepath.Join(cg, "cgroup.kill"), []byte("1"), 0o644) // Linux 5.14+: kill every task
	_ = os.Remove(cg)                                                      // rmdir; fails with EBUSY while tasks remain
}

// ---------------------------------------------------------------- container side (PID 1)

func initMain(args []string) int {
	fs := flag.NewFlagSet("init", flag.ExitOnError)
	rootfs := fs.String("rootfs", "", "")
	hostname := fs.String("hostname", "minirun", "")
	_ = fs.Parse(args)
	argv := fs.Args()

	if err := setupFilesystem(*rootfs); err != nil {
		return fail("filesystem", err)
	}
	if err := syscall.Sethostname([]byte(*hostname)); err != nil {
		return fail("hostname", err)
	}
	if err := hardenProcess(); err != nil {
		return fail("harden", err)
	}
	cmd := exec.Command(argv[0], argv[1:]...)
	cmd.Env = []string{"PATH=/bin:/usr/bin:/sbin:/usr/sbin", "TERM=" + os.Getenv("TERM"), "HOME=/"}
	code, err := initproc.Run(cmd)
	if err != nil {
		fmt.Fprintln(os.Stderr, "minirun init:", err)
	}
	return code
}

func setupFilesystem(root string) error {
	const rec = syscall.MS_REC
	// 1. Stop propagation. Without this, every mount below can appear on the host.
	if err := syscall.Mount("", "/", "", rec|syscall.MS_PRIVATE, ""); err != nil {
		return fmt.Errorf("make / private: %w", err)
	}
	// 2. pivot_root requires new_root to be a mount point: bind it onto itself.
	if err := syscall.Mount(root, root, "", rec|syscall.MS_BIND, ""); err != nil {
		return fmt.Errorf("bind rootfs: %w", err)
	}
	for _, d := range []string{"proc", "dev", "tmp"} {
		if err := os.MkdirAll(filepath.Join(root, d), 0o755); err != nil {
			return err
		}
	}
	// 3. /proc: nosuid,nodev,noexec. Inside a user namespace these flags become "locked"
	//    and any later remount must repeat them or the kernel returns EPERM.
	const locked = syscall.MS_NOSUID | syscall.MS_NODEV | syscall.MS_NOEXEC
	if err := syscall.Mount("proc", filepath.Join(root, "proc"), "proc", locked, ""); err != nil {
		return fmt.Errorf("mount proc: %w", err)
	}
	if err := syscall.Mount("tmpfs", filepath.Join(root, "tmp"), "tmpfs", locked, "mode=1777,size=16m"); err != nil {
		return fmt.Errorf("mount /tmp: %w", err)
	}
	// 4. minimal /dev: tmpfs + bind-mounted host device nodes (mknod is forbidden in a userns).
	dev := filepath.Join(root, "dev")
	if err := syscall.Mount("tmpfs", dev, "tmpfs", syscall.MS_NOSUID|syscall.MS_NOEXEC, "mode=755,size=64k"); err != nil {
		return fmt.Errorf("mount /dev: %w", err)
	}
	for _, n := range []string{"null", "zero", "full", "random", "urandom", "tty"} {
		target := filepath.Join(dev, n)
		f, err := os.OpenFile(target, os.O_CREATE|os.O_RDONLY, 0o666)
		if err != nil {
			return err
		}
		f.Close()
		if err := syscall.Mount("/dev/"+n, target, "", syscall.MS_BIND, ""); err != nil {
			return fmt.Errorf("bind /dev/%s: %w", n, err)
		}
	}
	// 5. pivot_root(".", ".") idiom: stack the old root on top of the new one, detach it.
	oldroot, err := syscall.Open("/", syscall.O_DIRECTORY|syscall.O_RDONLY, 0)
	if err != nil {
		return err
	}
	defer syscall.Close(oldroot)
	if err := os.Chdir(root); err != nil {
		return err
	}
	if err := syscall.PivotRoot(".", "."); err != nil {
		return fmt.Errorf("pivot_root: %w", err)
	}
	if err := syscall.Fchdir(oldroot); err != nil {
		return err
	}
	// old root is shared/private depending on host; make it slave so unmounting cannot propagate
	if err := syscall.Mount("", ".", "", syscall.MS_SLAVE|rec, ""); err != nil {
		return fmt.Errorf("make old root slave: %w", err)
	}
	if err := syscall.Unmount(".", syscall.MNT_DETACH); err != nil {
		return fmt.Errorf("detach old root: %w", err)
	}
	if err := os.Chdir("/"); err != nil {
		return err
	}
	// 6. what runc calls maskedPaths / readonlyPaths.
	for _, p := range []string{"/proc/kcore", "/proc/sched_debug", "/proc/timer_list", "/proc/keys"} {
		if err := syscall.Mount("/dev/null", p, "", syscall.MS_BIND, ""); err != nil && !errors.Is(err, syscall.ENOENT) {
			return fmt.Errorf("mask %s: %w", p, err)
		}
	}
	for _, p := range []string{"/proc/sys", "/proc/sysrq-trigger", "/proc/bus", "/proc/fs", "/proc/irq"} {
		if err := syscall.Mount(p, p, "", syscall.MS_BIND|rec, ""); err != nil {
			if errors.Is(err, syscall.ENOENT) {
				continue
			}
			return fmt.Errorf("bind %s: %w", p, err)
		}
		if err := syscall.Mount("", p, "", syscall.MS_BIND|syscall.MS_REMOUNT|syscall.MS_RDONLY|rec|locked, ""); err != nil {
			return fmt.Errorf("remount ro %s: %w", p, err)
		}
	}
	return nil
}

// hardenProcess applies per-THREAD kernel attributes to EVERY thread of the Go runtime.
// Plain prctl/capset would change only the calling thread, and the thread that later forks
// the workload might be a different, still-privileged one. AllThreadsSyscall (Go 1.16+)
// broadcasts the call to all threads; it is unavailable (ENOTSUP) when cgo is linked.
func hardenProcess() error {
	if _, _, e := syscall.AllThreadsSyscall(syscall.SYS_PRCTL, prSetNoNewPrivs, 1, 0); e != 0 {
		return fmt.Errorf("no_new_privs: %w", e)
	}
	last := lastCap()
	keep := uint64(0)
	for _, c := range keepCaps {
		keep |= 1 << c
	}
	for c := uint(0); c <= last; c++ {
		if keep&(1<<c) != 0 {
			continue
		}
		if _, _, e := syscall.AllThreadsSyscall(syscall.SYS_PRCTL, prCapbsetDrop, uintptr(c), 0); e != 0 && e != syscall.EINVAL {
			return fmt.Errorf("drop cap %d: %w", c, e)
		}
	}
	// Also shrink the permitted/effective/inheritable sets of this supervisor itself.
	type hdr struct {
		version uint32
		pid     int32
	}
	type data struct{ effective, permitted, inheritable uint32 }
	h := hdr{version: capSetVersion3}
	var d [2]data
	for i := range d {
		m := uint32(keep >> (32 * uint(i)))
		d[i] = data{m, m, m}
	}
	if _, _, e := syscall.AllThreadsSyscall(syscall.SYS_CAPSET, uintptr(unsafe.Pointer(&h)), uintptr(unsafe.Pointer(&d[0])), 0); e != 0 {
		return fmt.Errorf("capset: %w", e)
	}
	return nil
}

func lastCap() uint {
	b, err := os.ReadFile("/proc/sys/kernel/cap_last_cap")
	if err != nil {
		return 40
	}
	n, _ := strconv.Atoi(strings.TrimSpace(string(b)))
	return uint(n)
}

func fail(what string, err error) int {
	fmt.Fprintf(os.Stderr, "minirun: %s: %v\n", what, err)
	return 1
}
```

Real output of the same payload under the hardened runtime (rootless; real-root mode printed the same):

```
 pid=10 ppid=1 uid=0 hostname=demo
 rootfs entries: dev miniinit probe proc tmp
 CapEff: 00000000000004eb
 CapBnd: 00000000000004eb
 NoNewPrivs: 1
 mounts visible: 16
 sethostname inside workload: operation not permitted
 write /proc/sys/kernel/hostname: open /proc/sys/kernel/hostname: read-only file system
```

### Subtle traps this code deliberately handles

| Trap | What goes wrong | Fix in the code |
|---|---|---|
| Namespaces are per OS thread | `unshare`/`setns` from Go affects one random thread | enter namespaces via `Cloneflags` and re-exec |
| `Pdeathsig` is tied to a **thread**, not a process | if the Go scheduler retires the thread that forked the child, the child is killed unexpectedly (or never) | `runtime.LockOSThread()` in the forking goroutine for the program's life |
| Capabilities, bounding set, `no_new_privs` are per thread | a child forked from an unmodified thread keeps old privileges | `syscall.AllThreadsSyscall` (needs `CGO_ENABLED=0`) |
| Mounts propagate to the host | `/proc` or tmpfs mounts appear on the host | `MS_REC|MS_PRIVATE` on `/` first |
| `pivot_root` needs a mount point | `EINVAL` | bind-mount the rootfs onto itself |
| Locked mount flags in user namespaces | `remount,ro` fails with `EPERM` if it drops `nosuid,nodev,noexec` | repeat the original flags on every remount |
| Process born outside its cgroup | unconstrained for a short window | `UseCgroupFD` → `CLONE_INTO_CGROUP` (Go 1.20+, kernel 5.7+) |
| Dangling processes in a cgroup | `rmdir` returns `EBUSY` | write `1` to `cgroup.kill` (5.14+) then `rmdir` |
| Threads consume PIDs | the workload is `pid=10`, not `2` | do not assume PID numbering in Go init processes |
| Swap silently extends `memory.max` | the "limit" is not enforced | also write `memory.swap.max=0` |
| `lo` is down in a new netns | `connect(127.0.0.1)` fails inside the container | bring it up with an ioctl or netlink before exec (left out here; see `01-golang/systems-programming`) |

### What a production runtime still needs

seccomp (a compiled BPF program; Go has no stdlib support, so `libseccomp` bindings or a hand-assembled filter), an AppArmor/SELinux label, a cgroup *namespace*, `/dev/pts` and console handling for TTYs, OCI hooks, image unpacking (Chapter 8), network plumbing (Chapter 10), and an exec fifo so create and start are separate phases (Chapter 7). That list is, in effect, the specification of `runc`.

---

# Chapter 14: PID 1: init duties in Go

**Analogy.** The night-shift supervisor of a building. Staff come and go; when someone leaves without handing over their tasks, those tasks fall to the supervisor. If the supervisor never checks the *"left the building"* log, the log fills with entries for people who are long gone, still occupying desks. And when the fire alarm sounds (`SIGTERM`), the supervisor must tell the staff, not stand there ignoring it.

## 14.1 What goes wrong without an init

```
 Process states relevant here:
   running ──exit()──► ZOMBIE (task_struct + exit status kept) ──parent wait4()──► gone
                         │
                         └─ if the parent exits first: child is re-parented to PID 1 (or the nearest subreaper)

 PID 1 = your app, which never calls wait() on children it did not start:
   orphan exits ──► Z state forever ──► each zombie keeps a PID and a task_struct ──► pids.max reached
                                                                                    ──► "fork: Resource temporarily unavailable"
 Signals: kernel drops SIGTERM sent from inside the namespace to PID 1 unless a handler is installed
          ──► `docker stop` waits the full timeout (10 s default), then SIGKILL → exit 137 and no graceful shutdown
```

Two further sources of the same symptom: **shell-form** `ENTRYPOINT my-app` or `CMD my-app` runs `/bin/sh -c "my-app"`, making the *shell* PID 1, and most shells neither forward signals nor reap arbitrary orphans; and a wrapper script that ends with `my-app` instead of `exec my-app` leaves the shell as the parent. Use **exec form** (`ENTRYPOINT ["/app"]`) and `exec` in scripts.

## 14.2 The supervisor

```go
// initproc/initproc.go
//go:build linux

// Package initproc implements the duties of PID 1 inside a container:
// reap every orphaned child, forward signals to the workload, and mirror its exit status.
package initproc

import (
	"fmt"
	"os"
	"os/exec"
	"os/signal"
	"syscall"
)

const prSetChildSubreaper = 36 // PR_SET_CHILD_SUBREAPER, linux/prctl.h

// Run starts cmd and supervises it as an init process. It returns the exit code the
// supervisor itself should exit with (128+N when the workload died from signal N).
func Run(cmd *exec.Cmd) (int, error) {
	// If we are not PID 1 (tests, `docker run` without --init semantics, nested use) orphans
	// reparent to the nearest subreaper. Declaring ourselves one makes the reaper loop
	// below correct in both situations.
	if _, _, e := syscall.RawSyscall(syscall.SYS_PRCTL, prSetChildSubreaper, 1, 0); e != 0 {
		return 1, fmt.Errorf("PR_SET_CHILD_SUBREAPER: %w", e)
	}

	// Subscribe BEFORE Start so a signal (or an instant SIGCHLD) between fork and Notify is not lost.
	// os/signal drops signals when the channel is full, so keep it generously buffered.
	sigs := make(chan os.Signal, 64)
	signal.Notify(sigs)
	defer signal.Stop(sigs)

	cmd.Stdin, cmd.Stdout, cmd.Stderr = os.Stdin, os.Stdout, os.Stderr // *os.File => no copy goroutines
	if err := cmd.Start(); err != nil {
		return 127, err
	}
	child := cmd.Process.Pid

	// IMPORTANT: never call cmd.Wait(). It would race our wait4(-1) loop for the same child
	// and one side would see ECHILD.
	for sig := range sigs {
		s, ok := sig.(syscall.Signal)
		if !ok {
			continue
		}
		switch s {
		case syscall.SIGCHLD:
			if code, done := reap(child); done {
				return code, nil
			}
		case syscall.SIGURG, syscall.SIGPIPE, syscall.SIGWINCH:
			// SIGURG is used by the Go runtime itself for goroutine preemption (Go 1.14+);
			// forwarding it would poison the workload. The others are not meaningful to relay.
		default:
			_ = syscall.Kill(child, s) // forward to the workload only (tini -g would use -child)
		}
	}
	return 1, fmt.Errorf("signal channel closed")
}

// reap drains every zombie that is ready. Standard signals do not queue, so ONE SIGCHLD may
// stand for many dead children: loop with WNOHANG until nothing is left.
func reap(child int) (code int, childDone bool) {
	for {
		var ws syscall.WaitStatus
		pid, err := syscall.Wait4(-1, &ws, syscall.WNOHANG, nil)
		if err == syscall.EINTR {
			continue
		}
		if pid <= 0 || err != nil { // 0: nothing ready, ECHILD: nothing to wait for
			return code, childDone
		}
		if pid == child {
			childDone = true
			if ws.Signaled() {
				code = 128 + int(ws.Signal())
			} else {
				code = ws.ExitStatus()
			}
		}
	}
}
```

```go
// cmd/miniinit/main.go
//go:build linux

// miniinit: a ~20-line tini. Use as ENTRYPOINT: ENTRYPOINT ["/miniinit", "--", "/app"]
package main

import (
	"fmt"
	"os"
	"os/exec"

	"dockerdeep/initproc"
)

func main() {
	args := os.Args[1:]
	if len(args) > 0 && args[0] == "--" {
		args = args[1:]
	}
	if len(args) == 0 {
		fmt.Fprintln(os.Stderr, "usage: miniinit -- cmd [args...]")
		os.Exit(2)
	}
	code, err := initproc.Run(exec.Command(args[0], args[1:]...))
	if err != nil {
		fmt.Fprintln(os.Stderr, "miniinit:", err)
	}
	os.Exit(code)
}
```

Design decisions and traps, each exercised in the tests below:

| Decision | Reason |
|---|---|
| `PR_SET_CHILD_SUBREAPER` | makes the reaper work whether or not we are really PID 1 |
| `signal.Notify` **before** `Start` | a signal or instant `SIGCHLD` between fork and subscription would be lost |
| Reap in a `WNOHANG` **loop** | standard signals coalesce: one `SIGCHLD` may represent many dead children |
| Never call `cmd.Wait()` | it races our own `wait4(-1)`; one side gets `ECHILD` |
| Skip `SIGURG` when forwarding | the Go runtime uses `SIGURG` for goroutine preemption (Go 1.14+); forwarding it would deliver spurious signals to the workload |
| Buffered signal channel | `os/signal` drops signals if the channel is full |
| Exit code `128+N` for signal death | matches what shells, Docker and orchestrators expect (137, 143) |

Verified behaviour (real runs). A PID 1 that waits for only one child versus `miniinit`, with a script that leaves an orphan that exits immediately:

```
 === naive Go PID 1 (cmd.Run() on one child) ===     zombies=1
 === miniinit as PID 1 ===                           zombies=0
 miniinit -- sh -c 'exit 3'                  → exit=3
 miniinit -- sh -c 'kill -9 $$'              → exit=137
 SIGTERM to miniinit while the child traps TERM → child prints "got TERM", exits 42 → miniinit exit=42
```

In Docker you rarely write this yourself: `docker run --init` (or `"init": true` in `HostConfig`) injects `docker-init`, a build of `tini`. Write your own only when you need extra duties (health reporting, multi-process supervision).

## 14.3 The application half: graceful shutdown

An init that forwards `SIGTERM` is useless if the app ignores it. The sequence `docker stop` triggers: `SIGTERM` (or the image's `STOPSIGNAL`), wait `--stop-timeout` (10 s default), then `SIGKILL`. Everything must finish inside that window, so the drain timeout (8 s) is shorter than the stop timeout.

```go
// cmd/graceful/main.go
//go:build linux

// graceful: the shutdown sequence a container-friendly Go service needs.
//
// docker stop sends SIGTERM, waits (default 10 s), then SIGKILL. Everything below must finish
// inside that window, so the drain timeout is deliberately shorter than the stop timeout.
package main

import (
	"context"
	"errors"
	"log"
	"net/http"
	"os/signal"
	"sync/atomic"
	"syscall"
	"time"
)

func main() {
	var draining atomic.Bool

	mux := http.NewServeMux()
	mux.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) { // liveness: process is up
		w.WriteHeader(http.StatusOK)
	})
	mux.HandleFunc("/readyz", func(w http.ResponseWriter, r *http.Request) { // readiness: send me traffic?
		if draining.Load() {
			http.Error(w, "draining", http.StatusServiceUnavailable)
			return
		}
		w.WriteHeader(http.StatusOK)
	})
	mux.HandleFunc("/slow", func(w http.ResponseWriter, r *http.Request) {
		select {
		case <-time.After(2 * time.Second):
			w.Write([]byte("done\n"))
		case <-r.Context().Done():
		}
	})

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           mux,
		ReadHeaderTimeout: 5 * time.Second, // without it a slowloris client pins a goroutine and a connection forever
	}

	// NotifyContext registers for the signals BEFORE we start serving: no window where SIGTERM kills us.
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)
	defer stop()

	errc := make(chan error, 1)
	go func() { errc <- srv.ListenAndServe() }()
	log.Println("listening on :8080")

	select {
	case err := <-errc:
		log.Fatalf("server failed: %v", err)
	case <-ctx.Done():
		stop() // restore default behaviour: a second Ctrl-C/SIGTERM now kills immediately
	}

	draining.Store(true)               // 1. fail readiness so load balancers stop sending new requests
	time.Sleep(500 * time.Millisecond) //    give them a moment to notice (match your LB's probe interval)
	shCtx, cancel := context.WithTimeout(context.Background(), 8*time.Second)
	defer cancel()
	if err := srv.Shutdown(shCtx); err != nil { // 2. stop accepting, wait for in-flight requests
		log.Printf("forced shutdown: %v", err)
		_ = srv.Close() // 3. out of time: cut remaining connections
	}
	if err := <-errc; !errors.Is(err, http.ErrServerClosed) {
		log.Printf("server error: %v", err)
	}
	log.Println("bye")
}
```

Verified run: while a 2-second request was in flight, `SIGTERM` flipped `/readyz` to `503` immediately, the in-flight request still completed (`done`), and the process exited 0. Match the grace period to reality: set `--stop-timeout` (or `terminationGracePeriodSeconds` in Kubernetes) *above* your drain time, and have the load balancer's health check interval shorter than the pre-drain sleep.

---

# Chapter 15: The Engine API: wire format and a Go client

**Analogy.** A counter service window. You do not talk to the kitchen; you fill in a form, slide it through a slot and read the answer. The CLI, Compose, IDE plugins and your Go program all use the same slot: an HTTP/1.1 server on a **unix socket**.

## 15.1 The protocol is plain HTTP

```bash
# the daemon answers on a socket file; no TCP port involved
curl --unix-socket /var/run/docker.sock http://localhost/v1.47/_ping                 # → OK
curl --unix-socket /var/run/docker.sock http://localhost/version
curl --unix-socket /var/run/docker.sock -H 'Content-Type: application/json' \
     -d '{"Image":"alpine","Cmd":["echo","hi"],"HostConfig":{"Memory":67108864}}' \
     'http://localhost/v1.47/containers/create?name=t1'                              # 201 {"Id":"…","Warnings":[]}
curl --unix-socket /var/run/docker.sock -X POST http://localhost/v1.47/containers/t1/start
curl --unix-socket /var/run/docker.sock -X POST http://localhost/v1.47/containers/t1/wait    # {"StatusCode":0,"Error":null}
curl --unix-socket /var/run/docker.sock 'http://localhost/v1.47/containers/t1/logs?stdout=1&stderr=1'   # multiplexed bytes
```

- **Versioning.** The path prefix (`/v1.47/`) selects API behaviour. The daemon accepts versions between its minimum (raised over time, so very old clients eventually break) and its maximum; `docker version` shows both. Pin a version in long-lived programs.
- **Access to the socket is root-equivalent.** Anyone who can talk to `/var/run/docker.sock` can start a privileged container that mounts `/`. Mounting the socket into a container hands that container the host. Prefer a socket proxy with an allowlist, rootless Docker, or a daemon-less builder.
- **Streaming endpoints** (`attach`, `exec/start`, `logs?follow`, `events`) keep the connection open. `attach` and `exec` *hijack* the connection: after an `Upgrade: tcp` handshake the HTTP framing ends and the socket carries raw bytes in both directions.

## 15.2 Wire layout of a container's output stream

Non-TTY containers have two output channels (stdout, stderr) over one connection, so the daemon *multiplexes* them with an 8-byte header per frame. With a TTY there is a single stream and **no framing at all**.

```
   byte:     0      1   2   3      4   5   6   7
          ┌───────┬───────────┬───────────────────┬──────────────────────────┐
          │stream │ 0   0   0 │ size (uint32, BE) │ payload (size bytes)     │ …next frame…
          └───────┴───────────┴───────────────────┴──────────────────────────┘
   stream: 0 = stdin (echo), 1 = stdout, 2 = stderr, 3 = daemon error text
   Content-Type: application/vnd.docker.multiplexed-stream (older engines send …raw-stream for both)
   TTY:    raw bytes; feeding them to a demultiplexer yields "corrupt frame header"
```

## 15.3 A stdlib-only client

```go
// dockerapi/stdcopy.go
package dockerapi

import (
	"encoding/binary"
	"errors"
	"fmt"
	"io"
)

// Wire format of a NON-TTY attach/logs stream (Engine API "multiplexed stream"):
//
//	 byte:   0        1  2  3     4  5  6  7
//	       +--------+--+--+--+--+--+--+--+--+----------------------+
//	       | stream | 0  0  0 |  size (u32, big-endian)  | payload  |
//	       +--------+--+--+--+--+--+--+--+--+----------------------+
//	stream: 0 = stdin (echoed), 1 = stdout, 2 = stderr, 3 = daemon error text
//
// With a TTY there is no framing at all: the stream is raw bytes, because a terminal has
// only one output channel.
const headerLen = 8

// StdCopy demultiplexes src into stdout/stderr. It never allocates a buffer based on the
// frame size sent by the peer (that would let a misbehaving endpoint force a huge allocation);
// it streams each frame with io.CopyN instead.
func StdCopy(stdout, stderr io.Writer, src io.Reader) (written int64, err error) {
	var hdr [headerLen]byte
	for {
		if _, err = io.ReadFull(src, hdr[:]); err != nil {
			if errors.Is(err, io.EOF) { // clean end between frames
				return written, nil
			}
			return written, fmt.Errorf("short frame header: %w", err)
		}
		if hdr[1]|hdr[2]|hdr[3] != 0 {
			return written, fmt.Errorf("corrupt frame header % x (is this a TTY stream?)", hdr[:])
		}
		n := int64(binary.BigEndian.Uint32(hdr[4:]))
		var dst io.Writer
		switch hdr[0] {
		case 0, 1:
			dst = stdout
		case 2:
			dst = stderr
		case 3:
			msg, _ := io.ReadAll(io.LimitReader(src, n))
			return written, fmt.Errorf("daemon: %s", msg)
		default:
			return written, fmt.Errorf("unknown stream type %d", hdr[0])
		}
		c, err := io.CopyN(dst, src, n)
		written += c
		if err != nil {
			return written, fmt.Errorf("frame body: %w", err)
		}
	}
}
```

```go
// dockerapi/client.go
// Package dockerapi is a deliberately small Docker Engine API client over the unix socket,
// stdlib only, to show what the official SDK does underneath: HTTP/1.1 over AF_UNIX,
// versioned paths, JSON bodies, streaming responses.
package dockerapi

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/url"
	"time"
)

type Client struct {
	hc   *http.Client
	base string // "http://docker/v1.47" - the host part is ignored by the unix dialer
}

// New returns a client. Pin the API version: the daemon speaks every version between its
// minimum (raised over time) and its maximum, so a fixed prefix keeps behaviour stable
// across daemon upgrades. Check `docker version` for the range your daemon supports.
func New(socket, apiVersion string) *Client {
	tr := &http.Transport{
		DialContext: func(ctx context.Context, _, _ string) (net.Conn, error) {
			var d net.Dialer
			return d.DialContext(ctx, "unix", socket)
		},
		MaxIdleConnsPerHost:   4,
		IdleConnTimeout:       30 * time.Second,
		ResponseHeaderTimeout: 30 * time.Second, // bounds "daemon accepted but never answers"
	}
	// NOTE: no http.Client.Timeout. It covers the whole body, which would cut off
	// long-lived streams (logs?follow=1, wait). Use a context per call instead.
	return &Client{hc: &http.Client{Transport: tr}, base: "http://docker/v" + apiVersion}
}

type HostConfig struct {
	Memory         int64    `json:"Memory,omitempty"`   // bytes -> memory.max
	NanoCPUs       int64    `json:"NanoCpus,omitempty"` // 1e9 = one CPU -> cpu.max
	PidsLimit      *int64   `json:"PidsLimit,omitempty"`
	ReadonlyRootfs bool     `json:"ReadonlyRootfs,omitempty"`
	CapDrop        []string `json:"CapDrop,omitempty"`
	SecurityOpt    []string `json:"SecurityOpt,omitempty"`
	Init           *bool    `json:"Init,omitempty"` // inject docker-init (tini) as PID 1
	AutoRemove     bool     `json:"AutoRemove,omitempty"`
	NetworkMode    string   `json:"NetworkMode,omitempty"`
}

type CreateRequest struct {
	Image      string     `json:"Image"`
	Cmd        []string   `json:"Cmd,omitempty"`
	Env        []string   `json:"Env,omitempty"`
	Tty        bool       `json:"Tty"`
	HostConfig HostConfig `json:"HostConfig"`
}

// APIError is the daemon's {"message": "..."} body with the HTTP status.
type APIError struct {
	Status  int
	Message string
}

func (e *APIError) Error() string { return fmt.Sprintf("docker api: %d: %s", e.Status, e.Message) }

func (c *Client) do(ctx context.Context, method, path string, q url.Values, body any) (*http.Response, error) {
	var rd io.Reader
	if body != nil {
		b, err := json.Marshal(body)
		if err != nil {
			return nil, err
		}
		rd = bytes.NewReader(b)
	}
	u := c.base + path
	if len(q) > 0 {
		u += "?" + q.Encode()
	}
	req, err := http.NewRequestWithContext(ctx, method, u, rd)
	if err != nil {
		return nil, err
	}
	if body != nil {
		req.Header.Set("Content-Type", "application/json")
	}
	resp, err := c.hc.Do(req)
	if err != nil {
		return nil, err
	}
	if resp.StatusCode >= 300 {
		defer resp.Body.Close()
		var e struct {
			Message string `json:"message"`
		}
		b, _ := io.ReadAll(io.LimitReader(resp.Body, 1<<16))
		_ = json.Unmarshal(b, &e)
		if e.Message == "" {
			e.Message = string(b)
		}
		return nil, &APIError{Status: resp.StatusCode, Message: e.Message}
	}
	return resp, nil
}

func (c *Client) call(ctx context.Context, method, path string, q url.Values, in, out any) error {
	resp, err := c.do(ctx, method, path, q, in)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if out == nil {
		_, _ = io.Copy(io.Discard, resp.Body) // drain so the connection can be reused
		return nil
	}
	return json.NewDecoder(resp.Body).Decode(out)
}

// Ping returns nil if the daemon answers on the socket.
func (c *Client) Ping(ctx context.Context) error {
	return c.call(ctx, http.MethodGet, "/_ping", nil, nil, nil)
}

func (c *Client) Create(ctx context.Context, name string, r CreateRequest) (string, error) {
	q := url.Values{}
	if name != "" {
		q.Set("name", name)
	}
	var out struct{ Id string }
	if err := c.call(ctx, http.MethodPost, "/containers/create", q, r, &out); err != nil {
		return "", err
	}
	return out.Id, nil
}

func (c *Client) Start(ctx context.Context, id string) error {
	return c.call(ctx, http.MethodPost, "/containers/"+id+"/start", nil, nil, nil)
}

// Wait blocks until the container is no longer running and returns its exit code.
// condition is "not-running" (default), "next-exit" or "removed". For AutoRemove containers
// you must call Wait(..., "next-exit") BEFORE Start, otherwise the container can be gone first.
func (c *Client) Wait(ctx context.Context, id, condition string) (int64, error) {
	q := url.Values{"condition": {condition}}
	var out struct {
		StatusCode int64
		Error      *struct{ Message string }
	}
	if err := c.call(ctx, http.MethodPost, "/containers/"+id+"/wait", q, nil, &out); err != nil {
		return 0, err
	}
	if out.Error != nil {
		return out.StatusCode, fmt.Errorf("wait: %s", out.Error.Message)
	}
	return out.StatusCode, nil
}

// Logs copies the container's output (created with Tty=false) into stdout/stderr.
func (c *Client) Logs(ctx context.Context, id string, stdout, stderr io.Writer) error {
	q := url.Values{"stdout": {"1"}, "stderr": {"1"}}
	resp, err := c.do(ctx, http.MethodGet, "/containers/"+id+"/logs", q, nil)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	_, err = StdCopy(stdout, stderr, resp.Body)
	return err
}

func (c *Client) Remove(ctx context.Context, id string, force bool) error {
	q := url.Values{"force": {fmt.Sprint(force)}, "v": {"true"}}
	return c.call(ctx, http.MethodDelete, "/containers/"+id, q, nil, nil)
}
```

```go
// cmd/dockerrun/main.go
// dockerrun: create -> start -> wait -> logs -> remove, with limits, against a real daemon.
//
//	go run ./cmd/dockerrun -image alpine:3.20 -- echo hello
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"time"

	"dockerdeep/dockerapi"
)

func main() {
	sock := flag.String("sock", "/var/run/docker.sock", "daemon socket")
	ver := flag.String("api", "1.47", "Engine API version to pin")
	image := flag.String("image", "alpine:3.20", "image (must already be pulled; pull is a separate streaming call)")
	flag.Parse()
	cmdline := flag.Args()
	if len(cmdline) == 0 {
		cmdline = []string{"echo", "hello from a container"}
	}

	c := dockerapi.New(*sock, *ver)
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
	defer cancel()
	if err := c.Ping(ctx); err != nil {
		fmt.Fprintln(os.Stderr, "daemon not reachable:", err)
		os.Exit(1)
	}

	pids, yes := int64(64), true
	id, err := c.Create(ctx, "", dockerapi.CreateRequest{
		Image: *image, Cmd: cmdline,
		HostConfig: dockerapi.HostConfig{
			Memory: 64 << 20, NanoCPUs: 500_000_000, PidsLimit: &pids,
			ReadonlyRootfs: true, CapDrop: []string{"ALL"}, Init: &yes,
			SecurityOpt: []string{"no-new-privileges"}, NetworkMode: "none",
		},
	})
	if err != nil {
		fmt.Fprintln(os.Stderr, "create:", err)
		os.Exit(1)
	}
	// Cleanup must use a context that survives cancellation of ctx, or a timeout leaks the container.
	defer func() {
		cctx, ccancel := context.WithTimeout(context.WithoutCancel(ctx), 15*time.Second)
		defer ccancel()
		if err := c.Remove(cctx, id, true); err != nil {
			fmt.Fprintln(os.Stderr, "cleanup:", err)
		}
	}()

	if err := c.Start(ctx, id); err != nil {
		fmt.Fprintln(os.Stderr, "start:", err)
		os.Exit(1)
	}
	code, err := c.Wait(ctx, id, "not-running")
	if err != nil {
		fmt.Fprintln(os.Stderr, "wait:", err)
		os.Exit(1)
	}
	if err := c.Logs(ctx, id, os.Stdout, os.Stderr); err != nil {
		fmt.Fprintln(os.Stderr, "logs:", err)
	}
	fmt.Fprintf(os.Stderr, "exit code: %d\n", code)
	os.Exit(int(code))
}
```

Unit tests (run against a fake daemon on a unix socket, with the race detector) cover: frame demultiplexing across a 70 KB frame, rejection of a TTY stream, a frame that *promises* 4 GiB but delivers 3 bytes (no allocation based on the peer's size), request path, query and JSON body for `create`, logs demultiplexing, `wait` exit code, and a 404 turning into `*APIError{Status: 404}`.

> **Not verified against a live daemon.** The build host had no Docker daemon, so `dockerrun` was compiled and its logic tested with the fake server only. Treat the first run against a real daemon as a test; the official SDK (`github.com/docker/docker/client`) is the better choice for production code (it handles version negotiation, TLS/SSH transports and hijacked connections), and reading this client shows what it does underneath.

### Traps encoded in the code

| Trap | Consequence | What the code does |
|---|---|---|
| `http.Client.Timeout` set | cuts off long-lived streams (`follow`, `wait`) | no client timeout; per-call `context` |
| Response body not drained | the unix connection cannot be reused; descriptor/goroutine leaks | `io.Copy(io.Discard, …)` before close |
| Cleanup using the cancelled context | after a timeout the container is leaked | `context.WithoutCancel(ctx)` (Go 1.21) with its own deadline |
| `AutoRemove` + `Wait` after `Start` | a fast container can be gone before `wait` | call `Wait(..., "next-exit")` **before** `Start` for auto-removed containers |
| Trusting the frame size | a hostile or buggy peer forces a huge allocation | stream with `io.CopyN` |
| Not pinning the API version | behaviour changes after a daemon upgrade | explicit `/v1.47` prefix |
| Reading logs of a TTY container with the demuxer | corrupt-header errors | create with `Tty:false`, or detect via inspect |

---

# Part V: Production playbook

# Chapter 16: Failure scenarios, diagnostics and fixes

Each scenario follows the same shape: **symptom → mechanism → diagnose → fix**. Commands assume a cgroup v2 host with the systemd cgroup driver; substitute the cgroupfs path if you use that driver. A shell helper makes the rest shorter:

```bash
ID=<container name or id>
PID=$(docker inspect -f '{{.State.Pid}}' "$ID")                   # host PID of the container's init
CG=/sys/fs/cgroup$(cut -d: -f3 /proc/$PID/cgroup)                  # its cgroup v2 directory
docker info --format '{{.CgroupVersion}} {{.CgroupDriver}} {{.LiveRestoreEnabled}}'   # sanity: "2 systemd …"
```

## 16.1 Container dies with exit code 137 / `OOMKilled`

```
 exit 137 ──► was it the OOM killer?  ── docker inspect -f '{{.State.OOMKilled}}' $ID
                 │ true  → memory.max hit: go to "diagnose"
                 │ false → someone sent SIGKILL: docker kill, orchestrator liveness probe, `docker stop` timeout expiry
                           (check `docker events --since 1h --filter container=$ID` and stop timeout vs your drain time)
```

**Mechanism:** Chapter 3.4. Page cache, tmpfs, kernel memory and the Go heap all count; the kill is scoped to the container's cgroup even though the host has free RAM.

**Diagnose:**

```bash
cat $CG/memory.events                                  # oom, oom_kill counters; high/max = pressure events
cat $CG/memory.max $CG/memory.current $CG/memory.peak  # limit, now, high-water mark (memory.peak: kernel 5.19+)
grep -E '^(anon|file|kernel|slab|sock|shmem|file_mapped) ' $CG/memory.stat     # WHAT is using it
dmesg -T | grep -E 'Memory cgroup out of memory|Killed process'                 # victim, its rss, oom_score
```

Reading `memory.stat`: large **`anon`** means heap/stacks (a leak or an undersized limit); large **`file`** is reclaimable cache and is *not* the problem by itself; large **`shmem`** points at `tmpfs` or `/dev/shm` usage; large **`kernel`/`slab`/`sock`** means socket buffers or many connections. For a Go service also capture `GODEBUG=gctrace=1`, `runtime/metrics` (`/memory/classes/total:bytes`) and a heap profile before the kill.

**Fix:** size `memory.max` from measured peak plus headroom; set `GOMEMLIMIT` about 10% under it (Chapter 3.4); move scratch files off `tmpfs` or bound it; set `--memory-swap` equal to `--memory` to make the limit honest; use `memory.high` (via orchestrator settings) to get throttling before killing where supported.

## 16.2 Latency spikes with low CPU usage: CFS throttling

**Symptom:** p99 latency jumps in regular steps (multiples of ~100 ms), CPU graphs show 30–50% of the limit.

```bash
cat $CG/cpu.stat            # nr_periods, nr_throttled, throttled_usec  ← sample twice, compare
cat $CG/cpu.max             # "200000 100000" = 2 CPUs
cat $CG/cpu.pressure
# Prometheus (cAdvisor): rate(container_cpu_cfs_throttled_periods_total[1m]) / rate(container_cpu_cfs_periods_total[1m])
```

**Mechanism:** Chapter 3.3. Parallel threads spend the whole quota early in the period; every thread is then held until the refill.

**Fix, in order of preference:** (1) make the runtime limit-aware: Go 1.25+ does it automatically, older toolchains need `automaxprocs` or an explicit `GOMAXPROCS` equal to the CPU limit; (2) raise or remove `--cpus` on latency-sensitive services and use `--cpu-shares` for fairness instead (weights only bite under contention); (3) on kernels with `cpu.max.burst` allow bursts; (4) pin with `--cpuset-cpus` for strict isolation. Use `throttlewatch` (Chapter 3) in staging to see the ratio directly.

## 16.3 `docker stop` takes 10 s, zombies accumulate, `fork: Resource temporarily unavailable`

```bash
docker exec $ID ps -eo pid,ppid,stat,comm      # look for STAT "Z" entries and PID 1's identity
docker inspect -f '{{.HostConfig.Init}} {{json .Config.Entrypoint}} {{json .Config.Cmd}}' $ID
cat $CG/pids.current $CG/pids.max $CG/pids.events
```

**Mechanism:** Chapter 14. Either PID 1 does not reap, or it ignores `SIGTERM`, or a shell wrapper is PID 1.

**Fix:** `docker run --init`, or `miniinit` as `ENTRYPOINT`; exec-form entrypoints; `exec` in shell scripts; handle `SIGTERM` in the app; align `--stop-timeout` with your drain time; set `--pids-limit` so a leak is contained, remembering that threads count.

## 16.4 `no space left on device` on the Docker host

```bash
df -h /var/lib/docker; df -i /var/lib/docker            # blocks AND inodes (overlay + many small files)
docker system df -v                                      # images, containers' writable layers, volumes, build cache
du -xsh /var/lib/docker/{overlay2,containers,volumes,buildkit,image} 2>/dev/null
find /var/lib/docker/containers -name '*-json.log' -size +100M -exec ls -lh {} +   # unrotated logs
```

**Usual culprits:** (1) **container logs**: the `json-file` driver keeps everything unless rotation is configured; (2) build cache growing in CI; (3) old image tags; (4) writable layers of long-lived containers (a process logging to a file inside the container); (5) anonymous volumes; (6) inode exhaustion from millions of tiny files.

**Fix:**

```json
// /etc/docker/daemon.json  (applies to NEW containers: existing ones keep their old log config until recreated)
{ "log-driver": "json-file", "log-opts": { "max-size": "20m", "max-file": "5" } }
```

`docker builder prune --filter until=168h`, `docker image prune -a --filter until=720h`, a cron job for `docker system prune` on CI nodes, put `/var/lib/docker` on its own filesystem, and log to stdout instead of files. After a migration to the containerd image store, check `/var/lib/containerd` as well: usage moves there.

## 16.5 A published port is reachable from the internet, or not reachable at all

```bash
docker port $ID; ss -ltnp | grep -E ':8080\b'            # who listens: docker-proxy or something else?
iptables -t nat -S DOCKER | grep 8080                     # the DNAT rule; use `nft list ruleset` on nft hosts
iptables -S DOCKER-USER                                   # your policy chain (Docker never edits it)
# from ANOTHER machine:  nmap -Pn -p 8080 <host>          # trust packets on the wire, not docs
```

**Exposed unexpectedly:** Chapter 10.5: Docker's NAT runs before the host firewall's `INPUT`. Publish on `127.0.0.1` or a specific interface, enforce policy in `DOCKER-USER`, or front it with a proxy.
**Unreachable:** `Bind … port is already allocated` (another process or container); a bridge subnet that overlaps the VPN or LAN; `net.ipv4.ip_forward=0` (Docker enables it; hardening scripts or other tools may flip it back); a firewall tool that flushed Docker's chains (`iptables -F`, `firewalld` reload) so the DNAT rules vanished: restart Docker to recreate them, and configure the other tool to leave Docker's chains alone.

## 16.6 Random connect timeouts and 5-second DNS delays

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
conntrack -S | head                                         # insert_failed, drop, early_drop growing = trouble
dmesg -T | grep -i 'nf_conntrack: table full'
conntrack -L 2>/dev/null | awk '{print $1,$5}' | sort | uniq -c | sort -rn | head     # top talkers (proto, src=)
docker exec $ID cat /etc/resolv.conf                          # 127.0.0.11 (user network) or a copy of the host's?
nsenter -t $PID -n tcpdump -ni any -c 50 port 53              # watch queries and retries from inside the netns
```

**Fix:** raise `nf_conntrack_max` (and `nf_conntrack_buckets`/hashsize) in proportion to RAM; shorten `nf_conntrack_tcp_timeout_established` where dead-peer flows linger; use HTTP keep-alive and connection pools; bypass tracking for hot, trusted internal flows with `NOTRACK` in the `raw` table; for the 5 s DNS pattern use `single-request-reopen` or `use-vc` and cache resolutions in the application (Chapter 11.2).

## 16.7 `docker rm` fails with `device or resource busy`; restarting `dockerd` killed my containers

```bash
grep -l "$ID" /proc/*/mountinfo 2>/dev/null                  # which processes' mount namespaces still hold this container's mounts
findmnt -R /var/lib/docker | head -30
nsenter -t <offending-pid> -m -- umount <path>               # detach it from that namespace; or restart the offender
docker info --format '{{.LiveRestoreEnabled}}'               # false → restarting dockerd stops every container
```

**Mechanism:** Chapter 12.3. A long-lived process (a monitoring agent, a CSI node plugin, a daemon with `rshared` host mounts) received a copy of the container's mount into its own mount namespace and holds it.
**Fix:** avoid `rshared` unless required; give such agents `rslave` mounts of the Docker root; restart the offender, then remove. For upgrades, enable `"live-restore": true` and *rehearse* the daemon restart on a canary host first.

## 16.8 Debugging a container with no shell (distroless, `scratch`)

You do not need a shell *inside*; use the host's tools inside the container's namespaces:

```bash
nsenter -t $PID -n ss -tanp                                 # sockets, using the HOST's ss in the container's NETWORK namespace
nsenter -t $PID -n tcpdump -ni eth0 -w /tmp/c.pcap          # packet capture of that container only
ls /proc/$PID/root/etc/ ; cat /proc/$PID/root/etc/resolv.conf      # its filesystem, via the magic root link
tr '\0' '\n' < /proc/$PID/environ                           # its environment (note: secrets here are visible to root)
cat /proc/$PID/{status,limits,mountinfo}                    # caps, rlimits, mounts
docker run --rm -it --pid=container:$ID --net=container:$ID --cap-add SYS_PTRACE nicolaka/netshoot   # throwaway toolbox sharing its namespaces
```

`strace -f -p $PID` and `perf` work from the host. With a Go binary, `kill -SIGQUIT $PID` prints all goroutine stacks to the container's stderr, and a mounted `pprof` endpoint is the cleanest approach.

## 16.9 Slow starts and slow pulls

| Suspect | Check | Fix |
|---|---|---|
| Large images | `docker history`, number and size of layers; `docker pull` throughput | multi-stage builds, distroless/`scratch`, `zstd` layers, lazy-pulling snapshotters |
| Low pull concurrency | `max-concurrent-downloads` (3 by default) | raise it on hosts with bandwidth to spare |
| Registry limits or auth latency | `docker events`, registry logs, token endpoint timings | pull-through cache or a mirror close to the hosts; authenticate |
| Many containers starting at once | serial network/iptables setup in `dockerd` | stagger starts; fewer published ports; `"userland-proxy": false` at high port counts |
| OCI hooks | runtime logs, hook timing | remove or optimise hooks; they run synchronously in create |
| Cold page cache | first start much slower than the second | pre-pull and pre-warm images on nodes |

## 16.10 Rootless Docker problems

```bash
docker info --format '{{.SecurityOptions}}'                 # should mention "rootless"
systemctl --user status docker ; loginctl enable-linger $USER      # daemon must outlive the login session
grep "^$USER:" /etc/subuid /etc/subgid                      # a delegated id range is required
sysctl net.ipv4.ip_unprivileged_port_start kernel.apparmor_restrict_unprivileged_userns
```

Typical fixes: widen `subuid`/`subgid` ranges; set the unprivileged port start for ports under 1024; allow user namespaces in AppArmor on Ubuntu 24.04+; expect lower network throughput through the user-space stack (`slirp4netns` or `pasta`) and no host networking features that need real privilege.

---

# Part VI: Version evolution

# Chapter 17: Myths retired and behaviour that changed

Use this chapter as a checklist when reading older blog posts, Dockerfiles or runbooks. Items marked **verify** are release-specific; confirm in the release notes of the versions you run.

| Topic | Old belief or behaviour | Current reality | Notes |
|---|---|---|---|
| What a container is | "a lightweight VM" | a process with namespaces, cgroups and filters on the *shared* kernel | Chapter 1 |
| cgroups | v1 with per-controller trees, `blkio`, `memory.limit_in_bytes` | v2 unified hierarchy: `memory.max`, `cpu.max`, `io.max`, PSI; the default on current mainstream distributions | Docker/Moby have announced cgroup v1 deprecation; plan migration, **verify** the removal timeline |
| `cpu.max` on old kernels | "quota throttles even when I am under the limit" | the slice-expiry bug was fixed in Linux 5.4; `cpu.max.burst` arrived in 5.14 | upgrade very old kernels |
| CPU scheduler | CFS | **EEVDF** replaced CFS as the default scheduler in Linux 6.6; bandwidth control (`cpu.max`) still applies | tail-latency tuning folklore from the CFS era may not transfer |
| `--cpu-shares` | "gives the container N CPUs' worth" | a *relative weight* applied only under contention; `--cpus` is the limit | Chapter 3.3 |
| Go and CPU limits | `GOMAXPROCS` = host CPUs unless `automaxprocs` | **Go 1.25+** derives `GOMAXPROCS` from the cgroup CPU limit and updates it; it ignores `cpu.weight` | Chapter 3.3 |
| Go and memory limits | tune only `GOGC` | `GOMEMLIMIT` (Go 1.19) is a soft whole-runtime limit; set it below `memory.max` | Chapter 3.4 |
| Go and file access | sanitise path strings | **`os.Root`** (Go 1.24) confines path resolution to a directory | Chapter 8.5 |
| Go process creation | move the child into a cgroup after `fork` | `SysProcAttr.UseCgroupFD` (Go 1.20) forks directly into it (`CLONE_INTO_CGROUP`) | Chapter 13 |
| Go cleanup after cancellation | reuse the cancelled `ctx` and leak | `context.WithoutCancel` (Go 1.21) | Chapter 15 |
| Go loop variables | per-loop variable captured by goroutines | per-iteration since Go 1.22 | removes a classic worker-pool bug |
| Builder | the legacy builder, `docker build` | BuildKit is the default (Engine 23.0+); `docker build` runs through Buildx | Chapter 9 |
| Image storage | graph drivers (`overlay2`) | the **containerd image store**, default for fresh installs in the Engine 29 line; stores blobs, indexes, attestations | **verify**; Chapter 8.4 |
| Image spec | Docker-specific manifest v2 | OCI image-spec **1.1** (2024): `artifactType`, `subject`, referrers API; `zstd` layers | Chapter 8.2 |
| Attestations | none | provenance (and optional SBOM) attached as extra manifests; can confuse registries and scanners | Chapter 9.3 |
| Runtime hardening | "`/proc/self/exe` re-exec is a safe trick" | CVE-2019-5736 led to sealed runtime binaries; CVE-2024-21626 showed leaked fds are fatal; more mount-race advisories followed | Chapter 4.5 |
| seccomp | the default profile is stable | default profiles have evolved (for example around `io_uring`); test under the profile you ship | **verify** |
| Firewall backend | `iptables` only | iptables may be the nft shim; a native nftables backend was added (initially experimental) | **verify**; Chapter 10.5 |
| Rootless networking | `slirp4netns` is the only option | `pasta`/`passt` exists as a faster alternative in newer stacks | **verify** |
| Rootless overlay | needs `fuse-overlayfs` | kernel overlayfs works unprivileged from 5.11 with `userxattr` (observed on this guide's build host) | Chapter 5.2 |
| User namespaces on Ubuntu | always allowed | AppArmor may restrict unprivileged userns (24.04 default): rootless needs a profile | Chapter 2.6 |
| ID mapping of mounts | recursive `chown` for userns containers | idmapped mounts (5.12; overlayfs 5.19) | enables shared images across mappings |
| `docker-proxy` | required for every published port | `"userland-proxy": false` is an option; behaviour differs for localhost/hairpin | Chapter 10.4 |
| Daemon restarts | containers keep running | **`live-restore` is off by default**: restarts stop containers | Chapter 6.4 |
| Entrypoints | shell form is fine | shell-form makes `/bin/sh` PID 1: signals and reaping break; use exec form and `--init` | Chapter 14 |

### How to stay current

- Read `docker version`, `docker info`, `containerd --version` and `runc --version` *as part of every incident*: the answer to "why does it behave like this" is often a version.
- Subscribe to the security advisories of `runc`, `containerd`, `moby` and your kernel vendor; most container escapes are fixed in these components.
- Keep a canary host on the next minor release of the engine, run your real workloads there, and compare `iptables-save`/`nft list ruleset`, `docker info` and `/proc/<pid>/status` against production.

---

# References

1. **OCI Runtime and Image specifications**: [`opencontainers/runtime-spec`](https://github.com/opencontainers/runtime-spec) (`config.md`, `runtime.md`: the bundle, `config.json` fields, lifecycle and hooks) and [`opencontainers/image-spec`](https://github.com/opencontainers/image-spec) (`manifest.md`, `config.md`, `layer.md`: digests, DiffIDs, whiteouts, media types).
2. **`runc` source, `libcontainer/nsenter/nsexec.c`**: [`opencontainers/runc`](https://github.com/opencontainers/runc/blob/main/libcontainer/nsenter/nsexec.c): the pre-Go-runtime C constructor that enters namespaces and the `libcontainer` package around it; the clearest description of why namespace setup cannot live in ordinary Go code.
3. **Linux kernel documentation**: [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) (controllers, delegation rules, PSI, `memory.events`) and [overlayfs](https://docs.kernel.org/filesystems/overlayfs.html) (lookup, copy-up, whiteouts, `metacopy`, `userxattr`).
4. **`namespaces(7)`, `user_namespaces(7)`, `pid_namespaces(7)`, `mount_namespaces(7)`**: [man7.org](https://man7.org/linux/man-pages/man7/namespaces.7.html): the authoritative semantics for everything in Chapter 2, written by the kernel's man-pages maintainer.
5. **Liz Rice, "Containers From Scratch"** (GOTO 2018 talk; code in [`lizrice/containers-from-scratch`](https://github.com/lizrice/containers-from-scratch)): the original short Go demonstration of building a container from `clone`, `chroot` and cgroups; a good first read before Chapter 13.
