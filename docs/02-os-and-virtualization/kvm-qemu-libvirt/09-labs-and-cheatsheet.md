# 09 · Labs and cheat sheet

> Labs are written to run on a Linux host with KVM. **None were executed in the authoring environment** (no KVM). Lab 0 and Lab 11 use the repo's Go code, which was tested.

## Contents
1. [Labs](#labs)
2. [Cheat sheet](#cheat-sheet)
3. [Self-check questions](#self-check-questions)

## Labs

**Lab 0 — Is this host capable?** (5 min)
`grep -Ec '(vmx|svm)' /proc/cpuinfo`, `lsmod | grep kvm`, `virt-host-validate qemu`, `cd code && go run ./kvmprobe`.
*Learn:* the stack's prerequisites. *Done when:* kvmprobe prints API version 12 (on a non-KVM host it prints the "/dev/kvm does not exist" message and exits 2).

**Lab 1 — First VM from a cloud image.** Follow [02 §5](02-install-first-vm.md#5-first-vm-path-a-virt-install--cloud-image). *Done when:* `ssh dev@$(virsh domifaddr web1 | awk '/ipv4/{print $4}' | cut -d/ -f1)` works.

**Lab 2 — Read the truth.** `virsh dumpxml web1 > live.xml`; diff against what you defined; find libvirt-added PCI addresses/controllers. Read `/var/log/libvirt/qemu/web1.log` and identify `-machine`, `-cpu`, `-drive`, `-netdev`. *Learn:* XML ⇒ QEMU argv.

**Lab 3 — Watch the process.** `pgrep -af qemu`, `top -H -p PID`, `ls /proc/PID/task`, `cat /proc/PID/cgroup`. Run `stress-ng --cpu 2` in the guest and see which host threads burn. *Learn:* VM = process; vCPU = thread.

**Lab 4 — Overlays.** Create base + 3 overlays (`qemu-img create -b`), boot two, write a file in each, `qemu-img info --backing-chain`, compare sizes with `du -h`. Delete an overlay = instant "factory reset". Then deliberately modify the base and observe breakage (on a throwaway copy!).

**Lab 5 — Custom network.** Generate with domgen's `NetworkXML` (see the Example output in [03](03-libvirt-deep.md#3-networking)), define/start it, attach a VM, `virsh net-dhcp-leases lab`, then add a static DHCP lease with `net-update`.

**Lab 6 — Bridge networking.** Create `br0`, move a VM to it, reach it from another LAN machine. Compare latency vs NAT with `ping`/`iperf3`.

**Lab 7 — External snapshot + commit.** Snapshot `--disk-only`, write data, `blockcommit --active --pivot`; verify with `qemu-img info --backing-chain` that the chain collapsed.

**Lab 8 — Live storage move.** While `ping` runs inside the guest, `virsh blockcopy ... --pivot` to another directory; confirm zero lost pings, check `virsh domblklist`.

**Lab 9 — Live migration** (two hosts or two nested VMs sharing NFS). `virsh migrate --live`, while `stress-ng --vm` dirties memory; watch `virsh domjobinfo`; then retry with `--auto-converge`, then `--postcopy`. Record downtime.

**Lab 10 — Hotplug.** Attach a disk and NIC live, `virsh setvcpus --live`, `setmem`. Watch `dmesg` in the guest.

**Lab 11 — Write a mini compute agent.** Using `domgen` + `libvirt.org/go/libvirt` **(verify)**: HTTP `POST /instances` → validate Spec → create overlay (`qemu-img` via `exec.Command`) → `DomainDefineXML` → `Create`; `DELETE` → destroy/undefine/remove overlay; add a reconcile loop and a lifecycle-event subscription. *Stretch:* add `Spec.NUMANode` and tests for it (extend `domgen` — tests first).

**Lab 12 — Performance experiment.** `fio` randrw in the guest under (a) qcow2 + cache=writeback, (b) qcow2 + cache=none + io=native, (c) raw on LV + iothread. Table the IOPS and p99. Then do pinning vs no-pinning with `sysbench cpu` and `perf kvm stat`.

**Bonus — Toy VMM.** Read `Documentation/virt/kvm/api.rst`; write a Go program that: opens `/dev/kvm`, `KVM_CREATE_VM`, `mmap`s 64 KiB, copies a few real-mode instructions (`out 0x3f8, al; hlt`), `KVM_CREATE_VCPU`, sets registers, loops on `KVM_RUN`, and prints the byte on `KVM_EXIT_IO`. (`kvmprobe` is the starting point; ioctl numbers in `<linux/kvm.h>`.)

## Cheat sheet

### virsh — domains
```
list [--all]            define/undefine X     start/shutdown/reboot/destroy X
suspend/resume X        save/restore          autostart [--disable] X
dominfo/domstate/dumpxml/edit X               console X (exit Ctrl+])
domifaddr/domiflist/domblklist X              domstats X
setvcpus/setmem X N --live --config           vcpupin/emulatorpin
attach-/detach-(disk|interface|device)        blockresize X vda 40G
snapshot-create-as/list/revert/delete         migrate --live DEST_URI
qemu-agent-command / qemu-monitor-command     event --all --loop
```
### virsh — networks / storage
```
net-list --all  net-define/start/autostart/destroy/undefine  net-dhcp-leases N  net-update
pool-list --all pool-define-as/build/start/autostart/refresh  vol-list/create-as/clone/resize/delete
nodeinfo  capabilities  domcapabilities  cpu-baseline  nodedev-list/detach/reattach
```
### qemu-img
```
info [--backing-chain]  create -f qcow2 [-b base -F qcow2] f SIZE  convert -O fmt [-c]
resize  check [-r all]  commit  rebase [-u] -b  map  compare  bench
```
### libguestfs / images
```
virt-customize  virt-sysprep  virt-sparsify  virt-resize  virt-ls/cat/df/inspector
guestfish -a x -i      guestmount -a x -i /mnt      virt-clone      virt-install --import
```
### Where things are
```
/etc/libvirt/{qemu,qemu/networks,storage}   /var/lib/libvirt/images   /var/log/libvirt/qemu/NAME.log
/etc/libvirt/qemu.conf                       /run/libvirt              ~/.config/libvirt (session)
```
### 10 rules that prevent 90% of pain
1. `qemu:///system` for anything real; set `LIBVIRT_DEFAULT_URI`.
2. virtio for disk/net/rng/balloon; virtio-win on Windows.
3. `cache=none`, `io=native` (or `io_uring` verified), `discard=unmap`.
4. Declare the **true** disk format; never the base-image-modified trick.
5. `host-model`/custom baseline unless you never migrate.
6. Pin machine type versions in fleets.
7. Guest agent everywhere (consistent snapshots, IPs, time sync).
8. Use `--config` and `--live` deliberately.
9. Keep backing chains short; back up XML, NVRAM, TPM state, too.
10. Read `/var/log/libvirt/qemu/NAME.log` first.

## Self-check questions
1. Which component handles an EPT violation — KVM or QEMU? Which handles an MMIO write to an emulated NIC register?
2. Why does `host-passthrough` hinder live migration?
3. What breaks if you edit a qcow2 base image after overlays exist?
4. Why can post-copy migration lose a VM when pre-copy cannot?
5. What does `--pivot` do in `blockcommit --active`?
6. Why is `cache=none` paired with `io=native`?
7. Why must all devices in an IOMMU group be passed to the same VM?
8. In KubeVirt, how many libvirtd/QEMU processes serve one VM?
9. Explain `qemu:///system` vs `qemu:///session` networking differences.
10. Which `virsh` flag combination makes a hotplugged disk survive a reboot?

*Answers:* 1) KVM; QEMU. 2) Guest sees exact host CPU flags; the destination must offer identical ones. 3) Every overlay silently reads wrong data/corrupts. 4) State is split between hosts after switchover; a link failure loses pages only on the source. 5) Switches the guest's active disk from the overlay to the base once the mirror is in sync. 6) `O_DIRECT` bypasses the page cache so Linux native AIO is truly async. 7) The IOMMU can only isolate at group granularity — peers could DMA to each other. 8) One. 9) System: bridges/virbr0 NAT, root-managed; session: user-mode networking only. 10) `--persistent --live` (or `--live --config`).
