# Complete Deep Dive: Docker & Linux Container Internals, OCI Standards & Production Scenarios

## Table of Contents

1. **Part I: Linux Kernel Primitives — Building a Container From Scratch**

   * **Chapter 1: What a Container Actually Is (Process Isolation Without a Hypervisor)**

   * **Chapter 2: Linux Namespaces Deep Dive (`clone`, `unshare`, `setns`, `PID 1`, `UserNS` ID Mapping)**

   * **Chapter 3: Control Groups v2 (`cgroups` Unified Hierarchy, CFS Bandwidth Throttling, Memory OOM & PSI)**

   * **Chapter 4: Union Filesystems Under the Hood (`OverlayFS` Lower/Upper/Merged/Work Dirs, Copy-Up & Whiteouts)**

   * **Chapter 5: Go Deep Dive — Writing a Minimal Container Runtime From Scratch Using Linux Syscalls**

2. **Part II: OCI Standards & The Container Runtime Stack**

   * **Chapter 6: The Execution Chain (`docker` CLI $\rightarrow$ `dockerd` $\rightarrow$ `containerd` $\rightarrow$ `shim` $\rightarrow$ `runc`)**

   * **Chapter 7: OCI Runtime Specification (`config.json`) & Lifecycle Hooks**

   * **Chapter 8: OCI Image Specification Internals (Manifest Lists, Content-Addressable Blobs & DiffIDs)**

   * **Chapter 9: BuildKit Internals (LLB DAGs, Content-Addressable Cache & Multi-Arch Emulation via `binfmt_misc`)**

3. **Part III: Container Networking & Storage Plumbing Internals**

   * **Chapter 10: Container Network Model (`CNM`), `veth` Pairs, Linux Bridges & `iptables` NAT Rules**

   * **Chapter 11: Embedded DNS (`127.0.0.11`), `/etc/resolv.conf` Bind-Mounts & `conntrack` Bottlenecks**

   * **Chapter 12: Storage Drivers, Volume Mount Propagation (`rprivate` vs. `rshared`) & `tmpfs`**

4. **Part IV: Kernel-Level Container Security & Hardening**

   * **Chapter 13: Linux Capabilities (Granular Privilege Splitting & `CAP_SYS_ADMIN` Risks)**

   * **Chapter 14: Seccomp-BPF Syscall Filtering & AppArmor/SELinux Mandatory Access Control**

   * **Chapter 15: Rootless Containers (`newuidmap` / `subuid`) & User Namespace Remapping (`userns-remap`)**

5. **Part V: Production Failure Modes & Low-Level Debugging Playbook**

   * **Chapter 16: The `PID 1` Signal & Zombie Reaping Problem (`SIGKILL` Delays & `tini`)**

   * **Chapter 17: CPU Throttling Tail-Latency Spikes (`cpu.stat` `nr_throttled` & `GOMAXPROCS`)**

   * **Chapter 18: OverlayFS Inode Exhaustion, Copy-Up Latency & Zombie Container Cleanup**

# Part I: Linux Kernel Primitives — Building a Container From Scratch

## Chapter 1: What a Container Actually Is

In Linux, there is no `create_container()` system call. A "container" is simply a **regular Linux user-space process** launched with three kernel isolation mechanisms applied simultaneously:

1. **Namespaces:** Restrict what kernel resources the process can **see** (processes, network interfaces, mounts, hostnames, UIDs).

2. **Control Groups (`cgroups v2`):** Restrict how much physical hardware the process can **consume** (CPU time, RAM, disk IOPS, PIDs).

3. **Filesystem Root Switching (`pivot_root` + `OverlayFS`):** Restrict what files the process can **access**, giving it an independent root filesystem (`/`) constructed from immutable shared image layers plus a thin copy-on-write layer.

Because containers share the host's single Linux kernel, there is zero hypervisor overhead, zero guest OS boot time, and near-native bare-metal execution speed. However, it also means **any kernel panic or unpatched kernel privilege-escalation vulnerability compromises the entire physical host**.

## Chapter 2: Linux Namespaces Deep Dive

Every process on Linux has a set of namespace pointers in `/proc/<pid>/ns/`. When two processes share the same namespace inode number (e.g., `net:[4026532198]`), they share that subsystem.

### 2.1 The 8 Linux Kernel Namespaces

| Namespace | Flag | Kernel Struct | What It Isolates & Subtle Production Nuances |
| :--- | :--- | :--- | :--- |
| **Mount** | `CLONE_NEWNS` | `mnt_namespace` | First namespace ever added to Linux (2002, hence `NEWNS`). Isolates filesystem mount points. Uses `pivot_root()` (not `chroot()`, which can be escaped via relative file descriptors) to swap the container's `/` directory. |
| **PID** | `CLONE_NEWPID` | `pid_namespace` | Gives the container its own process ID tree starting at **`PID 1`**. The host still sees the container process under a normal host PID (e.g., `PID 48219`), while inside `/proc` (when freshly mounted inside the container), the process sees itself as `PID 1`. |
| **Network** | `CLONE_NEWNET` | `net` | Isolates network devices (`lo`, `eth0`), IPv4/IPv6 stacks, routing tables, `iptables`/`nftables` rules, `/proc/net`, and port spaces (`0–65535`). |
| **UTS** | `CLONE_NEWUTS` | `uts_namespace` | Isolates `hostname` and NIS `domainname` returned by `uname()`. |
| **IPC** | `CLONE_NEWIPC` | `ipc_namespace` | Isolates POSIX message queues and System V shared memory segments (`shmget`), preventing cross-container shared-memory snooping. |
| **User** | `CLONE_NEWUSER` | `user_namespace` | Maps a range of UIDs/GIDs inside the container (e.g., `UID 0` root) to unprivileged high UIDs on the host (e.g., `UID 100000–165535`). |
| **Cgroup** | `CLONE_NEWCGROUP` | `cgroup_namespace` | Virtualizes `/proc/self/cgroup` so a container sees its own cgroup root as `/` instead of leaking host cgroup hierarchy paths. |
| **Time** | `CLONE_NEWTIME` | `time_namespace` | Isolates `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` offsets (useful for container checkpoint/restore via CRIU; not yet enabled by default in Docker). |

### 2.2 The Three Namespace Syscalls

* **`clone(flags, ...)`:** 
Creates a brand-new child process directly inside newly created namespaces (`CLONE_NEWPID | CLONE_NEWNET | ...`).

* **`unshare(flags)`:** 
Moves the *currently running* process into new namespaces. 
*(Subtlety: `unshare(CLONE_NEWPID)` does NOT change the calling process's own PID—only its **future children** enter the new PID namespace!)*

* **`setns(fd, nstype)`:** 
Joins an **existing** namespace by opening a target process's namespace file descriptor (`/proc/<target_pid>/ns/<type>`). 
This is literally how **`docker exec -it my-container bash`** works: `runc` opens the target container's `mnt`, `pid`, `net`, `ipc`, and `uts` namespace file descriptors, calls `setns()` on each, and `execve()`s `/bin/bash`!

### 2.3 Why `pivot_root` Beats `chroot`

Docker never uses `chroot()` to isolate a container's filesystem:

* `chroot()` only changes how pathname resolution starts at `/` for a process—it leaves old directory file descriptors open, allowing a privileged process to escape back to the host root via `mkdir("escape"); chroot("escape"); chdir("../../../../")`.

* **`pivot_root(new_root, put_old)`** swaps the entire root mount of the current **Mount Namespace**, moves the old host root mount onto `put_old`, and then immediately unmounts `put_old` with `umount2(put_old, MNT_DETACH)`. Once unmounted, the host filesystem is **completely unreachable** from inside that mount namespace.

## Chapter 3: Control Groups v2 (`cgroups` Unified Hierarchy)

Modern Linux distributions (Ubuntu 22.04+, Debian 11+, RHEL 9+) use **cgroups v2** mounted as a single unified hierarchy at `/sys/fs/cgroup`.

When Docker starts container `c89f12...`, it creates a directory `/sys/fs/cgroup/system.slice/docker-c89f12....scope/` and writes container PIDs into `cgroup.procs`.

### 3.1 CPU Controller (`cpu.max` & CFS Bandwidth Throttling)

When you run `docker run --cpus="1.5" my-app`, Docker writes:

```text
# /sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.max
150000 100000
```

* **`100000` microseconds (`100ms`):** The enforcement **period**.

* **`150000` microseconds (`150ms`):** The **quota** of CPU time all threads in this container can consume across all CPU cores combined during every `100ms` window.

* **The Multi-Threaded Burst Trap:** Suppose your container has 8 Go threads running on an 8-core host. All 8 threads wake up at `t = 0ms` and run simultaneously for **`18.75ms`** ($8 \times 18.75\text{ms} = 150\text{ms}$). The container has now burned 100% of its `150ms` quota in just `18.75ms`! The Linux scheduler **freezes every single thread in the container for the remaining `81.25ms`** of that period—causing sudden 80ms latency spikes even though overall CPU utilization looks low!

### 3.2 Memory Controller (`memory.max`, `memory.high` & OOM Killer)

Inside the container's cgroup directory, Docker configures:

* **`memory.max` (`--memory=512m`):** The hard ceiling. Includes **anonymous heap/stack RAM + page cache** charged to this cgroup. If usage hits `memory.max` and kernel page reclaim cannot free memory fast enough, the kernel invokes the **cgroup OOM Killer**, terminating the highest-scoring process inside that container with `SIGKILL` (**Exit Code 137**) without affecting the rest of the host.

* **`memory.high` (`--memory-reservation`):** A soft throttling threshold. Exceeding `memory.high` does *not* kill the container—instead, the kernel puts allocating threads into **direct memory reclaim**, slowing down allocations while aggressively reclaiming page cache.

* **`memory.swap.max` (`--memory-swap`):** Controls swap allowance. In latency-sensitive production workloads, set `--memory-swap` equal to `--memory` (`memory.swap.max = 0`) so containers never stall on slow disk swap.

### 3.3 Pressure Stall Information (`PSI`)

Every cgroup v2 directory exposes `cpu.pressure`, `memory.pressure`, and `io.pressure` showing the exact percentage of wall-clock time tasks spent stalled waiting on resources:

```text
some avg10=14.20 avg60=5.12 avg300=1.08 total=4829102
full avg10=2.15 avg60=0.80 avg300=0.12 total=912340
```

* **`some`:** At least one runnable thread in the container was stalled waiting for CPU/RAM/I/O.

* **`full`:** **Every single thread** in the container was simultaneously stalled—meaning zero forward progress occurred during that percentage of time!

## Chapter 4: Union Filesystems Under the Hood (`OverlayFS`)

Docker's `overlay2` storage driver stacks multiple read-only image directories (**`lowerdir`**) beneath a single writable container directory (**`upperdir`**) and presents them as a unified directory (**`merged`**) to the container.

```text
/var/lib/docker/overlay2/
├── l/                         <-- Short symlink aliases (avoids 4096-byte mount option limit!)
├── <layer-1-id>/diff/         <-- lowerdir (base OS files: /bin, /lib)
├── <layer-2-id>/diff/         <-- lowerdir (app binary: /app/server)
└── <container-id>/
    ├── diff/                  <-- upperdir (writable container changes)
    ├── work/                  <-- workdir (atomic staging area required by kernel OverlayFS)
    └── merged/                <-- Unified mount point used as container's `/`
```

### 4.1 How Kernel OverlayFS Handles File Operations

1. **Reading a File (`open(O_RDONLY)`):**

   * Kernel looks in `upperdir` first. If not found, searches `lowerdir` layers from top to bottom. Once found, opens the underlying file directly—**near-native filesystem read speed** with shared kernel Page Cache across all containers using the same image!

2. **Modifying an Existing Image File (`open(O_WRONLY)` / `O_RDWR`):**

   * **Copy-Up Operation:** Because `lowerdir` layers are strictly immutable, the kernel copies the *entire* file from `lowerdir` into `upperdir` before allowing the write!

   * **Performance Trap:** If an image contains a **2 GB SQLite database or log file** and a container appends **1 single byte** to it, OverlayFS must copy all **2 GB** from `lowerdir` to `upperdir` first, stalling the `open()` syscall for seconds! *(Modern kernels mitigate metadata-only changes like `chmod`/`chown` via `metacopy=on`, which copies only inode metadata up without copying data blocks.)*

3. **Deleting an Image File (`unlink("/app/config.yaml")`):**

   * OverlayFS creates a **character device node with device number `0/0`** (`c 0, 0`) at `upperdir/app/config.yaml`. When the kernel sees a `0/0` char device in `upperdir`, it hides the file from `merged/` without touching `lowerdir`.

4. **Deleting and Recreating a Directory (`rm -rf /app/cache && mkdir /app/cache`):**

   * OverlayFS sets the extended attribute **`trusted.overlay.opaque = "y"`** on `upperdir/app/cache`, telling the kernel not to merge any older files from `lowerdir/app/cache`.

## Chapter 5: Go Deep Dive — Building a Minimal Container Runtime From Scratch

To solidify how Linux namespaces, `pivot_root`, `/proc` mounting, and `cgroups v2` fit together, here is a complete, working Go program (`mini-runc`) that isolates and executes a command in its own PID, UTS, Mount, and IPC namespaces with cgroup memory limits:

```go
//go:build linux

package main

import (
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"strconv"
	"syscall"
)

// Usage:
//   sudo go run main.go run /path/to/alpine-rootfs /bin/sh
func main() {
	if len(os.Args) < 4 {
		fmt.Fprintf(os.Stderr, "usage: %s run <rootfs> <cmd> [args...]\n", os.Args[0])
		os.Exit(1)
	}

	switch os.Args[1] {
	case "run":
		parent(os.Args[2], os.Args[3], os.Args[4:])
	case "child":
		child(os.Args[2], os.Args[3], os.Args[4:])
	default:
		fmt.Fprintf(os.Stderr, "unknown command: %s\n", os.Args[1])
		os.Exit(1)
	}
}

// parent runs on the host: configures cgroups v2 and spawns a re-executed child
// inside fresh PID, UTS, Mount, and IPC namespaces.
func parent(rootfs, command string, args []string) {
	// Re-invoke /proc/self/exe with "child" so we can run setup inside the new namespaces
	// BEFORE exec'ing the user's target binary.
	childArgs := append([]string{"child", rootfs, command}, args...)
	cmd := exec.Command("/proc/self/exe", childArgs...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr

	// Create new Mount, UTS, IPC, and PID namespaces via clone() flags
	cmd.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWNS |
			syscall.CLONE_NEWUTS |
			syscall.CLONE_NEWIPC |
			syscall.CLONE_NEWPID,
		// Prevent mount events inside the container from leaking back to the host
		Unshareflags: syscall.CLONE_NEWNS,
	}

	if err := cmd.Start(); err != nil {
		panic(fmt.Sprintf("failed to start container process: %v", err))
	}

	// Enforce cgroups v2 memory and PID limits on the newly created child PID
	cgPath := "/sys/fs/cgroup/mini-container-demo"
	if err := setupCgroupV2(cgPath, cmd.Process.Pid, 128*1024*1024, 64); err != nil {
		fmt.Fprintf(os.Stderr, "warning: cgroup setup failed: %v\n", err)
	}
	defer os.Remove(cgPath) // Clean up cgroup directory after container exits

	if err := cmd.Wait(); err != nil {
		fmt.Fprintf(os.Stderr, "container exited with error: %v\n", err)
	}
}

// child runs INSIDE the new namespaces as PID 1.
func child(rootfs, command string, args []string) {
	// 1. Set isolated container hostname (UTS namespace)
	if err := syscall.Sethostname([]byte("isolated-container")); err != nil {
		panic(err)
	}

	// 2. Switch root filesystem using pivot_root (Mount namespace)
	if err := pivotRoot(rootfs); err != nil {
		panic(fmt.Sprintf("pivot_root failed: %v", err))
	}

	// 3. Mount a fresh /proc inside the container so `ps` only sees container PIDs
	if err := os.MkdirAll("/proc", 0555); err != nil {
		panic(err)
	}
	if err := syscall.Mount("proc", "/proc", "proc", 0, ""); err != nil {
		panic(fmt.Sprintf("mount /proc failed: %v", err))
	}
	defer syscall.Unmount("/proc", 0)

	// 4. Replace PID 1 process image with the target container command via execve()
	binaryPath, err := exec.LookPath(command)
	if err != nil {
		panic(fmt.Sprintf("lookup command %s: %v", command, err))
	}

	env := []string{"PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin", "TERM=xterm"}
	if err := syscall.Exec(binaryPath, append([]string{command}, args...), env); err != nil {
		panic(fmt.Sprintf("execve failed: %v", err))
	}
}

func pivotRoot(newRoot string) error {
	// Ensure host mounts are private so pivot_root never propagates to host
	if err := syscall.Mount("", "/", "", syscall.MS_PRIVATE|syscall.MS_REC, ""); err != nil {
		return err
	}

	// Bind-mount newRoot onto itself (kernel requirement: newRoot must be a mount point)
	if err := syscall.Mount(newRoot, newRoot, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
		return err
	}

	putOld := filepath.Join(newRoot, ".pivot_old")
	if err := os.MkdirAll(putOld, 0700); err != nil {
		return err
	}

	// Atomically swap root filesystem
	if err := syscall.PivotRoot(newRoot, putOld); err != nil {
		return err
	}
	if err := os.Chdir("/"); err != nil {
		return err
	}

	// Detach and remove the old host root mount so it is completely inaccessible
	if err := syscall.Unmount("/.pivot_old", syscall.MNT_DETACH); err != nil {
		return err
	}
	return os.Remove("/.pivot_old")
}

func setupCgroupV2(cgPath string, pid int, maxMemBytes int64, maxPids int) error {
	if err := os.MkdirAll(cgPath, 0755); err != nil {
		return err
	}
	// Set hard memory limit (bytes)
	if err := os.WriteFile(filepath.Join(cgPath, "memory.max"), []byte(strconv.FormatInt(maxMemBytes, 10)), 0644); err != nil {
		return err
	}
	// Prevent fork bombs via PIDs limit
	if err := os.WriteFile(filepath.Join(cgPath, "pids.max"), []byte(strconv.Itoa(maxPids)), 0644); err != nil {
		return err
	}
	// Move container PID into this cgroup
	return os.WriteFile(filepath.Join(cgPath, "cgroup.procs"), []byte(strconv.Itoa(pid)), 0644)
}
```

# Part II: OCI Standards & The Container Runtime Stack

## Chapter 6: The Execution Chain (`dockerd` $\rightarrow$ `containerd` $\rightarrow$ `shim` $\rightarrow$ `runc`)

Modern Docker is built on standardized **OCI (Open Container Initiative)** components shared across Docker, Kubernetes, and Podman:

```text
+------------+   REST/Unix Sock   +------------+    gRPC/ttrpc     +------------+
| docker CLI | -----------------> |  dockerd   | ----------------> | containerd |
+------------+ (/var/run/docker)  +------------+                   +------------+
                                                                         |
                                                                  (Spawns Shim)
                                                                         v
+---------------+   execve()   +-------------+   clone/pivot_root   +---------------+
| Container App | <----------- |    runc     | <------------------- | containerd-   |
| (PID 1 in NS) |              | (Exits!)    |                      | shim-runc-v2  |
+---------------+              +-------------+                      +---------------+
        ^                                                                   |
        +------------------- Adopted as Child Process (STDOUT/STDERR/Exit) -+
```

### Why `containerd-shim-runc-v2` Exists:

1. **`runc` is ephemeral:** `runc` reads the OCI `config.json`, creates the kernel namespaces and cgroups, forks your application process, and **exits immediately** so it consumes zero ongoing RAM.

2. **Daemonless Survival (`--live-restore`):** `containerd-shim-runc-v2` sits directly above your container's `PID 1` as its subreaper (`PR_SET_CHILD_SUBREAPER`), holding open the container's `STDIN`/`STDOUT`/`STDERR` FIFO pipes and capturing its exit status.

3. Because the shim is completely decoupled from `dockerd` and `containerd`, **you can restart or upgrade `dockerd` and `containerd` on production servers without interrupting running containers!**

## Chapter 7: OCI Runtime Specification (`config.json`) & Lifecycle Hooks

When `containerd` launches a container via `runc`, it generates an **OCI Runtime Bundle** containing `rootfs/` and a deterministic `config.json` defining:

* **`process`:** `args`, `env`, `cwd`, `user` (`uid`, `gid`, `additionalGids`), `capabilities` (`bounding`, `effective`, `inheritable`, `permitted`, `ambient`), `rlimits`, and `noNewPrivileges: true`.

* **`linux.namespaces`:** Exact list of namespaces to create or join (e.g., sharing a `network` namespace path `/var/run/netns/...` when running Kubernetes Pod sidecars!).

* **`linux.resources`:** Exact cgroups v2 CPU, memory, hugepage, and block I/O device rules.

* **`linux.seccomp`:** JSON-compiled BPF syscall allowlist.

* **`hooks`:** Lifecycle callbacks (`createRuntime`, `poststart`, `poststop`) used by CNI plugins (like Calico/Cilium) and NVIDIA GPU Container Toolkit to inject network interfaces or GPU device nodes into the container's namespaces *after* namespaces are created, *before* the user entrypoint executes!

## Chapter 8: OCI Image Specification Internals

An OCI container image is not a single binary—it is a **Merkle DAG (Directed Acyclic Graph) of immutable content-addressable JSON documents and compressed tarballs**, all addressed by their `sha256:<digest>`:

```text
+-----------------------------------------------------------------------+
|  OCI Image Index (Manifest List — Multi-Arch Entrypoint)              |
|  - sha256:aaa... -> linux/amd64 Manifest                              |
|  - sha256:bbb... -> linux/arm64 Manifest                              |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  OCI Image Manifest (for linux/amd64)                                 |
|  - config: sha256:ccc... (Image Config JSON: ENV, CMD, ENTRYPOINT)    |
|  - layers:                                                            |
|      [0] sha256:111... (application/vnd.oci.image.layer.v1.tar+zstd)  |
|      [1] sha256:222... (application/vnd.oci.image.layer.v1.tar+zstd)  |
+-----------------------------------------------------------------------+
```

### `Digest` vs. `DiffID` vs. `ChainID` (Crucial Registry & Storage Internals)

* **Layer `Digest`:** SHA-256 of the **compressed** archive (`tar.gz` or `tar.zst`) stored in the registry. Used for network transfer verification.

* **Layer `DiffID`:** SHA-256 of the **uncompressed** `tar` stream (recorded in the Image Config JSON under `rootfs.diff_ids`). Why? Because two registries might recompress a layer with different `gzip` compression levels (changing the compressed `Digest`), while the uncompressed filesystem content (`DiffID`) remains identical!

* **`ChainID`:** Recursive hash (`ChainID(n) = sha256(ChainID(n-1) + " " + DiffID(n))`) uniquely identifying a stacked snapshot of layers on local disk—allowing `containerd` to deduplicate shared base layers across hundreds of different images safely.

## Chapter 9: BuildKit Internals (LLB DAGs & Multi-Arch Emulation)

Legacy `docker build` executed Dockerfile lines sequentially one by one. Modern Docker uses **BuildKit**, which compiles your Dockerfile into **LLB (Low-Level Builder)**—a binary, content-addressable **Directed Acyclic Graph (DAG)** of build operations:

1. **Parallel Stage Execution:** Independent stages in a multi-stage Dockerfile (`FROM node AS frontend` and `FROM golang AS backend`) execute **simultaneously** across CPU cores, and unused stages are skipped entirely!

2. **Cache Mounts (`--mount=type=cache`):** Mounts a persistent host-managed directory during `RUN` (e.g., `/go/pkg/mod` or `/root/.cache/pip`) that is **never committed into the final image layer**, keeping images tiny while speeding up dependency builds by 10x.

3. **Secret Mounts (`--mount=type=secret,id=npm_token`):** Exposes build-time credentials via an in-memory `tmpfs` file (`/run/secrets/npm_token`) during a single `RUN` step. Even if someone runs `docker history` or inspects every layer tarball, **the secret never exists in any layer or cache metadata**.

4. **Cross-Platform Builds (`linux/arm64` on `amd64`):** Uses Linux **`binfmt_misc`** kernel registration paired with static `qemu-user-static` binaries—intercepting ARM64 ELF binary headers at `execve()` time and translating instructions transparently (or better yet, using native cross-compilation like `GOOS=linux GOARCH=arm64 go build` to avoid QEMU emulation overhead!).

# Part III: Container Networking & Storage Plumbing Internals

## Chapter 10: Container Network Model (`CNM`), `veth` Pairs & `iptables` NAT

When you create a user-defined bridge network (`docker network create app-net`) and run a container with `-p 8080:80`, Docker configures three kernel networking components:

```text
External Client (192.168.1.50)
       |
       v  (DstIP: HostIP:8080)
[ Host eth0 ]
       |
       v  (iptables PREROUTING -> DOCKER chain: DNAT to 172.18.0.2:80)
[ Linux Bridge: br-9a81f2c (172.18.0.1/16) ]
       |
       v  (Kernel L2 switch forwards frame to veth port)
[ Host veth4e91a2 ] <=== Kernel Memory Pipe ===> [ Container eth0 (172.18.0.2/16) ]
```

1. **`veth` Pair:** Created via Netlink (`RTM_NEWLINK`). One end moves into the container's Network Namespace and is renamed `eth0`; the other end stays in the host's root Network Namespace and attaches to the Linux Bridge (`br-<netid>`).

2. **Outbound Internet Access (`MASQUERADE` / SNAT):**

   * Docker inserts an `iptables` rule in the `POSTROUTING` chain:
     `-A POSTROUTING -s 172.18.0.0/16 ! -o br-9a81f2c -j MASQUERADE`

   * When the container sends a packet to `8.8.8.8`, the kernel rewrites `SrcIP` from `172.18.0.2` to the host's `eth0` IP and records the mapping in `nf_conntrack`.

3. **Inbound Port Publishing (`DNAT` + `docker-proxy`):**

   * Docker inserts a `DNAT` rule in `iptables` (`PREROUTING` $\rightarrow$ `DOCKER` chain) rewriting incoming `HostIP:8080` packets to `172.18.0.2:80`.

   * *(Performance Note: By default, Docker also spawns a user-space `docker-proxy` process per published port solely to handle hairpin localhost connections when `br_netfilter` hairpin mode isn't available. Disabling `"userland-proxy": false` in `/etc/docker/daemon.json` eliminates thousands of idle processes and relies purely on kernel `iptables`/`nftables` DNAT.)*

## Chapter 11: Embedded DNS (`127.0.0.11`) & `conntrack` Bottlenecks

### 11.1 How Container Service Discovery Works (`127.0.0.11`)

On user-defined bridge networks, Docker bind-mounts a generated `/etc/resolv.conf` into the container pointing to `nameserver 127.0.0.11`:

* Inside the container's Network Namespace, `dockerd` injects `iptables` NAT rules redirecting `127.0.0.11:53` (UDP/TCP) to a high random port where `dockerd`'s embedded DNS resolver listens.

* If the queried name matches a container name or network alias on that bridge (e.g., `postgres`), `dockerd` answers immediately with `172.18.0.3`. Otherwise, it forwards the query to the host's upstream DNS servers.

### 11.2 High-RPS `conntrack` Saturation on Container Hosts

Every outbound connection from a bridged container creates a `nf_conntrack` entry on the host. Under 50,000+ connections/sec:

* **`nf_conntrack` table overflow** silently drops `SYN` packets across all containers on the host.

* **Solution for High-Throughput Workloads:** Use `--network=host` (eliminates `veth`, bridge, and `MASQUERADE` NAT overhead completely—ideal for ingress proxies, metrics collectors, and high-throughput Kafka/gRPC workers) or tune `net.netfilter.nf_conntrack_max = 1048576` and lower `nf_conntrack_tcp_timeout_established = 600`.

## Chapter 12: Storage Drivers, Mount Propagation & `tmpfs`

### 12.1 Bind Mount Propagation (`rprivate` vs. `rshared` vs. `rslave`)

When bind-mounting host paths (`-v /mnt/storage:/data:rshared`), **Mount Propagation** controls what happens when new sub-mounts (like FUSE filesystems, CSI volumes, or NFS shares) appear *inside* `/mnt/storage` after the container starts:

* **`rprivate` (Docker Default):** Neither the host nor the container sees sub-mounts created by the other. Maximum isolation.

* **`rslave`:** Sub-mounts mounted on the host propagate **into** the container, but mounts created inside the container stay private. (Required when a containerized storage agent reads host-mounted CSI volumes).

* **`rshared`:** Bi-directional propagation—sub-mounts created inside the container become visible on the host (required when running storage plugins or `containerd` inside a container).

# Part IV: Kernel-Level Container Security & Hardening

## Chapter 13: Linux Capabilities (Granular Privilege Splitting)

Traditionally, Unix systems had a binary privilege model: `UID 0` (`root`) could do anything, and non-root users could do almost nothing. Linux splits `root` powers into **41 granular Capabilities** (`man 7 capabilities`):

* Docker grants a restricted subset of 14 capabilities by default (such as `CAP_NET_BIND_SERVICE` to bind ports `< 1024` and `CAP_CHOWN`) while dropping dangerous ones like `CAP_SYS_MODULE` (load kernel modules) and `CAP_SYS_TIME` (change host clock).

* **Never Use `--privileged`:** `--privileged` grants **all 41 capabilities**, disables Seccomp and AppArmor, and mounts the host's `/dev` directory read-write into the container—allowing a trivial 1-line escape (`mount /dev/nvme0n1p1 /mnt`) to gain full host root access!

* **Production Standard:** Always pass `--cap-drop=ALL` and add back only the single specific capability needed (e.g., `--cap-add=NET_BIND_SERVICE`).

## Chapter 14: Seccomp-BPF Syscall Filtering & AppArmor

Even an unprivileged non-root process can exploit a kernel vulnerability if it is allowed to invoke obscure, rarely-audited syscalls (such as `io_uring_setup`, `userfaultfd`, `bpf`, or `keyctl`).

1. **Seccomp-BPF (Secure Computing Mode):**

   * Attaches a **Berkeley Packet Filter (BPF)** program directly to the process's syscall entry hook in the kernel.

   * Docker's default Seccomp profile blocks \~44 high-risk syscalls out of \~350+ Linux syscalls while allowing standard applications to run transparently.

   * In high-security environments, generate a custom **least-privilege Seccomp allowlist** permitting only the exact 40–60 syscalls your Go binary actually invokes.

2. **AppArmor (Mandatory Access Control):**

   * Restricts file path access, mount operations, and raw socket creation even if a process runs as `UID 0` inside the container (e.g., blocking writes to `/proc/sysrq-trigger` or `/sys/fs/cgroup`).

## Chapter 15: Rootless Containers & User Namespace Remapping

In standard Docker, `dockerd` runs as host `root`, and `UID 0` inside a container maps directly to `UID 0` on the host.

1. **`userns-remap` (Daemon-Level User Namespaces):**

   * Configured in `/etc/docker/daemon.json` (`"userns-remap": "default"`).

   * Uses `/etc/subuid` and `/etc/subgid` (e.g., `dockremap:100000:65536`) so `UID 0` inside *every* container maps to unprivileged `UID 100000` on the host. Even if an attacker escapes the container, they hold zero root privileges on the host kernel!

2. **Rootless Docker (`dockerd-rootless.sh`):**

   * Runs the entire `dockerd`, `containerd`, and `runc` stack inside an unprivileged user's User Namespace using `newuidmap` and `slirp4netns` / `pasta` user-space networking—eliminating root daemons on multi-user bastion or CI build hosts completely.

# Part V: Production Failure Modes & Low-Level Debugging Playbook

## Chapter 16: The `PID 1` Signal & Zombie Reaping Problem

Two subtle Linux kernel rules break naive containers in production:

### 16.1 Why `SIGTERM` Is Ignored by `PID 1`

In Linux, **`PID 1` is treated specially by the kernel**: default signal dispositions for `SIGTERM` and `SIGINT` are **ignored** unless the `PID 1` process explicitly registers a signal handler!

* **Shell Form Trap (`ENTRYPOINT /app/server`):** Docker runs `/bin/sh -c "/app/server"`. `/bin/sh` becomes `PID 1`, ignores `SIGTERM` from `docker stop`, and does **not** forward it to `/app/server`. After 10 seconds, Docker sends `SIGKILL`, causing abrupt connection drops and corrupted writes.

* **Fix:** Always use JSON **Exec Form** (`ENTRYPOINT ["/app/server"]`) so your binary is `PID 1` directly, AND register explicit `SIGTERM` handling (`signal.NotifyContext` in Go).

### 16.2 Zombie Process Accumulation (`<defunct>`)

When a child process exits, it remains in the kernel process table in state `Z` (Zombie) until its parent calls `wait4()` to read its exit code. If a process's parent dies, the kernel reparents that orphan to **`PID 1` of the PID Namespace**.

* If your container spawns sub-processes (e.g., `ffmpeg`, `wkhtmltopdf`, or shell scripts) and your app doesn't call `waitpid(-1, ...)` for adopted orphans, zombie processes accumulate until `pids.max` is exhausted and `fork()` fails with `EAGAIN: Resource temporarily unavailable`!

* **Fix:** Run containers with `--init` (which injects `tini` as `PID 1` to reap zombie processes and forward signals cleanly) or implement a `SIGCHLD` reaper in Go.

## Chapter 17: CPU Throttling Tail-Latency Spikes (`nr_throttled` & `GOMAXPROCS`)

### 17.1 Diagnosing Hidden CPU Throttling

A Go microservice has `--cpus="2"` (`200ms` quota per `100ms` period) on a 64-core server. CPU usage dashboards show only **35% utilization**, yet p99 latency spikes from `5ms` to `120ms`!

Inspect the container's live cgroup v2 CPU stats directly on the host:

```bash
cat /sys/fs/cgroup/system.slice/docker-<container-id>.scope/cpu.stat
```

```text
usage_usec 482910420
user_usec 391029100
system_usec 91881320
nr_periods 18420
nr_throttled 9412        <-- Over 50% of periods were throttled!
throttled_usec 412890100 <-- Total time threads spent frozen by the kernel!
```

### 17.2 The `GOMAXPROCS` Container Trap

* By default, Go sets `GOMAXPROCS` equal to the **host machine's total physical cores** (e.g., `64`), completely ignoring cgroup CPU quotas (`--cpus="2"`).

* Go's runtime spawns 64 OS threads (`M`s) and runs parallel GC mark workers across all 64 cores simultaneously—burning the container's entire `200ms` CPU quota in **`3.1ms`** (`200ms / 64`) and getting frozen for the remaining **`96.9ms`** of every `100ms` period!

* **The Production Fix:** Import `go.uber.org/automaxprocs` (or set `GOMAXPROCS=2` explicitly in container env vars) so Go's scheduler matches the cgroup CPU quota, eliminating CFS throttling latency spikes completely!

## Chapter 18: Low-Level Container Debugging Without Shell/Tools (`nsenter`)

Production Distroless images contain no `bash`, `sh`, `ss`, `tcpdump`, or `curl`. When debugging a Distroless container in production, **never bloat your production image with debug tools**—use **`nsenter`** from the host to enter the container's kernel namespaces while executing debugging binaries from the host's own root filesystem!

```bash
# 1. Find the host PID of the running Distroless container
PID=$(docker inspect --format '{{.State.Pid}}' my-distroless-api)

# 2. Enter ONLY the container's Network Namespace (-n) while keeping the host's filesystem & tools!
# You can now run host `ss`, `tcpdump`, `iptables`, `ip route`, or `curl` inside the container's network!
sudo nsenter -t "$PID" -n ss -tin state established
sudo nsenter -t "$PID" -n tcpdump -i eth0 -nn port 8080

# 3. Inspect the container's isolated filesystem directly from the host via /proc/<PID>/root
sudo ls -la /proc/"$PID"/root/app/
```

### Summary Blueprint: Container Internals & Production Checklist

| Layer / Subsystem | Underlying Kernel / OCI Mechanism | Production Standard & Key Safeguard |
| :--- | :--- | :--- |
| **Process & Root Isolation** | `clone()` namespaces + `pivot_root()` + `umount2(MNT_DETACH)` | Always use JSON exec-form `ENTRYPOINT` + `--init` (`tini`) for signal forwarding & zombie reaping. |
| **CPU & Runtime Pacing** | `cgroups v2` `cpu.max` (CFS quota/period) | Match `GOMAXPROCS` (`uber-go/automaxprocs`) to cgroup CPU quota; monitor `cpu.stat` `nr_throttled`. |
| **Memory & OOM Protection** | `cgroups v2` `memory.max` + `PSI` (`memory.pressure`) | Set `GOMEMLIMIT` to ~85% of container `memory.max`; disable swap (`--memory-swap == --memory`). |
| **Filesystem (`OverlayFS`)** | Immutable `lowerdir` layers + `upperdir` Copy-Up + `0/0` whiteouts | Never mutate large files baked into image layers (avoids multi-GB Copy-Up stalls); mount Volumes for writes. |
| **Security & Least Privilege** | User Namespaces, Linux Capabilities, Seccomp-BPF, AppArmor | Non-root `USER`, `--cap-drop=ALL`, `--security-opt=no-new-privileges`, `--read-only` rootfs, zero `--privileged`. |
| **Production Debugging** | `/proc/<pid>/ns/*` + `setns()` syscall | Use `sudo nsenter -t $PID -n` from the host to run `tcpdump`/`ss` against minimal Distroless containers. |