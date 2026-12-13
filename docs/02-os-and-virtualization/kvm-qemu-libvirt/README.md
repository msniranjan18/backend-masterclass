# KVM · QEMU · libvirt — Beginner to Advanced

A layered guide to Linux virtualization, written for an engineer who will build or operate an IaaS compute layer.

## The one-minute mental model

```
 you / OpenStack Nova / KubeVirt / virt-manager / Terraform
            │   (libvirt API: XML in, state out)
            ▼
        ┌─────────┐   management plane: defines VMs, networks, storage pools,
        │ libvirt │   launches + supervises QEMU, applies cgroups/SELinux, migrates
        └────┬────┘
             │ fork/exec + QMP socket
             ▼
        ┌─────────┐   device-model plane: one QEMU process = one VM.
        │  QEMU   │   emulates/paravirtualizes disk, NIC, display, firmware
        └────┬────┘
             │ ioctl() on /dev/kvm
             ▼
        ┌─────────┐   CPU/memory plane: kernel module. Runs guest code on the
        │   KVM   │   real CPU (VT-x / AMD-V), handles VM exits
        └─────────┘
```

* **KVM** = the kernel part. Turns Linux into a hypervisor. Only does CPU + memory (+ in-kernel irqchip/timers).
* **QEMU** = the userspace part. Everything a guest can touch that isn't CPU/RAM.
* **libvirt** = the stable management API/daemon so nobody has to type 40-flag QEMU command lines.

## Reading order

| # | File | Level | You will be able to… |
|---|------|-------|----------------------|
| 1 | [01-fundamentals.md](docs/01-fundamentals.md) | Beginner | Explain VM exits, EPT, virtio, and the KVM ioctl flow |
| 2 | [02-install-first-vm.md](docs/02-install-first-vm.md) | Beginner | Install the stack, verify hardware, boot a cloud image with cloud-init |
| 3 | [03-libvirt-deep.md](docs/03-libvirt-deep.md) | Intermediate | Read/write domain XML, networks, storage pools, `virsh` daily ops |
| 4 | [04-qemu-deep.md](docs/04-qemu-deep.md) | Intermediate | Use `qemu-img`, qcow2 chains, QMP, raw QEMU command lines |
| 5 | [05-performance-tuning.md](docs/05-performance-tuning.md) | Advanced | Pin CPUs, tune NUMA/hugepages/virtio, passthrough devices |
| 6 | [06-advanced-ops.md](docs/06-advanced-ops.md) | Advanced | Snapshots, backups, live migration, hotplug, nested, TPM, Windows |
| 7 | [07-automation-and-iaas.md](docs/07-automation-and-iaas.md) | Advanced | Drive libvirt from code; see how Nova/KubeVirt use it |
| 8 | [08-troubleshooting.md](docs/08-troubleshooting.md) | All | Diagnose the 25 most common failures |
| 9 | [09-labs-and-cheatsheet.md](docs/09-labs-and-cheatsheet.md) | All | Do 12 labs; keep the cheat sheet |

## Honesty note (read this)

The environment this guide was written in has **no `/dev/kvm`, no QEMU, no libvirt**. So:

* **Executed and tested here:** the Go code in `code/` (`domgen` — XML generator with tests under `-race`; `kvmprobe` — raw KVM ioctl probe, whose real output on a no-KVM host is quoted).
* **Not executed here:** every `virsh`, `qemu-img`, `qemu-system-*`, `virt-install`, `guestfish` command. They are written from the documented behaviour of these tools. Where I am less sure of a version-specific detail it is tagged **(verify)**. Run `--help` / `man` on your version before trusting flags in automation.
* Version baseline: a current mainstream distro (QEMU 8–9, libvirt 9–11, kernel 6.x). Reference URLs listed at the end of each file were **not fetched** while writing.

## Code in this repo

```
code/
  go.mod                 module kvmlab (stdlib only, Go 1.24)
  kvmprobe/main.go       open /dev/kvm, call KVM_GET_API_VERSION / KVM_CHECK_EXTENSION
  domgen/domgen.go       Spec -> libvirt <domain> XML, NAT <network> XML, validation
  domgen/*_test.go       round-trip + validation + checked Example output
```

Run: `cd code && go vet ./... && go test -race ./... && go run ./kvmprobe`
