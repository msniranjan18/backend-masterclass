# Roadmap

Three career tracks, one shared foundation. Pick a track, follow its phases, and use the chapter links to know what to read or write in this book.

| Track | Target role | Core bet |
|---|---|---|
| **A** | Staff Backend Engineer (Go), IaaS | Own the design of a cloud control plane and its failure modes |
| **B** | Senior Platform Engineer (Go) | Build the internal platform other engineers run on (K8s, operators, golden paths) |
| **C** | Senior AI Platform Engineer | Run LLM and GPU workloads reliably, cheaply and safely at scale |

The tracks overlap heavily. About 60% of the work (Go, Linux, networking, Kubernetes, distributed systems, reliability) is shared, so you can start with the common core and branch.

---

## 1. How to use this roadmap

- **Status legend** for chapters: `[exists]` already written in this repo, `[extend]` exists but needs new sections, `[new]` still to write.
- **Depth over breadth.** For every topic, aim to reach three levels: (1) explain it on a whiteboard, (2) implement a small version in Go, (3) describe how it fails in production.
- **Proof of work.** Each phase ends with a deliverable (a chapter, a repo, a design doc). Publishing these is the point of this repo.
- **Time budget.** Phases assume about 10 hours per week. Double the pace and you halve the calendar time; the order stays the same.

### Self-assessment scale

| Level | Meaning |
|---|---|
| L1 | I have used it |
| L2 | I can explain how it works |
| L3 | I can debug it in production |
| L4 | I can design it and defend the trade-offs |

Staff and Architect roles are judged mainly on **L4** in two or three areas and **L3** across the rest. Rate yourself in the skills matrix in section 9 and revisit it every quarter.

---

## 2. Shared foundation (all tracks, Months 0–3)

Goal: close the gaps that every track depends on.

### Phase 0: Go mastery (weeks 1–6)

| Topic | Chapter | Status | Deliverable |
|---|---|---|---|
| Scheduler, channels, select, sync/context | `01-golang/concurrency/*` | `[exists]` | Re-run the interview scenarios without notes |
| GC, escape analysis, memory leaks | `01-golang/runtime-and-memory/*` | `[exists]` | Fix a real leak with pprof and write it up |
| Benchmarking and profiling | `01-golang/performance/*` | `[exists]` | Add tracing and PGO sections |
| Interfaces, generics, maps, slices internals | `01-golang/language-internals/*` | `[new]` | 4 short pages with `unsafe`/assembly evidence |
| Package layout, errors, `slog`, config, graceful shutdown | `01-golang/engineering-practices/*` | `[new]` | A template service repo you reuse everywhere |
| Syscalls, netlink, cgroups from Go | `01-golang/systems-programming/*` | `[new]` | Go tool that creates a veth pair + netns |

Exit criteria: you can review a Go PR for concurrency bugs, allocation hot spots, and shutdown correctness in under 30 minutes.

### Phase 1: Systems fundamentals (weeks 7–12)

| Topic | Chapter | Status |
|---|---|---|
| Linux internals, systemd, cgroups v2 | `02-os-and-virtualization/linux-os`, `cgroups-v2-and-resource-isolation` | `[exists]` / `[new]` |
| Virtual memory, NUMA, I/O (epoll, io_uring) | `02-os-and-virtualization/os-and-hypervisor-fundamentals` | `[exists]` |
| Networking from wire to overlay | `03-networking/networking`, `networking-deep` | `[exists]` |
| Docker and container internals | `05-containers-and-kubernetes/docker/*` | `[exists]` |
| Kubernetes internals | `05-containers-and-kubernetes/kubernetes/*` | `[exists]` |

Exit criteria: given a slow or failing pod/VM, you can say which layer (app, cgroup, kernel, NIC, fabric) is responsible and prove it with a command.

### Phase 2: Distributed-systems core (weeks 9–16, overlaps Phase 1)

| Topic | Chapter | Status |
|---|---|---|
| Raft, 2PC, time and clocks | `06-distributed-systems/consensus-raft-paxos`, `time-clocks-ordering` | `[extend]` (extract from `database-advance`) |
| Idempotency, retries, hedging | `06-distributed-systems/idempotency-and-retries` | `[new]` |
| Leases, fencing, leader election | `06-distributed-systems/leases-fencing-leader-election` | `[new]` |
| Backpressure, load shedding, fairness | `06-distributed-systems/backpressure-and-rate-limiting` | `[new]` |
| Reliability basics: SLOs, burn-rate alerts | `10-reliability-and-observability/slo-sli-error-budgets` | `[new]` |

Reading: *Designing Data-Intensive Applications* (Kleppmann), the Raft paper, Google SRE Book (SLO, overload, cascading-failure chapters), AWS Builders' Library articles on retries, timeouts and static stability.

Exit criteria: you can design a retry policy, a lease-based leader election and an idempotent API for a multi-step operation, and explain what breaks if any clock or message assumption is wrong.

---

## 3. Track A: Staff Backend Engineer (Go), IaaS

**What the role actually is.** You are accountable for the architecture of one or more control-plane services (compute, volume, network, image, quota), for their correctness under partial failure, and for steering several teams toward a coherent design. The signal is judgment: what not to build, what to migrate, where the risk is.

### Capability map

| Area | Target level | Where it lives |
|---|---|---|
| Control-plane architecture (state machines, reconciliation vs workflow) | L4 | `09-iaas-control-plane/architecture-overview`, `resource-model-and-state-machines` |
| VM lifecycle, live migration, host evacuation | L4 | `09-iaas-control-plane/compute-service-and-vm-lifecycle`, `02-os-and-virtualization/live-migration` |
| Scheduler and placement | L4 | `09-iaas-control-plane/scheduler-and-placement` |
| Node agent design | L4 | `09-iaas-control-plane/node-agent-design` |
| Block storage, snapshots, QoS | L3–L4 | `04-storage/*`, `09-iaas-control-plane/volume-service` |
| SDN, VPC, security groups | L3–L4 | `03-networking/*`, `09-iaas-control-plane/network-service` |
| Quota, metering, billing correctness | L4 | `09-iaas-control-plane/quota-and-metering-billing` |
| Cloud API design (LROs, idempotency, versioning) | L4 | `08-api-design/cloud-api-design` |
| Multi-tenancy, IAM, isolation | L3 | `09-iaas-control-plane/iam-and-multi-tenancy`, `11-security/*` |
| Data stores (Postgres, etcd, Kafka) | L3 | `07-data-and-messaging/*` |
| Cells, failure domains, DR | L4 | `06-distributed-systems/cell-based-architecture-and-failure-domains`, `multi-region-and-dr` |
| Staff skills (RFCs, strategy, migrations) | L4 | `13-staff-engineering/*` |

### Phases

**A1: Control-plane fundamentals (Months 3–5)**
- Write `09-iaas-control-plane/architecture-overview`, `resource-model-and-state-machines` and `compute-service-and-vm-lifecycle`.
- Content to cover: sync API vs async worker, a `status` + `task_state` model, optimistic locking, soft delete, rollback on partial failure, stuck-in-`BUILD` recovery, orphan detection and garbage collection.
- **Project:** `mini-iaas`, a small Go control plane. API server, Postgres state, a worker that provisions Firecracker or KVM microVMs through a node agent. Required properties: idempotent create, resumable operations, a reconciler that fixes drift.

**A2: Placement, node agent and data plane (Months 5–7)**
- Write `scheduler-and-placement`, `node-agent-design`, `live-migration`, `firecracker-and-microvms`.
- Content: filter/weigh pipeline, bin-packing vs spreading, NUMA/hugepage/GPU awareness, optimistic claims and placement races, heartbeats, fencing on host failure (the double-boot problem), safe agent upgrades.
- **Project:** add a scheduler service to `mini-iaas` with a simulator that replays synthetic fleet workloads and reports utilisation, fragmentation and rejection rate for each policy.

**A3: Storage, network, quota (Months 7–9)**
- Write `04-storage/*` (block, Ceph, NVMe-oF, snapshots/QoS), `03-networking/sdn-ovs-ovn`, `vpc-design`, `quota-and-metering-billing`.
- Content: attach/detach flow and fencing, CoW clones, per-volume token-bucket QoS, overlay MTU math, security-group enforcement via conntrack/ACLs, reservation-based quota, usage-event pipelines with reconciliation.
- **Project:** a quota service with reserve/commit/release semantics, plus a metering pipeline (Kafka, dedup, reconciliation against ground truth) with a test that injects duplicates and loss.

**A4: Reliability, security, API (Months 9–10)**
- Write `08-api-design/cloud-api-design`, `10-reliability-and-observability/*`, `11-security/*`.
- Content: AIP-style resources, long-running operations, pagination tokens, per-tenant rate limits, control-plane vs data-plane SLOs, tracing a VM-create across services, hypervisor-host threat model, KMS and secrets, audit logs.

**A5: Design cases and staff behaviours (Months 10–12)**
- Write all six `12-system-design-case-studies/*` and `13-staff-engineering/*`.
- Each case uses the same template: requirements and scale numbers, API, data model, components, critical flows, failure modes, capacity math, trade-offs, what to cut for v1.
- Write two real RFCs from your own experience (for example, a migration or a reliability improvement) using the ADR template in `13-staff-engineering/writing-rfcs-and-adrs`.

### Staff-level signals to build

- You can state the **blast radius** of every component and have a plan to shrink it.
- You can explain **why** a design is event-driven, workflow-based or reconciler-based, and when you would switch.
- You have driven at least one **cross-team migration** from proposal to completion, with a deprecation plan.
- You can reduce a messy outage to a small set of **systemic fixes**, not just a patch.
- You write documents that other teams adopt without you in the room.

### Interview prep for Track A

- System design: the six case studies, each practised aloud in 45 minutes with capacity math.
- Deep dives: "How does live migration converge?", "How do you prevent two hosts from running the same VM?", "How do you make quota correct under concurrent creates?", "Design idempotent create for a multi-resource operation."
- Behavioural: three stories each on influencing without authority, a design you reversed, an incident you led.

### Reading list (Track A)

Borg, Omega and Kubernetes papers; Firecracker paper; AWS Nitro and "Static stability" posts; Spanner; Ceph and CRUSH papers; OpenStack Nova/Neutron/Cinder architecture docs; *Software Engineering at Google* (selected chapters); *Staff Engineer* (Will Larson) and *The Staff Engineer's Path* (Tanya Reilly).

### Done when

- `09-iaas-control-plane/*` and `12-system-design-case-studies/*` are published and consistent with each other.
- `mini-iaas` runs end to end with a demo and a failure-injection test suite.
- You have rated L4 on at least control-plane architecture, scheduling, and one of storage or networking.

---

## 4. Track B: Senior Platform Engineer (Go)

**What the role actually is.** You build the internal platform: clusters, controllers, deployment paths, developer tooling, and the paved road other teams use. Success is measured by adoption, reliability of the platform, and time saved for product engineers.

### Capability map

| Area | Target level | Where it lives |
|---|---|---|
| Kubernetes internals (API server, etcd, scheduler) | L4 | `05-containers-and-kubernetes/kubernetes/*` |
| Controllers, operators, informers | L4 | `controllers-operators`, `indexers-and-informers` |
| CRD API design and versioning | L4 | `controllers-operators` `[extend]` |
| Multi-cluster, multi-tenancy | L3–L4 | `k8s-scale-and-multi-cluster` |
| Cluster lifecycle (Cluster API, upgrades) | L3 | `cluster-api-and-kubevirt` |
| Networking (CNI, eBPF, Gateway API) | L3 | `03-networking/*`, `kubernetes-deep` |
| CI/CD, GitOps, supply chain | L3 | `11-security/supply-chain-security` `[new]` |
| Observability stack | L3–L4 | `10-reliability-and-observability/*` |
| Cost and capacity | L3 | `capacity-planning`, `13-staff-engineering/cost-and-efficiency` |
| Developer experience and platform product thinking | L3 | New: `13-staff-engineering/platform-as-a-product` |

### Phases

**B1: Controller engineering (Months 3–5)**
- Extend `controllers-operators` with: API conventions (conditions, `observedGeneration`, status patterns), CRD versioning and conversion webhooks, admission (validating/mutating, CEL policies), finalizer and ownership pitfalls, testing with `envtest`, and a section on scaling a controller (sharding, rate limits, informer memory).
- **Project:** `platform-operator`, an operator offering a "Database as a Service" or "Environment as a Service" CRD. Requirements: leader election, status conditions, drift correction, e2e tests, metrics and events, safe deletion.

**B2: Cluster lifecycle and scale (Months 5–7)**
- Write `cluster-api-and-kubevirt` and `k8s-scale-and-multi-cluster`. Content: Cluster API providers, fleet upgrades with canaries and rollback, etcd sizing and defragmentation, API Priority and Fairness, large-cluster scheduler tuning, multi-cluster service discovery and failover.
- **Project:** a fleet manager that upgrades N kind clusters in waves with automated health gates.

**B3: Delivery, policy and security (Months 7–9)**
- Write a GitOps chapter (Argo CD / Flux), policy-as-code (Kyverno / OPA Gatekeeper / ValidatingAdmissionPolicy), supply-chain security (SBOM, signing with Sigstore, provenance), workload identity (SPIFFE/SPIRE), secrets (External Secrets, KMS).
- **Project:** a "golden path" repo: one command creates a service with CI, signed images, policy checks, dashboards, alerts and a runbook.

**B4: Observability and reliability (Months 9–10)**
- Fill `prometheus-and-grafana` and write `opentelemetry-tracing-logging`, `slo-sli-error-budgets`, `incident-response-and-postmortems`, `chaos-and-game-days`.
- **Project:** SLO-as-code pipeline: CRD for an SLO, generating burn-rate alerts and dashboards automatically.

**B5: Platform as a product (Months 10–12)**
- Write `13-staff-engineering/platform-as-a-product`: user research with internal teams, adoption metrics, deprecation policy, self-service vs ticket ops, cost showback, on-call load as a design input.
- Prepare two case studies: "design an internal developer platform for 200 engineers" and "migrate 100 services to a new cluster without downtime".

### Senior-level signals

- You treat the platform as a **product** with users, roadmap and metrics.
- You can explain why a controller is **level-triggered** and design for missed events and restarts.
- You prevent your own outages: policy guards, canaries, safe rollouts, backoff in every loop.
- Teams adopt your tooling voluntarily because the paved road is faster than the alternative.

### Interview prep for Track B

- Deep dives: "Walk through `kubectl apply` to a running pod", "What happens when etcd is slow?", "Design a controller that manages external cloud resources", "How do you upgrade 50 clusters safely?"
- Practical: be ready to write a reconciler live, including idempotency, requeue strategy and status updates.

### Certifications (optional, useful as ATS signals)

CKA first (hands-on and respected), CKS if you lean to security. A cloud associate certification only if a target employer asks for it.

### Done when

- `platform-operator` and the golden-path repo are public, with CI and docs.
- Kubernetes, operators and observability chapters are rated L4 and have outage playbooks.

---

## 5. Track C: Senior AI Platform Engineer

**What the role actually is.** You build the infrastructure that lets other teams train, fine-tune, serve and evaluate models and agents: GPU capacity and scheduling, inference serving, data and vector layers, gateways, guardrails, evaluation, and cost control. Your focus (LLM applications and platform, not training research) matches the market for this role: most teams need people who can run inference reliably and cheaply and give application teams a safe, observable way to ship LLM features.

### Capability map

| Area | Target level | Where it lives |
|---|---|---|
| GPU and accelerator fundamentals (memory, interconnect, MIG, time-slicing) | L3 | `14-ai-platform/gpu-and-accelerator-fundamentals` |
| GPU scheduling on Kubernetes (device plugins, Kueue, gang scheduling, topology) | L4 | `14-ai-platform/gpu-scheduling-on-kubernetes` |
| Inference serving (vLLM, batching, KV cache, quantisation) | L4 | `14-ai-platform/llm-inference-serving` |
| Model serving platform (KServe, autoscaling, canary, rollback) | L3–L4 | `14-ai-platform/model-serving-platform` |
| LLM gateway (routing, caching, rate limits, fallbacks, spend control) | L4 | `14-ai-platform/llm-gateway` |
| RAG platform (ingestion, chunking, vector stores, hybrid search) | L3–L4 | `14-ai-platform/rag-platform` |
| Agent platform (tools, MCP, state, workflows, sandboxing) | L3–L4 | `14-ai-platform/agent-platform` |
| Evaluation and observability for LLM systems | L4 | `14-ai-platform/llm-evals-and-observability` |
| Safety, guardrails, data governance, multi-tenancy | L3 | `14-ai-platform/safety-and-governance` |
| Training and fine-tuning infrastructure (Ray, distributed jobs, checkpoints) | L2–L3 | `14-ai-platform/training-and-finetuning-infra` |
| Cost, capacity and FinOps for GPUs | L3–L4 | `14-ai-platform/gpu-cost-and-capacity` |

Add `14-ai-platform/` to `SUMMARY.md` as a new section after `13-staff-engineering`.

### Phases

**C1: LLM application fundamentals (Months 3–5)**
- Learn the concepts in Python first (it is where the tools, tutorials and papers are), then rebuild the important pieces in Go: tokenisation and context windows, prompting and structured output, tool calling, embeddings and retrieval, evaluation basics, LangChain/LangGraph concepts.
- Go-native tooling to know: official provider SDKs, OpenAI-compatible HTTP clients, `langchaingo`, and writing your own thin client with retries, streaming (SSE) and cancellation.
- **Project:** `llm-gateway-go`: an OpenAI-compatible reverse proxy in Go. Features: provider routing and fallback, per-tenant API keys and rate limits (tokens/minute, not just requests), streaming pass-through with backpressure, request/response logging with redaction, token and cost accounting, semantic or exact-match caching.

**C2: Inference serving (Months 5–7)**
- Study how modern servers work: continuous batching, paged KV cache, prefix caching, speculative decoding, tensor/pipeline parallelism, quantisation trade-offs, prefill/decode disaggregation. Read the vLLM paper and docs; benchmark yourself.
- Learn the metrics: time to first token, inter-token latency, throughput per GPU, queue time, KV cache utilisation, tokens per dollar.
- **Project:** deploy an open-weight model on a GPU (rented, spot where possible) behind your gateway. Produce a benchmark report: latency and throughput at different concurrency levels, batch settings and quantisation, with cost per million tokens.

**C3: GPU scheduling on Kubernetes (Months 7–9)**
- Leverage your Kubernetes and operator skills: device plugins, GPU Operator, MIG and time-slicing, topology-aware placement (NVLink/PCIe/NUMA), gang scheduling and quotas (Kueue, Volcano), preemption policies, node autoscaling for GPUs, cold-start reduction (image pre-pull, model weight caching, lazy loading).
- **Project:** `gpu-queue-operator`: a controller that admits batch and inference jobs against per-team GPU quotas with fair sharing and preemption. Simulator included. This is the same skill set as Track A's scheduler, aimed at accelerators, which makes it your strongest differentiator.

**C4: RAG, agents and evals (Months 9–10)**
- RAG platform: ingestion pipelines, chunking strategies, embedding model versioning and re-indexing, vector store choices (pgvector first, then a dedicated store when scale demands), hybrid search and re-ranking, access control on retrieved documents.
- Agent platform: tool registries and MCP servers, durable execution for long-running agents (reuse your saga and workflow chapters), sandboxed code execution (Firecracker/gVisor, which links to your IaaS knowledge), human-in-the-loop checkpoints, budget and loop limits.
- Evals: golden datasets, LLM-as-judge with calibration, regression gates in CI, online sampling, tracing (OpenTelemetry GenAI conventions, Langfuse or similar).
- **Project:** an "agent runtime" service: submit an agent run, execute tools in sandboxed microVMs, persist every step, resume after crash, enforce per-run token and time budgets, emit traces.

**C5: Governance, cost and platform product (Months 10–12)**
- Safety and governance: PII redaction, prompt-injection mitigations, tenant data isolation, audit logging, model and prompt versioning, provider data-retention terms.
- FinOps: cost per request and per tenant, cache hit economics, model routing by difficulty, spot/on-demand mix, utilisation targets.
- Prepare case studies: "design an LLM gateway for 500 internal teams", "design multi-tenant GPU scheduling", "design a RAG platform with document-level ACLs", "design an agent execution platform".

### Senior-level signals

- You can reason about **tokens, latency and dollars** together and show data.
- You know which problems need a bigger model, a better retrieval step, or a better eval, and you can prove it.
- You build with **failure in mind**: provider outages, rate limits, partial streams, runaway agents, poisoned documents.
- You can speak with ML engineers and with infra engineers, and translate between them.

### Interview prep for Track C

- System design: the four case studies above.
- Deep dives: "How does continuous batching improve throughput?", "Why does KV cache dominate memory?", "How do you autoscale inference when cold start is minutes?", "How do you evaluate a RAG system without labelled data?", "How do you stop a runaway agent?"
- Be ready to show a benchmark and a trace from your own projects.

### Reading and learning list (Track C)

vLLM / PagedAttention paper, FlashAttention overview, *Efficient Memory Management for LLM Serving*, Anthropic and OpenAI engineering posts on agents and tool use, DeepLearning.AI short courses (LangGraph, evals, RAG), LangChain Academy, KServe and Kueue docs, Ray docs, OpenTelemetry GenAI semantic conventions, MCP specification.

Because this field moves quickly, re-check tool and framework choices every quarter and note the date in each chapter.

### Done when

- `llm-gateway-go`, the inference benchmark report, `gpu-queue-operator` and the agent runtime are public, each with a README, architecture diagram and numbers.
- `14-ai-platform/*` chapters are published with at least one outage playbook each (OOM from KV cache growth, GPU node failure mid-job, provider outage, cost spike).

---

## 6. Track comparison and shared work

| Skill | A: IaaS Staff | B: Platform Senior | C: AI Platform Senior |
|---|---|---|---|
| Go depth | Essential | Essential | Essential (gateway, operators, runtimes) |
| Linux / virtualization | Core | Useful | Useful (GPU hosts, sandboxes) |
| Networking | Core | Core | Useful |
| Kubernetes and operators | Useful (K8s-as-IaaS) | Core | Core |
| Scheduling | Core | Useful | Core (GPU queues) |
| Storage | Core | Useful | Useful (weights, vector stores) |
| Distributed systems | Core | Core | Core |
| Observability and SLOs | Core | Core | Core (plus evals) |
| ML / LLM knowledge | Not needed | Not needed | Core (applied, not research) |
| Product and org influence | Core (Staff) | Core | Core |

**Highest-leverage combination for your profile:** Track A as the main spine, with Track C as the differentiator. A Go engineer who understands VM isolation, scheduling, quotas and fencing is unusually well placed to build GPU scheduling, sandboxed agent execution and multi-tenant inference platforms. Track B is mostly covered by the shared foundation and A2/A3.

---

## 7. Twelve-month calendar (suggested, combined path)

| Months | Focus | Output |
|---|---|---|
| 0–1.5 | Go mastery (Phase 0) | Service template, 4 language-internals pages, systems-programming demo |
| 1.5–3 | Systems + distributed core (Phases 1–2) | Distributed-systems chapters 1–4, SLO chapter, housekeeping PR on this repo |
| 3–5 | A1 control plane + C1 LLM fundamentals | `mini-iaas` v1, `llm-gateway-go` v1 |
| 5–7 | A2 scheduler/node agent + C2 inference serving | Scheduler simulator, inference benchmark report |
| 7–9 | A3 storage/network/quota + C3 GPU scheduling | Quota + metering service, `gpu-queue-operator` |
| 9–10 | A4 API/reliability/security + B3/B4 highlights + C4 agents/evals | Cloud API chapter, SLO-as-code, agent runtime |
| 10–12 | A5 case studies + C5 governance + interview sprint | 6 + 4 design cases, 2 RFCs, mock interviews |

Cadence that works: a 3-week build, 1-week write-up and polish cycle. If you slip a month, cut scope within a phase, not the write-ups.

---

## 8. Interview and job-search track (runs in parallel from Month 4)

1. **Coding:** 2–3 medium problems per week, in Go, with a focus on concurrency and graph/heap/interval patterns. Keep a short log of patterns you missed.
2. **System design:** one case study every two weeks, written down, with capacity math, then spoken aloud against a timer.
3. **Core CS and systems:** use the quizzes in this book. Add short quizzes for networking, OS and distributed systems.
4. **Behavioural:** keep a story bank (situation, your decision, result, what you would change) of at least 10 stories mapped to leadership themes.
5. **Visibility:** pin this repo and the three flagship projects; write one short post per phase; ask for referrals at companies where the target team's work matches a project you built.
6. **Target list:** product companies whose problems match your projects (cloud, infra, developer-platform and AI-infrastructure teams). Tailor the top project and the system-design case to each.

---

## 9. Skills matrix (copy, fill in, review quarterly)

Rate each 1–4 using the scale in section 1.

| Skill | Today | 6 months | 12 months | Evidence (chapter / project / incident) |
|---|---|---|---|---|
| Go concurrency and runtime | | | | |
| Go performance and profiling | | | | |
| Linux internals and cgroups | | | | |
| KVM / Firecracker | | | | |
| Networking and SDN | | | | |
| Block storage and Ceph | | | | |
| Kubernetes internals | | | | |
| Controllers and operators | | | | |
| Raft, leases, fencing | | | | |
| Idempotency, sagas, workflows | | | | |
| Scheduling and placement | | | | |
| Quota, metering, billing | | | | |
| Cloud API design | | | | |
| Postgres and etcd | | | | |
| Kafka and eventing | | | | |
| Observability and SLOs | | | | |
| Security and tenant isolation | | | | |
| GPU scheduling | | | | |
| LLM inference serving | | | | |
| RAG and agent platforms | | | | |
| LLM evals and cost control | | | | |
| System design communication | | | | |
| RFCs and technical strategy | | | | |
| Mentoring and influence | | | | |

---

## 10. Chapter backlog, in priority order

This is the single list to work from. Items marked ★ serve more than one track.

1. ★ Housekeeping PR: fix `SUMMARY.md` links, stubs, typos, folder moves.
2. ★ `06-distributed-systems/idempotency-and-retries`, `leases-fencing-leader-election`, `backpressure-and-rate-limiting`
3. `09-iaas-control-plane/architecture-overview`, `resource-model-and-state-machines`, `compute-service-and-vm-lifecycle`
4. `09-iaas-control-plane/scheduler-and-placement`, `node-agent-design`
5. ★ `14-ai-platform/llm-gateway`, `llm-inference-serving`
6. ★ `14-ai-platform/gpu-scheduling-on-kubernetes`
7. `09-iaas-control-plane/quota-and-metering-billing`, `volume-service`, `network-service`
8. ★ `10-reliability-and-observability/*` (fill the Prometheus stub first)
9. `08-api-design/cloud-api-design`
10. `14-ai-platform/rag-platform`, `agent-platform`, `llm-evals-and-observability`
11. ★ `11-security/*` (fill the PKI stub first)
12. `12-system-design-case-studies/*` and `13-staff-engineering/*`
13. `14-ai-platform/safety-and-governance`, `gpu-cost-and-capacity`, `training-and-finetuning-infra`
14. Platform track extras: `cluster-api-and-kubevirt`, `k8s-scale-and-multi-cluster`, GitOps, policy-as-code, `platform-as-a-product`

---

## 11. Rules for keeping this roadmap honest

- Update status tags (`[new]` → `[exists]`) when you publish a chapter.
- Every chapter ends with: failure modes, an outage playbook, a Go example, and links to the next chapter.
- Review this file at the end of each phase. Drop or defer anything that no longer matches the roles you are targeting.
- Treat dates, tool versions and market claims in the AI section as time-sensitive; verify them against current docs before relying on them.
