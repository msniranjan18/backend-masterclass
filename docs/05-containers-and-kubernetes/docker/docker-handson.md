# Docker Hands-On Lab Guide
**From Scratch to Manual `runc` Container Creation**

> **Practice Environment:** Run these labs on a Linux machine or Ubuntu 24.04+ VM with `docker`, `runc`, `iproute2`, `jq`, and `curl` installed. Every lab is designed so you can copy-paste, execute, inspect the live kernel/filesystem state, and verify the result.

---

## Table of Contents

1. **Level 1: Foundations — Containers, Images & Interactive Inspection**
   * **Lab 1.1:** Running, Inspecting & Entering Containers (`run`, `exec`, `logs`, `inspect`, `stats`)
   * **Lab 1.2:** Seeing Kernel Isolation Live (`ps`, `/proc`, Host PIDs vs. Container PIDs)
2. **Level 2: Building Production Images — Layer Caching, Multi-Stage & BuildKit**
   * **Lab 2.1:** Observing Layer Cache Hits & Invalidation in Real Time
   * **Lab 2.2:** Multi-Stage Build + Non-Root Distroless Image (Shrinking 850 MB $\rightarrow$ 12 MB)
   * **Lab 2.3:** BuildKit Secret Mounts (`--mount=type=secret`) Without Leaking Secrets in `docker history`
3. **Level 3: Networking, Persistent Storage & Multi-Container Stacks**
   * **Lab 3.1:** Custom Bridge Networks, Embedded DNS (`127.0.0.11`) & Network Isolation
   * **Lab 3.2:** Named Volumes, Bind Mounts, Read-Only RootFS & `tmpfs`
   * **Lab 3.3:** Production Docker Compose Stack (`healthcheck` + `service_healthy` + Resource Caps)
4. **Level 4: Security Hardening & Live Debugging Without a Shell**
   * **Lab 4.1:** Dropping Linux Capabilities (`--cap-drop=ALL`), `no-new-privileges` & Memory OOM (`Exit 137`)
   * **Lab 4.2:** Live-Debugging a Distroless Container Using `nsenter` & `/proc/$PID/root`
5. **Level 5 (Capstone Pro Lab): Building "Docker" Manually Step-by-Step with `OverlayFS`, `Netns`, `Cgroups v2` & `runc`**
   * **Step 1:** Extract a Real Root Filesystem from an OCI Image (`docker export`)
   * **Step 2:** Stack Read-Only + Writable Layers Manually Using Linux `OverlayFS`
   * **Step 3:** Create a Custom Linux Bridge & `veth` Pair Manually (`ip link`)
   * **Step 4:** Generate an OCI Runtime Specification (`runc spec` $\rightarrow$ `config.json`) & Wire `cgroups v2` + Network Namespace
   * **Step 5:** Create, Start, Inspect & Delete the Container Manually Using `runc` (Zero `dockerd` Involved!)

---

## Level 1: Foundations — Containers, Images & Live Kernel Isolation

### Lab 1.1: Lifecycle & Inspection Commands

Create a scratch workspace and run an Nginx web server detached (`-d`) with port publishing (`-p`) and resource caps:

```bash
mkdir -p ~/docker-labs && cd ~/docker-labs

# 1. Start a container in the background
docker run -d \
  --name lab-web \
  -p 8088:80 \
  --memory=128m \
  --cpus="0.5" \
  nginx:alpine

# 2. Verify running status, port mapping, and live resource metrics
docker ps
curl -I http://127.0.0.1:8088
docker stats --no-stream lab-web

# 3. Inspect internal IP address and host PID directly via Go templates
docker inspect -f 'IP={{.NetworkSettings.IPAddress}} HostPID={{.State.Pid}}' lab-web

# 4. Execute an interactive shell inside the running container's namespaces
docker exec -it lab-web /bin/sh -c "ps aux && ip addr show eth0"
```

### Lab 1.2: Proving a Container Is Just a Host Process

While `lab-web` is running, compare what the **container** sees vs. what the **Ubuntu host** sees:

```bash
# Inside the container, nginx master runs as PID 1:
docker exec lab-web ps -o pid,comm

# On the host, find that exact same process in the host process tree!
HOST_PID=$(docker inspect -f '{{.State.Pid}}' lab-web)
ps -fp "$HOST_PID"
pstree -ps "$HOST_PID"

# Compare their Linux Kernel Namespace inode numbers:
sudo ls -l /proc/1/ns/pid /proc/"$HOST_PID"/ns/pid
sudo ls -l /proc/1/ns/net /proc/"$HOST_PID"/ns/net

# Clean up Lab 1
docker rm -f lab-web
```
*(Notice how `containerd-shim-runc-v2` is the direct parent of `$HOST_PID`, and the `pid` and `net` namespace inode numbers differ completely from host PID 1!)*

---

## Level 2: Building Production Images — Caching, Multi-Stage & BuildKit Secrets

### Lab 2.1 & 2.2: Multi-Stage Go Build (850 MB $\rightarrow$ ~12 MB Non-Root Image)

Create a small Go HTTP service and compare a naive single-stage image against a hardened multi-stage Distroless image:

```bash
mkdir -p ~/docker-labs/go-app && cd ~/docker-labs/go-app

cat <<'EOF' > main.go
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		hostname, _ := os.Hostname()
		fmt.Fprintf(w, "ok from %s (uid=%d)\n", hostname, os.Getuid())
	})
	fmt.Println("listening on :8080")
	_ = http.ListenAndServe(":8080", nil)
}
EOF

cat <<'EOF' > go.mod
module example.com/labapp

go 1.23
EOF

# Create .dockerignore so .git or temp files never enter build context
cat <<'EOF' > .dockerignore
.git
*.md
Dockerfile*
EOF
```

Now create a **Production Multi-Stage `Dockerfile`**:

```bash
cat <<'EOF' > Dockerfile
# syntax=docker/dockerfile:1

# Stage 1: Build static binary using BuildKit cache mounts
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY go.mod ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY main.go ./
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/server .

# Stage 2: Distroless non-root runtime (~12 MB, no shell, no package manager, UID 65532)
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/server /app/server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app/server"]
EOF

docker build -t lab-go-api:v1 .
docker images lab-go-api:v1
```

Test it and verify it runs as non-root (`uid=65532`) and has **no shell**:

```bash
docker run -d --name go-api -p 8080:8080 lab-go-api:v1
curl http://127.0.0.1:8080/healthz
# Expected output: ok from <container-id> (uid=65532)

# Verify an attacker cannot spawn /bin/sh inside your container:
docker exec -it go-api /bin/sh || echo "Blocked: No shell in Distroless!"

docker rm -f go-api
```

### Lab 2.3: Injecting Build-Time Secrets Safely (`--mount=type=secret`)

Never pass tokens via `ARG` or `ENV` (they remain permanently visible in `docker history`). Practice BuildKit secret mounts:

```bash
echo "super-secret-api-token-999" > my_secret.txt

cat <<'EOF' > Dockerfile.secret
# syntax=docker/dockerfile:1
FROM alpine:3.20
RUN --mount=type=secret,id=api_token \
    echo "Token length during build: $(wc -c < /run/secrets/api_token)" && \
    ls -la /run/secrets/api_token
EOF

docker build --no-cache -f Dockerfile.secret --secret id=api_token,src=my_secret.txt -t secret-test .

# Verify the secret never leaked into image layers or history:
docker history --no-trunc secret-test
docker run --rm secret-test ls /run/secrets/api_token || echo "Clean: Secret not persisted in image!"

rm -f my_secret.txt Dockerfile.secret
docker rmi secret-test
```

---

## Level 3: Custom Networking, Volumes & Production Compose

### Lab 3.1: Custom Bridge DNS vs. Network Isolation

```bash
# Create two isolated user-defined bridge networks
docker network create frontend-net
docker network create backend-net

# Start a Redis database ONLY on backend-net
docker run -d --name db-redis --network backend-net redis:7-alpine

# Start an app container on frontend-net ONLY
docker run -d --name web-client --network frontend-net alpine:3.20 sleep 3600

# 1. Verify web-client CANNOT reach db-redis (network isolation!)
docker exec web-client ping -c 2 db-redis || echo "Isolated: Cannot resolve db-redis across networks!"

# 2. Dynamically attach web-client to backend-net at runtime
docker network connect backend-net web-client

# 3. Verify embedded Docker DNS (127.0.0.11) now resolves db-redis automatically!
docker exec web-client cat /etc/resolv.conf
docker exec web-client ping -c 2 db-redis

docker rm -f db-redis web-client
docker network rm frontend-net backend-net
```

### Lab 3.2: Named Volumes, Read-Only RootFS & `tmpfs`

```bash
# Run a hardened Nginx container whose root filesystem is 100% READ-ONLY,
# granting writable RAM-only tmpfs mounts ONLY to /var/cache/nginx and /var/run:
docker run -d \
  --name readonly-nginx \
  --read-only \
  --tmpfs /var/cache/nginx:rw,noexec,nosuid,size=32m \
  --tmpfs /var/run:rw,noexec,nosuid,size=8m \
  -p 8089:80 \
  nginx:alpine

curl -I http://127.0.0.1:8089

# Prove an attacker cannot drop malware anywhere on the container's root filesystem:
docker exec readonly-nginx touch /evil.sh || echo "Blocked: Read-only root filesystem!"

docker rm -f readonly-nginx
```

### Lab 3.3: Production Docker Compose Stack (`healthcheck` + Dependency Gating)

```bash
mkdir -p ~/docker-labs/compose-stack && cd ~/docker-labs/compose-stack

cat <<'EOF' > docker-compose.yml
services:
  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 3s
      timeout: 2s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 128M

  api:
    image: lab-go-api:v1
    ports:
      - "8080:8080"
    depends_on:
      redis:
        condition: service_healthy
    read_only: true
    tmpfs:
      - /tmp:size=16M
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 64M

volumes:
  redis-data:
EOF

docker compose up -d
docker compose ps
curl http://127.0.0.1:8080/healthz
docker compose down -v
```

---

## Level 4: Security Hardening & Live Debugging Without a Shell

### Lab 4.1: Triggering & Diagnosing Cgroup OOMKill (`Exit Code 137`)

```bash
# Run a container capped at 32MB RAM (with swap disabled) and allocate ~60MB in Python/sh:
docker run --name oom-test --memory=32m --memory-swap=32m alpine:3.20 \
  /bin/sh -c "dd if=/dev/zero bs=1M count=60 | base64 > /dev/null"

# Inspect exact exit code (137 = 128 + 9 SIGKILL) and OOMKilled boolean:
docker inspect -f 'ExitCode={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}}' oom-test
docker rm oom-test
```

### Lab 4.2: Live-Debugging a Distroless Container Using `nsenter`

Earlier in Lab 2.2, `lab-go-api:v1` had **no `/bin/sh`, no `ss`, and no `curl`**. Practice debugging it live from the host using **`nsenter`**:

```bash
docker run -d --name prod-distroless -p 8080:8080 lab-go-api:v1
curl -s http://127.0.0.1:8080/healthz > /dev/null

# 1. Grab the host PID of the Distroless Go binary
PID=$(docker inspect -f '{{.State.Pid}}' prod-distroless)

# 2. Enter ONLY its Network Namespace (-n) while keeping the host's root filesystem & tools!
sudo nsenter -t "$PID" -n ss -tlpn
sudo nsenter -t "$PID" -n ip addr show eth0

# 3. Inspect the Distroless container's files directly via /proc/$PID/root
sudo ls -la /proc/"$PID"/root/app/

docker rm -f prod-distroless
```

---

## Level 5 (Capstone Pro Lab): Building a Container Manually Step-by-Step with `OverlayFS`, `Netns`, `Cgroups v2` & `runc`

In this capstone exercise, **you will act as `dockerd` and `containerd` yourself**. You will **not** use `docker run`. Instead, you will manually:
1. Extract a root filesystem tarball.
2. Mount a real **Linux `OverlayFS`** union filesystem (`lowerdir` + `upperdir` + `workdir` $\rightarrow$ `merged/`).
3. Build a **Linux Bridge + `veth` pair + isolated Network Namespace** (`ip netns`) with internet NAT access.
4. Generate an **OCI `config.json`** specification, customize its **cgroups v2** memory/CPU limits, drop capabilities, and bind it to your network namespace.
5. Create, start, exec into, and destroy the container directly with **`runc`**!

### Step 1: Extract a Base Root Filesystem (`lowerdir`)

```bash
mkdir -p ~/manual-docker/{lower,upper,work,merged,bundle}
cd ~/manual-docker

# Export the filesystem contents of alpine:3.20 into lower/ (our read-only image layer)
CID=$(docker create alpine:3.20)
docker export "$CID" | tar -C ~/manual-docker/lower -xf -
docker rm "$CID"

ls -la ~/manual-docker/lower
```

### Step 2: Mount `OverlayFS` Manually (Just Like `dockerd`'s `overlay2` Driver)

```bash
# Stack read-only lower/ beneath writable upper/ into unified merged/
sudo mount -t overlay overlay \
  -o lowerdir=/home/$USER/manual-docker/lower,upperdir=/home/$USER/manual-docker/upper,workdir=/home/$USER/manual-docker/work \
  ~/manual-docker/merged

# Verify the OverlayFS mount is active in the kernel mount table
mount | grep manual-docker
```

### Step 3: Build Virtual Networking Manually (`Bridge` + `veth` Pair + `netns` + NAT)

```bash
# 1. Create a custom Linux Bridge (our manual equivalent of `docker0`)
sudo ip link add name br-manual type bridge
sudo ip addr add 10.99.0.1/24 dev br-manual
sudo ip link set br-manual up

# 2. Create an isolated Network Namespace for our container
sudo ip netns add manual-ct-net

# 3. Create a virtual Ethernet patch cable (veth pair)
sudo ip link add veth-host type veth peer name veth-ct

# 4. Plug host end into br-manual bridge
sudo ip link set veth-host master br-manual
sudo ip link set veth-host up

# 5. Move container end into the container's Network Namespace, rename to eth0, assign IP & gateway
sudo ip link set veth-ct netns manual-ct-net
sudo ip netns exec manual-ct-net ip link set veth-ct name eth0
sudo ip netns exec manual-ct-net ip addr add 10.99.0.2/24 dev eth0
sudo ip netns exec manual-ct-net ip link set lo up
sudo ip netns exec manual-ct-net ip link set eth0 up
sudo ip netns exec manual-ct-net ip route add default via 10.99.0.1

# 6. Enable IP forwarding & outbound NAT (MASQUERADE) so the container can reach the internet
sudo sysctl -w net.ipv4.ip_forward=1 > /dev/null
DEFAULT_IFACE=$(ip route show default | awk '{print $5; exit}')
sudo iptables -t nat -A POSTROUTING -s 10.99.0.0/24 -o "$DEFAULT_IFACE" -j MASQUERADE

# Configure DNS inside our OverlayFS merged rootfs
echo "nameserver 1.1.1.1" | sudo tee ~/manual-docker/merged/etc/resolv.conf > /dev/null
```

### Step 4: Generate & Customize the OCI Runtime Spec (`config.json`)

Now create an OCI bundle pointing `rootfs` to our `OverlayFS` `merged/` directory, configuring `cgroups v2` limits (`128 MB` RAM, `0.5` CPU), joining `manual-ct-net`, and running an interactive shell (or background HTTP server):

```bash
cd ~/manual-docker/bundle
ln -s ~/manual-docker/merged rootfs

# Generate baseline OCI config.json
runc spec

# Customize config.json using jq (just like dockerd generates before calling containerd/runc):
# 1. Run `sleep 3600` detached as PID 1 (set terminal: false)
# 2. Set custom hostname "manual-oci-box"
# 3. Join our manual network namespace "/var/run/netns/manual-ct-net"
# 4. Enforce cgroups v2 memory limit (128MB) and CPU quota (50000/100000 = 0.5 cores)
jq '
  .process.terminal = false |
  .process.args = ["/bin/sh", "-c", "echo Container booted at $(date) > /tmp/boot.log && sleep 3600"] |
  .hostname = "manual-oci-box" |
  .linux.namespaces |= map(
    if .type == "network" then . + {"path": "/var/run/netns/manual-ct-net"} else . end
  ) |
  .linux.resources.memory = {"limit": 134217728} |
  .linux.resources.cpu = {"quota": 50000, "period": 100000}
' config.json > config.json.tmp && mv config.json.tmp config.json
```

### Step 5: Run, Inspect & Clean Up the Container Using `runc` Directly!

```bash
# 1. Create and start the container directly via runc (NO dockerd involved!)
sudo runc run -d --pid-file /tmp/manual-ct.pid my-manual-container

# 2. Verify container state via runc
sudo runc list
sudo runc state my-manual-container

# 3. Verify cgroups v2 limits were applied in the Linux kernel!
CT_PID=$(cat /tmp/manual-ct.pid)
CGROUP_PATH=$(awk -F: '{print $3}' /proc/"$CT_PID"/cgroup)
cat /sys/fs/cgroup"$CGROUP_PATH"/memory.max
cat /sys/fs/cgroup"$CGROUP_PATH"/cpu.max

# 4. Execute commands inside your manually built container (equivalent to `docker exec`)!
sudo runc exec my-manual-container hostname
sudo runc exec my-manual-container ip addr show eth0
sudo runc exec my-manual-container ping -c 2 1.1.1.1

# 5. Prove OverlayFS Copy-on-Write works:
#    /tmp/boot.log exists ONLY in upperdir (diff/), while lower/ remains completely untouched!
ls -la ~/manual-docker/upper/tmp/
ls -la ~/manual-docker/lower/tmp/

# 6. Full Teardown & Cleanup
sudo runc kill my-manual-container KILL
sleep 1
sudo runc delete my-manual-container
sudo umount ~/manual-docker/merged
sudo iptables -t nat -D POSTROUTING -s 10.99.0.0/24 -o "$DEFAULT_IFACE" -j MASQUERADE
sudo ip netns delete manual-ct-net
sudo ip link delete br-manual
rm -rf ~/manual-docker /tmp/manual-ct.pid
```

---

## Practice Progression Checklist

| Level | Core Skill Mastered | Verification Milestone |
| :--- | :--- | :--- |
| **Level 1** | Container lifecycle & live namespace inspection | Verified host PID vs. container `PID 1` and `/proc/$PID/ns/*` inode isolation. |
| **Level 2** | Multi-stage builds, BuildKit cache & secret mounts | Built a `<15 MB` non-root Distroless Go image with zero leaked secrets in `docker history`. |
| **Level 3** | Bridge DNS (`127.0.0.11`), read-only rootfs & Compose | Built a health-gated multi-service stack with `--read-only` rootfs and `tmpfs` scratch mounts. |
| **Level 4** | OOM diagnosis (`Exit 137`) & Distroless debugging | Used `nsenter -t $PID -n` from host to inspect sockets inside a shell-less Distroless container. |
| **Level 5** | Manual container orchestration without `dockerd` | Built `OverlayFS` + `bridge`/`veth`/`netns` + `cgroups v2` + OCI `config.json` and ran it with `runc`. |