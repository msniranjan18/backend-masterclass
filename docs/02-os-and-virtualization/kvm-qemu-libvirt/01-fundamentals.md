# 01 · Fundamentals — how a VM actually runs

> Level: beginner. Goal: after this file the words *VM exit*, *EPT*, *virtio*, *vCPU thread* have precise meaning.

## Contents
1. [Why virtualization exists](#1-why-virtualization-exists)
2. [Types of virtualization](#2-types-of-virtualization)
3. [Hardware assist: VT-x / AMD-V](#3-hardware-assist-vt-x--amd-v)
4. [Memory virtualization: EPT / NPT](#4-memory-virtualization-ept--npt)
5. [I/O: emulation vs virtio vs passthrough](#5-io-emulation-vs-virtio-vs-passthrough)
6. [The KVM API, concretely](#6-the-kvm-api-concretely)
7. [A VM is a Linux process](#7-a-vm-is-a-linux-process)
8. [Check your host](#8-check-your-host)
9. [Glossary](#9-glossary)
10. [References](#10-references)

## 1. Why virtualization exists

Analogy: a physical server is a **building**. Virtualization builds **apartments** — each tenant (guest OS) believes it owns a whole building (CPU, RAM, disks, NICs), while a landlord (hypervisor) keeps them from entering each other's rooms and shares the plumbing.

IaaS (the cloud "give me a machine" API) is this landlord, automated.

## 2. Types of virtualization

| Kind | Idea | Example | Isolation | Speed |
|------|------|---------|-----------|-------|
| Full emulation | Software interprets every guest instruction | QEMU TCG (`-accel tcg`) | Strong | 10–100× slower |
| Hardware-assisted | Guest code runs directly on the CPU; hypervisor only intervenes on sensitive ops | **KVM** | Strong (separate kernel) | Near native |
| Paravirtualization | Guest knows it is virtual and cooperates | Xen PV, virtio drivers | Strong | Fast I/O |
| Containers | Same kernel, namespaces + cgroups | Docker | Weaker (shared kernel) | Native |
| MicroVM | KVM with a minimal device model | Firecracker, Cloud Hypervisor | Strong | Fast boot (~100s ms) |

*Type 1 vs Type 2* is a marketing distinction; KVM turns the Linux kernel itself into a Type 1 hypervisor, while QEMU is an ordinary process — the model is "both".

## 3. Hardware assist: VT-x / AMD-V

Without assist, the CPU has four rings and the guest kernel wants ring 0 — the same ring as the hypervisor. Intel VT-x (flag `vmx`) and AMD-V (flag `svm`) add a *new dimension*: **root mode** (hypervisor) and **non-root mode** (guest). The guest kernel runs in non-root ring 0 — it thinks it is the boss — but certain events force the CPU to hand control back.

```
   host (VMX root)                          guest (VMX non-root)
 ┌───────────────────┐   VM-ENTER (vmlaunch/vmresume)   ┌──────────────────┐
 │ KVM / QEMU        │ ───────────────────────────────▶ │ guest kernel+apps │
 │ vCPU thread       │                                  │ runs at full speed│
 │                   │ ◀─────────────────────────────── │                   │
 └───────────────────┘   VM-EXIT (cause recorded)       └──────────────────┘
```

State lives in a per-vCPU control block (**VMCS** on Intel, **VMCB** on AMD) holding guest registers, host registers to restore, and a bitmap of "what causes an exit".

Typical **VM exit causes** (each costs roughly ~1–2 µs round trip on modern HW **(verify per CPU)**):

| Cause | Example | Who handles it |
|-------|---------|----------------|
| `HLT` | guest idle | KVM in kernel (blocks the vCPU thread) |
| CPUID | guest asks CPU features | KVM (returns the *configured* CPU model) |
| EPT violation | guest touches unmapped page | KVM (allocate/map host page) |
| I/O port / MMIO access | guest pokes an emulated device register | **QEMU** (exit to userspace) |
| External interrupt | host timer/NIC IRQ | host kernel, then re-enter |
| MSR access, control reg | sensitive ops | KVM |

**Performance law:** a VM is fast if it exits rarely. Everything in this guide (virtio, vhost, posted interrupts, hugepages, passthrough) is a way to cause fewer or cheaper exits.

## 4. Memory virtualization: EPT / NPT

Three address spaces:

```
 guest virtual (GVA) ──guest page tables──▶ guest physical (GPA) ──EPT──▶ host physical (HPA)
```

Before EPT, KVM kept "shadow page tables" combining both steps in software — each guest page-table write caused an exit. **EPT** (Intel) / **NPT** (AMD) let the MMU walk both tables in hardware. Cost: a TLB miss now requires a *2-D walk* — with 4-level tables on both sides, up to 24 memory references instead of 4. That is why:

* **Hugepages** (2 MiB / 1 GiB) matter: fewer levels, far fewer TLB misses.
* Guest RAM in QEMU is just an `mmap()`'d anonymous region of the QEMU process; KVM maps it into the guest's GPA space via `KVM_SET_USER_MEMORY_REGION`. Host kernel can swap, KSM-merge, or THP-back it like any process memory.

## 5. I/O: emulation vs virtio vs passthrough

```
 Emulated (e1000, IDE)    Paravirtual (virtio)        Passthrough (VFIO)
 guest driver pokes       guest driver fills a        guest driver talks to the
 fake registers:          shared ring (virtqueue),    real PCI device directly;
 EVERY access = exit      one "kick" per batch        IOMMU confines its DMA
   slow, universal          fast, needs guest drv       fastest, 1 device : 1 VM
```

virtio essentials:
* **virtqueue** = shared-memory ring of descriptors. Guest posts buffers, kicks (one exit), device consumes, posts "used", interrupts back.
* Devices: `virtio-blk`, `virtio-scsi`, `virtio-net`, `virtio-balloon`, `virtio-rng`, `virtio-fs`, `vsock`, `virtio-gpu`, `virtio-serial` (guest agent).
* **vhost**: move the virtio data path out of QEMU userspace into the kernel (`vhost-net`) or another process (`vhost-user`, DPDK/SPDK) — no QEMU in the packet path.

Rule: **always use virtio** for Linux guests; for Windows install `virtio-win` drivers.

## 6. The KVM API, concretely

QEMU talks to the kernel with `ioctl()`s on three kinds of file descriptors. This is the *entire* kernel-userspace contract for CPU/memory virtualization:

```
 /dev/kvm  (system fd)
   KVM_GET_API_VERSION   -> must be 12
   KVM_CHECK_EXTENSION   -> does this kernel support capability X?
   KVM_CREATE_VM         -> returns a VM fd
        VM fd:  KVM_SET_USER_MEMORY_REGION  (map host mmap -> guest physical)
                KVM_CREATE_IRQCHIP / KVM_CREATE_PIT2
                KVM_CREATE_VCPU              -> returns a vCPU fd
             vCPU fd: KVM_SET_REGS / SREGS / CPUID2 ...
                      mmap(vcpu_fd)  -> struct kvm_run (shared page)
                      KVM_RUN        -> blocks; returns when guest exits to userspace
```

The heart of every VMM (QEMU, Firecracker, crosvm, your own 300-line toy):

```
 for {
     ioctl(vcpu_fd, KVM_RUN)
     switch kvm_run.exit_reason {
     case KVM_EXIT_IO:     emulate the port access, write result into kvm_run, loop
     case KVM_EXIT_MMIO:   emulate MMIO device register
     case KVM_EXIT_HLT:    guest halted
     case KVM_EXIT_SHUTDOWN: ...
     }
 }
```

Most exits (EPT faults, CPUID, HLT, interrupts) are handled **inside the kernel** and never reach userspace — only device-model work does.

### Try it: `kvmprobe` (this repo's Go code)

`code/kvmprobe/main.go` opens `/dev/kvm` and asks the kernel what it supports. On the host where this guide was authored (no KVM) the real output was:

```
/dev/kvm does not exist: no KVM here (CPU lacks VT-x/AMD-V, disabled in BIOS, module not loaded, or you are in a VM/container without nested virtualization).
exit status 2          # printed by `go run`; the program itself exits 2
```

On a real KVM host it prints the API version (expect `12`) and capability values, e.g. `KVM_CAP_MAX_VCPUS = <number>` (the numbers depend on kernel; not measured here). Constants used (`0xAE00`, `0xAE03`, cap ids 0/3/9/10/66) come from `<linux/kvm.h>` — **(verify)** against your headers.

## 7. A VM is a Linux process

Once libvirt starts a guest you can see it with ordinary tools:

```
 qemu-system-x86_64 -name guest=web1 ...        # one process per VM
   ├─ main thread        (QEMU main loop, QMP, device emulation)
   ├─ CPU 0/KVM          (vCPU 0 thread: loops on KVM_RUN)
   ├─ CPU 1/KVM
   ├─ IO iothread1       (optional dedicated disk I/O thread)
   └─ vhost-<pid>        (kernel thread for vhost-net)
```

Consequences you can exploit: `top -H -p <pid>` shows per-vCPU load; `taskset`/cgroups pin vCPUs; `perf` profiles them; `kill -9` kills a VM; OOM-killer can kill a VM; memory ballooning/KSM/THP are ordinary Linux features.

## 8. Check your host

```bash
# 1. CPU flags: vmx (Intel) or svm (AMD). 0 means no hardware virtualization.
grep -Ec '(vmx|svm)' /proc/cpuinfo

# 2. Kernel modules loaded?
lsmod | grep kvm          # kvm + kvm_intel or kvm_amd

# 3. Device node and permissions
ls -l /dev/kvm            # crw-rw---- root kvm

# 4. libvirt's own checker (package libvirt-clients / libvirt-daemon-driver-qemu)
virt-host-validate qemu

# 5. Our probe
cd code && go run ./kvmprobe
```

Nested (you are inside a cloud VM)? Check `cat /sys/module/kvm_intel/parameters/nested` (`Y`/`1` = allowed) — cloud providers often disable it.

## 9. Glossary

| Term | Meaning |
|------|---------|
| Guest / Domain | The VM (libvirt calls it a *domain*) |
| Host | The physical machine running the hypervisor |
| vCPU | A guest CPU = one host thread |
| VMCS/VMCB | Hardware per-vCPU control structure |
| VM exit | Hardware transfers control from guest to hypervisor |
| EPT/NPT | Hardware nested page tables |
| virtio | Standard paravirtual device family |
| vhost | Kernel/other-process backend for virtio data path |
| QMP | QEMU Machine Protocol (JSON over a socket) |
| OVMF | UEFI firmware for QEMU |
| IOMMU | Hardware that translates/limits device DMA (VT-d / AMD-Vi) |
| VFIO | Linux framework to hand a device to userspace/VM |
| qcow2 | QEMU copy-on-write image format |
| cloud-init | First-boot guest configuration from a metadata seed |

## 10. References
1. Linux kernel docs: `Documentation/virt/kvm/api.rst` (the KVM API).
2. Intel SDM Vol. 3C (VMX) / AMD APM Vol. 2 (SVM).
3. QEMU documentation: https://www.qemu.org/docs/master/
4. libvirt docs: https://libvirt.org/docs.html
5. virtio specification (OASIS).

*(URLs were not fetched while writing this file.)*
