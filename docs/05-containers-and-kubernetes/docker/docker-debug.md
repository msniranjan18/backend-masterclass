# Docker Debugging Field Guide: Homelab and Production

**A runbook for the failures you will actually meet: how to localise them, prove the cause, fix them, and stop them recurring.**

---

## How to use this guide

Each scenario has the same shape: **Symptom** (what you see), **Mechanism** (why it happens, so you can reason about variants), **Diagnose** (commands that confirm or kill the hypothesis), **Fix**, **Prevent**. Read Part 1 once; after that, jump by symptom using the index in Part 2.

**Honesty note.** The commands and behaviours here come from the Docker/containerd/Linux documented behaviour and common operational experience. They were **not executed against a live daemon while writing** (no Docker daemon was available in the authoring environment). Items that changed across releases or that I am not certain of are tagged **(verify)**. Always test destructive commands (`prune`, `rm`, `truncate`) on a non-critical host first.

**Assumed baseline:** Linux host, Docker Engine 25-29 era with Compose v2 (`docker compose`), cgroup v2, systemd. Homelab notes cover Raspberry Pi / mini-PC / NAS style hosts.

---

# Part 1. Method

## 1.1 The layers: where can it be broken?

```
  you / CI / Compose
        |  docker CLI  (REST over /var/run/docker.sock)
        v
  dockerd  ---- networking (bridge, iptables/nftables, embedded DNS 127.0.0.11)
        |  ---- storage    (overlay2 / containerd snapshotter, volumes, bind mounts)
        |  ---- logging    (json-file / local / journald / fluentd ...)
        v  gRPC
  containerd ---- images, snapshots, content store
        |
        v  one per container
  containerd-shim-runc-v2
        |
        v
  runc  ---- clone(CLONE_NEW*), cgroup limits, seccomp, caps, pivot_root, exec
        |
        v
  your process (PID 1 in its own PID namespace)  <---- Linux kernel: namespaces, cgroups, netfilter, overlayfs
```

A failure belongs to exactly one layer first. Ask, in order:

1. **Did the process start?** (`docker ps -a`, `State.Error`) -> runc / image / entrypoint problem.
2. **Did it stay up?** (exit code, `OOMKilled`, restart count) -> app or cgroup limit.
3. **Is it healthy and reachable?** (health status, `ss` inside the netns, iptables) -> network / app binding.
4. **Is the host the problem?** (disk, inodes, memory, conntrack, daemon logs) -> not the container at all.

## 1.2 First five minutes: the universal triage

Run these before forming theories. They are read-only.

```bash
# 1. Is the daemon healthy and what is it configured with?
docker version ; docker info | grep -Ei 'server version|storage driver|cgroup|logging|root dir|live restore|containerd|warning'
systemctl status docker containerd --no-pager | head -30
journalctl -u docker -u containerd --since "30 min ago" --no-pager | tail -100

# 2. What is running, what died, and how?
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}\t{{.Ports}}'
docker events --since 30m --until 0s          # state changes: oom, die, health_status, kill
docker inspect -f '{{.Name}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} err={{.State.Error}} restarts={{.RestartCount}} started={{.State.StartedAt}} finished={{.State.FinishedAt}}' <ctr>

# 3. The host: disk, inodes, memory, load, kernel complaints
df -hT /var/lib/docker / ; df -i /var/lib/docker
free -m ; uptime
dmesg -T | tail -50 | grep -Ei 'oom|killed|segfault|nf_conntrack|i/o error|ext4|xfs'
docker system df

# 4. Per-container resource view
docker stats --no-stream
```

## 1.3 Exit codes decoded

`docker inspect -f '{{.State.ExitCode}}'` and `docker ps -a` show the code. Codes above 128 mean "killed by signal (code - 128)".

| Code | Meaning | Typical cause | Next step |
|---|---|---|---|
| 0 | Normal exit | Process finished; a one-shot used as a service; shell-form `CMD` that ran and returned | Is it supposed to be long-running? |
| 1 | Generic app error | Crash, bad config, missing env/secret | `docker logs` |
| 2 | Shell/usage misuse | Bad flags, wrong arguments | Check `CMD`/`command:` |
| 125 | **Docker daemon** failed to run the container | Bad `docker run` flags, port conflict, name conflict | The error is on the CLI/daemon log, not in container logs |
| 126 | Command found but **not executable** | Missing `+x`, wrong arch binary, noexec mount | `ls -l`, `file` the binary |
| 127 | Command **not found** | Wrong `PATH`, missing binary in slim/distroless image, CRLF in script shebang | `docker run --entrypoint sh`; check `\r` |
| 130 | SIGINT (Ctrl-C) | Interactive stop | Normal |
| 137 | **SIGKILL** (9) | OOM killer, or `docker stop` grace period expired, or manual `kill -9` | Check `OOMKilled` and stop timing |
| 139 | **SIGSEGV** (11) | Native crash, bad library/CPU feature mismatch (e.g. AVX on old CPU, musl/glibc mix) | Core/`dmesg`, image/arch |
| 143 | SIGTERM (15) | Normal `docker stop` where app did not catch SIGTERM and died | Usually fine; if unexpected, who sent it? |

`OOMKilled=true` is set when the cgroup OOM killer targets a process in the container. Be careful: if the kernel kills a **child** and PID 1 survives, `OOMKilled` can be false while the app is broken; confirm with `memory.events` (Scenario 3.1).

## 1.4 The toolbox for containers that have no tools

Most production images are slim or distroless: no `sh`, `curl`, `ss`, `strace`. Do not rebuild the image to debug it. Attach tools from outside.

```bash
# Network namespace of the target, tools from another image (best general-purpose trick)
docker run -it --rm --network container:<target> nicolaka/netshoot
#   inside: ss -tlnp ; ip a ; ip r ; dig ; curl ; tcpdump -ni any port 8080

# Process view + strace of the target's PID 1 without touching its image
docker run -it --rm --pid container:<target> --cap-add SYS_PTRACE --security-opt seccomp=unconfined <image-with-strace> strace -f -p 1

# From the HOST: enter specific namespaces of the container's process
PID=$(docker inspect -f '{{.State.Pid}}' <target>)
sudo nsenter -t $PID -n ss -tlnp            # its network namespace, host's tools
sudo nsenter -t $PID -m -u -i -n -p sh      # all namespaces (needs a shell in the image)
sudo ls /proc/$PID/root/                    # browse its filesystem from the host (no shell needed)
sudo cat /proc/$PID/limits                  # ulimits as the process sees them
sudo cat /proc/$PID/cgroup

# Copy a file in/out even from distroless
docker cp <target>:/etc/app/config.yaml .

# Run the same image with a shell, same config, to reproduce
docker run -it --rm --entrypoint sh <image>
```

`docker debug <ctr>` (attaches a toolbox shell to any container) exists in Docker's newer CLI but is tied to Docker Desktop / subscription features **(verify availability on your install)**; the `--network container:` and `nsenter` patterns above work everywhere.

## 1.5 Daemon-level observability

```bash
# Debug logging without restart (containers keep running): set "debug": true in /etc/docker/daemon.json then
sudo kill -SIGHUP $(pidof dockerd)

# Goroutine dump of a hung dockerd (location is printed in the daemon log)
sudo kill -SIGUSR1 $(pidof dockerd) ; journalctl -u docker -n 20

# Talk to the API directly: bypasses CLI quirks, shows raw JSON
curl --unix-socket /var/run/docker.sock http://localhost/containers/<id>/json | jq .State

# containerd view (below dockerd)
sudo ctr -n moby containers ls ; sudo ctr -n moby tasks ls
```

## 1.6 A debugging discipline that saves hours

```
   Observe  -->  Hypothesise (ONE layer)  -->  Predict ("if X, then command Y shows Z")  -->  Test  --+
      ^                                                                                              |
      +------------------ change ONE variable, record result, revert if no effect <------------------+
```

- Capture evidence **before** restarting anything (`docker inspect`, `docker logs`, `dmesg`, `docker events`). A restart destroys the exit state and the log of the failure.
- Reproduce with the smallest case (`docker run --rm` with the same flags).
- Prefer a **targeted** fix to a reflexive `docker system prune` or reboot.

---

# Part 2. Symptom index

| Symptom | Go to |
|---|---|
| Container exits immediately / restarts forever | 3.1, 3.2, 3.3 |
| Exit 137 / OOMKilled | 3.1 |
| `docker stop` takes 10 s / app doesn't shut down | 3.4 |
| Zombie processes pile up | 3.5 |
| `no space left on device` | 4.1, 4.2, 4.3 |
| Latency spikes, low average CPU | 4.4 |
| `too many open files` / `failed to watch` | 4.5 |
| Cannot reach the internet / DNS fails from container | 5.1, 5.2 |
| `port is already allocated` / `address already in use` | 5.3 |
| Published port unreachable, or reachable when it should NOT be | 5.4, 5.5 |
| Containers can't talk to each other by name | 5.6 |
| Works on LAN, hangs on VPN/overlay (large packets) | 5.7 |
| `Pool overlaps` / `all predefined address pools have been fully subnetted` | 5.8 |
| `permission denied` on bind mount | 6.1 |
| Data disappeared after recreate | 6.2 |
| NFS/SMB mount flaky | 6.3 |
| `exec format error` | 7.1 |
| Pull fails (rate limit, TLS, manifest unknown) | 7.2 |
| Build slow / cache never hits / disk balloons | 7.3 |
| `docker` hangs / daemon won't start / socket denied | 8.1-8.4 |
| Compose ordering, env, orphan problems | 9.x |
| Logs missing, huge, or app blocks on logging | 10.x |
| Security hardening / seccomp / socket exposure | 11.x |
| Homelab: Pi, Pi-hole DNS, GPU, USB, mDNS | 12.x |

---

# Part 3. Container lifecycle

## 3.1 Exit 137: OOMKilled

**Symptom.** Container dies with code 137, restarts, dies again. Often under load or after hours/days (a leak). `docker inspect` shows `OOMKilled: true`, or it doesn't.

**Mechanism.** `--memory` sets cgroup v2 `memory.max`. When the cgroup cannot reclaim enough (anonymous memory, plus page cache it can't shed fast enough), the kernel OOM-kills a process inside it. There is also a **host-wide** OOM (no limit set, or limits overcommitted) where the kernel picks victims by `oom_score`; Docker sets `--oom-score-adj` only if asked. Swap changes the picture: with `memory.swap.max=0` the cgroup dies sooner but swaps nothing.

```
   container cgroup                            host
   memory.max = 512M                           RAM 8G, containers' limits sum to 12G (overcommit)
   +--------------------+                      \_ cgroup OOM  : one container exceeded ITS limit
   | app anon+cache     |  > 512M  --> kill    \_ global OOM  : host ran out; kernel picks highest oom_score
   +--------------------+
```

**Diagnose.**

```bash
docker inspect -f 'oom={{.State.OOMKilled}} exit={{.State.ExitCode}} mem={{.HostConfig.Memory}} swap={{.HostConfig.MemorySwap}}' <ctr>
dmesg -T | grep -Ei 'oom|killed process'          # names the cgroup and shows memory breakdown at kill time
# cgroup v2, systemd driver path:
CID=$(docker inspect -f '{{.Id}}' <ctr>)
cat /sys/fs/cgroup/system.slice/docker-$CID.scope/memory.events     # oom, oom_kill counters (oom_kill>0 even if OOMKilled=false)
cat /sys/fs/cgroup/system.slice/docker-$CID.scope/memory.current /sys/fs/cgroup/system.slice/docker-$CID.scope/memory.stat | head -30
docker stats --no-stream <ctr>                    # note: "usage" may include page cache; compare to working set
```

Distinguish: leak (monotonic growth in `memory.current` / RSS), spike (a batch job, a big request), or limit simply too low for the runtime's defaults.

**Fix.**

- Raise the limit to measured peak plus headroom; or fix the leak (heap profile).
- **Runtime-aware settings** matter more than the limit: Go: `GOMEMLIMIT` at about 90% of the limit so the GC works before the kernel kills; JVM: `-XX:MaxRAMPercentage` (modern JVMs read the cgroup limit; heap is not the whole footprint, leave 25-40% for metaspace/threads/direct buffers); Node: `--max-old-space-size` below the limit.
- If page cache from file-heavy workloads is the issue, the kernel normally reclaims cache before OOM; real cause is usually anonymous memory.
- Set `--memory-reservation` (soft) below `--memory` for fairer sharing.

**Prevent.** Alert on `memory.events` `oom_kill` and on `container_memory_working_set_bytes / limit > 0.85`. Don't leave critical services without limits on a shared host: one leak then OOM-kills whatever the kernel likes, including the daemon.

## 3.2 Restart loop (CrashLoop equivalent)

**Symptom.** `Restarting (1) 3 seconds ago`, status flaps, `RestartCount` climbing.

**Mechanism.** With `restart: unless-stopped|always|on-failure[:N]` the daemon restarts on exit with an **exponential delay** starting around 100 ms, doubling up to about a minute, reset after the container has run successfully for ~10 s. A fast crash therefore looks like frantic restarts early, then a slow cadence.

**Diagnose.**

```bash
docker logs --tail 200 <ctr>                       # last run's output (survives restarts)
docker inspect -f '{{.RestartCount}} {{.State.ExitCode}} {{.State.Error}}' <ctr>
docker events --filter container=<ctr> --since 10m
# Stop the loop to debug and look at the failing command:
docker update --restart=no <ctr> ; docker stop <ctr>
docker run -it --rm --entrypoint sh <image>       # then run the real command by hand
docker compose config                              # the RENDERED config; env interpolation mistakes show here
```

Common causes: missing env var/secret (interpolated to empty), config file mounted as a **directory** (bind mount of a non-existent host path creates a directory), DB not ready yet (Scenario 9.1), wrong user can't write its volume (Scenario 6.1), port in use (5.3), CRLF line endings in an entrypoint script (`env: 'sh\r': No such file` => exit 127).

**Fix.** Address the root cause; add a **healthcheck** and `depends_on: condition: service_healthy` rather than hoping a restart loop eventually wins; use `on-failure:5` for jobs so a bad deploy stops instead of looping forever.

## 3.3 Exit 126/127 and `exec: ... not found` for a file that exists

**Mechanism.** `exec` can fail with "not found" when the **dynamic loader** the binary needs doesn't exist: a glibc binary in an Alpine (musl) image, or a binary built for another architecture. The file is there; its interpreter is not.

```bash
docker run --rm --entrypoint sh <image> -c 'ls -l /app/bin; file /app/bin 2>/dev/null; ldd /app/bin'
# From the host without a shell in the image: readelf -l <extracted-binary> | grep -i interpreter
docker image inspect -f '{{.Os}}/{{.Architecture}}' <image>
```

**Fix.** Build static (Go: `CGO_ENABLED=0`) or match libc to the base image; `chmod +x` before `COPY` or use `COPY --chmod=755`; normalise line endings (`.gitattributes` `*.sh text eol=lf`).

## 3.4 `docker stop` takes 10 seconds; app loses in-flight work

**Mechanism.** `docker stop` sends **SIGTERM to PID 1** and, after the stop timeout (default 10 s), **SIGKILL**. Two ways the app never sees SIGTERM:

1. **Shell-form** `CMD ./app` runs `/bin/sh -c ./app`; `sh` is PID 1 and does not forward signals.
2. Your process is PID 1 but has no SIGTERM handler. PID 1 in a PID namespace gets **no default signal actions**: an unhandled SIGTERM is ignored, unlike for ordinary processes.

```
   docker stop --> SIGTERM --> PID 1 (sh)  --X-->  app          (never forwarded)  -->  10 s  -->  SIGKILL (exit 137)
   docker stop --> SIGTERM --> PID 1 (app, no handler)           (ignored by kernel for PID 1)  -->  SIGKILL
```

**Diagnose.** Time `docker stop`; exit code 137 after a stop (not an OOM) means the grace period expired. `docker top <ctr>` shows what PID 1 really is.

**Fix.** Exec form (`CMD ["./app"]`), or `exec ./app` at the end of an entrypoint script; install a handler and drain; `docker run --init` / `init: true` in Compose to put tini at PID 1; set `stop_grace_period` / `--stop-timeout` to your real drain time; `STOPSIGNAL` if the app expects another signal (nginx graceful = SIGQUIT).

## 3.5 Zombie processes

**Mechanism.** An orphaned child is reparented to PID 1. If PID 1 never calls `wait()`, finished children stay as `Z` entries forever, eventually exhausting the PID limit.

```bash
docker exec <ctr> ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
docker inspect -f '{{.HostConfig.PidsLimit}}' <ctr> ; docker stats --no-stream --format '{{.Name}} pids={{.PIDs}}'
```

**Fix.** `--init` (tini) or a PID 1 that reaps; set `--pids-limit` so a fork leak is contained to the container instead of the host.

---

# Part 4. Resources and the host

## 4.1 Disk full: `/var/lib/docker`

**Symptom.** `no space left on device` on pull/build/write, containers unable to start, daemon errors, database corruption risk.

**Mechanism.** Space is consumed by four distinct things; deleting the wrong one is the classic outage-maker.

```
 /var/lib/docker/
   overlay2/        image layers + each container's writable layer      (docker system df: Images, Containers)
   volumes/         named volumes (YOUR DATA)                           (docker system df: Local Volumes)
   containers/<id>/<id>-json.log   unbounded logs by default           (NOT shown by docker system df)
   buildkit/        build cache                                         (docker system df: Build Cache)
 Newer installs may use the containerd image store:  /var/lib/containerd/  (check `docker info`)  (verify default on your version)
```

**Diagnose.**

```bash
docker system df -v | head -60
sudo du -xh --max-depth=1 /var/lib/docker | sort -h | tail
sudo du -sh /var/lib/docker/containers/*/*-json.log | sort -h | tail      # the log hog
docker ps -a --size --format 'table {{.Names}}\t{{.Size}}'                  # big writable layers (app writing into the container FS)
docker info | grep -E 'Docker Root Dir|Storage Driver'
```

**Fix (safest first).**

```bash
# 1. Runaway log: truncate in place (the daemon keeps the fd open, don't rm it)
sudo truncate -s 0 /var/lib/docker/containers/<id>/<id>-json.log
# 2. Build cache and dangling images
docker builder prune --filter until=168h
docker image prune                    # dangling only
# 3. Unused images older than a week (not used by any container)
docker image prune -a --filter until=168h
# 4. Stopped containers
docker container prune --filter until=24h
```

**Never** `rm -rf /var/lib/docker/overlay2/*` by hand (breaks layer metadata) and be very careful with `docker system prune -a --volumes`: it deletes **volumes not attached to a running container**, including your stopped database's data. Without `--volumes`, volumes are safe.

**Prevent.** Log rotation (4.2), scheduled `builder prune`, put `data-root` on its own filesystem so a full Docker disk cannot take down `/`, alert at 80%.

## 4.2 Unbounded container logs

**Mechanism.** The default `json-file` driver does **not rotate** unless configured. The `local` driver rotates by default (small defaults) and is more compact.

```json
// /etc/docker/daemon.json  (applies to NEW containers; recreate existing ones)
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" }
}
```

Per service in Compose: `logging: { driver: local, options: { max-size: "20m", max-file: "5" } }`. Restart the daemon (`systemctl restart docker`; with `live-restore` containers survive) and **recreate** containers: `docker inspect -f '{{.HostConfig.LogConfig}}' <ctr>` shows what an existing one uses.

## 4.3 Inode exhaustion (disk "full" at 40%)

```bash
df -i /var/lib/docker            # IUse% 100% = out of inodes, free space irrelevant
sudo find /var/lib/docker/overlay2 -xdev -type f | wc -l
```

Causes: millions of tiny files (node_modules layers, mail spools, caches written into the container FS). Fix: prune images/containers, move the hot directory to a volume on a filesystem with enough inodes (XFS allocates dynamically, ext4 fixes the count at mkfs), clean the app's cache.

## 4.4 CPU throttling: slow with low CPU

**Mechanism.** `--cpus=1` => `cpu.max = 100000 100000`: **100 ms period, 100 ms quota**. A multi-threaded process with 8 busy threads exhausts the quota in ~12 ms then is frozen for the remaining ~88 ms. Averages hide it.

```bash
CID=$(docker inspect -f '{{.Id}}' <ctr>)
cat /sys/fs/cgroup/system.slice/docker-$CID.scope/cpu.stat
#   nr_periods N   nr_throttled T   throttled_usec U      -> T/N is the throttled fraction of periods
watch -n1 "grep -E 'nr_throttled|throttled_usec' /sys/fs/cgroup/system.slice/docker-$CID.scope/cpu.stat"
```

**Fix.** Raise `--cpus` or drop the hard limit and use `--cpu-shares` (relative weight under contention); set runtime parallelism to the limit (`GOMAXPROCS`: newer Go versions derive it from the cgroup limit, older need `automaxprocs` **(verify the version)**; JVM container support is automatic; Node: worker count). Watch `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` > ~5-10% on latency-critical services.

## 4.5 `too many open files` and inotify limits

Two different limits with similar messages:

1. **File descriptors per process** (`RLIMIT_NOFILE`): `cat /proc/<pid>/limits | grep 'open files'`. Fix: `--ulimit nofile=65536:65536` or `ulimits:` in Compose. Historical gotcha: some containerd/Docker versions started containers with an effectively unlimited default (~1 billion), which made certain programs very slow or memory hungry at startup (they iterate or size tables by the limit); if you see that, set an explicit `nofile` **(verify against your versions)**.
2. **inotify** (`fs.inotify.max_user_instances` default 128, `max_user_watches`): hits media stacks (Plex/Jellyfin/*arr, Syncthing, IDE watchers) with many containers per user. Symptom: `Too many open files` or `ENOSPC: System limit for number of file watchers reached` (note: it says "no space" but it is not disk).

```bash
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches
echo 'fs.inotify.max_user_instances=1024' | sudo tee /etc/sysctl.d/60-inotify.conf
echo 'fs.inotify.max_user_watches=524288' | sudo tee -a /etc/sysctl.d/60-inotify.conf ; sudo sysctl --system
```

## 4.6 PID limit and fork bombs

```bash
docker stats --no-stream --format '{{.Name}} {{.PIDs}}'
docker run --pids-limit 512 ...      # Compose: pids_limit: 512
```

An app leaking threads/processes without a limit can exhaust the host's `pid_max` and make **everything** fail to fork. A per-container limit is cheap insurance.

---

# Part 5. Networking

## 5.0 The mental model

```
  container eth0 (172.18.0.2) ---veth pair--- br-<id> (172.18.0.1 on host)  --- host routing --- NAT (MASQUERADE) --- uplink
        |                                              |
        | resolv.conf -> 127.0.0.11 (embedded DNS)     +-- iptables/nft: DOCKER (DNAT for published ports), DOCKER-USER (YOUR rules),
        |   user-defined bridges only: name -> IP         DOCKER-ISOLATION-STAGE-*, FORWARD, POSTROUTING MASQUERADE
  Published port  -p 8080:80  =  DNAT host:8080 -> 172.18.0.2:80  (+ a docker-proxy for loopback/hairpin cases)
```

Rules to keep in your head: default `bridge` (docker0) has **no name resolution**; user-defined bridges do. Published ports are implemented in **netfilter**, which is why host firewalls behave surprisingly (5.5). `ip_forward` must be 1.

## 5.1 Container cannot reach the internet

```bash
docker run --rm busybox ping -c2 1.1.1.1            # IP works?  yes => DNS problem (5.2) ; no => routing/NAT/firewall
sysctl net.ipv4.ip_forward                            # must be 1
sudo iptables -t nat -S POSTROUTING | grep -i masq    # MASQUERADE for the bridge subnet present?
sudo iptables -S FORWARD | head ; sudo iptables -S DOCKER-USER
docker network inspect bridge | jq '.[0].IPAM'
ip -br a ; ip r                                       # overlapping subnet with LAN/VPN (5.8) routes traffic the wrong way
update-alternatives --display iptables 2>/dev/null    # legacy vs nft backends mixed?
```

Typical causes: `ip_forward=0` (hardening scripts), firewalld/ufw/nftables flushed Docker's rules (restart Docker to re-create them), **iptables-legacy vs iptables-nft mismatch** (Docker writes one set, the firewall tool reads the other), a docker subnet that overlaps a corporate/VPN range, `"iptables": false` in daemon.json (then you own NAT). Fix by restoring forwarding/NAT, aligning the iptables backend, or moving Docker's subnet (5.8). Docker's native nftables backend is arriving in recent versions **(verify status and flags on your release)**.

## 5.2 DNS failures inside containers

**Mechanism.** Container `resolv.conf` is generated: on user-defined networks it points at the embedded DNS `127.0.0.11`, which forwards to the host's resolvers. If the host uses a **loopback stub** (systemd-resolved `127.0.0.53`), Docker substitutes the real upstream list from `/run/systemd/resolve/resolv.conf`, because a container's loopback is not the host's.

```bash
docker run --rm busybox cat /etc/resolv.conf
docker run --rm busybox nslookup example.com ; docker run --rm busybox nslookup example.com 1.1.1.1   # system DNS vs direct
docker exec <ctr> getent hosts <other-service>          # name resolution as the app sees it (musl/glibc differ)
cat /etc/resolv.conf ; resolvectl status | head -30     # what the HOST uses
```

Causes and fixes:

| Cause | Fix |
|---|---|
| Host DNS is a LAN resolver (Pi-hole, AdGuard) **running as a container on this same host** and not yet up at boot | Set daemon `"dns": ["1.1.1.1","9.9.9.9"]` as fallback; start order; do not depend on the thing you are bringing up |
| DNS server on `127.0.0.1` only | Bind it to the LAN IP, or pass `--dns <LAN-IP>` |
| VPN pushes DNS that containers cannot reach | `--dns` explicitly; check MTU (5.7) |
| UDP/53 blocked or conntrack race => random 5 s delays | Retry-friendly resolver settings, NodeLocal-style caching, `options single-request-reopen` (glibc) |
| Alpine/musl behaviour differences with search domains | Use FQDNs; test with `getent hosts` |
| Name lookup between containers on default `bridge` | Use a user-defined network (5.6) |

## 5.3 `port is already allocated` / `address already in use`

```bash
sudo ss -ltnp 'sport = :8080'              # who owns the port on the host
docker ps --format '{{.Names}} {{.Ports}}' | grep 8080
docker compose ps -a                        # a leftover/orphan project holding the port
```

Fix: stop the owner, pick another host port, or bind to a specific IP (`127.0.0.1:8080:80`). **Orphan** containers from a renamed Compose project or old stack are the usual hidden owner. A port that is "free" in `ss` but still refused can be a stale `docker-proxy`, restart the daemon.

## 5.4 Published port unreachable

Work from inside out, one hop at a time:

```bash
docker exec <ctr> ss -tlnp                         # (or: nsenter -t $PID -n ss -tlnp) is the app listening?
#   listening on 127.0.0.1:80 inside the container  => NOT reachable via the published port. Must bind 0.0.0.0 / ::
curl -v http://<container-ip>:<port>/              # from the host, bypassing the publish
curl -v http://127.0.0.1:<hostport>/               # through the publish, from the host
curl -v http://<host-lan-ip>:<hostport>/           # from another machine => firewall / cloud security group
sudo iptables -t nat -S DOCKER | grep <hostport>   # DNAT rule exists?
docker port <ctr>
```

The single most common cause: **the app binds `127.0.0.1` inside the container**. Dev servers (Vite, Flask `--host`, Jupyter) default to loopback; set `0.0.0.0`.

## 5.5 Docker bypasses your firewall (and what to do about it)

**Mechanism.** `-p 8080:80` inserts DNAT in `nat PREROUTING` and accepts in the `FORWARD` path via Docker's chains. Traffic to a published port is **forwarded, not delivered to the host's INPUT chain**, so `ufw deny 8080` (INPUT-based) does nothing. Result: your "firewalled" database is reachable from the LAN or internet.

```bash
sudo ss -ltnp | grep docker-proxy ; docker ps --format '{{.Names}} {{.Ports}}'      # 0.0.0.0:5432->5432 = exposed on all interfaces
nmap -p 5432 <host-ip>                                                              # test from ANOTHER machine
```

**Fix, in order of preference:**

1. **Don't publish** what only other containers need; put them on a shared user-defined network.
2. **Publish to loopback or a specific interface**: `127.0.0.1:5432:5432`, then front it with a reverse proxy/SSH tunnel.
3. Enforce policy in the **`DOCKER-USER`** chain (evaluated before Docker's own rules, preserved across restarts), matching the *original* destination port with conntrack:
   `iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 5432 --ctdir ORIGINAL -j DROP`
4. Recent Docker releases tightened this: direct access to *unpublished* container ports from other hosts is blocked by default, and bind-address behaviour was refined **(verify per version; it changed around 28.x)**. Don't rely on it for published ports.

## 5.6 Container name resolution fails

On the default `bridge` network there is no DNS by name (only legacy `--link`). On a user-defined network (including every Compose project network), containers resolve each other by **service name and container name**, plus `networks.<n>.aliases`.

```bash
docker network ls ; docker network inspect <net> | jq '.[0].Containers | keys'
docker exec <a> getent hosts <b>
```

Gotchas: two Compose projects have **separate networks** (join an external one: `networks: { shared: { external: true } }`); a container in `network_mode: host` is not on any bridge, so no names; `network_mode: service:x` shares x's stack; and `localhost` inside a container is the container, not the host: use the service name, or `host.docker.internal` (Docker Desktop built in; on Linux add `extra_hosts: ["host.docker.internal:host-gateway"]`).

## 5.7 MTU black holes: small requests work, big ones hang

**Mechanism.** The path MTU (VPN, WireGuard/Tailscale ~1280-1420, PPPoE 1492, cloud overlays) is smaller than the bridge's 1500. Small packets pass; TLS handshakes and large responses vanish when ICMP "fragmentation needed" is blocked. Classic: `curl` hangs after `Connected`, `git clone`/`apt` stalls.

```bash
ip link show docker0 | grep mtu ; ip link show <uplink-or-wg0> | grep mtu
docker run --rm busybox ping -c3 -M do -s 1372 <host>        # increase -s until it fails: path MTU = size + 28
```

**Fix.** Set the daemon default `{"mtu": 1400}` or per network `--opt com.docker.network.driver.mtu=1400` (Compose: `driver_opts: { com.docker.network.driver.mtu: "1400" }`), and/or MSS clamp on the host: `iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`.

## 5.8 Address-pool exhaustion and subnet overlap

**Symptom.** `Pool overlaps with other one on this address space` or `all predefined address pools have been fully subnetted`; containers cannot reach a corporate/VPN/home range.

**Mechanism.** Each new network takes the next free /16 from the default pools (172.17-31.x, then 192.168.x /20 slices): about 30 networks, then you are out. And any of them can **overlap a real route** (home LAN 192.168.x, VPN 172.16.x), so replies route into the bridge instead.

```bash
docker network ls -q | xargs docker network inspect -f '{{.Name}} {{range .IPAM.Config}}{{.Subnet}}{{end}}'
ip r
```

```json
// /etc/docker/daemon.json : carve smaller networks from a range that does not collide with anything you use
{ "default-address-pools": [ { "base": "10.200.0.0/16", "size": 24 } ] }
```

Apply with a daemon restart; existing networks keep their subnets (recreate them: `docker compose down && up`). Remove unused networks: `docker network prune`.

## 5.9 conntrack table full / NAT oddities

```bash
dmesg -T | grep conntrack                          # "nf_conntrack: table full, dropping packet"
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

Busy proxies/DNS/UDP workloads on one host can fill the table: raise `nf_conntrack_max` (memory-bound), shorten UDP timeouts, or use `network_mode: host` for the hot service. Related: `--userland-proxy` and hairpin NAT (container reaching itself via the host's published port) can be fixed by using the service name instead.

## 5.10 IPv6

Off by default on the default bridge. Enable via daemon `{"ipv6": true, "fixed-cidr-v6": "fd00:d0c::/64"}` (newer versions simplify this per network; **verify**). If hosts have broken IPv6 routing, apps preferring AAAA records hang before falling back: test with `curl -4` vs `-6`, and fix upstream or disable IPv6 in the container with `--sysctl net.ipv6.conf.all.disable_ipv6=1`.

---

# Part 6. Storage and volumes

## 6.1 `permission denied` on a bind mount or volume

**Mechanism.** Linux checks **numeric UID/GID**, not names. A container running as UID 1000 (or a non-root image user) writing to a host directory owned by root (or by another UID) is denied. In rootless Docker or with `userns-remap`, container UID 0 maps to a high host UID, so host-owned files look "foreign". On SELinux hosts a correct UID is still denied by the **label**.

```bash
docker exec <ctr> id                                  # who am I (numeric)
docker exec <ctr> ls -ldn /data                       # numeric owner of the mount as seen inside
ls -ldn /host/path ; stat -c '%u:%g %a %C' /host/path # %C = SELinux context
docker inspect -f '{{.Config.User}} {{json .Mounts}}' <ctr> | jq .
sudo ausearch -m avc -ts recent 2>/dev/null | tail    # SELinux denials (RHEL/Fedora/Rocky)
```

**Fix.**

- Make ownership match: `chown -R 1000:1000 /host/path`, or run the container with `user: "1000:1000"` (Compose) / `--user`. For images that drop privileges themselves, use the PUID/PGID environment convention (linuxserver.io-style images).
- Prefer a **named volume**: Docker initialises it with the image's directory ownership on first use.
- SELinux: append `:z` (shared) or `:Z` (private) to the bind mount; never disable SELinux as the fix.
- A bind mount of a **missing** host path creates a root-owned *directory* there (including where you meant a file). Use `--mount type=bind,...` which errors instead of silently creating.
- `noexec`/`nosuid` host mount options also surface as permission errors on binaries.

## 6.2 Data disappeared after recreating the container

**Mechanism.** The container filesystem is a disposable writable layer. Data survives only in volumes/bind mounts. Common ways to lose it:

- The app writes to a path **not** mounted (config says `/var/lib/app`, volume mounted at `/data`).
- Anonymous volumes (from `VOLUME` in the Dockerfile) get a random name per container; recreate => a *new* anonymous volume, old data orphaned but still on disk (`docker volume ls -f dangling=true`).
- Compose **project name changes** (directory renamed) change volume names (`<project>_<volume>`): a fresh empty volume is created while the old one sits unused.
- `docker compose down -v` or `docker system prune --volumes` deleted it.

```bash
docker volume ls ; docker volume inspect <v> | jq '.[0] | {Name,Mountpoint,Labels}'
docker inspect -f '{{json .Mounts}}' <ctr> | jq .
sudo ls -la $(docker volume inspect -f '{{.Mountpoint}}' <v>)       # old data may still be there
```

**Fix/Prevent.** Name volumes explicitly (`name:` in Compose, `external: true` for precious ones), pin `COMPOSE_PROJECT_NAME`/`name:` at top of the file, keep **backups** (stop or snapshot the DB, then `docker run --rm -v vol:/d -v $PWD:/b busybox tar czf /b/vol.tgz -C /d .`), and never run `prune --volumes` on a host with data you care about.

## 6.3 NFS/SMB volumes: hangs, stale handles, locking

**Symptom.** `docker ps`/`exec` hang; containers stuck in `D` state; `Stale file handle`; SQLite/database corruption on a network share.

**Mechanism.** A hard NFS mount whose server disappears blocks any process touching it **uninterruptibly**, and anything that lists mounts or stats them can block too. SQLite and most databases need POSIX locking and fsync semantics that NFS/SMB do not reliably give.

```bash
mount | grep -E 'nfs|cifs' ; dmesg -T | grep -Ei 'nfs|cifs|not responding'
ps -eo pid,stat,wchan:30,cmd | awk '$2 ~ /D/'          # uninterruptible waiters
```

**Fix.** Mount with sane options (`soft,timeo=,retrans=` trade-offs, or `hard` with `nofail` and systemd `x-systemd.automount`, `_netdev`), start containers only after the mount (systemd `RequiresMountsFor=`), keep **database files on local disk** and put only bulk media on the share, back up with the DB's own tooling. Use `--mount type=volume` with the `local` driver NFS options rather than ad-hoc host mounts when you want Docker to own the lifecycle.

## 6.4 overlay2 and filesystem prerequisites

```bash
docker info | grep -E 'Storage Driver|Backing Filesystem|Supports d_type|Using metacopy|userxattr'
```

overlay2 needs a backing filesystem with `d_type` (ext4, XFS with `ftype=1`). XFS with `pquota` is required to enforce `--storage-opt size=`. Running Docker's data-root on NFS/ZFS-without-care/exFAT is unsupported or slow. ZFS users: use the zfs storage driver or a ZVOL formatted ext4/XFS, not overlay2 directly on ZFS in older setups **(verify with your OpenZFS version)**.

---

# Part 7. Images, registries, builds

## 7.1 `exec format error` / platform mismatch

**Mechanism.** The image's architecture (amd64 vs arm64 vs armv7) differs from the host CPU. Typical: an image built on an Apple-silicon laptop (arm64) deployed to an amd64 server, or an amd64-only image pulled onto a Raspberry Pi.

```bash
docker image inspect -f '{{.Os}}/{{.Architecture}}/{{.Variant}}' <image>
uname -m
docker buildx imagetools inspect <image>                    # which platforms the manifest actually offers
docker run --rm --platform linux/amd64 <image>              # force; slow under emulation, and warns on mismatch
```

**Fix.** Build multi-arch: `docker buildx build --platform linux/amd64,linux/arm64 -t repo/app:tag --push .`; in CI avoid building for one arch and tagging `latest`. For emulation, install binfmt handlers (`docker run --privileged --rm tonistiigi/binfmt --install all`). Pin `FROM --platform=$BUILDPLATFORM` + cross-compile for fast builds.

## 7.2 Pull failures

| Error | Meaning | Action |
|---|---|---|
| `toomanyrequests` / rate limit | Registry throttles anonymous/free pulls per IP/account; limits change over time, check the current policy | `docker login`; use a pull-through cache/mirror (`registry-mirrors`); mirror base images into your own registry |
| `x509: certificate signed by unknown authority` | Private CA / TLS-intercepting proxy not trusted by the **daemon** | Put CA in `/etc/docker/certs.d/<registry>/ca.crt`, or install system CA and restart docker. Don't use `insecure-registries` in prod |
| `manifest unknown` / `not found` | Tag doesn't exist, or no manifest for your platform | `docker buildx imagetools inspect`; check tag/arch |
| `no matching manifest for linux/arm64` | Image not published for your arch | Find an arm build or build yourself |
| `unauthorized` / `denied` | Wrong/expired credentials; private repo | `docker login`, check `~/.docker/config.json` credsStore, token scope, CI secret |
| `EOF` / `connection reset` mid-pull | Proxy, MTU (5.7), flaky network, disk full | Retry; check `dmesg`, MTU, free space; daemon proxy config under `/etc/systemd/system/docker.service.d/` |
| `i/o timeout` to registry | DNS or egress firewall | 5.2; test `curl -v https://registry-1.docker.io/v2/` from the **host** |

The daemon does not read your shell's `HTTP_PROXY`; configure it with a systemd drop-in (`Environment="HTTP_PROXY=..." "NO_PROXY=..."`) then `systemctl daemon-reload && systemctl restart docker`.

## 7.3 Builds: slow, cache misses, huge images

```bash
docker build --progress=plain --no-cache . 2>&1 | tail -50      # see which step is slow
docker history --no-trunc <image> | head -30                     # which layer is big
docker builder du                                                # BuildKit cache usage
docker buildx build --cache-to type=registry,ref=repo/cache --cache-from type=registry,ref=repo/cache .   # CI cache
```

Rules that fix most of it:

1. **Order for cache**: copy dependency manifests (`go.mod go.sum`, `package*.json`, `requirements.txt`) and install **before** copying source.
2. `.dockerignore` (`.git`, `node_modules`, build outputs): shrinks context, stops accidental cache busts.
3. **Multi-stage** builds: compile in a fat stage, copy only the artifact to a slim/distroless stage.
4. BuildKit cache mounts: `RUN --mount=type=cache,target=/root/.cache/go-build go build ./...`.
5. Combine `apt-get update && apt-get install --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in **one** layer; deleting files in a later layer does not shrink earlier ones.
6. **Secrets never in `ENV`/`ARG`/`COPY`**: they persist in layers and `docker history`. Use `RUN --mount=type=secret,id=tok ...`.
7. Pin base image by digest in production for reproducibility; rebuild on a schedule for patches.

## 7.4 Image hygiene

`latest` in production makes rollbacks and incident forensics guesswork: tag immutably (git SHA), keep the digest in your deploy record (`docker inspect -f '{{index .RepoDigests 0}}' <ctr-image>`). Scan (`docker scout`, Trivy, Grype). Run as a non-root `USER` with a numeric UID.

---

# Part 8. The daemon itself

## 8.1 `docker` commands hang

```bash
timeout 5 docker info ; echo $?                                   # is the daemon responsive at all?
systemctl status docker --no-pager ; journalctl -u docker -n 100 --no-pager
sudo kill -SIGUSR1 $(pidof dockerd)                               # goroutine dump to find what is stuck (path in log)
ps -eo pid,stat,wchan:30,cmd | awk '$2 ~ /D/' | head              # D-state: blocked on storage/NFS
iostat -x 1 3 2>/dev/null ; dmesg -T | tail -30                   # disk saturation / I/O errors
```

Usual causes: a **hung runtime call for one container** (stuck `exec`, unmountable overlay, dead NFS mount) blocking a lock; the disk is saturated or failing; the daemon is out of fds/memory. Capture the goroutine dump, then restart. With `"live-restore": true` a daemon restart does **not** kill running containers.

## 8.2 Daemon won't start

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json     # syntax / unknown keys (supported in recent versions)
python3 -m json.tool /etc/docker/daemon.json
journalctl -xeu docker --no-pager | tail -50
```

Frequent causes: **invalid JSON**, a key set both in `daemon.json` and as a CLI flag in the systemd unit (`the following directives are specified both as a flag and in the configuration file`), `data-root` on a missing/unmounted path, unsupported storage driver on this filesystem, a stale `/var/run/docker.pid`, port 2375/2376 collision, corrupted `/var/lib/docker` after a full disk. After a disk-full crash, free space first, then restart; look for `containerd` metadata errors.

## 8.3 `permission denied` on `/var/run/docker.sock`

The socket is `root:docker 0660`. Add the user to the `docker` group (`sudo usermod -aG docker $USER`, then **re-login**), or use rootless Docker/`sudo`. Remember: **docker group = root on the host** (anyone who can talk to the socket can mount `/` into a container). Don't add service accounts or expose the socket casually.

## 8.4 containerd / shim problems

```bash
systemctl status containerd --no-pager ; journalctl -u containerd -n 100 --no-pager
ps -ef | grep containerd-shim | wc -l                               # shims vs `docker ps -q | wc -l` : a large excess = leaked shims
sudo ctr -n moby tasks ls                                          # tasks containerd thinks exist
```

Symptoms: `failed to create shim task`, `OCI runtime create failed`, containers stuck `Removal In Progress`/`Dead`. Look at the runc message (the real reason is usually there: seccomp, cgroup, mount, read-only rootfs). Orphaned shims after a crash can be cleaned by killing the shim PID after confirming no live task; if a container is stuck Dead, `docker rm -f` then restart the daemon.

## 8.5 A trustworthy `daemon.json` baseline (production)

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" },
  "live-restore": true,
  "default-address-pools": [ { "base": "10.200.0.0/16", "size": 24 } ],
  "dns": ["1.1.1.1", "9.9.9.9"],
  "default-ulimits": { "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 } },
  "no-new-privileges": true,
  "userland-proxy": false,
  "metrics-addr": "127.0.0.1:9323"
}
```

`live-restore` is incompatible with Swarm mode. `no-new-privileges` as a default can break images that rely on setuid binaries (some `sudo`-using entrypoints). `metrics-addr` exposes Prometheus metrics (engine-level; per-container metrics need cAdvisor). Test each key on a staging host; some are version-dependent **(verify)**.

---

# Part 9. Docker Compose

## 9.1 `depends_on` does not wait for readiness

`depends_on` (short form) only orders **container start**, not "database accepting connections". Use health-based ordering:

```yaml
services:
  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 20s
  app:
    image: myapp:1.4.2
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped
```

Also make the app retry its DB connection with backoff: ordering at startup doesn't cover the DB restarting later. Health state: `docker inspect -f '{{json .State.Health}}' <ctr> | jq` (shows last probe outputs). A healthcheck that needs `curl` fails with exit 127 in images that lack it.

## 9.2 Variables: "it works on my machine"

Precedence (highest first): values set in the **shell environment**, then `--env-file`, then the project `.env` (used for **interpolation** in the YAML), while `env_file:` / `environment:` set variables **inside** the container (a different mechanism!).

```bash
docker compose config                    # fully rendered YAML after interpolation, the source of truth
docker compose config --environment 2>/dev/null | head   # variables compose used (newer CLIs) (verify)
docker compose exec <svc> env | sort
```

`$` in values must be written `$$`. Unset variables silently become empty strings (warning only), so a missing password can start a database with none. Use `${VAR:?error message}` to fail fast.

## 9.3 Orphans, stale networks, "name already in use"

```bash
docker compose ls ; docker compose ps -a
docker compose down --remove-orphans
docker ps -a --filter label=com.docker.compose.project=<name>
docker network ls | grep <project>
```

`Conflict. The container name "/x" is already in use`: a hard-coded `container_name:` collides with another project. Avoid `container_name`, let Compose name them. Renaming the project directory orphans the old stack: `docker compose -p oldname down` first.

## 9.4 Update workflow that doesn't surprise you

```bash
docker compose pull && docker compose up -d       # recreates only changed services
docker compose up -d --force-recreate <svc>       # config unchanged but you need a fresh container
docker compose logs -f --since 5m <svc>
docker image prune -f                             # old image layers after update
```

Auto-updaters (Watchtower and similar) are convenient in a homelab and a liability in production: unreviewed `latest` pulls will eventually break something at 3 a.m. Pin tags, update deliberately, keep the previous digest for rollback.

---

# Part 10. Logging

## 10.1 `docker logs` empty or missing history

`docker logs` reads from the log driver's local store. Drivers that ship logs remotely historically broke `docker logs` (modern Docker keeps a local "dual logging" cache for them); `journald` needs `journalctl CONTAINER_NAME=<n>`. Logs are lost when the container is **removed**. If the app logs to a **file** inside the container instead of stdout/stderr, `docker logs` is empty: symlink to `/dev/stdout`, or configure it to write to stdout. Time-bound views: `docker logs --since 10m --timestamps <ctr>`.

## 10.2 The app hangs because logging blocks

**Mechanism.** The default log delivery mode is **blocking**: if the driver (fluentd, syslog, gelf over TCP) is slow or down, the container's `write()` to stdout blocks and the **application stalls**, seemingly randomly.

```yaml
logging:
  driver: fluentd
  options:
    mode: non-blocking
    max-buffer-size: 4m       # drops messages when the ring buffer fills rather than blocking the app
    fluentd-async: "true"
```

Trade-off: non-blocking can drop logs; blocking can drop your service. For production, usually choose to protect the service and alert on drops. Sanity-check by `strace -p <pid>` showing `write(1, ...)` stuck.

---

# Part 11. Security and hardening failures

| Finding | Why it matters | Fix |
|---|---|---|
| `-v /var/run/docker.sock:/var/run/docker.sock` in an app/CI container | Equivalent to root on the host | Don't. Use a socket proxy with an allow-list of API calls, rootless Docker, or a build service (BuildKit remote) |
| `privileged: true`, `--cap-add SYS_ADMIN`, `network_mode: host` "to make it work" | Defeats isolation | Find the **specific** capability/device needed (`--cap-add NET_ADMIN`, `--device`); drop the rest |
| Running as root, writable root FS | Container escape/persistence is easier | `user: "10001"`, `read_only: true` + `tmpfs: [/tmp]`, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]` |
| Docker API on `tcp://0.0.0.0:2375` | Unauthenticated remote root; actively scanned | Never unauthenticated. Use SSH (`DOCKER_HOST=ssh://`) or mTLS (2376) |
| Secrets in `environment:` | Visible in `docker inspect`, `/proc/<pid>/environ`, child processes | Compose `secrets:` / files, or a secrets manager |
| `seccomp` blocking a needed syscall | App fails with `EPERM`/`Operation not permitted` | Confirm with `--security-opt seccomp=unconfined` **as an experiment only**, find the syscall (`strace`, audit log), then add a narrow custom profile; never ship `unconfined` |
| `ptrace`, `perf`, `iptables` inside container fail | Missing capabilities by design | Add the minimum cap only on a debug container |

Hardened service template:

```yaml
services:
  app:
    image: registry.example.com/app@sha256:<digest>
    user: "10001:10001"
    read_only: true
    tmpfs: [ "/tmp" ]
    cap_drop: [ ALL ]
    security_opt: [ "no-new-privileges:true" ]
    pids_limit: 512
    mem_limit: 512m
    cpus: 1.0
    restart: unless-stopped
    healthcheck: { test: ["CMD", "/app/healthz"], interval: 10s, timeout: 3s, retries: 3, start_period: 15s }
    logging: { driver: local, options: { max-size: "20m", max-file: "5" } }
    ports: [ "127.0.0.1:8080:8080" ]
```

Rootless Docker and `userns-remap` shrink the blast radius further, at the cost of restrictions (privileged ports below 1024 need a sysctl, some storage drivers/networking features differ, ownership mapping per 6.1).

---

# Part 12. Homelab-specific scenarios

## 12.1 Raspberry Pi / SBC

- **SD card wear and corruption.** Move `data-root` and logs to SSD/USB3 SSD; use `local`/rotated logs; `docker system df` regularly. Symptoms of a dying card: random `I/O error`, read-only remount (`dmesg`), daemon not starting.
- **Memory limits ignored / warning `No memory limit support`.** On some images the memory cgroup controller is off by default; add `cgroup_enable=memory cgroup_memory=1` to `/boot/firmware/cmdline.txt` (or `/boot/cmdline.txt`) and reboot **(verify: newer Raspberry Pi OS releases enable it)**.
- **Under-voltage/thermal throttling** produces "random" slowness: `vcgencmd get_throttled`.
- **Architecture:** armv7 vs arm64 images (7.1).
- **Swap on SD** destroys the card; prefer zram.

## 12.2 Pi-hole/AdGuard on the same host as Docker (DNS chicken-and-egg)

If the host resolver points at a container that has not started, nothing can pull images or resolve names after a reboot. Give the daemon fallback DNS (`"dns"` in daemon.json), give the host a second resolver, and don't let `docker pull` depend on the container that is being pulled. Also remember port 53 conflicts with `systemd-resolved`'s stub on `127.0.0.53:53`: bind the container to the LAN IP or disable the stub listener (`DNSStubListener=no`).

## 12.3 Reverse proxy (Traefik/Caddy/nginx) can't reach backends

- Proxy and backend must share a **network**; Traefik also needs the right `traefik.docker.network` label when a container is on several.
- Backend port label wrong, or the backend not healthy (Traefik drops unhealthy ones if configured).
- `502/504`: app binding to loopback (5.4); slow start vs proxy timeout; MTU on a tunnel (5.7).
- Mounting the Docker socket into the proxy: use a read-only socket proxy (Part 11).
- Certificates: ACME rate limits when you recreate containers without persisting `acme.json` (keep it on a volume with 600 permissions).

## 12.4 GPU / hardware transcoding (Plex, Jellyfin, Frigate, Ollama)

```bash
ls -l /dev/dri/                                  # Intel/AMD: pass the device and the right group
docker run --rm --device /dev/dri --group-add $(getent group render | cut -d: -f3) <img> ...
docker run --rm --gpus all nvidia/cuda:<tag> nvidia-smi        # needs NVIDIA Container Toolkit on the host
```

Failures: device node not passed, container user not in the `render`/`video` group (numeric GID, see 6.1), toolkit not configured in `/etc/docker/daemon.json` runtimes, driver/toolkit/CUDA version mismatch (host driver must be >= what the image's CUDA needs).

## 12.5 USB / serial (Zigbee, Z-Wave, UPS) and device names

`/dev/ttyUSB0` renumbers across reboots/replug. Map by stable path: `--device /dev/serial/by-id/usb-...:/dev/ttyACM0`. Container user needs the `dialout` group (numeric GID). Pass the device **before** the container starts; hot-plug after start won't appear without `--device-cgroup-rule` tricks.

## 12.6 mDNS/SSDP/DHCP discovery (Home Assistant, Sonos, Chromecast)

Multicast does not cross the Docker bridge. Options: `network_mode: host` for that service (lose isolation and port mapping), a macvlan/ipvlan network giving the container a LAN IP (the **host** cannot talk to its own macvlan containers without a macvlan shim interface), or an mDNS reflector/avahi in repeater mode.

## 12.7 Time, clocks and Tailscale/VPN

Containers use the **host clock**: fix NTP on the host, not in the container (TLS and TOTP failures, ACME errors). Sidecar VPN patterns (`network_mode: service:tailscale`) tie the app's networking to the sidecar's lifecycle; if the sidecar restarts, dependents lose their namespace and must be recreated (Compose handles this only on `up`). MTU (5.7) is the top suspect for "VPN works for ping but not for big transfers".

---

# Part 13. Worked incident: "the whole host went read-only at 03:12"

A condensed example of the method applied end to end (illustrative, not a captured session).

```
 03:12  alert: API 5xx.  docker ps: 4 containers "Restarting".  docker logs: "no space left on device".
 Hypothesis  : disk full.                       Test: df -hT /var/lib/docker   -> 100%.  df -i -> 12% (not inodes).
 Narrow      : which of images/volumes/logs/cache?  docker system df -> Images 9GB, Volumes 4GB, Cache 2GB (not the hog).
               du on containers/*/*-json.log   -> one 71GB json log (a debug flag left on, no log rotation).
 Evidence kept before any restart:  docker inspect + last 500 lines + the log's size and timestamp to a ticket.
 Fix (reversible first): truncate -s 0 that json log  ->  space freed, containers recover on next restart cycle.
 Verify      : df -h, docker ps healthy for 10 min, error rate back to baseline.
 Prevent     : daemon.json log-driver local + max-size/max-file; recreate containers; alert at 80% disk on data-root;
               remove the debug flag; add a runbook entry; put data-root on its own filesystem.
```

---

# Part 14. One-page cheat sheet

```
 Died?        docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' C ; docker logs --tail 200 C
 137?         OOM (memory.events, dmesg) or stop timeout (SIGTERM ignored: PID1/shell-form CMD)
 Won't start? docker events ; journalctl -u docker -u containerd ; docker run -it --rm --entrypoint sh IMG
 Disk?        docker system df -v ; du -h /var/lib/docker/containers/*/*-json.log ; df -i
 Slow?        cpu.stat nr_throttled ; docker stats ; iostat ; conntrack count
 Network?     ping IP -> DNS -> nsenter -t PID -n ss -tlnp -> iptables -t nat -S DOCKER -> MTU
 Port open?   app on 0.0.0.0 inside? ss -ltnp on host? firewall ? DOCKER-USER ? (test from ANOTHER host)
 Perms?       numeric uid/gid both sides ; SELinux :z/:Z ; named volume
 Arch?        docker image inspect -f '{{.Architecture}}' ; buildx imagetools inspect
 Hung CLI?    SIGUSR1 goroutine dump ; D-state procs ; NFS ; disk
 Compose?     docker compose config ; ps -a ; down --remove-orphans ; healthcheck + service_healthy
 Never:       rm -rf overlay2 ; prune --volumes on a data host ; publish DBs to 0.0.0.0 ; mount docker.sock casually
```

---

## Version notes

| Topic | Note | Confidence |
|---|---|---|
| Image store | Newer Docker installs may default to the containerd image store, changing where layers live (`/var/lib/containerd`) and what `docker system df` reflects | medium **(verify)** |
| Firewall backend | Native nftables support for Docker's networking is arriving/experimental in recent releases; the iptables-legacy vs nft mismatch is still the common trap | medium **(verify)** |
| Unpublished-port exposure | Newer engines block direct remote access to unpublished container ports by default | medium **(verify)** |
| cgroups | cgroup v2 is the default on modern distros; v1 paths (`/sys/fs/cgroup/memory/docker/...`) differ from the v2 paths used here | high |
| Compose | `docker compose` (v2 plugin); `docker-compose` v1 is end-of-life; the top-level `version:` key is obsolete | high |
| Go runtime in containers | Cgroup-aware `GOMAXPROCS` in newer Go; `GOMEMLIMIT` since Go 1.19 | medium **(verify version)** |

## References

1. **Docker Engine documentation: "Packet filtering and firewalls"** (docs.docker.com/engine/network/packet-filtering-firewalls/). Authoritative description of Docker's iptables/nftables chains, `DOCKER-USER`, and why published ports bypass host firewalls.
2. **Linux kernel documentation: "Control Group v2"** (docs.kernel.org/admin-guide/cgroup-v2.html). Defines `memory.max/events/stat`, `cpu.max/stat` and `pids.max`, the files used throughout Part 4.
3. **Docker Engine documentation: "Logging drivers" and "Configure logging drivers"** (docs.docker.com/engine/logging/). Delivery modes (blocking vs non-blocking), `local` vs `json-file`, rotation options.
4. **moby/moby and containerd/containerd issue trackers and source** (github.com/moby/moby, github.com/containerd/containerd). The ground truth for daemon behaviour, error strings and version-specific regressions; search the exact error message there first.
5. **Docker Compose specification** (compose-spec.io). Exact semantics of `depends_on` conditions, healthchecks, variable interpolation and precedence.

URLs were not fetched in the authoring environment; confirm they resolve for your release.
