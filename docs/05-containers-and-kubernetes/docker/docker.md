# Docker
**Complete Guide to Docker: Architecture, Internals & Production Scenarios**

## Table of Contents

1. **Part I: How Docker Actually Works Under the Hood (Linux Kernel Internals)**

   * **Chapter 1: Containers vs. Virtual Machines (Why Containers Are So Fast)**

   * **Chapter 2: The 3 Linux Kernel Pillars — Namespaces, cgroups & Union Filesystems (OverlayFS)**

   * **Chapter 3: Docker Architecture — CLI, `dockerd`, `containerd`, `runc` & Shim**

2. **Part II: Image Internals, Multi-Stage Builds & Layer Caching**

   * **Chapter 4: How Image Layers, Content-Addressable Digests & Copy-on-Write Work**

   * **Chapter 5: Writing Production Dockerfiles (Layer Ordering, BuildKit Cache Mounts & Distroless)**

   * **Chapter 6: Multi-Architecture Builds (`linux/amd64` & `linux/arm64`)**

3. **Part III: Docker Networking, Storage & Compose**

   * **Chapter 7: Docker Network Drivers (`bridge`, `host`, `none`, `overlay`) & Embedded DNS**

   * **Chapter 8: Persistent Data (`Volumes` vs. `Bind Mounts` vs. `tmpfs`)**

   * **Chapter 9: Production Docker Compose (Healthchecks, Dependency Ordering & Resource Limits)**

4. **Part IV: Security Hardening & Real-World Production Scenarios**

   * **Chapter 10: Container Security (Non-Root Users, Capabilities, Seccomp & Read-Only RootFS)**

   * **Chapter 11: Real-World Production Scenarios & Troubleshooting Playbook**

# Part I: How Docker Actually Works Under the Hood

## Chapter 1: Containers vs. Virtual Machines

A common myth is that a Docker container is a "lightweight Virtual Machine." **It is not.**

* **Virtual Machine (VM):** Runs a **full guest Operating System kernel** on top of a Hypervisor (KVM, VMware, Hyper-V). Each VM boots its own OS kernel, reserving gigabytes of RAM and taking 30–60 seconds to start.

* **Docker Container:** Just an **isolated Linux process** running directly on the **host machine's Linux kernel**. There is no guest OS and no hypervisor. Starting a container takes **milliseconds** and adds nearly **zero CPU or RAM overhead**.

*(Note: When you run Docker Desktop on macOS or Windows, Docker runs a tiny hidden Linux VM under the hood because Linux containers require a Linux kernel.)*

## Chapter 2: The 3 Linux Kernel Pillars

Docker does not invent virtualization—it orchestrates three built-in features of the Linux kernel:

### 2.1 Linux Namespaces (What a Container Can *See*)

Namespaces isolate system views so a process inside a container believes it has an entire computer to itself:

| Namespace | What It Isolates | What the Container Sees | 
| ----- | ----- | ----- | 
| **`pid`** | Process IDs | Your app is `PID 1`. It cannot see or kill processes on the host or in other containers. | 
| **`net`** | Network Stack | Its own virtual network card (`eth0`), IP address, routing table, and port `8080` (no port collisions!). | 
| **`mnt`** | Filesystem Mounts | Its own `/` root directory (from the container image), completely separated from the host's `/`. | 
| **`uts`** | Hostname & Domain | Its own hostname (usually the container ID) without changing the host server's hostname. | 
| **`ipc`** | Inter-Process Comm. | Isolated shared memory segments and message queues. | 
| **`user`** | User & Group IDs | Lets `root` (`UID 0`) inside the container map to an unprivileged user (`UID 100000`) on the host. | 

### 2.2 Control Groups — `cgroups` v2 (What a Container Can *Use*)

While Namespaces restrict *visibility*, **`cgroups` restrict hardware resource consumption** so one runaway container cannot starve the entire server:

* **Memory Limit (`--memory=512m`):** Enforced strictly by the kernel. If a container tries to allocate more than 512 MB, the kernel triggers the OOM Killer and terminates the process (**Exit Code 137**).

* **CPU Limit (`--cpus="1.5"`):** Enforced via Linux CFS (Completely Fair Scheduler) quotas. If a container tries to use more than 1.5 CPU cores, the kernel **throttles** (pauses) its CPU time slices until the next 100ms period—it does **not** kill the container.

* **PIDs Limit (`--pids-limit=256`):** Prevents fork-bomb attacks from exhausting the host kernel's process table.

### 2.3 Union Filesystems — `OverlayFS` (How Images Share Disk Space)

Suppose you run **20 containers** all based on `ubuntu:24.04` (80 MB). Docker does **not** copy that 80 MB 20 times (which would waste 1.6 GB). Instead, it uses **OverlayFS**:

```
+-------------------------------------------------------+
|  Container Layer (Read/Write)  <-- New/edited files   |  (Unique per container)
+-------------------------------------------------------+
|  Image Layer 3: COPY app /app  (Read-Only)            |  \
|  Image Layer 2: RUN apt-get    (Read-Only)            |   |-- Shared by all 20
|  Image Layer 1: ubuntu:24.04   (Read-Only)            |  /    containers on disk!
+-------------------------------------------------------+


```

* **LowerDir (Read-Only Image Layers):** Stacked immutable layers shared across all containers using that image.

* **UpperDir (Read-Write Container Layer):** A thin writable layer created when a container starts.

* **Copy-on-Write (CoW):**

  * *Reading a file:* Reads straight from the shared read-only layer at native disk speed.

  * *Modifying an existing image file:* OverlayFS copies the file up into the container's thin `UpperDir` first, then modifies the copy.

  * *Deleting an image file:* Since lower layers are read-only, OverlayFS creates a special zero-byte **"whiteout" file** in `UpperDir` hiding the lower file.

## Chapter 3: Docker Engine Architecture

When you type `docker run nginx`, four components coordinate behind the scenes:

1. **`docker` CLI:** Sends a REST API request over `/var/run/docker.sock` to the Docker daemon.

2. **`dockerd` (Docker Daemon):** Manages images, networks, volumes, and build pipelines, then delegates container execution to `containerd`.

3. **`containerd`:** Industry-standard container supervisor (also used directly by Kubernetes!) that manages image pulls, snapshots, and container lifecycles.

4. **`containerd-shim` + `runc`:**

   * `runc` (OCI runtime) talks to the Linux kernel to create the Namespaces and cgroups, launches your app process, and **immediately exits**.

   * **`containerd-shim`** stays alive as the parent of your container process, keeping `STDOUT`/`STDERR` log pipes open and reporting the exit code back to `containerd`. Because `runc` exits and `shim` is decoupled from `dockerd`, **you can restart or upgrade `dockerd` without killing running containers!**

# Part II: Image Internals & Production Dockerfiles

## Chapter 4: Image Layers & Layer Caching Rules

Every instruction in a `Dockerfile` (`FROM`, `RUN`, `COPY`) creates a **read-only layer** identified by a cryptographic SHA-256 digest.

### The Golden Rule of Docker Build Caching

When building an image, Docker checks each line from top to bottom:

* If the instruction and its input files haven't changed since the last build, Docker reuses the cached layer in **0 milliseconds**.

* **The moment ONE layer changes, Docker invalidates the cache for that layer AND every single line below it!**

**Practical Consequence:** Always place things that change rarely (OS packages, Go/Node/Python dependency downloads) **near the top**, and copy your frequently edited application source code **near the bottom**.

## Chapter 5: Writing Production Dockerfiles (Multi-Stage + BuildKit + Distroless)

Shipping a Go or Node compiler, `curl`, `bash`, and package managers inside your production container wastes hundreds of megabytes and gives attackers ready-made tools if your app is ever compromised.

### Production Multi-Stage Go Dockerfile Example

```
# syntax=docker/dockerfile:1

# ==============================================================================
# Stage 1: Builder (Contains Go compiler, git, build tools)
# ==============================================================================
FROM golang:1.24-alpine AS builder

WORKDIR /src

# 1. Copy dependency manifests FIRST so `go mod download` is cached
#    unless go.mod or go.sum actually changes!
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

# 2. Now copy the rest of the source code
COPY . .

# 3. Compile a completely static binary with debug symbols stripped (-s -w)
#    and use BuildKit compiler cache for ultra-fast incremental builds
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/api-server ./cmd/api

# ==============================================================================
# Stage 2: Final Production Runtime (Distroless — ~15 MB, NO shell, NO root!)
# ==============================================================================
FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app

# Copy ONLY the compiled binary from Stage 1 (leaves compiler & source behind)
COPY --from=builder /out/api-server /app/api-server

# Run explicitly as unprivileged non-root user (UID 65532)
USER nonroot:nonroot

EXPOSE 8080

# Use exec-form JSON array so our app runs as PID 1 and receives SIGTERM directly!
ENTRYPOINT ["/app/api-server"]


```

### Why This Dockerfile Is Production-Grade:

1. **Tiny Footprint (\~15 MB vs. \~850 MB):** Faster image pulls during autoscaling and smaller attack surface.

2. **BuildKit Cache Mounts (`--mount=type=cache`):** Persists Go module and build caches across builds on disk without bloating the final image layers.

3. **Distroless Non-Root Base:** Contains no `sh`, `bash`, `apt`, or `curl`, and runs as non-root `UID 65532` by default.

4. **Always Include a `.dockerignore` File:** Prevent `.git/`, `.env`, `node_modules/`, and local test binaries from being sent to the Docker daemon build context (`COPY . .`).

## Chapter 6: Multi-Architecture Builds (`amd64` & `arm64`)

With developers on Apple Silicon Macs (`arm64`) and cloud clusters running cost-efficient AWS Graviton (`arm64`) alongside traditional `amd64` instances, build multi-architecture images using **Docker Buildx**:

```
# Create a multi-platform builder and push a single manifest list supporting both CPU architectures
docker buildx create --use --name multiarch-builder
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/orders-api:v1.4.0 \
  --push .


```

# Part III: Docker Networking, Storage & Compose

## Chapter 7: Docker Network Drivers & Embedded DNS

1. **`bridge` (Default for Containers):**

   * Docker creates a virtual switch (`docker0` or a custom bridge) on the host. Containers on the same **user-defined bridge network** get private IPs (`172.18.0.x`) and can reach each other by **container/service name** (e.g., `postgres:5432`) via Docker's built-in DNS server at `127.0.0.11`.

   * *(Note: Always create a custom bridge network rather than using the legacy default `bridge` network, because the legacy default bridge disables automatic DNS name resolution between containers!)*

2. **`host` (`--network=host`):**

   * Disables network namespace isolation completely—the container shares the host machine's IP and ports directly. Zero NAT overhead, used for ultra-high-throughput packet processors or network monitors.

3. **`none` (`--network=none`):**

   * Completely air-gapped container with only a `lo` loopback interface. Ideal for offline batch jobs or untrusted code sandboxes.

4. **`overlay`:**

   * Spans multiple Docker hosts using VXLAN tunnels (used by Docker Swarm).

## Chapter 8: Persistent Storage (`Volumes` vs. `Bind Mounts` vs. `tmpfs`)

Never store database files or user uploads inside a container's writable `OverlayFS` layer—when the container is deleted, that data vanishes, and OverlayFS Copy-on-Write is slow for heavy database writes.

| Storage Type | Where It Lives | Best Use Case | 
| ----- | ----- | ----- | 
| **Named Volumes** (`-v pgdata:/var/lib/postgresql/data`) | Managed by Docker in `/var/lib/docker/volumes/` | **Production databases & stateful data.** Highest performance, isolated from host paths, easy backups. | 
| **Bind Mounts** (`-v ./src:/app/src`) | Any arbitrary path on the host filesystem | **Local development** (live code reload) or mounting read-only host config files. | 
| **`tmpfs` Mounts** (`--tmpfs /tmp:rw,size=64m`) | Stored strictly in **host RAM** (never written to disk) | Sensitive in-memory tokens, temporary scratch files, or read-only root filesystem containers needing `/tmp`. | 

## Chapter 9: Production Docker Compose Blueprint

For local multi-service stacks or single-node production deployments, use `healthcheck` + `depends_on: condition: service_healthy` so your API waits until PostgreSQL is *actually accepting queries* (not just started), and enforce resource caps:

```
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: orders
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d orders"]
      interval: 5s
      timeout: 3s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 1G

  orders-api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy
    read_only: true
    tmpfs:
      - /tmp:size=64M
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    restart: unless-stopped

volumes:
  pgdata:


```

# Part IV: Security Hardening & Real-World Production Scenarios

## Chapter 10: Container Security Hardening Checklist

Because all containers share the host's Linux kernel, container security is about **defense-in-depth**:

1. **Never Run as `root` (`USER 10001`):** By default, `UID 0` inside a container is `UID 0` on the host. If an attacker escapes the container via a kernel vulnerability, they have root on the host. Always specify a non-root `USER` in your Dockerfile.

2. **Drop All Linux Capabilities (`--cap-drop=ALL`):** Linux breaks root powers into ~40 granular capabilities (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, `CAP_CHOWN`). Drop `ALL` capabilities by default and add back only what is strictly required (e.g., `CAP_NET_BIND_SERVICE` if binding to port 80).

3. **Block Privilege Escalation (`--security-opt=no-new-privileges`):** Prevents processes inside the container from gaining extra privileges via `setuid` binaries.

4. **Read-Only Root Filesystem (`--read-only`):** Prevents attackers who exploit a vulnerability in your app from downloading malware scripts or modifying binaries on disk. Pair with `--tmpfs /tmp` if your app writes temporary scratch files.

5. **Never Mount `/var/run/docker.sock` Into Untrusted Containers:** Mounting the Docker socket gives a container full root control over the host machine (it can spin up a privileged container mounting the host's `/` drive in 1 second).

## Chapter 11: Real-World Production Scenarios & Troubleshooting Playbook

### Scenario 1: Container Takes 10 Seconds to Stop (`SIGKILL` Instead of Graceful Shutdown)

* **The Problem:** You run `docker stop my-api`, it hangs for 10 full seconds, and then kills your app abruptly—dropping active HTTP requests.

* **Root Cause (The `PID 1` Signal Trap):**

  1. If you wrote `ENTRYPOINT /app/api-server` (**Shell Form** without brackets), Docker wraps your command inside `/bin/sh -c "/app/api-server"`. `/bin/sh` becomes **`PID 1`**, and `/bin/sh` **does NOT forward `SIGTERM` signals** to child processes! Your Go/Node app never receives `SIGTERM`, so Docker waits 10 seconds and sends an uncatchable `SIGKILL`.

  2. Even with **Exec Form** (`ENTRYPOINT ["/app/api-server"]`), Linux treats `PID 1` specially: the kernel ignores `SIGTERM` unless your application explicitly registers a signal handler (`signal.NotifyContext` in Go).

* **The Fix:** Always use JSON **Exec Form** (`ENTRYPOINT ["/app/api-server"]`) **AND** handle `SIGTERM` explicitly in your application code.

### Scenario 2: Disk Space 100% Full on Host Server (`No space left on device`)

* **Diagnosis:** Check Docker's disk breakdown with `docker system df`.

* **Common Culprits:**

  1. **Unbounded Container JSON Logs:** By default, Docker's `json-file` logging driver writes every `STDOUT` line to disk **forever with no rotation**! A chatty app can fill a 100 GB disk in days.

     * *Fix:* Configure log rotation in `/etc/docker/daemon.json`:

       ```
       {
         "log-driver": "json-file",
         "log-opts": {
           "max-size": "50m",
           "max-file": "3"
         }
       }
       
       ```

  2. **Dangling Build Cache & Old Images:** Run `docker image prune -f` and `docker builder prune --keep-storage 5GB` periodically in CI runners.

### Scenario 3: `Exit Code 137` (`OOMKilled`) vs. `Exit Code 139` (`SIGSEGV`)

Run `docker inspect <container> --format='{{.State.ExitCode}} {{.State.OOMKilled}}'` to diagnose crashes immediately:

* **`Exit Code 137` (`128 + 9 = SIGKILL`):**

  * If `OOMKilled: true`: Your container exceeded its cgroup memory limit. Increase `--memory` or profile heap usage (and in Go, set `GOMEMLIMIT` to ~85% of the container limit).

  * If `OOMKilled: false`: An administrator or orchestrator forcefully killed the container (or the host ran out of global RAM).

* **`Exit Code 139` (`128 + 11 = SIGSEGV`):** Segmentation fault (invalid memory access, often caused by CGo native library bugs or corrupted binaries).

* **`Exit Code 143` (`128 + 15 = SIGTERM`):** Normal graceful termination requested by `docker stop` or Kubernetes.

### Scenario 4: Slow `COPY` & Bloated Builds (`Sending build context to Docker daemon 2.4GB`)

* **Root Cause:** Docker zips up the *entire* directory passed to `docker build .` and sends it to `dockerd` before evaluating a single line of the Dockerfile—including `.git` history, local datasets, and `node_modules`.

* **The Fix:** Add a strict **`.dockerignore`** file at the project root:

  ```
  .git
  .gitignore
  .env*
  **/node_modules
  **/vendor
  dist/
  build/
  *.log
  *.md
  
  ```