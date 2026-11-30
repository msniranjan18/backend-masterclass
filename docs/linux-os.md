# Linux OS
**Complete Ubuntu Linux Guide: Virtualization Systems Engineering & SRE Operations**

## Table of Contents

1. **Part I: Ubuntu Server Architecture & Boot-to-User-Space Internals**

   * **Chapter 1: Ubuntu Release Cycles, Kernel Flavors (`generic` vs. `kvm` vs. `HWE`) & Livepatch**

   * **Chapter 2: The Linux Boot Sequence (`UEFI` $\rightarrow$ `GRUB2` $\rightarrow$ `initramfs` $\rightarrow$ `systemd`)**

   * **Chapter 3: Mastering `systemd` (Units, Slices, Cgroups Resource Control & `journald`)**

   * **Chapter 4: Ubuntu Networking (`Netplan`, `systemd-networkd`, Bridges, VLANs & Bonds)**

2. **Part II: Ubuntu as a Bare-Metal Virtualization Host (Systems Engineer Perspective)**

   * **Chapter 5: Installing & Architecting the KVM / QEMU / `libvirt` Stack on Ubuntu**

   * **Chapter 6: Host Kernel Tuning for Virtualization (`sysctl`, CPU Governors, HugePages & `KSM`)**

   * **Chapter 7: Virtualization Storage Backends on Ubuntu (`LVM-Thin`, `ZFS`, `qcow2` vs. Raw & `O_DIRECT`)**

   * **Chapter 8: Security Isolation (`AppArmor` Profiles for `libvirt`/`QEMU`, `UFW`/`nftables` & `VFIO` PCIe Passthrough)**

3. **Part III: SRE Observability, Performance Tuning & Live Incident Playbook**

   * **Chapter 9: The SRE Performance Method (USE Method & Kernel Telemetry via `/proc` and `/sys`)**

   * **Chapter 10: High-Precision Diagnostics (`perf`, `bpftrace`/`eBPF`, `ss`, `iostat` & `vmstat`)**

   * **Chapter 11: Real-World SRE Incident Playbook (D-State Processes, OOM Killer, Split-Brain/Clock Drift & Disk Inode Exhaustion)**

   * **Chapter 12: Go Example — Building an Ubuntu SRE & Hypervisor Health Exporter**

# Part I: Ubuntu Server Architecture & Boot-to-User-Space Internals

## Chapter 1: Ubuntu Release Cycles, Kernel Flavors & Livepatch

When running production fleets or bare-metal KVM hypervisors on Ubuntu Server (such as Ubuntu 24.04 LTS Noble Numbat), choosing the right kernel flavor is critical:

1. **`linux-image-generic` (Standard LTS Kernel):**

   * Stays on the baseline kernel version shipped with the LTS release (e.g., Linux 6.8 on Ubuntu 24.04) for 5+ years, receiving backported security patches without ABI/driver surprises. Best for stability-critical hypervisor hosts.

2. **`linux-image-generic-hwe-24.04` (Hardware Enablement Kernel):**

   * Rolls forward every 6 months to newer upstream Linux kernels (6.11, 6.14, etc.). Essential when deploying brand-new bare-metal servers whose NVMe controllers, 100GbE NICs, or AMD EPYC / Intel Xeon CPUs need newer drivers.

3. **`linux-image-kvm` (Cloud/Guest VM Kernel):**

   * A stripped-down, ultra-fast-booting kernel built specifically for **running inside KVM guest VMs**—removes physical GPU, sound, Wi-Fi, and legacy hardware drivers to cut boot time to <1 second and reduce RAM footprint.

4. **Canonical Livepatch:**

   * Applies critical Linux kernel CVE patches **directly into running kernel memory without rebooting the physical hypervisor**—avoiding mass VM live migrations for urgent security updates.

## Chapter 2: The Linux Boot Sequence

When a bare-metal Ubuntu hypervisor powers on, troubleshooting a failed boot requires knowing the exact handoff chain:

1. **UEFI Firmware:** Initializes CPU, RAM, and PCIe devices, reads the EFI System Partition (`/boot/efi`), and loads `shimx64.efi` (for Secure Boot) $\rightarrow$ `grubx64.efi`.

2. **GRUB2 (`/etc/default/grub`):** Loads the compressed Linux kernel (`vmlinuz`) and initial RAM disk (`initrd.img`) into memory, passing kernel boot parameters (like `intel_iommu=on hugepagesz=2M`).

3. **`initramfs` (`initrd.img`):** A tiny temporary root filesystem unpacked into RAM containing storage/RAID/LVM/NVMe kernel modules needed to mount the real root disk (`/dev/nvme0n1p2`). *(If you change LVM, ZFS, or VFIO driver configs, you MUST run `sudo update-initramfs -u` so `initrd.img` gets updated!)*

4. **`systemd` (`PID 1`):** Mounts `/etc/fstab` filesystems, brings up networking, and starts all system daemons (`libvirtd`, `containerd`, `sshd`) in parallel dependency order.

## Chapter 3: Mastering `systemd` (Units, Slices & `journald`)

In Ubuntu, `systemd` is not just an init daemon—it is your primary **cgroup v2 resource manager** and service supervisor.

### 3.1 Organizing Resources with `systemd` Slices

`systemd` organizes every process on the machine into a hierarchical **cgroup v2 tree**:

* `system.slice`: System daemons (`sshd`, `libvirtd`, `dockerd`).

* `user.slice`: Interactive SSH user sessions.

* `machine.slice`: **Every QEMU/KVM Virtual Machine** launched by `libvirt` automatically lives inside `machine.slice`!

By setting resource protections on `system.slice` and `machine.slice`, you guarantee that runaway VMs can never starve host SSH access, monitoring agents, or storage daemons:

```
# /etc/systemd/system/system.slice.d/override.conf
[Slice]
# Guarantee host system services always get high CPU weight and protected RAM
CPUWeight=500
MemoryLow=4G
```

### 3.2 `journald` Tuning (Preventing Disk & CPU Spikes)

By default on Ubuntu, `systemd-journald` stores logs in `/var/log/journal` and rate-limits noisy services. On busy hypervisors or high-RPS nodes, tune `/etc/systemd/journald.conf`:

```
[Journal]
Storage=persistent
SystemMaxUse=2G
SystemKeepFree=5G
MaxRetentionSec=14day
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

## Chapter 4: Ubuntu Networking (`Netplan` & Linux Bridges)

Ubuntu configures all network interfaces declaratively via **Netplan** (`/etc/netplan/*.yaml`), which renders configuration into `systemd-networkd` (server default) or `NetworkManager`.

### Production Bare-Metal Hypervisor Network Config (LACP Bond + VLAN + Bridge)

On a virtualization host, you typically bond two physical 25GbE/100GbE NICs (`eno1`, `eno2`) using **802.3ad LACP** for redundancy/throughput, attach a VLAN interface, and expose a Linux Bridge (`br0`) so VMs can plug directly into the physical datacenter network:

```
# /etc/netplan/01-hypervisor-net.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: false
      mtu: 9000 # Jumbo Frames for high-throughput VM & storage traffic
    eno2:
      dhcp4: false
      mtu: 9000

  bonds:
    bond0:
      interfaces: [eno1, eno2]
      mtu: 9000
      parameters:
        mode: 802.3ad
        lacp-rate: fast
        mii-monitor-interval: 100
        transmit-hash-policy: layer3+4

  vlans:
    vlan100:
      id: 100
      link: bond0
      mtu: 9000

  bridges:
    br-vms:
      interfaces: [vlan100]
      addresses: [10.20.100.15/24]
      routes:
        - to: default
          via: 10.20.100.1
      nameservers:
        addresses: [10.20.0.2, 1.1.1.1]
      parameters:
        stp: false        # Disable Spanning Tree delay on leaf bridges
        forward-delay: 0
      mtu: 9000
```

Apply safely without locking yourself out of SSH:

```
sudo netplan try   # Automatically rolls back in 120s if you lose SSH connectivity!
sudo netplan apply # Makes it permanent
```

# Part II: Ubuntu as a Bare-Metal Virtualization Host

## Chapter 5: Installing & Architecting the KVM / QEMU / `libvirt` Stack

On Ubuntu Server, the standard open-source virtualization stack consists of:

* **KVM (`kvm_intel` / `kvm_amd`):** Kernel module providing hardware-assisted CPU & EPT memory virtualization.

* **QEMU (`qemu-system-x86_64`):** User-space VMM emulating VirtIO storage, network, and PCIe devices.

* **`libvirt` (`libvirtd` / modular daemons `virtqemud`):** Management API, XML lifecycle manager, virtual network manager, and live-migration coordinator.

```
# 1. Verify hardware virtualization extensions (must return > 0)
egrep -c '(vmx|svm)' /proc/cpuinfo

# 2. Install KVM, QEMU, libvirt, and guest inspection tools on Ubuntu
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst libguestfs-tools

# 3. Validate host virtualization readiness (checks KVM, IOMMU, cgroups, networking)
sudo virt-host-validate qemu
```

## Chapter 6: Host Kernel Tuning for Virtualization

Out-of-the-box Ubuntu defaults are tuned for general-purpose servers. For a dedicated KVM hypervisor host, apply these kernel and `sysctl` optimizations:

### 6.1 Enabling IOMMU & HugePages in GRUB

Edit `/etc/default/grub` to enable hardware DMA isolation (`IOMMU`) and pre-allocate `2MB` HugePages so VMs avoid TLB cache misses:

```
# /etc/default/grub
# For Intel CPUs use: intel_iommu=on iommu=pt
# For AMD EPYC CPUs use: amd_iommu=on iommu=pt
GRUB_CMDLINE_LINUX_DEFAULT="intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=32768"
```

*(Note: `32768 * 2MB = 64 GB` of RAM reserved exclusively for HugePages. Update GRUB with `sudo update-grub` and reboot.)*

### 6.2 Production Hypervisor `sysctl` Profile (`/etc/sysctl.d/99-hypervisor.conf`)

```
# 1. Memory & Swap: Never swap out live guest VM RAM to disk unless emergency OOM
vm.swappiness = 1
vm.overcommit_memory = 1

# 2. Dirty Page Writeback: Prevent sudden I/O stalls when flushing large disk buffers
vm.dirty_background_ratio = 5
vm.dirty_ratio = 10

# 3. Network Buffers & Conntrack for High-Density Multi-VM Hosts
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.netdev_max_backlog = 16384
net.ipv4.ip_forward = 1
net.netfilter.nf_conntrack_max = 1048576

# 4. Prevent bridged VM packets from needlessly traversing host iptables rules
# (Improves bridge throughput and prevents conntrack table exhaustion)
net.bridge.bridge-nf-call-iptables = 0
net.bridge.bridge-nf-call-ip6tables = 0
```

### 6.3 CPU Frequency Governor (`performance`)

Ubuntu defaults to `powersave` or `ondemand` CPU frequency scaling, which causes micro-stutters when idle vCPUs suddenly wake up under load. Lock bare-metal hypervisor cores to maximum clock speed:

```
sudo apt install -y linux-tools-common linux-tools-$(uname -r)
sudo cpupower frequency-set -g performance
```

## Chapter 7: Virtualization Storage Backends on Ubuntu

Choosing the wrong disk format or caching mode on Ubuntu is the #1 cause of slow VM I/O and data corruption:

| Storage Backend | How It Works | Best For | 
| ----- | ----- | ----- | 
| **`qcow2` Files** | Copy-on-Write file images supporting snapshots & thin provisioning. | Dev/test environments, rapid image templates. *(Slightly higher metadata overhead).* | 
| **Raw Block Devices (`LVM-Thin` / `ZFS zvol`)** | Exposes raw kernel block devices (`/dev/vg0/vm-101`) directly to VirtIO-blk. | **Production VMs & databases.** Near bare-metal NVMe IOPS + instant CoW snapshots. | 

### Critical `libvirt` Disk Configuration Rules:

1. **`cache='none'` (Enforces `O_DIRECT`):** Bypasses the Ubuntu host's RAM Page Cache so guest writes go directly to physical NVMe storage—preventing double caching and guaranteeing crash consistency on power loss.

2. **`io='native'` (or `io='io_uring'`):** Uses asynchronous Linux kernel AIO / `io_uring` instead of blocking QEMU user-space thread pools.

3. **`discard='unmap'`:** Passes `TRIM` commands from inside the guest VM down to the host SSD/LVM-Thin pool so deleted files inside VMs actually free physical disk blocks on the host!

```
<!-- Production libvirt XML snippet for high-IOPS VM disk -->
<disk type='block' device='disk'>
  <driver name='qemu' type='raw' cache='none' io='io_uring' discard='unmap'/>
  <source dev='/dev/vg_nvme/vm-prod-db-01'/>
  <target dev='vda' bus='virtio'/>
</disk>
```

## Chapter 8: Security Isolation (`AppArmor` & `VFIO`)

1. **AppArmor (`virt-aa-helper`):**

   * Unlike RHEL/CentOS (which uses SELinux), Ubuntu enforces Mandatory Access Control via **AppArmor**.

   * Every time `libvirt` starts a VM, `virt-aa-helper` automatically generates a custom AppArmor profile (`/etc/apparmor.d/libvirt/libvirt-<UUID>`) restricting that specific QEMU process so it can **only** read/write its own disk image and TAP socket. Even if an attacker escapes QEMU, AppArmor blocks access to other VMs' disks.

   * *SysEng Tip:* If you store VM images in a custom directory like `/srv/vms/` instead of `/var/lib/libvirt/images/`, add `/srv/vms/** rwk,` to `/etc/apparmor.d/local/abstractions/libvirt-qemu`, otherwise AppArmor will block VM startup with `Permission denied`.

2. **PCIe GPU / NVMe Passthrough (`VFIO`):**

   * To bind a physical GPU or NVMe drive directly to a VM, blacklist the host driver in `/etc/modprobe.d/vfio.conf` (`options vfio-pci ids=10de:2684`) so the `vfio-pci` stub driver claims the device at boot before NVIDIA/NVMe drivers load.

# Part III: SRE Observability, Performance Tuning & Incident Playbook

## Chapter 9: The SRE Performance Method (USE Method & Kernel Telemetry)

When paged for a slow Ubuntu server or hypervisor, SREs apply Brendan Gregg's **USE Method** across every hardware resource (**CPU, Memory, Disk, Network**):

* **U**tilization: What % of the resource is busy?

* **S**aturation: How much extra work is queued waiting?

* **E**rrors: Are hardware/driver errors occurring?

### 60-Second SRE Triage Commands (Run in Order on Any Incident)

```
uptime                  # 1. Load averages (1m, 5m, 15m) vs. core count
dmesg -T | tail -n 30   # 2. Kernel errors, OOM kills, hardware resets, link flaps
vmstat 1 5              # 3. Run queue (r), blocked I/O (b), swap (si/so), CPU steal (st)
mpstat -P ALL 1 3       # 4. Per-core CPU usage (spot single-core bottlenecks or %softirq)
pidstat 1 3             # 5. Per-process CPU & voluntary/involuntary context switches
iostat -xz 1 3          # 6. Disk utilization (%util), queue depth (aqu-sz), latency (await)
free -m                 # 7. Real available memory ("available", NOT "free"!)
ss -s                   # 8. Socket summary (TCP established, TIME-WAIT, orphan sockets)
```

### Understanding Linux Memory (`free -m`) — The Classic Trap

Never panic because `free` memory looks tiny (e.g., `120 MB free` out of `64 GB`). Linux intentionally uses idle RAM as **Page Cache (`buff/cache`)** to accelerate disk reads, and instantly releases it whenever applications need RAM. Always look at the **`available`** column!

## Chapter 10: High-Precision SRE Diagnostics (`perf` & `eBPF/bpftrace`)

When standard metrics aren't enough, Ubuntu provides kernel-level dynamic tracing via **`perf`** and **`bpftrace`**:

```
sudo apt install -y linux-tools-common linux-tools-$(uname -r) bpftrace

# 1. Live CPU FlameGraph / Hotspot sampling across the entire host for 15 seconds
sudo perf top -g

# 2. Trace which processes are opening files in real time (eBPF)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s -> %s\n", comm, str(args->filename)); }'

# 3. Measure block disk I/O latency histogram in microseconds (spot slow NVMe drives)
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @start[args->dev, args->sector] = nsecs; }
  tracepoint:block:block_rq_complete /@start[args->dev, args->sector]/ {
    @us = hist((nsecs - @start[args->dev, args->sector]) / 1000);
    delete(@start[args->dev, args->sector]);
  }'
```

## Chapter 11: Real-World SRE Incident Playbook

### Incident 1: Load Average Is 80.0, Yet CPU Usage Is Only 5% (`D-State` Processes)

* **Symptom:** `uptime` shows massive load (`80.0`), SSH feels sluggish, `top` shows 95% idle CPU, and `vmstat` shows a high **`b`** (blocked) column.

* **Root Cause:** Linux load average includes both **Runnable (`R`)** processes AND **Uninterruptible Sleep (`D`)** processes waiting on disk or NFS/network storage I/O. Because `D`-state processes cannot be killed (even `kill -9` waits until the kernel I/O syscall returns), a hung NFS mount or failing NVMe controller piles up `D`-state threads.

* **Diagnosis:** Find the exact kernel stack trace where `D`-state processes are stuck:

  ```
  ps -eo pid,stat,comm,wchan:32 | awk '$2 ~ /D/'
  # Inspect exact kernel function blocking PID 1234:
  sudo cat /proc/1234/stack
  ```

### Incident 2: Silent Packet Drops Despite Low CPU (`RX Ring Buffer` / `SoftIRQ` Drops)

* **Symptom:** Applications report TCP retransmits and latency spikes, yet NIC bandwidth is only at 40%.

* **Diagnosis:** Check NIC hardware ring drops and kernel softnet drops:

  ```
  ethtool -S eno1 | grep -iE 'drop|miss|err'
  cat /proc/net/softnet_stat # Column 2 = dropped packets due to netdev_max_backlog overflow
  ```

* **Fix:** Increase the NIC ring buffer size (`sudo ethtool -G eno1 rx 4096 tx 4096`) and raise `net.core.netdev_max_backlog = 16384`.

### Incident 3: `No space left on device` When `df -h` Shows 40% Free Disk

* **Symptom:** Applications fail to write files with `ENOSPC`, yet `df -h` shows 100 GB available.

* **Two Classic Root Causes:**

  1. **Inode Exhaustion (`df -i`):** Millions of tiny 1-byte files (e.g., uncleaned session files or mail queues) consumed 100% of filesystem inodes (`IUse% = 100%`).

  2. **Deleted-But-Open Files (`lsof +L1`):** Someone deleted a massive 80 GB log file (`rm /var/log/app.log`) while the process still held an open file descriptor. Linux cannot reclaim the disk blocks until the process closes the FD or restarts!

     ```
     sudo lsof +L1 | grep deleted   # Find the PID holding the deleted file open
     ```

### Incident 4: VM Clock Drift & Sudden Time Jumps After Live Migration or Host Overload

* **Root Cause:** When a vCPU experiences heavy host CPU steal (`%st`), guest timer interrupts are delayed.

* **Fix:** Ensure Ubuntu guest VMs use **`kvm-clock`** (`/sys/devices/system/clocksource/clocksource0/current_clocksource` should read `kvm-clock`), run `chrony` with `makestep 1.0 3`, and expose the `PTP` (`ptp_kvm`) virtual hardware clock device to VMs for sub-microsecond clock sync.

## Chapter 12: Go Example — Ubuntu SRE & Hypervisor Health Exporter

In production SRE environments, lightweight Go agents read directly from Linux `/proc` and `/sys` virtual filesystems (zero subprocess overhead) to detect **CPU Steal**, **Memory Pressure (`PSI` — Pressure Stall Information)**, and **Conntrack Saturation** before outages occur:

```
//go:build linux

package main

import (
	"bufio"
	"fmt"
	"log/slog"
	"os"
	"strconv"
	"strings"
	"time"
)

// HostHealthSnapshot holds key Ubuntu SRE & Hypervisor telemetry read directly from /proc.
type HostHealthSnapshot struct {
	Load1m          float64
	MemAvailableMB  uint64
	ConntrackUsed   uint64
	ConntrackMax    uint64
	CPUStealPercent float64
	IOFullSomeAvg10 float64 // Linux PSI (Pressure Stall Information) 10s stall %
}

// ReadConntrackUsage checks Linux netfilter connection tracking table saturation.
func ReadConntrackUsage() (used uint64, max uint64, err error) {
	countBytes, err := os.ReadFile("/proc/sys/net/netfilter/nf_conntrack_count")
	if err != nil {
		return 0, 0, err
	}
	maxBytes, err := os.ReadFile("/proc/sys/net/netfilter/nf_conntrack_max")
	if err != nil {
		return 0, 0, err
	}
	used, _ = strconv.ParseUint(strings.TrimSpace(string(countBytes)), 10, 64)
	max, _ = strconv.ParseUint(strings.TrimSpace(string(maxBytes)), 10, 64)
	return used, max, nil
}

// ReadMemAvailableMB parses /proc/meminfo for real reclaimable+free RAM ("MemAvailable").
func ReadMemAvailableMB() (uint64, error) {
	f, err := os.Open("/proc/meminfo")
	if err != nil {
		return 0, err
	}
	defer f.Close()

	scanner := bufio.NewScanner(f)
	for scanner.Scan() {
		line := scanner.Text()
		if strings.HasPrefix(line, "MemAvailable:") {
			fields := strings.Fields(line)
			if len(fields) >= 2 {
				kb, err := strconv.ParseUint(fields[1], 10, 64)
				return kb / 1024, err
			}
		}
	}
	return 0, fmt.Errorf("MemAvailable not found in /proc/meminfo")
}

// ReadIOPressureAvg10 reads Linux Pressure Stall Information (/proc/pressure/io),
// which directly measures the percentage of time tasks stalled waiting on storage I/O!
func ReadIOPressureAvg10() (float64, error) {
	f, err := os.Open("/proc/pressure/io")
	if err != nil {
		return 0, err
	}
	defer f.Close()

	scanner := bufio.NewScanner(f)
	for scanner.Scan() {
		line := scanner.Text()
		// Example line: "some avg10=12.45 avg60=4.10 avg300=1.05 total=9823412"
		if strings.HasPrefix(line, "some ") {
			for _, field := range strings.Fields(line) {
				if valStr, ok := strings.CutPrefix(field, "avg10="); ok {
					return strconv.ParseFloat(valStr, 64)
				}
			}
		}
	}
	return 0, fmt.Errorf("some avg10 not found in /proc/pressure/io")
}

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

	ticker := time.NewTicker(5 * time.Second)
	defer ticker.Stop()

	for range ticker.C {
		memMB, err := ReadMemAvailableMB()
		if err != nil {
			logger.Error("failed reading meminfo", slog.Any("err", err))
		}

		ctUsed, ctMax, err := ReadConntrackUsage()
		if err != nil {
			// nf_conntrack module may not be loaded on hosts without stateful firewalling
			ctUsed, ctMax = 0, 0
		}

		ioStall10s, _ := ReadIOPressureAvg10()

		logger.Info("ubuntu_host_telemetry",
			slog.Uint64("mem_available_mb", memMB),
			slog.Uint64("conntrack_used", ctUsed),
			slog.Uint64("conntrack_max", ctMax),
			slog.Float64("io_psi_some_avg10", ioStall10s),
		)

		// Proactive SRE Alerting thresholds
		if ctMax > 0 && float64(ctUsed)/float64(ctMax) > 0.85 {
			logger.Warn("ALERT: nf_conntrack table >85% full — risk of packet drops!")
		}
		if ioStall10s > 20.0 {
			logger.Warn("ALERT: high storage I/O stall pressure detected (>20%)")
		}
	}
}
```