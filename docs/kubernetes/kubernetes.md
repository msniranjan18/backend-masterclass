# Kubernetes
**Complete Guide to Kubernetes: Architecture, Internals & Production Scenarios**

## Table of Contents

1. **Part I: Kubernetes Architecture & How It Works Under the Hood**

   * **Chapter 1: The Big Picture — Control Plane vs. Worker Nodes**

   * **Chapter 2: Step-by-Step Lifecycle of `kubectl apply` (What Happens Internally)**

2. **Part II: Core Workloads & Scheduling Internals**

   * **Chapter 3: Pods, ReplicaSets, Deployments, StatefulSets, DaemonSets & Jobs**

   * **Chapter 4: How the Scheduler Places Pods (Filtering, Scoring, Taints & Affinity)**

   * **Chapter 5: Resource Management (`Requests` vs. `Limits`, QoS Classes & OOMKills)**

3. **Part III: Kubernetes Networking, DNS & Traffic Routing**

   * **Chapter 6: The Kubernetes Network Model (CNI, Pod IPs & `kube-proxy`)**

   * **Chapter 7: Services (`ClusterIP`, `NodePort`, `LoadBalancer`, `Headless`), CoreDNS & Ingress / Gateway API**

4. **Part IV: Storage, Configuration & Security**

   * **Chapter 8: ConfigMaps, Secrets & Persistent Storage (`PV`, `PVC`, `StorageClass`, CSI)**

   * **Chapter 9: Security Architecture (RBAC, ServiceAccounts, NetworkPolicies & Pod Security)**

5. **Part V: Autoscaling & Real-World Production Scenarios**

   * **Chapter 10: Autoscaling (`HPA`, `VPA`, `KEDA` & Cluster Autoscaler / Karpenter)**

   * **Chapter 11: Real-World Production Scenarios & Troubleshooting Playbook**

# Part I: Kubernetes Architecture & How It Works Under the Hood

## Chapter 1: The Big Picture — Control Plane vs. Worker Nodes

Think of a Kubernetes cluster like a **modern automated shipping port**:

* The **Control Plane** is the **Control Tower**—it makes decisions, tracks inventory, schedules ships, and reacts when something breaks. It never carries cargo itself.

* The **Worker Nodes** are the **Cargo Ships and Cranes**—they actually run your containerized applications.

```
+-----------------------------------------------------------------------+
|                           CONTROL PLANE                               |
|                                                                       |
|  +---------------+     +-------------------+     +-----------------+  |
|  |   Scheduler   | <-> |  kube-apiserver   | <-> |      etcd       |  |
|  +---------------+     +-------------------+     +-----------------+  |
|                               ^     ^              (Cluster Brain)    |
|                               |     |                                 |
|  +----------------------------+     +------------------------------+  |
|  | Controller Manager |             | Cloud Controller Manager     |  |
|  +--------------------+             +------------------------------+  |
+-----------------------------------------------------------------------+
                                  |
                 (HTTPS / Watch Connections)
                                  v
+---------------------------------+-------------------------------------+
|                          WORKER NODE                                  |
|                                                                       |
|  +-----------+     +-------------+     +---------------------------+  |
|  |  kubelet  | <-> | containerd  | --> | [ Pod ]  [ Pod ]  [ Pod ] |  |
|  +-----------+     +-------------+     +---------------------------+  |
|                                                                       |
|  +------------+    +-----------------------------------------------+  |
|  | kube-proxy |    | CNI Network Plugin (Calico / Cilium / Flannel)  |  |
|  +------------+    +-----------------------------------------------+  |
+-----------------------------------------------------------------------+

```

### 1.1 Control Plane Components (The Brain)

1. **`kube-apiserver` (The Front Door):**

   * The **only** component allowed to talk directly to the database (`etcd`).

   * Every `kubectl` command, dashboard click, and internal component communicates via REST/gRPC with `kube-apiserver`.

   * Handles **Authentication** (who are you?), **Authorization / RBAC** (are you allowed?), and **Admission Control** (mutating/validating webhooks).

2. **`etcd` (The Source of Truth):**

   * A distributed, strongly consistent key-value database (using the Raft consensus algorithm).

   * Stores the entire state of the cluster: every Pod, Deployment, Secret, and IP address. If `etcd` is lost without backups, the cluster forgets everything.

3. **`kube-scheduler` (The Matchmaker):**

   * Watches for newly created Pods that have `spec.nodeName == ""` (unassigned).

   * Evaluates CPU/RAM availability, affinity rules, and taints, then picks the best Worker Node and binds the Pod to it.

4. **`kube-controller-manager` (The Self-Healing Loops):**

   * Runs dozens of background reconciliation loops (Deployment Controller, Node Controller, EndpointSlice Controller).

   * Continuously compares **Desired State** (`spec`) vs. **Actual State** (`status`). If a node dies, the Node Controller notices missed heartbeats and marks its Pods for rescheduling.

5. **`cloud-controller-manager`:**

   * Connects Kubernetes to your cloud provider (AWS, GCP, Azure) to provision cloud Load Balancers and attach block storage volumes (EBS, Persistent Disk).

### 1.2 Worker Node Components (The Muscle)

1. **`kubelet` (The Node Captain):**

   * An agent running on every Worker Node.

   * Watches `kube-apiserver` for Pods assigned to *its* node, instructs the container runtime to start those containers, runs health checks (`liveness`/`readiness` probes), and reports Pod status back to the API server.

2. **Container Runtime (`containerd` / `CRI-O`):**

   * Pulls container images from registries and runs isolated Linux containers using kernel **Namespaces** (isolating PIDs, network, mounts) and **cgroups** (enforcing CPU and memory limits).

3. **`kube-proxy` (or eBPF via Cilium):**

   * Maintains network routing rules (`iptables` or `IPVS`) on every node so traffic sent to a Service's virtual IP (`ClusterIP`) forwards smoothly to healthy backend Pods.

## Chapter 2: Step-by-Step Lifecycle of `kubectl apply`

When you run `kubectl apply -f deployment.yaml` (asking for 3 Nginx Pods), here is the exact chain reaction inside Kubernetes:

1. **API Validation & Storage:** `kubectl` sends the YAML to `kube-apiserver`. It verifies your identity, checks RBAC permissions, validates the schema, and saves the `Deployment` object into `etcd`.

2. **Deployment Controller Reacts:** The Deployment Controller (watching via an Informer) sees the new `Deployment` and creates a **`ReplicaSet`** object in `etcd` with `replicas: 3`.

3. **ReplicaSet Controller Reacts:** The ReplicaSet Controller sees `desired=3, actual=0` and creates **3 `Pod` objects** in `etcd` (with `nodeName` still empty).

4. **Scheduler Assigns Nodes:** `kube-scheduler` spots the 3 unscheduled Pods, scores all Worker Nodes, and updates each Pod's `spec.nodeName` (e.g., `node-1`, `node-2`, `node-3`).

5. **`kubelet` Starts Containers:** Each node's `kubelet` sees a Pod assigned to its name. It calls `containerd` to pull the `nginx` image, asks the CNI plugin to assign a Pod IP address, starts the container, and updates the Pod's `status.phase` to `Running`.

6. **Service Endpoints Updated:** Once the Pod's `readinessProbe` passes, the `EndpointSlice` controller adds the Pod's IP to the Service's routing table so live user traffic begins flowing to it.

# Part II: Core Workloads & Scheduling Internals

## Chapter 3: Core Workload Controllers

You rarely create bare Pods directly—if a bare Pod's node crashes, that Pod disappears forever. Instead, you wrap Pods in higher-level controllers:

| Workload | What It Is & When to Use It | 
| ----- | ----- | 
| **Pod** | The smallest deployable unit (1 or more tightly coupled containers sharing the same IP address, localhost network, and shared volumes). Ephemeral by design. | 
| **Deployment** | **Stateless apps** (REST APIs, web frontends, workers). Manages ReplicaSets to provide zero-downtime rolling updates, instant rollbacks, and horizontal scaling. | 
| **StatefulSet** | **Stateful apps** (PostgreSQL, Kafka, Redis, Elasticsearch). Gives each Pod a sticky identity (`kafka-0`, `kafka-1`), ordered startup/shutdown, and dedicated persistent storage volumes that follow the Pod across restarts. | 
| **DaemonSet** | **Node-level agents** (log collectors like FluentBit, monitoring agents like Prometheus Node Exporter, CNI plugins). Automatically runs **exactly 1 copy on every Worker Node**. | 
| **Job / CronJob** | **Batch & scheduled tasks** (DB migrations, nightly reports). Runs Pods until exit code `0` (success), retrying on failure, and stops once complete. | 

### Pod Lifecycle & Health Probes

* **`initContainers`:** Run sequentially *before* main app containers start (e.g., waiting for a database to become reachable or fetching secrets).

* **`startupProbe`:** Protects slow-starting legacy apps (like heavy JVM services) from being killed prematurely before initialization finishes.

* **`readinessProbe`:** Answers *"Is this Pod ready to receive user traffic?"* If it fails, Kubernetes removes the Pod's IP from the Service load balancer—**without restarting the container**.

* **`livenessProbe`:** Answers *"Is this app deadlocked or frozen?"* If it fails, `kubelet` **kills and restarts the container**. *(Never check external databases in a liveness probe—if the DB goes down, Kubernetes will restart all your app pods in an endless crash loop!)*

## Chapter 4: How the Scheduler Places Pods

When `kube-scheduler` places a Pod, it runs a two-phase pipeline:

1. **Filtering (Predicates — Hard Rules):** Eliminates nodes that *cannot* run the Pod (e.g., not enough free CPU/RAM, missing required node labels, unschedulable cordoned nodes, or Taints without matching Tolerations).

2. **Scoring (Priorities — Soft Preferences):** Ranks surviving nodes from `0–100` (e.g., spreading Pods across different Availability Zones for high availability, preferring nodes that already have the container image cached) and picks the highest-scoring node.

### Controlling Placement in Production

* **`nodeSelector` & `nodeAffinity`:** Attract Pods to specific hardware (e.g., `disktype: ssd` or `gpu: nvidia-a100`).

* **`podAntiAffinity`:** Repel Pods from each other so 3 replicas of your API never land on the same physical node (`topologyKey: kubernetes.io/hostname`).

* **`Taints` & `Tolerations`:** A **Taint** on a Node (e.g., `dedicated=gpu:NoSchedule`) *repels* all normal Pods unless the Pod explicitly carries a matching **Toleration**.

* **`TopologySpreadConstraints`:** Evenly distributes Pods across Availability Zones (`zone-a`, `zone-b`, `zone-c`) with a strict `maxSkew: 1`.

## Chapter 5: Resource Management (`Requests` vs. `Limits` & QoS Classes)

Every container should declare CPU and Memory **Requests** and **Limits**:

* **`requests` (Guaranteed Reservation):** Used by `kube-scheduler` to find a node with enough room. Kubernetes guarantees your container gets *at least* this amount.

* **`limits` (Hard Ceiling):** Enforced by Linux `cgroups` on the Worker Node:

  * **CPU is Compressible:** If a container exceeds its CPU limit, Linux **throttles** (slows down) its CPU time slices—it does **not** kill the container.

  * **Memory is Incompressible:** If a container tries to allocate 1 byte over its Memory limit, the Linux kernel immediately kills the process with **`OOMKilled` (Exit Code 137)**.

### Quality of Service (QoS) Classes (Eviction Order Under Pressure)

When a Worker Node runs low on memory, `kubelet` evicts Pods in strict priority order:

1. **`BestEffort` (First to be killed):** No `requests` or `limits` set on any container.

2. **`Burstable` (Second to be killed):** `requests` < `limits` (e.g., `request: 256Mi`, `limit: 1Gi`).

3. **`Guaranteed` (Last to be killed):** Every container sets `requests == limits` for both CPU and Memory. **Always use `Guaranteed` (or `request == limit` for Memory) on critical databases and stateful workloads.**

# Part III: Kubernetes Networking, DNS & Traffic Routing

## Chapter 6: The Kubernetes Network Model

Kubernetes enforces three simple networking rules:

1. Every Pod gets its own unique cluster-wide IP address (no NAT between Pods).

2. Any Pod on Node A can talk directly to any Pod on Node B using its Pod IP.

3. **CNI (Container Network Interface)** plugins (like **Cilium**, **Calico**, or **AWS VPC CNI**) implement this flat virtual network across nodes using overlay encapsulation (VXLAN/Geneve), BGP routing, or native cloud VPC IPs.

## Chapter 7: Services, CoreDNS & Ingress / Gateway API

Because Pods are ephemeral and get brand-new IP addresses every time they restart, clients never hardcode Pod IPs. Instead, they talk to a **Service**, which provides a stable virtual IP (`ClusterIP`) and DNS name (`my-svc.my-ns.svc.cluster.local`).

### 7.1 Service Types

* **`ClusterIP` (Default):** Internal-only virtual IP reachable only inside the cluster.

* **`Headless Service` (`clusterIP: None`):** Allocates no virtual IP. Instead, CoreDNS returns the **actual Pod IPs of every healthy backend Pod**. Essential for StatefulSets (Kafka/Cassandra) and client-side load balancing in gRPC.

* **`NodePort`:** Opens a static port (`30000–32767`) on every Worker Node's IP address and forwards traffic to the Service.

* **`LoadBalancer`:** Provisions an external cloud load balancer (AWS NLB/ALB, GCP GLB) and routes external internet traffic into the Service.

### 7.2 Ingress vs. Gateway API (Exposing HTTP/HTTPS to the World)

* **Ingress:** Routes external HTTP/HTTPS traffic by hostname and URL path (`api.example.com/v1/orders` $\rightarrow$ `orders-svc:80`) and terminates TLS certificates via an Ingress Controller (NGINX, Envoy, Traefik).

* **Gateway API (Modern Standard):** The successor to Ingress. Supports role-oriented separation (infrastructure teams manage `GatewayClass`/`Gateway`, app teams manage `HTTPRoute`/`GRPCRoute`), native traffic splitting (canary deployments `90% v1 / 10% v2`), header-based routing, and gRPC routing without vendor-specific annotations.

# Part IV: Storage, Configuration & Security

## Chapter 8: ConfigMaps, Secrets & Persistent Storage

### 8.1 ConfigMaps & Secrets

* **`ConfigMap`:** Stores non-sensitive configuration files or key-value flags.

* **`Secret`:** Stores sensitive credentials (API tokens, TLS certs, DB passwords). *(Note: Secrets are Base64-encoded in YAML, NOT encrypted by default—in production, enable **Encryption at Rest** in `etcd` and sync from AWS Secrets Manager / HashiCorp Vault using **External Secrets Operator**).*

* **Hot-Reloading Tip:** Mounting a ConfigMap/Secret as a **Volume** automatically updates the files inside the running Pod within \~60 seconds when changed, whereas injecting them as **Environment Variables** requires restarting the Pod to see updates.

### 8.2 Persistent Storage (`PV`, `PVC`, `StorageClass`)

Container filesystems are wiped clean when a Pod restarts. For durable data:

1. **`StorageClass`:** Defines storage tiers (e.g., `gp3-ssd`, `io2-fast`) and specifies the **CSI (Container Storage Interface)** driver that talks to cloud storage.

2. **`PersistentVolumeClaim` (`PVC`):** A Pod's request for storage (e.g., *"I need 50 GiB of `gp3-ssd` with `ReadWriteOnce` access"*).

3. **`PersistentVolume` (`PV`):** The actual underlying disk dynamically provisioned by the CSI driver and bound 1-to-1 to the PVC.

## Chapter 9: Security Architecture

1. **ServiceAccounts & Workload Identity (IRSA / Workload Identity):**

   * Every Pod runs under a `ServiceAccount` identity. Instead of storing static AWS IAM keys inside Secrets, use **OIDC Workload Identity** so Kubernetes exchanges a short-lived Pod token directly for temporary cloud IAM permissions.

2. **RBAC (Role-Based Access Control):**

   * Follows **Least Privilege**: `Role` (namespace-scoped) or `ClusterRole` (cluster-scoped) defines *verbs* (`get`, `list`, `watch`, `create`) on *resources* (`pods`, `secrets`). `RoleBinding` attaches that role to a User or ServiceAccount.

3. **NetworkPolicies (Zero-Trust Firewall):**

   * By default in Kubernetes, **all Pods can talk to all other Pods** across all namespaces!

   * Applying a default-deny `NetworkPolicy` blocks all traffic unless explicitly whitelisted (e.g., *"Only `checkout-service` Pods on port `8080` may talk to `payment-service` Pods"*).

4. **Pod Security Standards (PSS):**

   * Enforce the `restricted` profile per namespace to block privileged containers, forbid running as `root` (`runAsNonRoot: true`), drop Linux capabilities (`drop: ["ALL"]`), and enforce read-only root filesystems.

# Part V: Autoscaling & Real-World Production Scenarios

## Chapter 10: Autoscaling at Every Layer

1. **HPA (Horizontal Pod Autoscaler):** Scales the **number of Pod replicas** up or down based on CPU, memory, or custom Prometheus metrics (e.g., HTTP requests/sec).

2. **VPA (Vertical Pod Autoscaler):** Automatically adjusts a Pod's **CPU and Memory `requests`/`limits`** based on historical usage.

3. **KEDA (Event-Driven Autoscaling):** Scales Pods from **0 to N** based on external event queues—such as **Kafka consumer lag**, SQS queue depth, or Redis stream length.

4. **Cluster Autoscaler / Karpenter:** Watches for **Pending Pods** that cannot fit on existing nodes, provisions right-sized cloud VMs in seconds, and consolidates underutilized nodes to cut cloud bills.

## Chapter 11: Real-World Production Scenarios & Troubleshooting Playbook

### Scenario 1: Zero-Downtime Rolling Deployments (`502 Bad Gateway` During Rollouts)

* **The Problem:** During a `Deployment` rollout, `kube-apiserver` sends `SIGTERM` to an old Pod and removes its IP from the Load Balancer **at the exact same time** (asynchronously). For 1–3 seconds, the Load Balancer still routes new HTTP requests to a Pod that has already closed its listening socket—causing `502 Bad Gateway` errors.

* **The Production Fix:**

  1. Add a **`preStop` lifecycle hook** (`sleep 5`) so the Pod stays alive and continues serving in-flight requests for 5 seconds while load balancers finish removing its IP.

  2. Implement graceful shutdown in your app (stop accepting new connections after `preStop`, finish active requests) within `terminationGracePeriodSeconds: 30`.

  3. Define a **`PodDisruptionBudget` (`PDB`)** (`minAvailable: 80%`) so node upgrades or autoscaler drains never take down all replicas at once.

### Scenario 2: Pod Stuck in `Pending`

* **Diagnosis:** Run `kubectl describe pod <pod-name>` and check the `Events` table at the bottom.

* **Common Causes:**

  * `Insufficient cpu` or `Insufficient memory` $\rightarrow$ Cluster nodes are full; scale up nodes or lower Pod `requests`.

  * `0/5 nodes are available: 5 node(s) had untolerated taint` $\rightarrow$ Pod lacks a `Toleration` for tainted nodes.

  * `pod has unbound immediate PersistentVolumeClaims` $\rightarrow$ StorageClass provisioner failed or requested Availability Zone has no matching disk.

### Scenario 3: Pod Stuck in `CrashLoopBackOff`

* **What It Means:** `CrashLoopBackOff` is not an error itself—it means the container repeatedly crashed, and `kubelet` is waiting with exponential backoff (`10s`, `20s`, `40s`... up to `5m`) before restarting it again.

* **Diagnosis:**

  1. Check logs from the **previous** crashed container instance: `kubectl logs <pod-name> --previous`.

  2. Check the exit code via `kubectl describe pod <pod-name>`:

     * **Exit Code `137` (`OOMKilled`):** Container exceeded its memory `limit` (or node ran out of RAM). Increase memory limits or profile heap allocations.

     * **Exit Code `1` / `2`:** Application crash (panic, missing environment variable, or failed DB connection on startup).

     * **Exit Code `143` (`SIGTERM`):** Killed because `livenessProbe` failed repeatedly—check if `initialDelaySeconds` or `timeoutSeconds` is too aggressive.

### Scenario 4: Intermittent DNS Timeouts (`5-Second Delays` in Linux Containers)

* **The Problem:** Microservices occasionally experience exact 5-second latency spikes on DNS lookups.

* **Root Cause:** A known Linux `conntrack` race condition when parallel IPv4 (`A`) and IPv6 (`AAAA`) UDP DNS packets leave the same socket simultaneously, combined with Kubernetes' default `ndots:5` search domain expansion (turning a single lookup for `api.stripe.com` into 5 sequential cluster-domain queries before querying external DNS).

* **The Production Fix:**

  1. Deploy **NodeLocal DNSCache** (a DaemonSet running a local DNS cache on every Worker Node over TCP).

  2. Append a trailing dot to external FQDNs (`api.stripe.com.`) or tune `dnsConfig` (`ndots: 2`) on high-throughput Pods.

### Scenario 5: Uneven Traffic Across gRPC / HTTP/2 Pods

* **The Problem:** You scale a gRPC service from 2 Pods to 10 Pods, yet the 8 new Pods receive 0% traffic while the first 2 Pods remain overloaded.

* **Root Cause:** Standard `ClusterIP` Services load-balance at **Layer 4 (TCP connections)**, not Layer 7 (individual RPC requests). HTTP/2 multiplexes all requests over a single persistent TCP connection glued to the original Pods.

* **The Production Fix:** Use a **Headless Service (`clusterIP: None`)** with client-side `round_robin` load balancing (or an L7 proxy/Gateway like Envoy/Istio), and configure server-side `MaxConnectionAge` so clients periodically reconnect and rebalance across new Pods.