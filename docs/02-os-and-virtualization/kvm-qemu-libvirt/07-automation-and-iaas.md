# 07 · Automation and how IaaS stacks use all this

> Level: advanced. `domgen` and `kvmprobe` are tested/executed. API snippets using external libraries (libvirt-go, python-libvirt, Terraform, Ansible) are **not executed here** and tagged **(verify)** for exact signatures.

## Contents
1. [The compute-agent loop](#1-the-compute-agent-loop)
2. [Using domgen](#2-using-domgen-tested)
3. [Go with libvirt bindings](#3-go-with-libvirt-bindings)
4. [Python](#4-python)
5. [Terraform and Ansible](#5-terraform-and-ansible)
6. [OpenStack Nova](#6-openstack-nova)
7. [KubeVirt](#7-kubevirt)
8. [Alternatives: Firecracker, Cloud Hypervisor, rust-vmm](#8-alternatives)
9. [Design rules for your own compute agent](#9-design-rules-for-your-own-compute-agent)
10. [References](#10-references)

## 1. The compute-agent loop

Every IaaS node runs an agent doing this (Nova-compute, KubeVirt's virt-handler/virt-launcher, your own):

```
 control plane: "instance i-123: 2 vCPU, 4G, image X, net Y"
        │
        ▼
 1. prepare storage : fetch image → qemu-img create overlay / rbd clone / LV
 2. prepare network : plug tap/OVS port, security groups, DHCP/metadata
 3. prepare config  : cloud-init ConfigDrive / NoCloud ISO
 4. render XML      : Spec -> <domain>        (domgen)
 5. libvirt: defineXML -> create              (persistent, then start)
 6. watch events    : lifecycle (started/stopped/crashed) -> report up
 7. reconcile loop  : desired vs actual (`virsh list`), repair drift
 8. later: attach/detach, resize, snapshot, migrate, delete (undefine + cleanup storage/net)
```

The agent must be **idempotent** (re-running step N after a crash is safe) and treat libvirt as the source of truth for *runtime*, its own DB for *intent*.

## 2. Using domgen (tested)

```go
package main

import (
	"fmt"
	"log"

	"kvmlab/domgen"
)

func main() {
	xml, err := domgen.DomainXML(domgen.Spec{
		Name: "web1", MemoryMiB: 4096, VCPUs: 4,
		HostCPU: true, UEFI: true, GuestAgent: true, Hugepages: true,
		Disks: []domgen.Disk{{Path: "/var/lib/libvirt/images/web1.qcow2", Target: "vda", IOThread: 1}},
		NICs:  []domgen.NIC{{Network: "default", Queues: 4}},
		Pins:  []domgen.Pin{{VCPU: 0, HostCPU: 2}, {VCPU: 1, HostCPU: 3}, {VCPU: 2, HostCPU: 4}, {VCPU: 3, HostCPU: 5}},
		EmulatorCPUs: "0-1",
	})
	if err != nil { log.Fatal(err) }       // errors.Is(err, domgen.ErrInvalid) for bad specs
	fmt.Println(xml)
}
```
What the tests assert (executed, `-race`): XML is well-formed and round-trips; contains `host-passthrough`, `vcpupin`, `emulatorpin`, `hugepages`, `pflash`, `io="native"`, `cache="none"`, `discard="unmap"`, vhost multiqueue, iothreads, guest-agent channel, balloon; invalid specs are rejected with one aggregated `ErrInvalid` listing every problem:

```
invalid spec: name must be non-empty without spaces or slashes; memory must be at least 128 MiB; vcpus must be 1..512; disk needs path and a unique target: vda; bad pin 5->1; nic needs exactly one of network or bridge
```
Design choices to copy: **typed spec → validated → XML via `encoding/xml` structs** (never string concatenation of user input: XML injection into a hypervisor config is a security bug); **validate everything before touching libvirt**; defaults centralised (virtio, `cache=none`, `io=native`).

Limits of this toy (be honest): no PCI addresses (libvirt assigns), no SR-IOV/hostdev, no NUMA cells, no seclabel, no TPM, no arm64 specifics, hugepage size fixed to default. A real agent extends the struct set.

Probe the node first (`go run ./kvmprobe`): on a host without KVM it exits 2 with the message quoted in [01 §6](01-fundamentals.md#6-the-kvm-api-concretely); a compute agent should run an equivalent check at start-up and refuse to register the node as schedulable.

## 3. Go with libvirt bindings

Two common libraries **(verify current import paths/maintenance)**:
* `libvirt.org/go/libvirt` — cgo wrapper over libvirt.so (full API, needs libvirt-dev).
* `github.com/digitalocean/go-libvirt` — pure-Go RPC client speaking the libvirt wire protocol (no cgo).

Sketch with the cgo binding (not compiled here):
```go
import "libvirt.org/go/libvirt"

conn, err := libvirt.NewConnect("qemu:///system")
if err != nil { return err }
defer conn.Close()

dom, err := conn.DomainDefineXML(xml)          // persistent definition
if err != nil { return err }
if err := dom.Create(); err != nil { return err } // start

st, reason, _ := dom.GetState()                 // libvirt.DOMAIN_RUNNING ...
// events: needs an event loop first
//   libvirt.EventRegisterDefaultImpl(); go func(){ for { libvirt.EventRunDefaultImpl() } }()
//   conn.DomainEventLifecycleRegister(nil, func(c *libvirt.Connect, d *libvirt.Domain, e *libvirt.DomainEventLifecycle){...})
```
Tips: always `Free()`/close domain handles with the cgo binding; set keepalive (`conn.SetKeepAlive`) so you notice dead daemons; treat `libvirt.Error.Code` (e.g. `ERR_NO_DOMAIN`, `ERR_OPERATION_INVALID`) as typed errors; make `define` idempotent by checking `LookupDomainByName` first; wrap calls with timeouts (the API itself is blocking).

## 4. Python
```python
import libvirt                      # package: libvirt-python (verify)
conn = libvirt.open("qemu:///system")
for d in conn.listAllDomains():
    state, reason = d.state()
    print(d.name(), state, d.info())        # [state, maxMem KiB, mem KiB, nrVirtCpu, cpuTime ns]
dom = conn.defineXML(xml); dom.create()
conn.close()
```
`virsh` itself is a good "spec" for any API: `virsh --debug 4 …` shows the RPC calls. For ad-hoc ops, `virsh -c uri` + shell is often enough.

## 5. Terraform and Ansible
* **Terraform** `dmacvicar/libvirt` provider **(verify maintenance/version)**: resources `libvirt_pool`, `libvirt_volume` (with `base_volume_id` = backing chain), `libvirt_cloudinit_disk`, `libvirt_network`, `libvirt_domain`. Connection `uri = "qemu+ssh://user@host/system"`. Good for labs; for production prefer an orchestrator that owns lifecycle.
* **Ansible** `community.libvirt` collection: modules `virt`, `virt_net`, `virt_pool` **(verify)**. Typical use: provision hosts (install packages, br0, hugepages, tuned) → then define domains.
* **Vagrant** `vagrant-libvirt` for dev boxes.
* **Packer** `qemu` builder to bake golden qcow2 images.

## 6. OpenStack Nova

```
 nova-api ─► scheduler (filters/weights: CPU, RAM, NUMA, PCI, AZ) ─► nova-compute (per host)
                                                                         │ libvirt driver
 Glance (image) ─► local image cache + qcow2 backing overlay (or Ceph RBD clone)
 Neutron (port)  ─► os-vif plugs tap into OVS/linuxbridge ─► <interface> XML
 Cinder (volume) ─► <disk type='network' protocol='rbd'> / iSCSI / NVMe-oF
                                                                         ▼
                                                                    libvirt → QEMU/KVM
```
* Nova's libvirt driver builds the domain XML (a mature, big version of `domgen`), uses `ConfigDrive` or metadata service for cloud-init, `blockcopy`/`blockcommit` for volume migration and snapshots, `virsh migrate`-equivalent APIs for live migration, `<cputune>`/`<numatune>`/hugepages from *flavor extra specs* (`hw:cpu_policy=dedicated`, `hw:mem_page_size=large`, `hw:numa_nodes`).
* CPU model baseline set by `[libvirt] cpu_mode`/`cpu_models` in `nova.conf` **(verify names)**.
* Image properties (`hw_disk_bus`, `hw_vif_model`, `hw_machine_type`) pick virtio vs emulated devices.

## 7. KubeVirt

Runs VMs as Kubernetes objects:
```
 VirtualMachine (CRD) ─► virt-controller creates a "virt-launcher" Pod
 virt-handler (DaemonSet on each node) ─► talks to virt-launcher via gRPC
 virt-launcher Pod: runs libvirtd (own, in-pod) + QEMU for exactly ONE VM
 Pod = cgroup/network/storage boundary; CNI gives the Pod IP, which is bridged/masqueraded into the guest
 PVC (CSI) ─► the VM disk;  live migration = start a target Pod, QEMU migrate to it
```
Takeaways: **one libvirt+QEMU per VM, inside a Pod**; node needs `/dev/kvm` (device plugin `devices.kubevirt.io/kvm`) or software emulation fallback; `hugepages`, CPU pinning map to Pod QoS + CPU manager. See also `kubernetes-advance.md` for the controller/operator patterns KubeVirt uses.

## 8. Alternatives
| Project | What | Why |
|---------|------|-----|
| **Firecracker** | minimal VMM (Rust), KVM only, virtio-net/blk/vsock, no PCI, no UEFI | ~125 ms boot, tiny attack surface; powers AWS Lambda/Fargate |
| **Cloud Hypervisor** | Rust, modern devices, hotplug, live migration, VFIO | cloud workloads, Kata Containers |
| **crosvm** | Rust (ChromeOS) | sandboxing-first VMM |
| **QEMU microvm machine** | `-M microvm` | smaller QEMU without PCI/ACPI legacy |
| **rust-vmm** | shared crates (kvm-ioctls, vm-memory, virtio-queue…) | build your own VMM |
| **Kata Containers** | each Pod in a lightweight VM | container UX + VM isolation |
| **Xen, bhyve, Hyper-V, VMware ESXi** | other hypervisors | different trade-offs; libvirt can drive Xen/bhyve/ESX too |

Building a toy VMM in Go is possible (`ioctl` on `/dev/kvm`, `mmap` guest RAM, load a kernel, loop on `KVM_RUN`). `kvmprobe` is step 0 of that.

## 9. Design rules for your own compute agent
1. **Spec is data**: version it, validate it, render XML deterministically (so diffs are reviewable).
2. **Idempotent create/delete**; use deterministic names/UUIDs derived from the instance ID.
3. **Reconcile, don't just react**: periodic `listAllDomains` vs desired set; events are hints, not truth (they can be missed during daemon restarts).
4. **Timeouts and cancellation** on every libvirt call; libvirt can block on a hung QEMU (D-state disk).
5. **Resource accounting**: track vCPU/RAM/hugepage/PCI allocation on the host; fail closed.
6. **Clean up**: deleting a VM = destroy + undefine (`--nvram`, managed save, snapshots) + remove disks + unplug network + release IPs. Leaks are the #1 operational debt.
7. **Fencing for HA**: before restarting a VM elsewhere you must be certain the old host can't still write the disk (STONITH, storage-level locks such as `virtlockd`/`sanlock`, Ceph exclusive locks).
8. **Security**: unprivileged QEMU, sVirt on, no VNC on public IPs, secrets via libvirt secrets, per-tenant cgroup limits, patch QEMU promptly (device-emulation CVEs are the main escape route).
9. **Observability**: export `domstats` as metrics, record domain lifecycle events, keep `/var/log/libvirt/qemu/*.log` on rotation.

## 10. References
1. libvirt API reference and bindings docs: https://libvirt.org/docs.html
2. OpenStack Nova libvirt driver docs.
3. KubeVirt architecture docs: https://kubevirt.io/
4. Firecracker design doc (GitHub: firecracker-microvm/firecracker).
5. rust-vmm: https://github.com/rust-vmm

*(URLs were not fetched.)*
