# 03 · libvirt in depth

> Level: intermediate. Commands **not executed here**; XML generation is from the tested `domgen` package.

## Contents
1. [Architecture](#1-architecture)
2. [Domain XML anatomy](#2-domain-xml-anatomy)
3. [Networking](#3-networking)
4. [Storage pools and volumes](#4-storage-pools-and-volumes)
5. [Lifecycle and states](#5-lifecycle-and-states)
6. [Security: sVirt, cgroups, polkit](#6-security-svirt-cgroups-polkit)
7. [Events, hooks, logs](#7-events-hooks-logs)
8. [Remote management](#8-remote-management)
9. [Files and directories map](#9-files-and-directories-map)
10. [References](#10-references)

## 1. Architecture

```
 virsh / virt-manager / Nova / KubeVirt / your Go-Python-C program
        │  libvirt client library (libvirt.so)  -- "connect to a URI"
        ▼
  ┌────────────────────────── libvirtd (or virtqemud etc.) ───────────────────────┐
  │ generic API layer ──► drivers:  QEMU/KVM · network · storage · nodedev ·      │
  │                                 secret · nwfilter · interface                  │
  └────────────┬───────────────────────────────────────────────────────────────────┘
               │ for each VM: build cmdline from XML, create cgroup, label (SELinux/AppArmor),
               │ fork qemu-system-*, open QMP monitor socket, keep a state file
               ▼
         qemu-system-x86_64 -name guest=web1 -machine q35,accel=kvm ... -qmp unix:...
```

Key ideas:
* libvirt is **stateful about definitions** (XML under `/etc/libvirt`) and **stateless about running VMs** across daemon restarts: it re-attaches to running QEMU processes via their monitor sockets. Restarting libvirtd does not kill VMs.
* **Modular daemons** (libvirt ≥ 5.x introduced, default on newer distros **(verify)**): one daemon per driver (`virtqemud`, `virtnetworkd`, `virtstoraged`...), socket activated, with `virtproxyd` for remote/legacy socket compatibility.
* Everything is **XML in / XML out**, with a long-term-stable API: your code written against libvirt 1.x still works.

## 2. Domain XML anatomy

Top-level sections of `<domain type='kvm'>` and what each does:

| Element | Meaning | Notes |
|---------|---------|-------|
| `<name>`, `<uuid>` | identity | name must be unique per host; uuid auto-generated if omitted |
| `<memory>`, `<currentMemory>` | max / current RAM | difference is balloon headroom |
| `<memoryBacking>` | hugepages, `locked`, `nosharepages`, `source type=memfd` | needed for vhost-user/virtiofs (`memfd`+`shared`) |
| `<vcpu placement='static' current='2'>4</vcpu>` | max 4, online 2 | hot-plug vCPUs up to max |
| `<iothreads>` | dedicated disk I/O threads | pair with `<driver iothread='1'>` |
| `<cputune>` | `vcpupin`, `emulatorpin`, `iothreadpin`, `shares`, `quota` | see [05](05-performance-tuning.md) |
| `<numatune>` | memory node binding | |
| `<os>` | `<type arch machine>`, `<loader>`/`<nvram>` (UEFI), `<boot dev>` | machine `q35` = modern PCIe; `pc` = legacy i440FX |
| `<features>` | `acpi`, `apic`, `hyperv` enlightenments, `kvm hidden`, `smm`, `vmport` | |
| `<cpu>` | `mode=host-passthrough | host-model | custom` (+`<model>`, `<feature>`), `<topology>`, `<numa>` | defines migratability |
| `<clock>` | `utc`, timers `<timer name='hpet' present='no'/>` | Windows: `localtime` or hyperv timers |
| `<on_poweroff/_reboot/_crash>` | policy | |
| `<devices>` | everything the guest sees | below |
| `<seclabel>` | sVirt labelling | usually `dynamic` |

`<devices>` children: `emulator`, `disk`, `interface`, `controller`, `serial`/`console`, `channel` (guest agent, spice), `graphics`, `video`, `input`, `memballoon`, `rng`, `tpm`, `hostdev` (passthrough), `filesystem` (virtiofs), `vsock`, `watchdog`, `redirdev`.

### CPU modes — the migration trade-off

| Mode | Guest sees | Performance | Live migration |
|------|-----------|-------------|----------------|
| `host-passthrough` | exact host CPU (all flags) | best | only between **identical** CPUs |
| `host-model` | closest named model + flags libvirt expands at start | very good | works across *similar* hosts (same or newer) |
| `custom` + `<model>` | e.g. `Skylake-Server-v4` baseline | slightly less | best for heterogeneous fleets |

IaaS rule: **fleet-wide baseline `custom` model** (compute `virsh cpu-baseline`) unless every host is identical.

### Disk element, line by line

```xml
<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' cache='none' io='native' discard='unmap' iothread='1'/>
  <source file='/var/lib/libvirt/images/web1.qcow2'/>
  <target dev='vda' bus='virtio'/>
</disk>
```
* `type='file|block|network'` — where bytes come from (file, `/dev/vg/lv`, `rbd`/`nbd`/`iscsi`).
* `driver type` — **must match the real format** (declaring `raw` for qcow2 = guest sees the qcow2 header as data and libvirt can't confine backing files; security issue).
* `cache='none'` → `O_DIRECT`, bypasses host page cache; safe + predictable; pair with `io='native'`.
* `discard='unmap'` — guest TRIM frees space in sparse files.
* `target dev` — a *hint*; actual name in the guest depends on bus/driver.

## 3. Networking

`virsh net-list --all`; networks are defined by XML. Types:

| Mode | XML | Guest reachability | Typical use |
|------|-----|--------------------|-------------|
| NAT (default) | `<forward mode='nat'/>` | guests ↔ host, outbound NAT; inbound needs port-forward | desktop/lab |
| Routed | `<forward mode='route'/>` | guests routable, you add upstream routes | datacenter L3 |
| Isolated | no `<forward>` | guests ↔ host/each other only | private lab nets |
| Bridge (host bridge) | `<interface type='bridge'><source bridge='br0'/>` | guest is on the physical LAN | servers; **recommended for IaaS** |
| macvtap | `<interface type='direct'>` | on LAN; host↔guest traffic blocked on same NIC | simple, no bridge |
| Passthrough/SR-IOV | `<hostdev>` / `<forward mode='hostdev'>` | hardware NIC/VF | NFV, low latency |
| user (slirp/passt) | `<interface type='user'>` | outbound only; for `qemu:///session` | unprivileged dev |

The default NAT network:
* bridge `virbr0`, host IP `192.168.122.1/24`, **dnsmasq** instance serving DHCP/DNS only for that bridge, iptables/nftables rules for masquerade.
* Leases: `virsh net-dhcp-leases default`.
* Static lease: `virsh net-update default add ip-dhcp-host "<host mac='52:54:00:aa:bb:cc' ip='192.168.122.50'/>" --live --config`.

Generating a NAT network with the tested helper (real output of `ExampleNetworkXML`):

```xml
<network>
  <name>lab</name>
  <forward mode='nat'/>
  <bridge name='virbr1' stp='on' delay='0'/>
  <ip address='10.10.0.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.10.0.10' end='10.10.0.200'/>
    </dhcp>
  </ip>
</network>
```
```bash
virsh net-define lab.xml && virsh net-start lab && virsh net-autostart lab
```

### Host bridge for real servers (netplan example)

```yaml
# /etc/netplan/01-br0.yaml   (Ubuntu; other distros: NetworkManager / systemd-networkd / ifcfg)
network:
  version: 2
  ethernets: { eno1: {} }
  bridges:
    br0:
      interfaces: [eno1]
      dhcp4: true
```
Then in the domain: `<interface type='bridge'><source bridge='br0'/><model type='virtio'/></interface>`.

### Firewall gotcha (very common)
Docker sets the iptables `FORWARD` policy to `DROP`, which silently breaks libvirt NAT guests' outbound traffic when both run on one host. Fix: allow `virbr0` forwarding in `DOCKER-USER` (`iptables -I DOCKER-USER -i virbr0 -j ACCEPT; iptables -I DOCKER-USER -o virbr0 -j ACCEPT`) or use a dedicated host. Newer libvirt can use an nftables backend **(verify version/config)**.

## 4. Storage pools and volumes

A **pool** = a source of volumes. A **volume** = one disk image/LUN.

| Pool type | Backing | Use |
|-----------|---------|-----|
| `dir` | a directory | default: `/var/lib/libvirt/images` |
| `fs` / `netfs` | mounted block device / NFS | shared storage for migration |
| `logical` | LVM VG | thin/fast, snapshots via LVM |
| `disk` | partitions | rare |
| `iscsi` / `iscsi-direct` | iSCSI target | SAN |
| `rbd` | Ceph RBD | cloud scale |
| `zfs`, `gluster`, `sheepdog`, `mpath` | … | specialised |

```bash
virsh pool-define-as images dir --target /data/images
virsh pool-build images && virsh pool-start images && virsh pool-autostart images
virsh vol-create-as images web1.qcow2 20G --format qcow2
virsh vol-list images ; virsh vol-info web1.qcow2 --pool images
virsh vol-clone --pool images base.qcow2 web2.qcow2
virsh vol-resize web1.qcow2 40G --pool images
virsh vol-delete web1.qcow2 --pool images
```
Remember `pool-refresh` after changing files behind libvirt's back.

## 5. Lifecycle and states

```
            define                start
 (nothing) ─────────► shut off ─────────► running ◄──resume── paused
                         ▲   ▲               │ │ └─suspend──────▲
                         │   └─shutdown/destroy┘ │
                    undefine                     └─crash─► crashed / pmsuspended
```
`virsh domstate NAME --reason` explains *why* (e.g. `paused (ioerror)` = host disk full, `crashed (panicked)`).

Persistent vs live config: many commands take `--live`, `--config`, `--current`. **Forgetting `--config` means the change vanishes at next stop.**

## 6. Security: sVirt, cgroups, polkit

* **sVirt**: each QEMU gets a unique SELinux MCS label (`svirt_t:s0:c123,c456`) or AppArmor profile, and its disks get the matching label, so a hacked VM can't read another VM's disk. Disable it and you remove the main hypervisor-escape containment. Symptom of mislabeled storage path: `Permission denied` on start even though unix perms look right → check `ausearch -m avc -ts recent` or `/var/log/audit`, `restorecon -Rv /path` or use `/var/lib/libvirt/images`.
* **cgroups v2**: libvirt creates `machine.slice/machine-qemu\x2d…scope` per VM; `virsh schedinfo`, `memtune`, `blkiotune`, `blkdeviotune`, `domiftune` set limits.
* **QEMU runs unprivileged** (`qemu` / `libvirt-qemu` user, set in `/etc/libvirt/qemu.conf` `user=`/`group=`).
* **polkit/groups** gate who may connect to `qemu:///system` (`libvirt` group or polkit rules).
* Seccomp sandbox on QEMU (`seccomp_sandbox` in qemu.conf).
* Secrets (Ceph keys, LUKS passphrases): `virsh secret-*`, never in XML plaintext.

## 7. Events, hooks, logs

```bash
virsh event --all --loop                 # stream lifecycle events (what orchestrators subscribe to)
virsh qemu-monitor-event NAME --loop     # raw QMP events
journalctl -u libvirtd -f                # daemon log (virtqemud for modular)
tail -f /var/log/libvirt/qemu/NAME.log   # QEMU's own stderr + the exact command line
virsh qemu-monitor-command NAME --hmp 'info status'
```
Hooks: executables in `/etc/libvirt/hooks/` (`qemu`, `network`, ...) are run with `prepare/start/started/stopped/release/migrate` stages — used for firewall rules, hugepage reservation, GPU unbind.

Log tuning: `/etc/libvirt/libvirtd.conf` `log_filters="3:remote 4:event 3:util.json 3:rpc"`, `log_outputs="1:file:/var/log/libvirt/libvirtd.log"` **(verify syntax)**.

## 8. Remote management

```bash
virsh -c qemu+ssh://root@host2/system list --all      # easiest: SSH transport
virsh -c qemu+tls://host2/system list                 # TLS certs, port 16514
virsh -c qemu+tcp://host2/system ...                  # plaintext! lab only
```
Use `ssh-agent` keys; libvirt runs `nc`/`virt-ssh-helper` on the far end **(verify required helper on your version)**. For a fleet, prefer TLS with client certs or an SSH CA.

## 9. Files and directories map

| Path | Content |
|------|---------|
| `/etc/libvirt/qemu/*.xml` | persistent domain definitions (don't hand-edit while running; use `virsh edit`) |
| `/etc/libvirt/qemu/networks/` | network definitions |
| `/etc/libvirt/storage/` | pool definitions |
| `/etc/libvirt/qemu.conf` | QEMU driver config (user, nvram, hugepages, security) |
| `/etc/libvirt/libvirtd.conf` | daemon config (listen, auth, logging) |
| `/var/lib/libvirt/images/` | default disk images |
| `/var/lib/libvirt/qemu/` | runtime state, nvram, snapshots metadata, `save/`, `dump/` |
| `/run/libvirt/` | sockets, runtime state (tmpfs) |
| `/var/log/libvirt/qemu/NAME.log` | per-VM QEMU log |
| `~/.config/libvirt/` | session-mode equivalents |

## 10. References
1. libvirt domain XML format: https://libvirt.org/formatdomain.html
2. libvirt network XML: https://libvirt.org/formatnetwork.html
3. libvirt storage: https://libvirt.org/storage.html
4. libvirt security (sVirt): https://libvirt.org/drvqemu.html
5. `man virsh`

*(URLs were not fetched.)*
