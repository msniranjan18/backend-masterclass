# 04 · QEMU in depth

> Level: intermediate. Commands **not executed here**; flags tagged **(verify)** vary by version.

## Contents
1. [What QEMU does](#1-what-qemu-does)
2. [A raw command line, dissected](#2-a-raw-command-line-dissected)
3. [Machine types and CPU models](#3-machine-types-and-cpu-models)
4. [Disk images with qemu-img](#4-disk-images-with-qemu-img)
5. [qcow2 internals and backing chains](#5-qcow2-internals-and-backing-chains)
6. [Block layer tuning](#6-block-layer-tuning)
7. [QMP: controlling a live QEMU](#7-qmp-controlling-a-live-qemu)
8. [Devices catalogue](#8-devices-catalogue)
9. [Firmware, TPM, secure boot](#9-firmware-tpm-secure-boot)
10. [Other architectures and TCG](#10-other-architectures-and-tcg)
11. [References](#11-references)

## 1. What QEMU does
QEMU = **Q**uick **EMU**lator. Two roles:
1. **Emulator** (TCG, binary translation) — any CPU on any host, slow.
2. **Device model + VMM for KVM** — with `-accel kvm`, guest code runs natively; QEMU supplies disks, NICs, firmware, display, migration, snapshots.

Internals worth knowing: a single **main loop** thread (event-driven, GLib) handles QMP, timers, most device emulation; **vCPU threads** run `KVM_RUN`; optional **iothreads** run virtio-blk/scsi queue processing outside the main loop; **memory API** models RAM, ROMs and MMIO regions as a tree.

## 2. A raw command line, dissected

Every libvirt VM is just this (see `/var/log/libvirt/qemu/NAME.log` for the real one):

```bash
qemu-system-x86_64 \
  -name guest=web1 \
  -machine q35,accel=kvm \              # chipset + hypervisor
  -cpu host \                           # = host-passthrough
  -smp 4,sockets=1,cores=2,threads=2 \  # topology guest sees
  -m 4096 \
  -object memory-backend-ram,id=ram0,size=4096M \   # explicit backend (hugepage/NUMA-able)
  -drive file=web1.qcow2,if=none,id=d0,format=qcow2,cache=none,aio=native,discard=unmap \
  -device virtio-blk-pci,drive=d0,bootindex=1 \
  -netdev tap,id=n0,vhost=on,script=no,downscript=no \
  -device virtio-net-pci,netdev=n0,mac=52:54:00:12:34:56 \
  -device virtio-balloon-pci \
  -device virtio-rng-pci \
  -display none -serial mon:stdio \
  -qmp unix:/tmp/qmp.sock,server,wait=off
```
Pattern: **backend** (`-drive`, `-netdev`, `-object`, `-chardev`) + **frontend** (`-device`) wired by `id`. Learn this pairing and every QEMU flag becomes legible.

Quick no-libvirt test (needs /dev/kvm):
```bash
qemu-system-x86_64 -accel kvm -m 1G -nographic \
  -drive file=cloud.qcow2,if=virtio -drive file=seed.iso,media=cdrom \
  -nic user,hostfwd=tcp::2222-:22
ssh -p 2222 dev@localhost
```

## 3. Machine types and CPU models
* **`q35`** (PCIe, AHCI, modern; default for new VMs) vs **`pc`/i440FX** (legacy PCI, older guests).
* Machine types are **versioned** (`pc-q35-8.2`). Pinning a version keeps guest-visible hardware stable across QEMU upgrades — essential for live migration. `virsh capabilities` and `qemu-system-x86_64 -machine help` list them.
* CPU models: `-cpu help`; `host` (passthrough), `max` (all features TCG/KVM can offer), named ones (`Skylake-Server`, `EPYC`, `Haswell-noTSX`). Add/remove flags: `-cpu Skylake-Server,+avx512f,-hle`.
* `libvirt` equivalent: `virsh domcapabilities` shows what the *installed* QEMU+KVM allows.

## 4. Disk images with qemu-img

```bash
qemu-img info disk.qcow2                    # format, virtual vs disk size, backing file
qemu-img info --backing-chain top.qcow2
qemu-img create -f qcow2 disk.qcow2 20G
qemu-img create -f qcow2 -o preallocation=metadata disk.qcow2 20G
qemu-img create -f qcow2 -F qcow2 -b base.qcow2 overlay.qcow2      # COW overlay
qemu-img convert -p -f qcow2 -O raw  a.qcow2 a.raw
qemu-img convert -p -f raw   -O qcow2 -c a.raw a.qcow2             # -c compress
qemu-img convert -O qcow2 -o compression_type=zstd a.qcow2 b.qcow2 # (verify: needs recent QEMU)
qemu-img resize disk.qcow2 +10G            # then grow partition + FS inside guest
qemu-img resize --shrink disk.raw 10G      # DANGEROUS: shrink guest FS first
qemu-img check disk.qcow2                  # consistency; add -r all to repair
qemu-img commit overlay.qcow2              # merge overlay INTO its backing file (offline)
qemu-img rebase -b newbase.qcow2 -F qcow2 overlay.qcow2   # re-point backing
qemu-img map --output=json disk.qcow2      # allocated extents
qemu-img compare a.img b.img
qemu-img bench -f qcow2 -t none -w -c 100000 disk.qcow2   # quick I/O sanity
```
Never run `qemu-img` write operations on an image a running VM has open (qcow2 has image locking; `-U` overrides — don't).

Formats: **raw** (fastest, no features; sparse files fine), **qcow2** (COW, snapshots, compression, encryption, bitmaps), `vmdk`/`vhdx`/`vdi` for conversion from other hypervisors, `luks` (encrypted raw).

## 5. qcow2 internals and backing chains

qcow2 = a file made of **clusters** (default 64 KiB) addressed through two-level tables:

```
 header ─► L1 table ─► L2 tables ─► data clusters
              │refcount table/blocks track which clusters are in use (enables snapshots + COW)
```
Read path: guest offset → L1 → L2 → cluster; if unallocated, **fall through to the backing file**. Write path: allocate cluster in the top layer (COW copy first for partial writes).

```
 base.qcow2 (read-only, golden Ubuntu)      <- shared by many VMs
     ▲  backing
 web1.qcow2   web2.qcow2   web3.qcow2       <- tiny per-VM overlays
```
Benefits: fast provisioning (create overlay = ms), disk-space sharing, easy "revert" (delete overlay). Costs: long chains slow reads and complicate backup; **never modify the base after overlays exist** — it corrupts every overlay. Keep chains short (< ~5) and flatten with `qemu-img convert` or live `blockpull`/`blockcommit` (see [06](06-advanced-ops.md)).

Options: `cluster_size` (larger = better sequential, more COW amplification), `lazy_refcounts`, `l2-cache-size` (a big image with a small L2 cache = slow random I/O; libvirt/QEMU default cache covers 32 GiB by default **(verify)**; set `l2-cache-size`/`cache-clean-interval`), `preallocation=metadata|falloc|full`, `extended_l2=on` (subclusters; **verify** version support).

## 6. Block layer tuning

| Knob | Values | Guidance |
|------|--------|----------|
| `cache=` | `none` (O_DIRECT), `writeback`, `writethrough`, `directsync`, `unsafe` | `none` default for servers; `writeback` is fast but data in host RAM on host crash (guest flushes still honored); `unsafe` ignores flush → **tests only** |
| `aio=` | `threads`, `native` (Linux AIO, needs O_DIRECT), `io_uring` | `native` or `io_uring` **(verify)** with `cache=none`; `threads` for page-cache modes |
| `discard=` | `ignore`, `unmap` | `unmap` + guest `fstrim` reclaims space |
| `detect-zeroes=` | `off`, `on`, `unmap` | turn zero writes into holes |
| bus | `virtio-blk` vs `virtio-scsi` | blk = lowest overhead, one queue per device (multi-queue available); scsi = many disks, TRIM, passthrough LUNs, hot-plug scale |
| `iothread` | per-device | takes disk work off main loop; one iothread per busy disk |
| `num-queues` | = vCPUs | virtio-blk multiqueue **(verify)** |

Throttling: `<iotune>` / `virsh blkdeviotune NAME vda --total-iops-sec 2000 --total-bytes-sec 200M --live`.

## 7. QMP: controlling a live QEMU

QMP = JSON-RPC over a socket. libvirt uses it for everything; you can too, to see what's really happening.

```bash
# via libvirt (safe: libvirt owns the monitor)
virsh qemu-monitor-command NAME '{"execute":"query-status"}'
virsh qemu-monitor-command NAME '{"execute":"query-block"}' --pretty
virsh qemu-monitor-command NAME '{"execute":"query-cpus-fast"}'
virsh qemu-monitor-command NAME --hmp 'info network'

# standalone qemu started with  -qmp unix:/tmp/qmp.sock,server,wait=off
socat - UNIX-CONNECT:/tmp/qmp.sock
{"execute":"qmp_capabilities"}            # MUST be the first command (negotiation)
{"execute":"query-status"}
{"return": {"status": "running", "running": true}}
{"execute":"system_powerdown"}
{"execute":"quit"}
```
Message types: **command** `{"execute", "arguments", "id"}`, **return/error** `{"return"}` / `{"error":{"class","desc"}}`, **event** `{"event":"SHUTDOWN","timestamp":...}` (async: `BLOCK_JOB_COMPLETED`, `MIGRATION`, `DEVICE_DELETED`, `RESET`...).

Warning: sending QMP behind libvirt's back (`qemu-monitor-command`) taints the domain (`virsh dominfo` / log "tainted") — fine for debugging, not for automation.

QEMU Guest Agent (separate channel `org.qemu.guest_agent.0`, needs `qemu-guest-agent` in guest):
```bash
virsh qemu-agent-command NAME '{"execute":"guest-ping"}'
virsh qemu-agent-command NAME '{"execute":"guest-network-get-interfaces"}'
virsh domfsfreeze NAME ; virsh domfsthaw NAME      # consistent snapshots
virsh domfsinfo NAME ; virsh domtime NAME --sync
```

## 8. Devices catalogue

| Need | Device | Notes |
|------|--------|-------|
| Disk | `virtio-blk-pci`, `virtio-scsi-pci` (+`scsi-hd`), `nvme` | NVMe emulation for guests without virtio |
| NIC | `virtio-net-pci` (+ `vhost=on`), `e1000e`, `rtl8139` | e1000e for installers without virtio |
| Display | `virtio-vga`, `qxl`, `VGA`, `virtio-gpu` (+virgl/venus) | |
| Input | `usb-tablet`, `virtio-input` | tablet gives absolute pointer (no mouse capture) |
| USB | `qemu-xhci`, `usb-host` (passthrough), `usb-redir` | |
| Sharing | `virtio-9p` (old), **virtiofs** (`vhost-user-fs` + `virtiofsd`) | needs shared `memfd` memory backing |
| Socket | `vhost-vsock-pci` | host↔guest sockets by CID, no networking |
| Balloon / RNG / watchdog | `virtio-balloon`, `virtio-rng`, `i6300esb` | |
| PCI passthrough | `vfio-pci` | see [05](05-performance-tuning.md) |
| TPM | `tpm-tis` / `tpm-crb` + `swtpm` backend | |

## 9. Firmware, TPM, secure boot
* **SeaBIOS** (legacy BIOS) default; **OVMF** (UEFI) for Windows 11, secure boot, big disks, modern distros. Two files: `OVMF_CODE.fd` (read-only) and per-VM `OVMF_VARS.fd` (NVRAM, writable copy). Paths differ by distro (`/usr/share/OVMF/`, `/usr/share/edk2/ovmf/`) **(verify)**.
* Secure Boot: use the `_4M`/`.secboot` OVMF variants + `<smm state='on'/>` + `<loader secure='yes'>`; enrolled keys live in VARS.
* vTPM: `swtpm` process per VM; libvirt `<tpm model='tpm-crb'><backend type='emulator' version='2.0'/></tpm>`. State stored in `/var/lib/libvirt/swtpm/` — **back it up** with the VM or BitLocker/measured boot will break.

## 10. Other architectures and TCG
```bash
qemu-system-aarch64 -M virt -cpu cortex-a72 -accel tcg ...     # run ARM on x86 (slow)
qemu-system-aarch64 -M virt -cpu host -accel kvm ...            # ARM on ARM, fast
```
`qemu-user` + binfmt runs foreign-arch *binaries* (that's how Docker multi-arch builds work) — no VM at all.

## 11. References
1. QEMU docs: https://www.qemu.org/docs/master/
2. `qemu-img(1)`, `qemu-system-x86_64(1)` man pages.
3. QMP reference manual (QEMU docs, "QEMU QMP Reference Manual").
4. qcow2 spec: `docs/interop/qcow2.txt` in the QEMU tree.

*(URLs were not fetched.)*
