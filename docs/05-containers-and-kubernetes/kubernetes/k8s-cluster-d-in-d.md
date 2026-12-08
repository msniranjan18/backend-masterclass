# Building a Kubernetes Cluster in Docker (DinD) from Scratch: A Complete Architectural Guide

This guide walks through building a fully functional, multi-node Kubernetes cluster inside Docker containers—replicating the exact architecture of **`kind` (Kubernetes in Docker)** manually. Every step includes the underlying Linux kernel, container runtime, and networking rationale.

---

## Table of Contents
1. [Architectural Overview: How `kind` Works](#1-architectural-overview-how-kind-works)
2. [Phase 1: Building a Custom Node Base Image](#2-phase-1-building-a-custom-node-base-image)
3. [Phase 2: Creating the Container Network](#3-phase-2-creating-the-container-network)
4. [Phase 3: Launching the Control-Plane Node Container](#4-phase-3-launching-the-control-plane-node-container)
5. [Phase 4: Bootstrapping Kubernetes with `kubeadm`](#5-phase-4-bootstrapping-kubernetes-with-kubeadm)
6. [Phase 5: Configuring `kube-proxy` for Containerized Kernels](#6-phase-5-configuring-kube-proxy-for-containerized-kernels)
7. [Phase 6: Installing the Container Network Interface (CNI)](#7-phase-6-installing-the-container-network-interface-cni)
8. [Phase 7: Adding Worker Nodes](#8-phase-7-adding-worker-nodes)
9. [Phase 8: External Traffic Routing with MetalLB (Layer 2)](#9-phase-8-external-traffic-routing-with-metallb-layer-2)
10. [Phase 9: Layer 7 Routing with NGINX Ingress](#10-phase-9-layer-7-routing-with-nginx-ingress)
11. [Teardown & Cleanup](#11-teardown--cleanup)

---

## 1. Architectural Overview: How `kind` Works

`kind` treats **Docker containers as virtualized Linux nodes**. Instead of running a hypervisor (like KVM/QEMU with `.qcow2` disk images), `kind` leverages Linux namespaces and cgroups to run a full init system (`systemd`) and nested container runtime (`containerd`) inside each Docker container.

```text
[Host OS / WSL2 Linux Kernel]
  │
  ├── Docker Bridge Network (e.g., kind-manual: 172.20.2.0/24)
  │
  ├── Container: manual-control-plane (PID 1: systemd)
  │    ├── tmpfs: /run, /tmp (Volatile RAM sockets & IPC)
  │    ├── Volume: /var/lib/containerd (Bypasses nested overlayfs restriction)
  │    ├── containerd (Inner CRI runtime)
  │    ├── kubelet (Node agent)
  │    └── Static Pods: kube-apiserver, etcd, kube-scheduler, kube-controller-manager
  │
  └── Container: mcp-worker-1 (PID 1: systemd)
       ├── containerd + kubelet + kube-proxy + CNI Daemon
       └── Application Pods & MetalLB Speaker
```

---

## 2. Phase 1: Building a Custom Node Base Image

Standard OS container images (like `ubuntu:22.04`) run a single process and exit. A Kubernetes node requires `systemd`, `containerd`, `kubeadm`, `kubelet`, `kubectl`, and pre-cached control-plane images.

### 2.1 Directory Setup
```bash
mkdir -p custom-node-image/{rootfs/etc/containerd,rootfs/etc/systemd/system/kubelet.service.d,scripts}
cd custom-node-image
```

### 2.2 Entrypoint Script (`scripts/entrypoint.sh`)
```bash
cat <<'EOF' > scripts/entrypoint.sh
#!/bin/bash
set -o errexit
set -o nounset
set -o pipefail

# Ensure cgroup hierarchy is writable for inner systemd
if [ -d /sys/fs/cgroup ]; then
  mount -o remount,rw /sys/fs/cgroup || true
fi

mkdir -p /var/log/journal

# Hand over PID 1 to systemd
exec /lib/systemd/systemd "$@"
EOF
chmod +x scripts/entrypoint.sh
```
* **Why it is needed:** `systemd` expects to run as `PID 1` and manage `/sys/fs/cgroup`. Using `exec` replaces the shell script process with `systemd` so signals (`SIGRTMIN+3`) reach `systemd` directly.

### 2.3 Containerd & Kubelet Configurations
```bash
cat <<'EOF' > rootfs/etc/containerd/config.toml
version = 2

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.9"

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
EOF
```
* **Why it is needed:** `SystemdCgroup = true` forces `containerd` to use `systemd` for cgroup management rather than `cgroupfs`. Both `kubelet` and `containerd` must share the exact same cgroup driver to prevent resource accounting instability.

```bash
cat <<'EOF' > rootfs/etc/systemd/system/kubelet.service.d/10-kubeadm.conf
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf"
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
EnvironmentFile=-/var/lib/kubelet/kubeadm-flags.env
EnvironmentFile=-/etc/default/kubelet
ExecStart=
ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
Restart=always
StartLimitInterval=0
RestartSec=10
EOF
```

### 2.4 Dockerfile
```dockerfile
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV container=docker
ENV K8S_VERSION=v1.30

# 1. Install systemd, networking tools, and kernel module utilities
RUN apt-get update && apt-get install -y --no-install-recommends \
    apt-transport-https ca-certificates curl gnupg lsb-release \
    systemd systemd-sysv conntrack iptables iproute2 ethtool \
    socat util-linux kmod pigz \
    && rm -rf /var/lib/apt/lists/*

# Strip unnecessary systemd units (getty, logind) to reduce container overhead
RUN find /lib/systemd/system/sysinit.target.wants/ -not -name "systemd-tmpfiles-setup.service" -delete \
    && rm -f /lib/systemd/system/multi-user.target.wants/getty.target \
    && rm -f /lib/systemd/system/multi-user.target.wants/systemd-logind.service

# 2. Install containerd
RUN install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list \
    && apt-get update && apt-get install -y --no-install-recommends containerd.io \
    && rm -rf /var/lib/apt/lists/*

# 3. Install kubeadm, kubelet, kubectl
RUN curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/ /" > /etc/apt/sources.list.d/kubernetes.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends kubelet=1.30.2* kubeadm=1.30.2* kubectl=1.30.2* \
    && apt-mark hold kubelet kubeadm kubectl \
    && rm -rf /var/lib/apt/lists/*

COPY rootfs/ /
COPY scripts/entrypoint.sh /usr/local/bin/entrypoint

RUN systemctl enable containerd.service kubelet.service

# 4. Pre-pull Kubernetes control-plane images into containerd's image store
RUN containerd & \
    CONTAINERD_PID=$! && \
    sleep 3 && \
    kubeadm config images pull --kubernetes-version=v1.30.2 --cri-socket=unix:///run/containerd/containerd.sock && \
    kill -SIGTERM $CONTAINERD_PID && \
    wait $CONTAINERD_PID || true

STOPSIGNAL SIGRTMIN+3
ENTRYPOINT ["/usr/local/bin/entrypoint"]
```

### 2.5 Build and Push
```bash
DOCKER_USER="your-docker-username"
DOCKER_BUILDKIT=1 docker build -t "${DOCKER_USER}/custom-node:v1.30.2" .
docker push "${DOCKER_USER}/custom-node:v1.30.2"
```
*(Note: You can substitute `kindest/node:v1.30.2` in the steps below if using the official pre-built image).*

---

## 3. Phase 2: Creating the Container Network

```bash
docker network create kind-manual
```
* **Why it is needed:** Docker's default `bridge` network does not provide automatic DNS resolution between containers. Creating a user-defined bridge network (`kind-manual`) enables embedded DNS so worker nodes can resolve `manual-control-plane` by hostname and assigns a dedicated subnet (e.g., `172.20.2.0/24`).

---

## 4. Phase 3: Launching the Control-Plane Node Container

```bash
docker run -d \
  --name manual-control-plane \
  --hostname manual-control-plane \
  --network kind-manual \
  --privileged \
  --security-opt seccomp=unconfined \
  --cgroupns=private \
  --tmpfs /tmp \
  --tmpfs /run \
  -v manual-cp-containerd:/var/lib/containerd \
  -v /lib/modules:/lib/modules:ro \
  -p 6443:6443 \
  kindest/node:v1.30.2
```

### Architectural Breakdown of Every Flag
* **`--hostname manual-control-plane`**: `kubelet` uses the container's hostname as the Kubernetes `Node` object name during registration.
* **`--privileged` & `--security-opt seccomp=unconfined`**: Grants Linux capabilities (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`) and unblocks syscalls (`mount`, `pivot_root`, `unshare`, `bpf`) required for nested `containerd` and `runc` to create pod namespaces.
* **`--cgroupns=private`**: Isolates the container's cgroup hierarchy from the host's cgroup tree, preventing `systemd` and `kubelet` from colliding with host cgroups.
* **`--tmpfs /tmp` & `--tmpfs /run`**: Mounts volatile, RAM-backed `tmpfs` filesystems. `systemd` and `containerd` rely heavily on Unix domain sockets (`/run/containerd/containerd.sock`, `/run/systemd/private`). Placing `/run` on `overlay2` causes socket lifecycle and permission failures.
* **`-v manual-cp-containerd:/var/lib/containerd`**: **Critical Storage Fix.** The outer container's root filesystem (`rootfs`) runs on Docker's `overlay2` driver. The Linux kernel rejects mounting an inner `overlayfs` inside an existing `overlayfs` upper directory (`failed to mount rootfs component: invalid argument`). Mounting a Docker volume backs `/var/lib/containerd` with native host filesystem storage, allowing nested pods to mount cleanly.
* **`-v /lib/modules:/lib/modules:ro`**: Containers share the host kernel. Networking components (`kube-proxy`, CNI) run `modprobe` to load kernel modules (`ip_tables`, `nf_conntrack`, `br_netfilter`), which must be read from the host's `/lib/modules` directory.
* **`-p 6443:6443`**: Exposes the `kube-apiserver` port to your host machine so `kubectl` can communicate with the cluster.

---

## 5. Phase 4: Bootstrapping Kubernetes with `kubeadm`

### 5.1 Initialize the Control Plane
```bash
docker exec -it manual-control-plane kubeadm init \
  --ignore-preflight-errors=all \
  --apiserver-cert-extra-sans=127.0.0.1,localhost \
  --pod-network-cidr=10.244.0.0/16
```
* **Why `--ignore-preflight-errors=all` is needed:** Standard `kubeadm` runs bare-metal hardware checks (swap, sysctl flags, kernel configs) that trip inside containerized environments. `kind` bypasses these checks internally.
* **Why `--apiserver-cert-extra-sans=127.0.0.1,localhost` is needed:** Because you access the API server through Docker's localhost port mapping (`127.0.0.1:6443`), the API server's TLS certificate must include `127.0.0.1` and `localhost` as Subject Alternative Names (SANs) or `kubectl` will reject the TLS handshake.

### 5.2 Extract and Configure `kubeconfig`
```bash
docker cp manual-control-plane:/etc/kubernetes/admin.conf ./manual-kubeconfig.yaml
sed -i.bak -E 's|server: https://.*:6443|server: https://127.0.0.1:6443|g' ./manual-kubeconfig.yaml
alias mk='kubectl --kubeconfig=./manual-kubeconfig.yaml'
```
* **Why it is needed:** `admin.conf` inside the container points to the container's internal bridge IP (e.g., `172.20.2.2:6443`). Rewriting it to `127.0.0.1:6443` routes host `kubectl` commands through your mapped Docker port.

---

## 6. Phase 5: Configuring `kube-proxy` for Containerized Kernels

In containerized environments (especially WSL2), `/proc/sys/net/netfilter/nf_conntrack_max` is mounted read-only or protected by the host kernel. By default, `kube-proxy` attempts to tune this value on startup and crashes (`open /proc/sys/net/netfilter/nf_conntrack_max: permission denied`), preventing ClusterIP service routing (`10.96.0.1:443`) from working.

Configure `kube-proxy` to skip `conntrack` sysctl tuning and enable `strictARP` (required later for MetalLB):

```bash
mk -n kube-system get cm kube-proxy -o yaml | \
  sed -e 's/maxPerCore: null/maxPerCore: 0/' \
      -e 's/min: null/min: 0/' \
      -e 's/strictARP: false/strictARP: true/' | \
  mk apply -f -

mk -n kube-system rollout restart daemonset kube-proxy
```
* **Why it is needed:** Setting `maxPerCore: 0` and `min: 0` instructs `kube-proxy` not to modify kernel conntrack parameters, allowing it to program `iptables` DNAT rules for Kubernetes Services cleanly.

---

## 7. Phase 6: Installing the Container Network Interface (CNI)

Until a CNI plugin writes network configuration files into `/etc/cni/net.d/`, `kubelet` keeps all nodes in the `NotReady` state.

Deploy `kindnet` (a lightweight CNI engineered specifically for Docker-in-Docker topologies):

```bash
mk apply -f https://raw.githubusercontent.com/kubernetes-sigs/kind/main/images/kindnetd/upstream-k8s-kindnet.yaml
```

Verify node readiness:
```bash
mk get nodes -o wide
```
* **Why it is needed:** `kindnet` configures point-to-point routes between container node bridges and assigns pod IPs from the `--pod-network-cidr` (`10.244.0.0/16`). Once `/etc/cni/net.d/` is populated, `kubelet` transitions the node status to `Ready` and `coredns` pods start.

---

## 8. Phase 7: Adding Worker Nodes

### 8.1 Start Worker Container
```bash
docker run -d \
  --name mcp-worker-1 \
  --hostname mcp-worker-1 \
  --network kind-manual \
  --privileged \
  --security-opt seccomp=unconfined \
  --cgroupns=private \
  --tmpfs /tmp \
  --tmpfs /run \
  -v mcp-worker-1-containerd:/var/lib/containerd \
  -v /lib/modules:/lib/modules:ro \
  kindest/node:v1.30.2
```
* **Why `-p 6443:6443` is omitted:** Worker nodes do not run `kube-apiserver`. However, each worker **must** have its own unique Docker volume (`mcp-worker-1-containerd`) so workers do not corrupt each other's `containerd` image layers.

### 8.2 Join Worker to the Cluster
```bash
JOIN_CMD=$(docker exec -it manual-control-plane kubeadm token create --print-join-command | tr -d '\r')
docker exec -it mcp-worker-1 $JOIN_CMD --ignore-preflight-errors=all
```

---

## 9. Phase 8: External Traffic Routing with MetalLB (Layer 2)

In cloud environments, a Cloud Controller Manager provisions external load balancers for `Service` type `LoadBalancer`. In local/bare-metal clusters, `LoadBalancer` services remain stuck in `<pending>`.

**MetalLB** solves this at **OSI Layer 2** by claiming an unused IP address from your Docker bridge subnet and answering ARP requests (`"Who has 172.20.2.200?"`) with the MAC address of a cluster node.

### 9.1 Inspect Your Docker Bridge Subnet
```bash
docker network inspect kind-manual -f '{{json .IPAM.Config}}'
```
*Note: Verify the exact CIDR (e.g., `172.20.2.0/24`). Your MetalLB IP pool **must** fall inside this exact subnet so your host kernel routes traffic directly to the Docker bridge interface without requiring manual static routes.*

### 9.2 Install MetalLB
```bash
mk apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.8/config/manifests/metallb-native.yaml
mk wait --namespace metallb-system --for=condition=ready pod --selector=app=metallb --timeout=120s
```

### 9.3 Configure IP Pool & Layer 2 Advertisement
Adjust the IP range below to match an unused upper range of your `kind-manual` subnet:

```yaml
cat <<EOF | mk apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: dind-pool
  namespace: metallb-system
spec:
  addresses:
  - 172.20.2.200-172.20.2.240
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: dind-l2
  namespace: metallb-system
spec:
  ipAddressPools:
  - dind-pool
EOF
```

### 9.4 Test LoadBalancer Service
```bash
mk create deployment nginx-test --image=nginx:alpine --replicas=2
mk expose deployment nginx-test --port=80 --target-port=80 --type=LoadBalancer

# Retrieve assigned EXTERNAL-IP (e.g., 172.20.2.200) and test from host
mk get svc nginx-test
curl -I http://172.20.2.200
```

---

## 10. Phase 9: Layer 7 Routing with NGINX Ingress

While MetalLB routes raw TCP/UDP packets (Layer 2/4) into the cluster, **NGINX Ingress Controller** operates at **Layer 7 (HTTP/HTTPS)** to inspect hostnames (`app.local`) and URL paths (`/api`, `/web`) so dozens of services can share a single MetalLB external IP.

### 10.1 Deploy NGINX Ingress Controller
```bash
mk apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.2/deploy/static/provider/cloud/deploy.yaml
```
* **Why `provider/cloud` works here:** Because MetalLB is installed, the NGINX Ingress Controller's `LoadBalancer` service will automatically receive the next available IP from `dind-pool` (e.g., `172.20.2.201`).

### 10.2 Route Multiple Applications via Ingress
```yaml
cat <<EOF | mk apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: nginx.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80
EOF
```

Test Layer 7 domain routing against the Ingress Controller's MetalLB IP:
```bash
INGRESS_IP=$(mk get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl -H "Host: nginx.local" http://${INGRESS_IP}/
```

---

## 11. Teardown & Cleanup

To completely destroy the cluster, containers, storage volumes, and virtual network:

```bash
docker rm -f manual-control-plane mcp-worker-1
docker volume rm manual-cp-containerd mcp-worker-1-containerd
docker network rm kind-manual
rm -f manual-kubeconfig.yaml manual-kubeconfig.yaml.bak
```