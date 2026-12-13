# 05 · Performance tuning

> Level: advanced. Commands **not executed here**; thresholds are rules of thumb — measure on your hardware. The `domgen` package emits the XML shapes for pinning, hugepages, iothreads and multiqueue (tested).

## Contents
1. [Method: measure first](#1-method-measure-first)
2. [CPU: topology, pinning, models](#2-cpu-topology-pinning-models)
3. [Memory: NUMA, hugepages, KSM, ballooning](#3-memory-numa-hugepages-ksm-ballooning)
4. [Disk I/O](#4-disk-io)
5. [Network](#5-network)
6. [Device passthrough: VFIO and SR-IOV](#6-device-passthrough-vfio-and-sr-iov)
7. [Host settings](#7-host-settings)
8. [Observability toolbox](#8-observability-toolbox)
9. [Tuning checklist by workload](#9-tuning-checklist-by-workload)
10. [References](#10-references)

## 1. Method: measure first
1. Define the metric (p99 latency? IOPS? throughput?).
2. Baseline on **bare metal** or a reference VM.
3. Change **one** knob; re-measure; keep a log.
4. Check *host* saturation (CPU steal, IO wait) before blaming the guest.

Defaults are already good: virtio, host-model CPU, `cache=none`, THP. Do the heavy tuning only for latency-sensitive or dense workloads.

## 2. CPU: topology, pinning, models

**Overcommit:** vCPUs are threads; the scheduler time-shares them. 2–4:1 vCPU:pCPU is common for general IaaS; 1:1 for latency-sensitive. Symptom of overcommit inside the guest: high **steal** (`%st` in top/`mpstat`).

**Topology:** present a realistic one (`<topology sockets='1' dies='1' cores='4' threads='2'/>`), matching host SMT pairing when pinning.

**Pinning** (domain XML):
```xml
<vcpu placement='static'>4</vcpu>
<iothreads>1</iothreads>
<cputune>
  <vcpupin vcpu='0' cpuset='2'/>
  <vcpupin vcpu='1' cpuset='3'/>
  <vcpupin vcpu='2' cpuset='4'/>
  <vcpupin vcpu='3' cpuset='5'/>
  <emulatorpin cpuset='0-1'/>       <!-- QEMU main loop + non-vCPU threads -->
  <iothreadpin iothread='1' cpuset='0-1'/>
</cputune>
```
or live: `virsh vcpupin NAME 0 2 --live --config`, `virsh emulatorpin NAME 0-1`.

Pair with host isolation so the host scheduler leaves those cores alone: kernel cmdline `isolcpus=2-5 nohz_full=2-5 rcu_nocbs=2-5` (or cgroup cpusets / `tuned-profiles-cpu-partitioning`) **(verify tuned profile name)**. Pin **sibling hyperthreads together** (`lscpu -e`, `virsh capabilities`).

Other CPU features:
* `<cpu mode='host-passthrough' migratable='off'>` + `<feature policy='require' name='invtsc'/>` — stable TSC (disables migration).
* `<kvm><hint-dedicated state='on'/></kvm>` (+ `<hidden>`) and `<hyperv>` enlightenments for Windows.
* Disable guest idle exits on dedicated cores: `<kvm><poll-control state='on'/></kvm>` **(verify)**; `kvm.halt_poll_ns` module parameter trades CPU for wake latency.
* `<cputune><shares>` / `quota`/`period` — relative weight / hard cap in cgroup.

## 3. Memory: NUMA, hugepages, KSM, ballooning

**NUMA** (multi-socket, or AMD multi-CCD): memory on the "wrong" node costs 1.3–2× latency. Keep a VM's vCPUs and RAM on one node.
```bash
numactl --hardware ; lscpu | grep -i numa ; virsh nodeinfo
virsh numatune NAME
```
```xml
<numatune>
  <memory mode='strict' nodeset='0'/>
</numatune>
<cpu mode='host-passthrough'>
  <numa><cell id='0' cpus='0-3' memory='8' unit='GiB'/></numa>   <!-- guest-visible topology for big VMs -->
</cpu>
```
Modes: `strict` (fail if node lacks memory), `preferred`, `interleave`. For > 1 node guests, expose cells so the guest scheduler can optimise.

**Hugepages** — fewer TLB misses (see EPT 2-D walks in [01](01-fundamentals.md#4-memory-virtualization-ept--npt)), no swapping, required by some NFV stacks:
```bash
# reserve at boot (best: contiguous): kernel cmdline  hugepagesz=1G hugepages=16   or  default_hugepagesz=2M hugepages=8192
# or runtime (may fail if fragmented):
echo 8192 | sudo tee /proc/sys/vm/nr_hugepages
grep -i huge /proc/meminfo
```
```xml
<memoryBacking>
  <hugepages><page size='1' unit='GiB' nodeset='0'/></hugepages>
  <nosharepages/>
  <locked/>
</memoryBacking>
```
`domgen.Spec{Hugepages: true}` emits the simple `<memoryBacking><hugepages/></memoryBacking>` form (2 MiB default pool; the tested code does not generate per-node page sizes).

**THP** (transparent hugepages): automatic 2 MiB pages; `cat /sys/kernel/mm/transparent_hugepage/enabled`. `madvise` or `always` is typically fine; for latency-critical VMs prefer explicit hugetlbfs.

**KSM** (kernel same-page merging): dedupes identical pages across VMs (density win for many clones, costs CPU, and is a side-channel risk in multi-tenant). `/sys/kernel/mm/ksm/{run,pages_sharing}`; `ksmtuned` service. Disable for hugepage VMs (they can't merge) and for hostile tenants (`<nosharepages/>`).

**Ballooning:** `virtio-balloon` lets the host reclaim guest RAM: `virsh setmem NAME 2G --live`. Cooperative and slow; not a substitute for capacity planning. **Free page reporting** (`<memballoon model='virtio'><...free-page-reporting='on'/>`) returns freed guest pages automatically **(verify attribute name/version)**. Passthrough devices and `<locked/>` memory disable ballooning.

**Swap/OOM:** a QEMU process is OOM-killable. Set `vm.swappiness` low, leave host headroom (~10% or ≥ 4 GiB), watch `dmesg | grep -i oom`.

## 4. Disk I/O
Best-known configuration:
```xml
<driver name='qemu' type='raw' cache='none' io='native' discard='unmap' iothread='1' queues='4'/>
<target dev='vda' bus='virtio'/>
```
* Backing choice order for speed: **raw on LVM / block device or NVMe passthrough** > raw file > qcow2. qcow2 pays metadata overhead (~5–30% on random writes **(verify, workload dependent)**) but gives COW, snapshots, compression.
* `io='io_uring'` is available in newer QEMU/libvirt **(verify)**; benchmark vs `native`.
* **Host filesystem:** XFS/ext4 with `noatime`; fully-allocated raw or `preallocation=falloc` avoids ENOSPC surprises/fragmentation; avoid btrfs/ZFS CoW under qcow2 (CoW on CoW) unless disabled with `chattr +C` / zvol.
* **Host I/O scheduler** `none`/`mq-deadline` on NVMe/SSD.
* **Guest side:** `fstrim.timer`, correct alignment, `virtio_blk`/`virtio_scsi` multi-queue.
* Limit noisy neighbours: `virsh blkdeviotune`.
* Benchmark in the guest with `fio`:
```bash
fio --name=randrw --filename=/mnt/test --size=2G --rw=randrw --rwmixread=70 \
    --bs=4k --iodepth=32 --numjobs=4 --direct=1 --runtime=60 --time_based --group_reporting
```

## 5. Network
Ladder, slowest to fastest:

```
 e1000 emulated  <  virtio-net (QEMU userspace backend)  <  virtio-net + vhost-net (kernel)
   <  vhost-user + DPDK/OVS-DPDK  <  SR-IOV VF passthrough (no host involvement)
```
* Use `<model type='virtio'/>` and `<driver name='vhost' queues='N'/>` (N ≈ vCPUs, ≤ 8 typical). Inside the guest: `ethtool -L eth0 combined N`. `domgen.NIC{Queues: N}` generates the driver element.
* Offloads: keep TSO/GSO/GRO enabled; `ethtool -k`.
* Host bridge: `brctl`/`bridge link`; consider **Open vSwitch** for VLANs/overlays/flows.
* **macvtap** skips the bridge but host↔guest on the same NIC doesn't work.
* Jumbo frames: set MTU on bridge, tap, NIC, **and** guest.
* `net.core.*`, `net.ipv4.*` buffers and conntrack limits on the host for NAT-heavy workloads.
* Measure: `iperf3 -P 4`, `netperf`, per-packet latency with `ping -i 0.2` and `sockperf`.

## 6. Device passthrough: VFIO and SR-IOV

**Goal:** give a VM a real PCI device (GPU, NIC, NVMe) with near-native performance. Cost: that device can't be shared, VM can't live-migrate (usually), RAM pinned.

Requirements: CPU+chipset IOMMU (VT-d / AMD-Vi) enabled in firmware.

```bash
# 1. kernel cmdline, then reboot
intel_iommu=on iommu=pt        # AMD: amd_iommu=on iommu=pt  (AMD often on by default)
dmesg | grep -iE 'DMAR|IOMMU|AMD-Vi'

# 2. IOMMU groups: a group is the unit of isolation; ALL devices in a group go together
for g in /sys/kernel/iommu_groups/*; do echo "Group ${g##*/}"; for d in $g/devices/*; do echo -n "  "; lspci -nns ${d##*/}; done; done

# 3. bind device to vfio-pci instead of its host driver
lspci -nn | grep -i nvidia                                  # note [10de:xxxx]
echo "options vfio-pci ids=10de:xxxx,10de:yyyy" | sudo tee /etc/modprobe.d/vfio.conf
# initramfs regenerate (update-initramfs -u / dracut -f) and reboot
# or at runtime: virsh nodedev-detach pci_0000_01_00_0
```
```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source><address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/></source>
</hostdev>
```
`managed='yes'` lets libvirt detach/reattach the device automatically.

**SR-IOV:** one physical NIC exposes many **Virtual Functions** (VFs):
```bash
echo 8 | sudo tee /sys/class/net/enp3s0f0/device/sriov_numvfs
ip link show enp3s0f0                       # lists VFs; set MAC/VLAN: ip link set enp3s0f0 vf 0 mac ... vlan 100
```
Then assign a VF via `<hostdev>` or a libvirt network `<forward mode='hostdev' managed='yes'><pf dev='enp3s0f0'/></forward>`.

Alternatives: **mediated devices (mdev)** (vGPU, vendor-specific), **virtio-gpu/Venus**, **vDPA** (virtio on the wire, hardware dataplane — live-migratable, increasingly used) **(verify state of support)**.

Gotchas: ACS/shared IOMMU groups on consumer boards (ACS override patch = security tradeoff); GPU reset bugs; Nvidia "Code 43" in old consumer-driver days (`<kvm><hidden state='on'/></kvm>`, now mostly unneeded **(verify)**); resizable BAR; host console GPU conflicts.

## 7. Host settings
* Governor: `cpupower frequency-set -g performance`; tuned: `tuned-adm profile virtual-host` (host) and `virtual-guest` (guest).
* Disable C-states deeper than needed for latency VMs; `intel_pstate=passive` choices **(verify)**.
* `kvm_intel`/`kvm_amd` module params: `nested=1`, `ept=1`, `enable_apicv=1` (posted interrupts), `kvm.ignore_msrs=1` (Windows/macOS guests that poke unknown MSRs).
* Clock: guest uses `kvm-clock`; Windows with hyperv `<timer name='hypervclock' present='yes'/>`; run chrony/`qemu-guest-agent` `domtime --sync`.
* Power: avoid host suspend; `systemd-inhibit`.

## 8. Observability toolbox
```bash
virsh domstats NAME --cpu-total --balloon --vcpu --interface --block      # libvirt-level counters
virsh domblkstat NAME vda ; virsh domifstat NAME vnet0
virt-top                                                                  # top for domains
top -H -p $(pgrep -f 'guest=NAME')                                        # per vCPU thread load
sudo kvm_stat -1                                                          # VM-exit counters (if debugfs mounted)
sudo perf kvm stat record -p <qemu-pid> sleep 10 ; sudo perf kvm stat report   # exits by reason + time
sudo trace-cmd record -e kvm ...                                          # ftrace tracepoints
pidstat -t -p <qemu-pid> 1 ; mpstat -P ALL 1 ; iostat -x 1 ; sar -n DEV 1
```
Interpretation guide:
| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Guest `%steal` high | host CPU overcommit | host `mpstat`, count of runnable vCPUs |
| Many `EXTERNAL_INTERRUPT`/`MSR_WRITE` exits | timer/IRQ noise, no APICv | `kvm_stat`, kernel version, enable_apicv |
| Many `IO_INSTRUCTION`/`EPT_MISCONFIG` exits | emulated devices (not virtio) | switch to virtio |
| High `HLT` exits, high wake latency | idle polling | `halt_poll_ns`, dedicated CPUs |
| Disk latency spikes | host writeback, qcow2 metadata, shared iothread | `cache=none`, iothread, raw/LVM |
| Network drops | single queue, no vhost, IRQ on one core | multiqueue, `/proc/interrupts`, RSS |

## 9. Tuning checklist by workload
| Workload | Do |
|----------|----|
| General IaaS | virtio everything, host-model/custom CPU, cache=none, vhost-net, THP, KSM only if tenants trusted |
| Database | raw/LVM or NVMe, iothreads, hugepages, NUMA strict, vCPU pin (1:1), `io=native`, no ballooning |
| NFV/telco | SR-IOV or vhost-user+DPDK, 1 GiB hugepages, isolcpus + pin + emulatorpin, NUMA-aware NIC placement |
| CI runners / dev | overlays on shared base, KSM/THP, overcommit 4:1, discard=unmap |
| Windows desktop | q35 + OVMF + swtpm, virtio-win, hyperv enlightenments, `host-passthrough`, VirtIO-GPU or GPU passthrough |
| GPU compute | VFIO passthrough or vGPU, hugepages, NUMA-local GPU |

## 10. References
1. libvirt formatdomain — `cputune`, `numatune`, `memoryBacking`: https://libvirt.org/formatdomain.html
2. Linux kernel docs: `Documentation/admin-guide/kernel-parameters.txt` (isolcpus etc.), `Documentation/driver-api/vfio.rst`.
3. Red Hat "Virtualization Tuning and Optimization Guide" (RHEL docs).
4. `perf-kvm(1)`, `kvm_stat(1)` man pages.

*(URLs were not fetched.)*
