# 08 · Troubleshooting

> Not executed here; these are the well-known failure patterns and their standard diagnostics. Always start with the three logs.

## The three logs
```bash
tail -n 100 /var/log/libvirt/qemu/NAME.log     # QEMU stderr + exact command line
journalctl -u libvirtd -u virtqemud --since "10 min ago"     # whichever daemon you run
dmesg -T | tail -50                            # kernel: KVM, OOM, VFIO, AppArmor/SELinux, I/O errors
```
Plus `virsh domstate NAME --reason`, `virsh dominfo NAME`, `ausearch -m avc -ts recent` (SELinux), `aa-status`/`journalctl -k | grep apparmor`.

## Decision tree
```
VM won't start?  ── error text ──► table A
VM starts but no network? ───────► table B
VM slow? ────────────────────────► 05-performance, table C
Migration fails? ────────────────► table D
Disk problems? ──────────────────► table E
```

## A. Won't start / won't define
| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `Could not access KVM kernel module: No such file or directory` / no `/dev/kvm` | no VT-x/AMD-V, disabled in BIOS, module missing, running in a VM without nested | enable in firmware; `modprobe kvm_intel` / `kvm_amd`; enable nested on L0; `kvmprobe` / `virt-host-validate` |
| `Permission denied` on `/dev/kvm` | user not in `kvm` group (system mode QEMU runs as qemu user, normally fine) | `usermod -aG kvm,libvirt $USER`, re-login; check `ls -l /dev/kvm` udev rule |
| `Could not open '/path/disk.qcow2': Permission denied` | file perms/ownership, **SELinux label**, AppArmor profile, parent directory not traversable (`x`) | `ls -lZ`; `restorecon -Rv`; move into `/var/lib/libvirt/images`; add path to `/etc/apparmor.d/local/abstractions/libvirt-qemu`; `namei -l /path` |
| `Failed to get "write" lock` / `Is another process using the image?` | image opened by another QEMU/`qemu-img` | find user (`lsof file`); stop it; never use `-U` to bypass |
| `unsupported configuration: machine type 'pc-q35-X' is not supported` | XML from newer host | use alias `q35` or a type listed in `virsh domcapabilities` |
| `Failed to find OVMF` / `unable to find any usable loader` | firmware package missing/path differs | install `ovmf`/`edk2-ovmf`; use `<os firmware='efi'>` (auto selection, libvirt ≥ 5.2 **(verify)**) |
| `Cannot allocate memory` / OOM at start | host RAM or hugepages not available | `free -m`, `grep Huge /proc/meminfo`; reduce; reserve hugepages at boot |
| `internal error: process exited while connecting to monitor` | usually QEMU rejected an option → real cause is in the VM log | read `/var/log/libvirt/qemu/NAME.log` |
| `network 'default' is not active` | default net stopped | `virsh net-start default; virsh net-autostart default` |
| `error: Failed to connect socket to '/var/run/libvirt/libvirt-sock'` | daemon not running / wrong URI / socket-activated modular daemon not enabled | `systemctl enable --now libvirtd` (or `virtqemud.socket`…), set `LIBVIRT_DEFAULT_URI` |
| `XML error: ...` on define | schema violation | read message; `virt-xml-validate file.xml domain` |
| `Cannot get interface MTU on 'virbr0'` / bridge not found | network not started | `virsh net-start` |
| VM "disappears" after shutdown | was **transient** (`virsh create`) | use `define` |

## B. Network
| Symptom | Checks / fix |
|---------|--------------|
| Guest gets no DHCP lease (NAT) | `virsh net-dhcp-leases default`; is `dnsmasq` for the net running (`ps aux | grep dnsmasq`)? Host firewall blocking bootps (udp/67) on virbr0? Guest NIC model/driver present? |
| Guest has IP but no internet | host `sysctl net.ipv4.ip_forward=1`; **Docker's FORWARD DROP** (see [03 §3](03-libvirt-deep.md#3-networking)); `iptables -S FORWARD`, `nft list ruleset`; firewalld zone `libvirt` |
| Can't reach guest from LAN (NAT) | expected; use bridge, or DNAT/port-forward (libvirt hook or nftables) |
| Bridge guest has no connectivity | physical NIC enslaved? Wi-Fi interfaces can't be bridged for guests (use NAT/macvtap-not-either; routed/proxy-ARP) |
| Host can't reach macvtap guest | by design; use bridge or a second macvlan on host |
| Intermittent loss / slow | single queue, no vhost, MTU mismatch, `ethtool -S`, IRQ affinity |
| Name resolution fails in guest | dnsmasq upstream; `resolvectl`; check `/etc/resolv.conf` on host |

## C. Performance quick triage
1. Is host saturated? `mpstat -P ALL 1`, `iostat -x 1`, `vmstat 1` (si/so = swapping!).
2. Guest `%steal` > ~5% sustained = vCPU contention.
3. Disk virtio? `cache=none`? qcow2 on CoW filesystem?
4. Ballooned down? `virsh dommemstat NAME`.
5. NUMA remote memory? `numastat -p <pid>`.
6. Full method in [05](05-performance-tuning.md#8-observability-toolbox).

## D. Migration
| Error | Meaning / fix |
|-------|---------------|
| `Unsafe migration: Migration without shared storage is unsafe` | add `--copy-storage-all` or use shared storage; or `--unsafe` only if you know cache mode is safe |
| `guest CPU doesn't match specification: missing features: …` | CPU baseline problem; use `host-model`/custom baseline across fleet |
| `Cannot access storage file` on dest | path differs or mount missing; same paths on both hosts |
| `unable to execute QEMU command 'migrate': ...` / dest `Unknown ramblock` or machine mismatch | different QEMU/machine type versions; pin versioned machine types |
| Hangs at 99% | dirty rate > bandwidth; `domjobinfo`; auto-converge / post-copy / raise `max downtime` |
| `Failed to connect to remote libvirt` | SSH keys, firewall, `qemu+ssh` helper missing |
| `unable to connect to server at 'host:49152': No route` | open migration port range |
| Passthrough device / `<locked/>` memory | not migratable (unless vDPA/mdev with support) |

## E. Disk and image
| Symptom | Fix |
|---------|-----|
| VM paused with `ioerror` | host filesystem full or storage error. `df -h`, free space, `virsh resume NAME` |
| `qcow2: Image is corrupt; cannot be opened read/write` | `qemu-img check -r leaks|all`; restore backup; **stop VMs before repair** |
| Space not reclaimed after deleting files in guest | needs TRIM: `discard='unmap'` + guest `fstrim -av`; or `virt-sparsify` offline |
| Overlay broke after base edited | you modified a backing file; restore base; check `qemu-img info --backing-chain` |
| `Backing file ... must be specified with format` | pass `-F qcow2` on create/rebase |
| Disk grown but guest same size | `qemu-img resize` / `virsh blockresize`, then grow partition (`growpart`) + FS (`resize2fs`/`xfs_growfs`) |
| Very slow writes on qcow2 on btrfs/ZFS | CoW on CoW: `chattr +C` dir before creating, or use raw/zvol/LVM |
| `Could not open backing file` after moving files | backing path stored absolute/relative; `qemu-img rebase -u -b new` (unsafe rebase, only fixes the pointer) |

## F. Other gotchas
* **`virsh shutdown` does nothing** → guest lacks ACPI/agent; use `virsh shutdown --mode agent` or `destroy`.
* **`virsh destroy` ≠ delete** (it powers off). Delete = `undefine --nvram --remove-all-storage` (careful: shared/backing disks!).
* **Clock drift after suspend/migrate** → `virsh domtime NAME --sync` with guest agent; chrony in guest.
* **Console shows nothing** → guest needs `console=ttyS0,115200n8` on kernel cmdline and a getty on `ttyS0`.
* **`virsh edit` change lost** → you edited while running without restarting (persistent XML takes effect on next start); use `--live`.
* **Two libvirt hosts same MAC** → cloned XML; regenerate MACs/UUIDs (`virt-clone` does it).
* **Cloning VMs** → `virt-clone --original web1 --name web2 --auto-clone`, then `virt-sysprep` for machine-id/ssh keys.
* **IOMMU group not isolated** → whole group must be bound to vfio-pci; see [05 §6](05-performance-tuning.md#6-device-passthrough-vfio-and-sr-iov).

## Debug toolbox
```bash
virsh domcapabilities                # what THIS host's QEMU+KVM can do
virsh capabilities                   # host topology, CPU model, migration features
virt-xml-validate vm.xml
virsh domxml-to-native qemu-argv --domain NAME   # XML -> QEMU argv (may be removed/changed in newer versions: verify)
virsh qemu-monitor-command NAME --hmp 'info registers'    # debug only
virsh dump NAME /tmp/core --memory-only --format kdump-zlib  # guest memory dump for crash analysis
strace -f -p <qemu-pid> -e trace=ioctl,io_uring_enter -c      # where time goes
sudo trace-cmd record -e kvm -p <qemu-pid>
```
