# Table of contents

* [Introduction](README.md)

## Start Here

* [Roadmap](00-start-here/roadmap.md)
* [IaaS Mental Model](00-start-here/iaas-mental-model.md)
* [Glossary](00-start-here/glossary.md)

## 00 · DSA

* [DSA Patterns](00-dsa/dsa-patterns.md)

## 01 · Golang

* [Golang](01-golang/README.md)
  * [Language Internals](01-golang/language-internals/README.md)
    * [Interfaces](01-golang/language-internals/interfaces.md)
    * [Generics](01-golang/language-internals/generics.md)
    * [Maps & Slices](01-golang/language-internals/maps-and-slices.md)
    * [Strings & Errors](01-golang/language-internals/strings-and-errors.md)
  * [Concurrency](01-golang/concurrency/README.md)
    * [Goroutine Scheduling](01-golang/concurrency/goroutine-scheduling.md)
    * [Channels](01-golang/concurrency/channels/README.md)
      * [Channel Internals](01-golang/concurrency/channels/channel-internals.md)    
      * [Channel Patterns and Scenarios](01-golang/concurrency/channels/channel-patterns-scenarios.md)
      * [Channel Examples](01-golang/concurrency/channels/examples.md)
    * [Select](01-golang/concurrency/select.md)
    * [Sync and Context](01-golang/concurrency/sync-and-context.md)
    * [Testing Concurrency](01-golang/concurrency/testing-concurrency.md)
  * [Runtime & Memory](01-golang/runtime-and-memory/README.md)
    * [Pointers](01-golang/runtime-and-memory/pointers.md)
    * [Garbage Collector](01-golang/runtime-and-memory/gc.md)
    * [Memory Leaks](01-golang/runtime-and-memory/memory-leaks.md)
  * [Performance](01-golang/performance/README.md)
    * [Benchmarking](01-golang/performance/benchmarking.md)
    * [Profiling](01-golang/performance/profiling.md)
    * [Tracing & PGO](01-golang/performance/tracing-and-pgo.md)
  * [Systems Programming](01-golang/systems-programming/README.md)
    * [Syscalls & Netlink](01-golang/systems-programming/syscalls-and-netlink.md)
    * [cgo](01-golang/systems-programming/cgo.md)
    * [eBPF with Go](01-golang/systems-programming/ebpf-with-go.md)
    * [Talking to /dev/kvm](01-golang/systems-programming/dev-kvm.md)
  * [Engineering Practices](01-golang/engineering-practices/README.md)
    * [Project Layout](01-golang/engineering-practices/project-layout.md)
    * [Errors, Logging & Config](01-golang/engineering-practices/errors-logging-config.md)
    * [Testing Strategy](01-golang/engineering-practices/testing-strategy.md)
    * [Graceful Shutdown](01-golang/engineering-practices/graceful-shutdown.md)
  * [Interview Scenarios](01-golang/interview-scenarios/README.md)
    * [Rate Limiter](01-golang/interview-scenarios/rate-limiter.md)
    * [URL Fetcher-1](01-golang/interview-scenarios/url-fetcher-1.md)
    * [URL Fetcher-2](01-golang/interview-scenarios/url-fetcher-2.md)
    * [URL Fetcher-3](01-golang/interview-scenarios/url-fetcher-3.md)
    * [URL Fetcher-4](01-golang/interview-scenarios/url-fetcher-4.md)
    * [URL Fetcher-5](01-golang/interview-scenarios/url-fetcher-5.md)
  * [Quizzes](01-golang/quizzes.md)

## 02 · OS & Virtualization

* [Linux OS](02-os-and-virtualization/linux-os.md)
* [OS & Hypervisor Fundamentals](02-os-and-virtualization/os-and-hypervisor-fundamentals.md)
* [KVM QEMU Libvirt](02-os-and-virtualization/kvm-qemu-libvirt/README.md)
  * [01-fundamentals](02-os-and-virtualization/kvm-qemu-libvirt/01-fundamentals.md)
  * [02-install-first-vm](02-os-and-virtualization/kvm-qemu-libvirt/02-install-first-vm.md)
  * [03-libvirt-deep](02-os-and-virtualization/kvm-qemu-libvirt/03-libvirt-deep.md)
  * [04-qemu-deep](02-os-and-virtualization/kvm-qemu-libvirt/04-qemu-deep.md)
  * [05-performance-tuning](02-os-and-virtualization/kvm-qemu-libvirt/05-performance-tuning.md)
  * [06-advanced-ops](02-os-and-virtualization/kvm-qemu-libvirt/06-advanced-ops.md)
  * [07-automation-and-iaas](02-os-and-virtualization/kvm-qemu-libvirt/07-automation-and-iaas.md)
  * [08-troubleshooting](02-os-and-virtualization/kvm-qemu-libvirt/08-troubleshooting.md)
  * [09-labs-and-cheatsheet](02-os-and-virtualization/kvm-qemu-libvirt/09-labs-and-cheatsheet.md)
    * [VM Create](02-os-and-virtualization/kvm-qemu-libvirt/vm-create.md)
    * [Nested VM](02-os-and-virtualization/kvm-qemu-libvirt/nested-vm.md)
    * [VM Clone](02-os-and-virtualization/kvm-qemu-libvirt/vm-clone.md)
    * [Static DHCP Reservations](02-os-and-virtualization/kvm-qemu-libvirt/static-dhcp-reservations.md)
* [Firecracker & MicroVMs](02-os-and-virtualization/firecracker-and-microvms.md)
* [cgroups v2 & Resource Isolation](02-os-and-virtualization/cgroups-v2-and-resource-isolation.md)
* [Live Migration](02-os-and-virtualization/live-migration.md)

## 03 · Networking

* [Networking](03-networking/networking.md)
  * [Networking-Deep](03-networking/networking-deep.md)
* [SDN: OVS & OVN](03-networking/sdn-ovs-ovn.md)
* [VPC Design](03-networking/vpc-design.md)
* [Load Balancer as a Service](03-networking/load-balancer-as-a-service.md)

## 04 · Storage

* [Block Storage Architecture](04-storage/block-storage-architecture.md)
* [Ceph Internals](04-storage/ceph-internals.md)
* [NVMe-oF & SPDK](04-storage/nvme-of-and-spdk.md)
* [Snapshots, Clones & QoS](04-storage/snapshots-clones-and-qos.md)
* [Object Storage (S3) Design](04-storage/object-storage-s3-design.md)

## 05 · Containers & Kubernetes

* [Docker](05-containers-and-kubernetes/docker/docker.md)
  * [Docker-Debug](05-containers-and-kubernetes/docker/docker-debug.md)
  * [Docker-Deep](05-containers-and-kubernetes/docker/docker-deep.md)
  * [Docker-Handson](05-containers-and-kubernetes/docker/docker-handson.md)
  * [Docker-Advance](05-containers-and-kubernetes/docker/docker-advance.md)
* [Kubernetes](05-containers-and-kubernetes/kubernetes/kubernetes.md)
  * [Kubernetes-Handson](05-containers-and-kubernetes/kubernetes/kubernetes-handson.md)
  * [Kubernetes-Deep](05-containers-and-kubernetes/kubernetes/kubernetes-deep.md)
  * [Kubernetes-Advance](05-containers-and-kubernetes/kubernetes/kubernetes-advance.md)
  * [Kubernetes-Debug](05-containers-and-kubernetes/kubernetes/kubernetes-debug.md)
  * [Kubernetes-DinD](05-containers-and-kubernetes/kubernetes/k8s-cluster-d-in-d.md) 
  * [k8s Cluster Setup - Hard Way](05-containers-and-kubernetes/kubernetes/k8s-cluster-setup-hard-way.md)
* [Indexers & Informers](05-containers-and-kubernetes/indexers-and-informers.md)
* [Controllers/Operators](05-containers-and-kubernetes/controllers-operators.md)
* [Cluster API & KubeVirt](05-containers-and-kubernetes/cluster-api-and-kubevirt.md)
* [K8s Scale & Multi-Cluster](05-containers-and-kubernetes/k8s-scale-and-multi-cluster.md)

## 06 · Distributed Systems

* [Consensus: Raft & Paxos](06-distributed-systems/consensus-raft-paxos.md)
* [Idempotency & Retries](06-distributed-systems/idempotency-and-retries.md)
* [Sagas & Workflow Engines](06-distributed-systems/sagas-and-workflow-engines.md)
* [Leases, Fencing & Leader Election](06-distributed-systems/leases-fencing-leader-election.md)
* [Time, Clocks & Ordering](06-distributed-systems/time-clocks-ordering.md)
* [Backpressure & Rate Limiting](06-distributed-systems/backpressure-and-rate-limiting.md)
* [Cells & Failure Domains](06-distributed-systems/cell-based-architecture-and-failure-domains.md)
* [Multi-Region & DR](06-distributed-systems/multi-region-and-dr.md)

## 07 · Data & Messaging

* [Database](07-data-and-messaging/database/database.md)
  * [Database-Advance](07-data-and-messaging/database/database-advance.md)
  * [PostgreSQL](07-data-and-messaging/database/postgresql.md)
  * [Redis](07-data-and-messaging/database/redis.md)
* [etcd Internals](07-data-and-messaging/etcd-internals.md)
* [Kafka](07-data-and-messaging/kafka.md)
* [Outbox, CDC & Event Sourcing](07-data-and-messaging/outbox-cdc-and-event-sourcing.md)

## 08 · API Design

* [REST](08-api-design/rest/README.md)
  * [REST Guide](08-api-design/rest/rest.md)
  * [REST Implementation](08-api-design/rest/rest-implementation.md)
  * [REST Common Questions](08-api-design/rest/rest-common-questions.md)
  * [Interview Guide Advance](08-api-design/rest/interview-guide-advance.md)
* [gRPC](08-api-design/grpc/README.md)
  * [gRPC Guide](08-api-design/grpc/grpc.md)
  * [gRPC Guide Simple](08-api-design/grpc/grpc-simple.md)
  * [gRPC Implementation](08-api-design/grpc/grpc-implementation.md)
  * [gRPC Common Questions](08-api-design/grpc/grpc-common-questions.md)
  * [Interview Guide Advance](08-api-design/grpc/interview-guide-advance.md)
* [Cloud API Design](08-api-design/cloud-api-design.md)

## 09 · IaaS Control Plane

* [Architecture Overview](09-iaas-control-plane/architecture-overview.md)
* [Resource Model & State Machines](09-iaas-control-plane/resource-model-and-state-machines.md)
* [Compute Service & VM Lifecycle](09-iaas-control-plane/compute-service-and-vm-lifecycle.md)
* [Scheduler & Placement](09-iaas-control-plane/scheduler-and-placement.md)
* [Node Agent Design](09-iaas-control-plane/node-agent-design.md)
* [Image Service](09-iaas-control-plane/image-service.md)
* [Volume Service](09-iaas-control-plane/volume-service.md)
* [Network Service](09-iaas-control-plane/network-service.md)
* [IAM & Multi-Tenancy](09-iaas-control-plane/iam-and-multi-tenancy.md)
* [Quota, Metering & Billing](09-iaas-control-plane/quota-and-metering-billing.md)
* [Bare Metal Provisioning](09-iaas-control-plane/bare-metal-provisioning.md)
* [Upgrades & Rollouts](09-iaas-control-plane/upgrades-and-rollouts.md)
* [OpenStack vs Public Cloud](09-iaas-control-plane/openstack-vs-public-cloud-comparison.md)

## 10 · Reliability & Observability

* [SLO, SLI & Error Budgets](10-reliability-and-observability/slo-sli-error-budgets.md)
* [Prometheus & Grafana](10-reliability-and-observability/prometheus-and-grafana.md)
* [OpenTelemetry: Tracing & Logging](10-reliability-and-observability/opentelemetry-tracing-logging.md)
* [Incident Response & Postmortems](10-reliability-and-observability/incident-response-and-postmortems.md)
* [Chaos & Game Days](10-reliability-and-observability/chaos-and-game-days.md)
* [Capacity Planning](10-reliability-and-observability/capacity-planning.md)

## 11 · Security

* [PKI](11-security/pki.md)
* [mTLS & SPIFFE](11-security/mtls-and-spiffe.md)
* [Tenant Isolation & Hypervisor Security](11-security/tenant-isolation-and-hypervisor-security.md)
* [Secrets & KMS](11-security/secrets-and-kms.md)
* [Audit Logging](11-security/audit-logging.md)
* [Supply Chain Security](11-security/supply-chain-security.md)

## 12 · System Design Case Studies

* [Design an EC2-like Compute Service](12-system-design-case-studies/design-an-ec2-like-compute-service.md)
* [Design a Block Volume Service](12-system-design-case-studies/design-block-volume-service.md)
* [Design VPC & Security Groups](12-system-design-case-studies/design-vpc-and-security-groups.md)
* [Design a VM Scheduler](12-system-design-case-studies/design-vm-scheduler.md)
* [Design a Metering Pipeline](12-system-design-case-studies/design-metering-pipeline.md)
* [Design a Global Quota Service](12-system-design-case-studies/design-global-quota-service.md)

## 13 · Staff Engineering

* [Writing RFCs & ADRs](13-staff-engineering/writing-rfcs-and-adrs.md)
* [Technical Strategy & Trade-offs](13-staff-engineering/technical-strategy-and-tradeoffs.md)
* [Migrations & Deprecations](13-staff-engineering/migrations-and-deprecations.md)
* [Cost & Efficiency](13-staff-engineering/cost-and-efficiency.md)
* [Mentoring & Leading Without Authority](13-staff-engineering/mentoring-and-leading-without-authority.md)
* [Interview Guide](13-staff-engineering/interview-guide.md)

## Appendix

* [Cheatsheets](appendix/cheatsheets/README.md)
* [Reading List](appendix/reading-list.md)
* [Runbooks](appendix/runbooks/README.md)