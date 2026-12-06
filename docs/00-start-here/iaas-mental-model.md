# IaaS Mental Model

One page that holds the whole picture. Read it first, come back to it whenever a detail chapter feels lost, and use it as the checklist for any IaaS design review.

> **Diagram format.** ASCII diagrams render everywhere. Mermaid diagrams render on GitHub, MkDocs Material (with the Mermaid fence enabled), mdBook (`mdbook-mermaid`) and GitBook (Mermaid block). If your viewer shows them as code, the surrounding text still carries the meaning.

---

## 1. The one-sentence model

> **An IaaS cloud turns a pool of physical machines into API-addressable, isolated, metered resources (compute, block storage, networks, images) for many tenants, and keeps what the API says true of what is actually running, despite failures.**

Everything else is a consequence of that sentence:

| Phrase | What it forces you to build |
|---|---|
| "pool of physical machines" | Inventory, scheduler, host lifecycle, bare-metal provisioning |
| "API-addressable" | Resource model, long-running operations, idempotency, versioning |
| "isolated" | Hypervisor and kernel isolation, SDN, IAM, noisy-neighbour control |
| "metered" | Quota, usage events, billing reconciliation |
| "many tenants" | Fairness, per-tenant limits, blast-radius control, audit |
| "keeps API true of reality" | Reconciliation, state machines, drift detection, fencing |
| "despite failures" | Failure domains, retries, leases, cells, static stability |

---

## 2. The layered stack

```
 ┌───────────────────────────────────────────────────────────────────────┐
 │  L7  CUSTOMERS & TOOLS    console · CLI · SDK · Terraform · K8s CCM    │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L6  API EDGE             authN · authZ · rate limit · routing · audit │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L5  CONTROL PLANE        compute · volume · network · image · IAM     │
 │                           quota · metering · scheduler · workflows     │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L4  STATE & EVENTS       Postgres/etcd (truth) · Kafka (events)       │
 │                           caches · object store (images, backups)      │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L3  HOST AGENTS          node agent · network agent · storage agent   │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L2  DATA PLANE           hypervisor (KVM/Firecracker) · vSwitch/OVS   │
 │                           block client (RBD/NVMe-oF) · cgroups         │
 ├───────────────────────────────────────────────────────────────────────┤
 │  L1  HARDWARE             CPUs · NUMA · NICs/SmartNICs · NVMe · GPUs   │
 │                           ToR/leaf-spine fabric · power · cooling      │
 └───────────────────────────────────────────────────────────────────────┘
        ▲ requests flow down                    events & health flow up ▲
```

**Rule of thumb:** a bug in a higher layer rarely explains a symptom in a lower one, but a lower layer can explain nearly any symptom above it. Debug bottom-up when data-plane behaviour is wrong, top-down when state is wrong.

| Layer | Primary concern | Typical Go work | Repo chapters |
|---|---|---|---|
| L7–L6 | Contract with customers | API servers, gateways, SDK generation | `08-api-design/*` |
| L5 | Correctness of state transitions | Services, workflows, schedulers | `09-iaas-control-plane/*`, `06-distributed-systems/*` |
| L4 | Durable truth | Postgres/etcd access, outbox, consumers | `07-data-and-messaging/*` |
| L3 | Making hosts match desired state | Node agents, netlink, libvirt, cgroups | `01-golang/systems-programming`, `09-.../node-agent-design` |
| L2 | Isolation and speed | Rarely Go; know it deeply | `02-os-and-virtualization/*`, `03-networking/*`, `04-storage/*` |
| L1 | Physics | Inventory and firmware tooling | `09-.../bare-metal-provisioning` |

---

## 3. Three planes

Every cloud separates three planes with different availability, latency and blast-radius requirements.

```
                    ┌─────────────────────────────┐
                    │      MANAGEMENT PLANE       │
                    │  deploys, upgrades, config, │
                    │  fleet ops, break-glass     │
                    └──────────────┬──────────────┘
                                   │ (operates on)
        ┌──────────────────────────┴───────────────────────────┐
        ▼                                                       ▼
 ┌─────────────────────────────┐                ┌──────────────────────────────┐
 │       CONTROL PLANE         │   desired      │         DATA PLANE           │
 │  "decide and record"        │ ─────────────► │  "do the work, per packet /  │
 │  create, delete, resize,    │   state        │   per I/O, per instruction"  │
 │  schedule, attach, bill     │ ◄───────────── │  running VMs, volumes I/O,   │
 │                             │  actual state  │  packets, DHCP, metadata     │
 └─────────────────────────────┘                └──────────────────────────────┘
   Seconds of latency are fine.                   Microseconds matter.
   Can be down briefly (no new VMs).              Must keep running when the
   Strongly consistent state.                     control plane is down.
   Fails per region/cell.                         Fails per host/rack/AZ.
```

**The most important design property: data-plane independence.** If the control plane is down, existing VMs must keep running, keep their disks, and keep their networking. Customers forgive "cannot launch" far more than "my running instance died". Test this explicitly (turn off the control plane in staging and verify).

| Property | Control plane | Data plane |
|---|---|---|
| Latency target | 100 ms – minutes | µs – ms |
| Consistency | Strong (transactions) | Local, eventually reconciled |
| Failure impact | Cannot change things | Customer outage |
| Scale driver | API request rate, resource count | Bandwidth, IOPS, packets/s |
| Change safety | Canaries, cells | Live patch, drain, migrate |
| SLO type | API availability, operation success rate and time | Instance uptime, I/O latency, packet loss |

---

## 4. The resource hierarchy (what exists)

### 4.1 Tenancy tree

```
 Organisation / Account
   └── Project / Subscription        ← unit of quota, billing, IAM
         ├── Compute:  Instance ── Flavor, KeyPair, ServerGroup
         ├── Storage:  Volume ── Snapshot, Backup
         ├── Network:  VPC ── Subnet ── Port(NIC) ── SecurityGroup
         │                 └── Router, NAT, FloatingIP, LoadBalancer
         ├── Images:   Image (public, private, shared)
         └── Policy:   Role binding, Service account, Quota, Tags
```

### 4.2 Physical tree (where it runs)

```
 Region                      ← independent control plane + legal / latency boundary
   └── Availability Zone     ← independent power, cooling, network failure domain
         └── Room / Pod      ← network aggregation block
               └── Rack      ← shared power feed + ToR switch
                     └── Host (hypervisor)   ← NUMA nodes, NICs, disks, GPUs
                           └── Instance (VM / microVM)
```

### 4.3 Relationship between the trees

```
  Tenant view (logical)                Operator view (physical)
  ─────────────────────                ────────────────────────
  Instance  ───── placed on ─────────► Host
  Volume    ───── backed by ─────────► Storage cluster (replicas on disks/racks)
  Port      ───── implemented by ────► vSwitch ports + overlay tunnels
  Image     ───── cached on ─────────► Host-local store / regional object store
```

Almost every IaaS incident is a **mismatch between the two views**: a logical object says "active" while its physical implementation is gone, or the reverse (orphans).

---

## 5. The core loop: desired state vs actual state

All IaaS control planes are, at heart, a convergence engine.

```
            ┌──────────────────────────────────────────────┐
            │              SOURCE OF TRUTH (DB)            │
            │   desired: "instance i-1 should be running   │
            │            on host H with volume V attached" │
            └───────▲──────────────────────────────┬───────┘
                    │ record intent                │ read desired
        ┌───────────┴───────┐              ┌───────▼────────────┐
        │   API / workflow  │              │     RECONCILER     │
        │ (accept, validate,│              │ compare desired vs │
        │  persist, return) │              │ actual; act; retry │
        └───────────────────┘              └───────▲────────┬───┘
                                                   │        │ commands (idempotent)
                                       observe     │        ▼
                                       ┌───────────┴────────────────┐
                                       │   HOST AGENT + DATA PLANE  │
                                       │   (actual state lives here)│
                                       └────────────────────────────┘
```

Two styles coexist, and a Staff engineer chooses per operation:

| | Workflow / orchestration | Reconciliation (level-triggered) |
|---|---|---|
| Shape | Ordered steps with compensation | "Make it so" loop, repeated |
| Good for | Create with side effects across services, billing steps, migrations | Drift repair, steady-state config, health, GC |
| Failure handling | Resume from last step or roll back | Just try again; idempotency is mandatory |
| Observability | Per-operation trace and status | Per-resource conditions and events |
| Risk | Stuck workflows, missing compensation | Thrashing, hidden coupling between loops |
| Typical home | Compute create/resize/migrate | Node agent, network agent, quota GC, orphan sweeper |

**Practical rule:** use a workflow to *get to* a state with cross-service side effects, then hand the resource to reconcilers to *keep* it there.

---

## 6. Life of a request: "create a VM"

### 6.1 Sequence

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant API as API edge
    participant CS as Compute service
    participant Q as Quota service
    participant S as Scheduler
    participant VS as Volume service
    participant NS as Network service
    participant A as Node agent
    participant DB as State DB

    C->>API: POST /instances (Idempotency-Key)
    API->>API: authN, authZ, rate limit, validate
    API->>CS: CreateInstance
    CS->>DB: insert instance (status=PENDING), op record
    CS-->>C: 202 Accepted + operation id
    CS->>Q: reserve(project, 4 vCPU, 16 GiB)
    Q-->>CS: reservation id
    CS->>S: place(flavor, constraints)
    S-->>CS: host H (claim recorded)
    par prepare dependencies
        CS->>VS: create + attach boot volume
        CS->>NS: create port, IPs, security groups
    end
    CS->>A: StartInstance(spec, volume, port)  [idempotent]
    A->>A: image cached? start VM, wire vSwitch
    A-->>CS: running (or error)
    CS->>Q: commit reservation
    CS->>DB: status=ACTIVE, emit usage event
    C->>API: GET /operations/{id}
    API-->>C: done, instance ACTIVE
```

### 6.2 What can fail at each step, and the invariant that protects you

| Step | Failure | Invariant / mechanism |
|---|---|---|
| Accept request | Client retries after timeout | **Idempotency key** returns the same operation |
| Persist | Crash after DB insert, before reply | Operation row is the handle; client can poll |
| Quota reserve | Concurrent creates exceed limit | Atomic reserve in the same store or with a serialisable check |
| Schedule | Two schedulers pick the same last slot | Claim with optimistic versioning; loser retries |
| Dependencies | Volume ok, port fails | Saga: compensate (delete volume) or resume on retry |
| Start on host | Agent crashes mid-start | Agent start is idempotent by instance id; reconciler finishes it |
| Commit | Crash before commit | Reservation has TTL; sweeper releases or commits by observed state |
| Billing | Event lost or duplicated | Dedup key per event + periodic reconciliation to ground truth |

### 6.3 The three timelines in one create

```
 time ─────────────────────────────────────────────────────────────────►
 API contract:   │202│        poll ........ poll ........ │ACTIVE│
 Control state:  │PENDING│SCHEDULING│PREPARING│STARTING│ACTIVE│
 Reality:        │ nothing │ vols/ports exist │ qemu spawned │ guest booted │ agent in guest │
```

"ACTIVE" in the API only means the control plane believes the hypervisor started it. Guest readiness (cloud-init finished, SSH answering) is a separate, customer-visible signal and often a separate SLO.

---

## 7. State machines: make illegal states unrepresentable

### 7.1 Instance lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> SCHEDULING
    SCHEDULING --> PREPARING: host claimed
    SCHEDULING --> ERROR: no capacity
    PREPARING --> STARTING: volumes and ports ready
    PREPARING --> ERROR: dependency failed
    STARTING --> ACTIVE
    STARTING --> ERROR: start failed
    ACTIVE --> STOPPING
    STOPPING --> STOPPED
    STOPPED --> STARTING
    ACTIVE --> MIGRATING
    MIGRATING --> ACTIVE
    ACTIVE --> RESIZING
    RESIZING --> ACTIVE
    ACTIVE --> DELETING
    STOPPED --> DELETING
    ERROR --> DELETING
    DELETING --> DELETED
    DELETED --> [*]
```

Design rules for any state machine in IaaS:

1. **Separate "what the customer asked for" from "what the system is doing".** Use a stable `status` plus a transient `task_state` (or `operation`), so a stuck task does not corrupt the resource's meaning.
2. **Every transition is a conditional write**: `UPDATE ... SET status=$new, version=version+1 WHERE id=$id AND status=$expected AND version=$v`.
3. **Every non-terminal state has an owner and a timeout.** No timeout means a future stuck resource.
4. **`ERROR` is not terminal.** It must support retry, rebuild and delete.
5. **Deletion is a first-class workflow**: `DELETING` must be resumable, and must release quota, IPs, volumes and billing exactly once.
6. **Soft delete first, hard delete later**, so orphan hunts and audits have evidence.

### 7.2 Volume attach (shows why storage state is subtle)

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> ATTACHING: attach(instance, host)
    ATTACHING --> IN_USE: exported and connected
    ATTACHING --> AVAILABLE: failed, cleaned up
    IN_USE --> DETACHING: detach
    DETACHING --> AVAILABLE: disconnected and unexported
    DETACHING --> IN_USE: failed, still connected
    AVAILABLE --> DELETING
    DELETING --> [*]
```

The dangerous transition is `DETACHING` after a **host failure**: you cannot ask a dead host to disconnect. You must *fence* the old host (block it at the storage layer) before allowing another attach. See section 10.

---

## 8. Compute mental model

### 8.1 What a VM actually is on a host

```
  Host (Linux, KVM)
  ┌───────────────────────────────────────────────────────────────────┐
  │  node agent (Go)  ──controls──►  VMM process (QEMU / Firecracker) │
  │                                   │                               │
  │   cgroup v2 slice per VM ◄────────┤  vCPU threads  (pinned? NUMA?)│
  │   cpu.max, memory.max, io.max     │  guest RAM = host process mem │
  │                                   │  virtio-net ◄─► vhost/tap ──► OVS/bridge
  │                                   │  virtio-blk ◄─► RBD / NVMe-oF / LVM
  │                                   │  /dev/kvm ioctls (VT-x / AMD-V, EPT)
  └───────────────────────────────────────────────────────────────────┘
```

Key facts that explain most behaviour:

- A VM is **a Linux process (plus threads)**. Its vCPUs are threads scheduled by the host. CPU steal, throttling and NUMA effects come from there.
- Guest RAM is host memory. Over-commit works until the host reclaims, swaps or invokes the OOM killer; hugepages reduce TLB cost but reduce flexibility.
- Network and disk go through **paravirtual devices** (virtio). Offloads (vhost, SR-IOV, DPDK, SmartNIC) trade flexibility for speed.
- Isolation is a stack: hardware virtualisation, the VMM's attack surface, seccomp/jailer, cgroups, SELinux/AppArmor, and network policy.

### 8.2 Capacity model

```
  Host capacity (what the scheduler sees)
  ┌──────────────────────────────────────────────────────────┐
  │ physical: 128 cores, 1 TiB RAM, NUMA0/NUMA1, 2×25G NIC  │
  │ − reserved for host OS, agents, cache, safety headroom   │
  │ × overcommit ratios (CPU high, memory low, disk thin)    │
  │ = allocatable (per NUMA node, per resource class)        │
  └──────────────────────────────────────────────────────────┘
        placed instances consume allocatable; fragmentation is real
```

| Concept | Why it matters |
|---|---|
| Flavors (instance types) | Limit the shapes the scheduler must pack; improve utilisation |
| Overcommit | Economics vs noisy-neighbour risk; differs for burstable vs dedicated SKUs |
| NUMA alignment | Cross-node memory access can cost tens of percent throughput |
| Fragmentation | Free capacity that fits no flavor; track "stranded" resources |
| Headroom for failure | Enough free capacity to evacuate a rack/AZ (static stability) |
| Anti-affinity / spread | Customer HA depends on distinct hosts/racks/AZs |

### 8.3 Scheduling in one picture

```
   requests ─► [ queue ] ─► FILTER ─────► WEIGH ─────► CLAIM ─────► dispatch
                           (hard         (soft         (optimistic   to agent
                           constraints:   preferences:  versioned
                           capacity,AZ,   spread, pack, write on
                           flavor, GPU,   cost, load)   host record)
                           affinity)                      │
                                                          └─ conflict? retry next best
```

Two hard problems: **races** (many schedulers or many requests chasing the same capacity) and **feedback** (the host's reported usage lags reality). Solutions: optimistic claims with version checks, a short-lived pending-claims ledger, and periodic reconciliation of claimed vs actual.

### 8.4 Live migration, conceptually

```
  Source host                                    Destination host
  ┌──────────┐   1. pre-copy RAM pages (loop)   ┌──────────┐
  │   VM     │ ───────────────────────────────► │  VM (paused, loading) │
  │ running  │   2. track dirtied pages, resend │          │
  │          │   3. converge? stop-and-copy     │          │
  │ (paused) │ ───── final state + devices ───► │ resume   │
  └──────────┘   4. switch network + storage    └──────────┘
        │             attachment, ARP/GARP
        └── 5. release source resources, update DB (exactly one owner)
```

Failure rule: until the destination is confirmed running **and** the DB records the new owner, the source remains the owner. Dual ownership is the worst outcome (two writers on one disk).

---

## 9. Network mental model

### 9.1 Underlay and overlay

```
              OVERLAY (tenant-visible)                      UNDERLAY (operator-owned)
   VPC-A 10.0.0.0/16        VPC-B 10.0.0.0/16               leaf-spine, L3 to the host
 ┌────────┐   ┌────────┐   ┌────────┐                      ┌────────────────────────┐
 │ VM a1  │   │ VM a2  │   │ VM b1  │   same IPs, no clash │  spine  spine  spine   │
 └───┬────┘   └───┬────┘   └───┬────┘                      │   │ ╲  ╱ │ ╲  ╱ │      │
     │ vNIC       │            │                           │  leaf   leaf   leaf    │
 ┌───┴────────────┴────┐   ┌───┴──────────┐                │   │ ECMP │      │      │
 │ Host 1: vSwitch     │   │ Host 2: vSw  │◄══ VXLAN/Geneve tunnel (VNI = VPC id) ══►│
 │ (OVS/OVN, flows)    │   │              │                └────────────────────────┘
 └─────────────────────┘   └──────────────┘
```

- The **overlay** gives each tenant an isolated virtual network with their own address space; packets are encapsulated (VNI identifies the VPC).
- The **underlay** is a plain, routed fabric with ECMP. Keep it boring.
- **MTU math** is a recurring source of outages: encapsulation adds ~50 bytes (VXLAN over IPv4), so the underlay MTU must be larger than the tenant MTU or you get fragmentation and silent black holes.

### 9.2 Where a packet is decided

```
 VM ─► virtio ─► host vSwitch pipeline ─► [ ACL / security group (conntrack) ]
                                        ─► [ L2 lookup / L3 route / NAT ]
                                        ─► encapsulate ─► NIC ─► fabric ─► remote host ─► decap ─► VM
```

Control plane programs *flows* (or rules). Data plane applies them at line rate. When connectivity breaks, ask: **is the intended policy wrong (control), or is correct policy not installed yet (propagation), or installed but broken (data)?** Three different fixes.

### 9.3 Network services summary

| Service | Mental model | Classic failure |
|---|---|---|
| IPAM | Allocator with uniqueness invariant per subnet | Leaked IPs after failed create; duplicate allocation |
| Security groups | Stateful allow rules, enforced per port | conntrack table exhaustion; rule-explosion |
| Routing / NAT | Virtual routers, SNAT for egress, DNAT for floating IPs | Asymmetric routes, port exhaustion |
| DHCP / metadata | Link-local services per subnet/host | Metadata service as a thundering herd at boot storms |
| Load balancing | L4 (fast, DSR/IPVS) vs L7 (smart, Envoy) as a managed service | Health-check flapping, connection draining |

---

## 10. Storage mental model

### 10.1 Block volume architecture

```
   Control plane                       Data plane
 ┌────────────────┐             ┌──────────────────────────────────┐
 │ Volume service │  create     │  Storage cluster (e.g. Ceph/RBD) │
 │  (metadata,    │────────────►│   replicas / erasure-coded       │
 │   state, QoS,  │             │   across racks and AZs           │
 │   quota)       │  attach     └──────────────▲───────────────────┘
 └──────┬─────────┘                            │ network I/O
        │ instruct                             │
        ▼                          ┌───────────┴──────────┐
   ┌─────────┐   export/connect    │ Host: block client   │
   │  agent  │────────────────────►│ (krbd / NVMe-oF /    │──► virtio-blk ──► guest /dev/vda
   └─────────┘                     │  iSCSI initiator)    │
                                   └──────────────────────┘
```

### 10.2 Properties and trade-offs

| Property | Question to ask | Mechanism |
|---|---|---|
| Durability | How many failures lose data? | Replication / erasure coding across failure domains |
| Consistency | Can two hosts write the same volume? | Exclusive lock + fencing; multi-attach only for cluster-aware FS |
| Performance isolation | Does tenant A's I/O hurt tenant B? | Per-volume IOPS/bandwidth token buckets; `io.max` at the host |
| Snapshots / clones | How fast and how cheap? | Copy-on-write; crash-consistent vs application-consistent |
| Space efficiency | Thin provisioning risk? | Capacity accounting and alerts before the pool fills |
| Recovery impact | Does rebuild starve client I/O? | Rate-limit recovery; separate priorities |

### 10.3 The fencing problem (the single most important storage idea)

```
 Host A (believed dead, actually network-partitioned)   Host B (new owner)
        │ still writing to volume V                           │ attaches V, boots VM
        └──────────────► V ◄──────────────────────────────────┘
                      CORRUPTION (two writers)

 Fix: before B attaches, FENCE A: revoke A's lock/credential at the storage cluster
      (blocklist client, rotate key, break exclusive lock) so A's writes fail.
      Fencing must be enforced by the resource being protected, not by a polite message to A.
```

The same pattern applies to VM ownership, leader election and anything where "dead" might be "slow". Use **leases with fencing tokens**: the token increases on every ownership change and the resource rejects stale tokens.

---

## 11. Control-plane internals

### 11.1 Components and data flow

```mermaid
flowchart LR
    subgraph Edge
      GW[API gateway<br/>authN, rate limit, audit]
    end
    subgraph Control["Control plane (per region / cell)"]
      CS[Compute service]
      VS[Volume service]
      NS[Network service]
      IS[Image service]
      QS[Quota service]
      SCH[Scheduler]
      WF[Workflow engine]
      IAM[IAM / token service]
    end
    subgraph State
      PG[(Postgres<br/>source of truth)]
      K[[Kafka<br/>events and usage]]
      OBJ[(Object store<br/>images, backups)]
    end
    subgraph Hosts
      AG1[Node agent]
      AG2[Network agent]
      AG3[Storage agent]
    end
    GW --> CS & VS & NS & IS
    CS --> SCH
    CS --> QS
    CS --> WF
    CS --> PG
    VS --> PG
    NS --> PG
    CS -. outbox .-> K
    VS -. outbox .-> K
    K --> MET[Metering pipeline]
    CS -->|idempotent commands| AG1
    NS --> AG2
    VS --> AG3
    AG1 -->|heartbeats, state| CS
    IS --> OBJ
    GW --> IAM
```

### 11.2 Where state lives

| Data | Home | Why |
|---|---|---|
| Resource records and state machines | Relational DB (per service or per cell) | Transactions, constraints, conditional writes |
| Cluster coordination, leases, small config | etcd or the DB | Strong consistency, watch semantics |
| Events and usage | Kafka via transactional outbox | Durable, replayable, decoupled |
| Images, snapshots, backups | Object store | Cheap, large, immutable |
| Host actual state | Host (agent-owned) + periodically reported | Closest to truth; never the only copy of desired state |
| Caches (placement, tokens) | Redis / in-memory | Performance only, always rebuildable |

**Rule:** one writer per piece of truth. Two services writing the same row is a design bug, not a performance problem.

### 11.3 Contracts between services

- **Commands are idempotent** and carry an ID (operation id + step id). Replays must be harmless.
- **Calls have deadlines and retry budgets** (bounded retries with jitter) to avoid retry storms.
- **Events are facts, not requests**: published via the outbox, consumed idempotently, ordered per resource key.
- **Every cross-service call is assumed to fail ambiguously**: a timeout means "unknown", not "failed". The caller must be able to ask "did it happen?" (a read or an idempotent retry).

---

## 12. Multi-tenancy, quota and metering

### 12.1 Tenant boundaries

```
  Layer            Isolation mechanism                       Break-glass failure mode
  ───────────────  ───────────────────────────────────────  ───────────────────────────
  API              project-scoped tokens, ABAC/RBAC           IDOR / missing ownership check
  Compute          VM boundary, jailer, seccomp, cgroups      VMM escape, side channels
  Network          VNI / VRF, per-port ACLs, anti-spoofing    Missing filter, shared L2
  Storage          Per-volume keys, access control, QoS       Shared pool noisy neighbour
  Control plane    Per-tenant rate limits and fairness        One tenant starves all
  Data at rest     Encryption per volume/tenant, KMS           Key mix-up, snapshot sharing
```

**Authorization checklist for every endpoint:** (1) who is the caller, (2) which project owns the object, (3) is the object ID guessable, (4) does the check happen on the *object*, not only on the route, (5) is it logged.

### 12.2 Quota: reserve, commit, release

```
   request ──► reserve(+N)  ── ok ──► do work ──► commit      (usage counted)
                  │                      │
               denied                  failed ──► release    (reservation freed)
                                           │
                                  crash ──► TTL expiry + reconciliation sweeper
```

Invariants: `used + reserved ≤ limit` under concurrency; every reserve is eventually committed or released; quota usage can always be **recomputed from resources** (the reconciliation job that catches drift).

### 12.3 Metering: usage must be provable

```
 resource state changes ─► outbox ─► Kafka ─► dedup + window ─► usage records ─► rating ─► invoice
        ▲                                                         │
        └────────── periodic reconciliation (inventory vs usage) ◄─┘
```

Billing correctness rules: events are idempotent (dedup key), late events are handled by a watermark policy, deletions stop the meter exactly once, and a nightly job compares "resources that existed" with "usage billed" and pages on mismatch.

---

## 13. Failure domains and static stability

### 13.1 Blast-radius ladder

```
 smallest ──────────────────────────────────────────────────────────────► largest
 process → VM → host → rack(ToR/PDU) → AZ → region → global control plane / DNS / IAM
   │         │     │       │             │      │
   │         │     │       │             │      └ cells reduce this inside a region
   │         │     │       │             └ spread replicas and capacity across AZs
   │         │     │       └ anti-affinity at rack level; ToR redundancy
   │         │     └ evacuate + fence; failure detectors with hysteresis
   │         └ restart/rebuild policies; health checks
   └ supervisors, crash-only design
```

### 13.2 Cells (shuffle-sharding mindset)

```
                 ┌──────── Global router / cell map ────────┐
                 │  tenant → cell assignment (stable)        │
                 └───────┬──────────────┬──────────────┬─────┘
                         ▼              ▼              ▼
                   ┌─────────┐    ┌─────────┐    ┌─────────┐
                   │ Cell 1  │    │ Cell 2  │    │ Cell 3  │   each: full control plane
                   │ API+DB+ │    │ API+DB+ │    │ API+DB+ │   + a slice of hosts
                   │ hosts   │    │ hosts   │    │ hosts   │   bad deploy/query hits 1/N
                   └─────────┘    └─────────┘    └─────────┘
```

Cells limit the blast radius of bad deploys, poison requests and noisy tenants. Cost: cross-cell operations and rebalancing are harder, so keep the global layer thin and almost stateless.

### 13.3 Static stability

> The system should keep serving its steady-state workload **without** needing to make control-plane calls or scale up at the moment of a failure.

Examples: pre-provision spare capacity per AZ so an AZ loss does not need a scheduler to find space under stress; let host agents run last-known-good config when the control plane is unreachable; make failover decisions at the data plane using pre-distributed state.

### 13.4 Failure-detector discipline

- A missed heartbeat means "unknown", not "dead".
- Use hysteresis (N misses over T seconds) and a second signal (e.g. storage lease, switch port status) before declaring a host dead.
- **Never act destructively (restart VMs elsewhere) before fencing.** Fence first, then recover.
- Rate-limit automated recovery. A mass false-positive (network blip) must not trigger a mass evacuation.

---

## 14. Operations: how it changes safely

```
   code/config change
        │
        ▼
   unit + integration + simulation tests
        │
        ▼
   canary cell / canary hosts (1%) ──► bake with SLO gates ──► 10% ──► 50% ──► 100%
        │                                  │
        └── automatic rollback on burn-rate alert, error-rate or latency regression
```

| Concern | Practice |
|---|---|
| DB schema | Expand → migrate → contract; never lock hot tables; version skew tolerated |
| API compatibility | Additive changes only inside a version; deprecation policy with telemetry |
| Agent upgrades | Agents survive restarts without killing VMs; N and N-1 control-plane compatibility |
| Host patching | Live patch or drain + migrate; kernel upgrades in waves per rack/AZ |
| Capacity | Forecast from demand and lead time; watch stranded capacity; keep failure headroom |
| Runbooks | Every alert links to one; every outage adds or fixes one |

---

## 15. Observability map: what to measure where

| Layer | Golden signals | Questions it answers |
|---|---|---|
| API edge | Request rate, error %, latency by endpoint and tenant | Are customers failing? Is one tenant dominating? |
| Operations | Success rate, time-to-complete, stuck count by state | Are creates finishing? Where do they stall? |
| Scheduler | Placement latency, rejection rate, fragmentation, claim conflicts | Is capacity usable? |
| Node agent | Command latency, reconcile loop lag, drift count | Do hosts match intent? |
| Data plane | Steal, throttling, packet drops, disk latency p99, retransmits | Is the customer's workload healthy? |
| Billing | Usage lag, duplicate rate, reconciliation delta | Is revenue correct? |

Two SLO families (they differ): **control-plane SLOs** (API availability, operation success and latency, e.g. "99% of instance creates become ACTIVE in under N seconds") and **data-plane SLOs** (instance availability, I/O latency, packet loss). Tracing must follow the **operation id** across services, agents and events.

---

## 16. Design invariants (memorise these)

1. **The DB records intent; hosts hold reality; reconcilers connect them.**
2. **Every mutating call is idempotent and every ambiguous result is re-checkable.**
3. **Exactly one owner** per resource at any time (VM on a host, volume writer, IP, lease). Enforce with fencing tokens, not hope.
4. **Never destroy before you fence; never delete before you can reconstruct.**
5. **Every non-terminal state has an owner and a timeout.**
6. **Quota and billing can be recomputed from inventory.** Counters are caches.
7. **The data plane keeps running when the control plane is down.**
8. **A timeout is not a failure.** It is an unknown.
9. **Retries are budgeted;** unbounded retries are outages in disguise.
10. **Blast radius is a design input,** shrunk with cells, canaries and AZ spread.
11. **Per-tenant limits everywhere** (API, queue, scheduler, storage). Fairness is a feature, not an optimisation.
12. **Every incident ends with a systemic fix** (a new invariant, test, alert, or guard rail), not just a patch.

---

## 17. Failure catalogue (quick pattern recognition)

| Symptom | Likely cause | First check | Chapter |
|---|---|---|---|
| Instances stuck in `BUILD` / `STARTING` | Lost agent message, no timeout, reconciler gap | Operation row age, agent logs, host heartbeat | `compute-service-and-vm-lifecycle` |
| VM running on two hosts | Evacuation without fencing | Storage lock owner, instance host field | `leases-fencing-leader-election` |
| Orphaned volumes / IPs | Failed create without compensation | Resources with no live owner | `resource-model-and-state-machines` |
| Quota says full but nothing is used | Leaked reservations | Reservations older than TTL, recompute usage | `quota-and-metering-billing` |
| New VMs fail, old ones fine | Scheduler/DB/API outage | Placement errors, DB health, queue depth | `scheduler-and-placement` |
| Random packet loss across tenants | MTU mismatch, ECMP hash issue, conntrack full | `ip -s link`, MTU path test, conntrack count | `networking-deep`, `network-service` |
| Latency spikes for neighbours | Noisy neighbour, CPU steal, shared storage queue | `cpu.pressure`, steal time, volume QoS | `cgroups-v2-and-resource-isolation` |
| Boot storm overwhelms metadata/DHCP | Synchronised reboot after event | Request rate on metadata service | `network-service` |
| Control-plane brownout after a deploy | Bad canary, thundering herd after restart | Burn-rate alerts, retry rate, DB connections | `upgrades-and-rollouts` |
| Billing mismatch | Duplicate/lost events, missing delete event | Reconciliation delta report | `quota-and-metering-billing` |

---

## 18. Mapping to real systems

| Concept | OpenStack | AWS (public names) | Kubernetes analogue |
|---|---|---|---|
| Compute API | Nova | EC2 | Pod / KubeVirt VM |
| Scheduler | nova-scheduler + Placement | Internal placement | kube-scheduler |
| Node agent | nova-compute | Nitro host components | kubelet |
| Network | Neutron (OVS/OVN) | VPC | CNI + NetworkPolicy |
| Block storage | Cinder (Ceph/LVM) | EBS | CSI + PV/PVC |
| Images | Glance | AMI | Container registry |
| Identity | Keystone | IAM | RBAC + ServiceAccounts |
| Orchestration | Heat | CloudFormation | Controllers, Helm |
| Bare metal | Ironic | Metal instances | Cluster API + metal provider |
| Quotas | Per-project quotas | Service quotas | ResourceQuota |

The names differ; the shapes (resource model, scheduler, agent, reconciler, fencing, metering) are the same. Learning one system deeply transfers to all.

---

## 19. Orders of magnitude (calibrate your intuition)

These are rough ranges for reasoning, not specifications. Measure your own system.

| Quantity | Typical range |
|---|---|
| Hosts per cell | Hundreds to a few thousand |
| Instances per host | Tens to a couple of hundred (microVMs can be higher) |
| API create → instance running | Seconds (cached image, microVM) to minutes (large image, cold host) |
| Heartbeat interval / failure-detection time | Seconds / tens of seconds to minutes (hysteresis) |
| Live migration of a busy VM | Seconds to minutes; downtime ideally sub-second to a few seconds |
| Network round trip in-AZ | Sub-millisecond |
| Network round trip cross-region | Tens to hundreds of ms |
| Block I/O latency (network NVMe class) | Hundreds of µs to a few ms |
| Overlay encapsulation overhead (VXLAN/IPv4) | ~50 bytes per packet |
| Control-plane DB write rate | Hundreds to low thousands per second per cell |

Use them to catch impossible designs fast (for example, a design needing a synchronous cross-region call in the create path).

---

## 20. The five questions for any IaaS design

Ask these in every design review, interview, and RFC.

1. **Where is the truth, and who is the single writer?**
2. **What happens if this step times out, repeats, or runs twice?**
3. **What is the blast radius, and what limits it?**
4. **What keeps running if the control plane disappears?**
5. **How do we know it is correct** (reconciliation, invariants, alerts), **and how do we roll it back?**

If a design cannot answer all five concisely, it is not ready.

---

## 21. Where to go next

| If you want to… | Read |
|---|---|
| Understand the host and hypervisor | `02-os-and-virtualization/*` |
| Understand packets, overlays and SDN | `03-networking/*` |
| Understand block storage | `04-storage/*` |
| Build the control plane | `09-iaas-control-plane/*` |
| Get the distributed-systems tools | `06-distributed-systems/*` |
| Practise design interviews | `12-system-design-case-studies/*` |
| Follow a structured plan | `00-start-here/roadmap.md` |
