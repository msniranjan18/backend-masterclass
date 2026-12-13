# 06 · Advanced operations

> Level: advanced. All commands **not executed here**. Option names tagged **(verify)** differ across libvirt/QEMU versions.

## Contents
1. [Snapshots](#1-snapshots)
2. [Block jobs: blockcopy, blockcommit, blockpull](#2-block-jobs)
3. [Backups and checkpoints](#3-backups-and-checkpoints)
4. [Live migration](#4-live-migration)
5. [Hotplug](#5-hotplug)
6. [Nested virtualization](#6-nested-virtualization)
7. [Windows guests](#7-windows-guests)
8. [libguestfs: edit disks offline](#8-libguestfs-edit-disks-offline)
9. [virtiofs, vsock, guest agent](#9-virtiofs-vsock-guest-agent)
10. [Confidential computing](#10-confidential-computing)
11. [Cloud-init at scale](#11-cloud-init-at-scale)
12. [References](#12-references)

## 1. Snapshots

Three different things share the word:

| Kind | Stores | Where | Command | Notes |
|------|--------|-------|---------|-------|
| **Internal** (qcow2) | disk (+RAM) inside the qcow2 file | one file | `virsh snapshot-create-as NAME s1` | simple, qcow2 only, slower, discouraged for production |
| **External** | new overlay file becomes active; old file frozen as backing | many files | `virsh snapshot-create-as NAME s1 --disk-only --atomic` | production-grade; needs merge later |
| **Storage-level** | LVM/ZFS/Ceph snapshot | storage | `lvcreate -s`, `zfs snapshot`, `rbd snap create` | fastest; need consistency (fsfreeze) |

```bash
# Disk-only external snapshot, consistent via guest agent fs-freeze
virsh snapshot-create-as web1 pre-upgrade --disk-only --atomic --quiesce \
   --diskspec vda,file=/var/lib/libvirt/images/web1.pre-upgrade.qcow2
virsh snapshot-list web1 ; virsh snapshot-info web1 pre-upgrade
# after the snapshot, web1 writes to the NEW overlay; the old file is read-only backing.

# Revert (internal snapshots; for external you re-define XML to the old file) 
virsh snapshot-revert web1 pre-upgrade
virsh snapshot-delete web1 pre-upgrade [--metadata]
```
`--quiesce` needs the guest agent (`virsh domfsfreeze`); without it you get **crash-consistent**, not **application-consistent**, state. With `--memspec` + running VM you get a full "live" snapshot (RAM saved) — long pause on big guests.

## 2. Block jobs

Operations on a **running** VM's disks — each is a QEMU block job, visible with `virsh blockjob NAME vda --info`.

```
 blockcopy   : mirror the active disk to a new file/device (storage migration, flatten, convert)
 blockcommit : merge an overlay DOWN into its backing file (finish an external snapshot)
 blockpull   : pull backing-file data UP into the overlay (flatten chain, detach from base)
```

```bash
# Finish an external snapshot: merge the active overlay into its base and pivot back
virsh blockcommit web1 vda --active --pivot --verbose --wait
# Move a running VM's disk to other storage (storage live-migration)
virsh blockcopy web1 vda /fast-nvme/web1.qcow2 --wait --verbose --pivot --format qcow2
# Flatten: independent of the base image
virsh blockpull web1 vda --wait --verbose
virsh blockjob web1 vda --abort            # cancel
```
Mental model for `--active --pivot`: commit copies overlay data into the base while the guest still writes; when it reaches "ready" (mirror in sync), `--pivot` atomically switches the guest back to the base file.

## 3. Backups and checkpoints

Naïve `cp` of a running qcow2 = corrupt backup. Options:

1. **Stop VM → copy** (simple, downtime).
2. **External snapshot → copy the now-frozen base → blockcommit** (classic, brief I/O consistency need).
3. **libvirt push/pull backup API** (`virsh backup-begin`) — QEMU copies a point-in-time view while the guest runs, using a **dirty bitmap** for incrementals:
```bash
cat > backup.xml <<'X'
<domainbackup mode='push'>
  <disks><disk name='vda' type='file'><target file='/backup/web1.full.qcow2'/><driver type='qcow2'/></disk></disks>
</domainbackup>
X
virsh backup-begin web1 backup.xml --checkpointxml <(echo "<domaincheckpoint><name>cp1</name></domaincheckpoint>") --quiesce  # (verify argument forms)
virsh checkpoint-list web1
# next day: incremental since cp1
#   <domainbackup mode='push'><incremental>cp1</incremental> ... </domainbackup>
```
Pull mode exports the point-in-time disk over **NBD**, letting a backup server read only changed blocks (used by commercial backup products). Needs libvirt ≥ 6.0 / QEMU ≥ 4.2 for the supported implementation **(verify)**.

Don't forget to back up: domain XML (`virsh dumpxml`), NVRAM, vTPM state, secrets, network XML. **Test restores.**

## 4. Live migration

Move a *running* VM to another host with milliseconds–seconds of downtime.

```
  Pre-copy (default)                               Post-copy (opt-in)
  1. copy all RAM while guest runs                 1. brief pause, send CPU+minimal state, resume on DEST
  2. re-send pages dirtied during copy (rounds)    2. DEST page-faults pull missing pages over the network
  3. when remaining dirty set small: pause,        Converges for any dirty rate; BUT if the link dies, the
     send last pages + CPU state, resume on dest   VM is lost (state split across hosts)
```
Pre-requisites: **shared storage** (NFS/Ceph/iSCSI) *or* `--copy-storage-all` (copies disks through the stream); same/compatible **CPU model** (host-passthrough → identical CPUs); same **machine type**; reachable libvirt + migration ports (49152–49215 default); compatible QEMU versions; consistent bridge/network names; hugepages/NUMA available at destination.

```bash
# basic, shared storage
virsh migrate --live --persistent --undefinesource --verbose web1 qemu+ssh://host2/system

# storage not shared (copies disks; destination needs pre-created empty images of same size, or --migrate-disks)
virsh migrate --live --persistent --undefinesource --copy-storage-all --verbose web1 qemu+ssh://host2/system

# tuning
virsh migrate-setmaxdowntime web1 300             # ms of allowed final pause
virsh migrate-setspeed web1 1000                  # MiB/s cap (0 = unlimited)
virsh migrate --live --auto-converge ...          # throttle guest CPU if it dirties too fast
virsh migrate --live --postcopy --postcopy-after-precopy ...  # then: virsh migrate-postcopy web1
virsh migrate --live --parallel --parallel-connections 4 ...  # multifd: use multiple TCP streams
virsh migrate --live --compressed ...             # (verify; multifd compression alternatives)
virsh migrate --live --p2p --tunnelled ...        # peer-to-peer; tunnelled through libvirtd (slower, firewall-friendly)
virsh domjobinfo web1                             # progress: data remaining, dirty rate, downtime
virsh domjobabort web1                            # cancel
```
Tuning thinking: migration time ≈ RAM_size / (link − dirty_rate). If dirty rate ≥ link bandwidth, pre-copy never converges → use auto-converge, post-copy, bigger link/multifd, or `--zerocopy`/RDMA **(verify)**. Always **test with a memory-dirtying load** (`stress-ng --vm 2 --vm-bytes 80%`) before promising SLAs.

Failure modes: CPU feature mismatch ("unsupported configuration: guest CPU doesn't match specification"), different machine type version, missing disk path/permissions on destination, firewall blocking migration port, source uses `host-passthrough` with a newer CPU, `/dev/shm`/hugepage shortage, NVRAM/TPM state not copied (libvirt handles with `--persistent`, verify for swtpm **(verify)**).

## 5. Hotplug

```bash
# disk
virsh attach-disk web1 /var/lib/libvirt/images/data.qcow2 vdb --driver qemu --subdriver qcow2 --persistent --live
virsh detach-disk web1 vdb --persistent
# NIC
virsh attach-interface web1 network default --model virtio --persistent --live
virsh detach-interface web1 network --mac 52:54:00:xx:xx:xx --persistent
# generic: any device from XML
virsh attach-device web1 dev.xml --live --config ; virsh detach-device web1 dev.xml --live --config
# CPU / RAM
virsh setvcpus web1 4 --live --config            # up to <vcpu>MAX</vcpu>; to hot-UNplug the guest must cooperate
virsh setmem web1 3G --live                      # balloon (<= max memory)
virsh attach-device web1 dimm.xml --live         # DIMM hotplug: <memory model='dimm'><target><size unit='GiB'>1</size><node>0</node></target></memory>
```
Hot-unplug is a *request* to the guest OS (ACPI/PCIe hotplug); it can fail or hang if the guest doesn't release the device — wait for the `DEVICE_DELETED` event.

## 6. Nested virtualization

Running KVM **inside** a VM (labs, CI that needs `/dev/kvm`, Kubernetes+KubeVirt on cloud VMs).
```bash
# on the L0 host
cat /sys/module/kvm_intel/parameters/nested        # Y or 1  (AMD: kvm_amd)
echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-nested.conf   # many modern kernels default on
```
L1 VM XML: `<cpu mode='host-passthrough'/>` (so `vmx`/`svm` flags are visible). Inside L1 run `grep -c vmx /proc/cpuinfo` and `kvmprobe`. Costs: L2 exits bounce through L0 → expect noticeably slower (~10–50% worse for exit-heavy loads **(verify; workload dependent)**), no live migration of nested state on some versions. Public clouds: only some instance types/providers expose it.

## 7. Windows guests
* Machine: **q35 + OVMF (UEFI)** (+ `<smm state='on'/>`, secure boot for Win11) + **swtpm** TPM 2.0 for Windows 11.
* Drivers: attach the **virtio-win ISO** as a CD; during install "Load driver" for `viostor`/`vioscsi` to see the disk; after install install `NetKVM`, `Balloon`, `vioserial`/QEMU-GA, `viorng`. (Or use e1000e/SATA first, then switch.)
* Performance: `<hyperv>` enlightenments (`relaxed`, `vapic`, `spinlocks retries=8191`, `vpindex`, `synic`, `stimer`, `frequencies`, `tlbflush`, `ipi`…), `<clock offset='localtime'>` with `hypervclock` timer, `hpet` off, `host-passthrough`.
* Guest agent: `qemu-ga` MSI from virtio-win for fs-freeze/VSS-quiesced snapshots and `guest-set-user-password`.
* Licensing: respect Microsoft's terms; no activation tricks here.

## 8. libguestfs: edit disks offline
Launches a tiny appliance VM to operate on image files; works for any image **not in use** by a running VM (or read-only: `--ro`).

```bash
virt-customize -a base.qcow2 --install qemu-guest-agent,curl --root-password locked:disabled \
     --run-command 'systemctl enable qemu-guest-agent' --ssh-inject root:file:key.pub --selinux-relabel
virt-sysprep -a base.qcow2           # "generalize": wipe SSH host keys, machine-id, logs, DHCP leases, bash history
virt-sparsify --in-place disk.qcow2  # reclaim zeroed/free space
virt-resize --expand /dev/sda1 old.qcow2 new.qcow2     # create bigger image, grow partition/FS
virt-df -a disk.qcow2 ; virt-ls -a disk.qcow2 /etc ; virt-cat -a disk.qcow2 /etc/fstab
virt-inspector disk.qcow2            # OS type, apps, fstab
virt-builder fedora-40 -o f40.qcow2 --size 20G --root-password password:x   # (verify available templates)
guestfish --rw -a disk.qcow2 -i      # interactive: ><fs> ls /, edit, download, upload...
guestmount -a disk.qcow2 -i /mnt/guest   # FUSE mount (use --ro unless sure)
```
Golden-image pipeline: **install → virt-customize → virt-sysprep → virt-sparsify → qemu-img convert -c → upload to image store** (this is the heart of an IaaS image service).

## 9. virtiofs, vsock, guest agent
* **virtiofs** (shared dir with near-native performance via FUSE-over-virtio + DAX option):
```xml
<memoryBacking><source type='memfd'/><access mode='shared'/></memoryBacking>
<filesystem type='mount' accessmode='passthrough'>
  <driver type='virtiofs'/>
  <source dir='/srv/share'/>
  <target dir='share'/>
</filesystem>
```
Guest: `mount -t virtiofs share /mnt`. Not live-migratable on many versions **(verify)**.
* **vsock**: `<vsock model='virtio'><cid auto='yes'/></vsock>` → host/guest AF_VSOCK sockets without networking (CID 2 = host). Great for agents.
* **Guest agent**: see [04 §7](04-qemu-deep.md#7-qmp-controlling-a-live-qemu).

## 10. Confidential computing
AMD **SEV / SEV-ES / SEV-SNP**, Intel **TDX**: guest memory encrypted with a key the hypervisor can't read. Needs recent kernel + QEMU + libvirt, firmware support, special OVMF, `<launchSecurity type='sev'>` in XML **(verify per vendor/version)**. Limitations: no live migration in many setups, no memory overcommit/ballooning, attestation flow required to be useful. Treat as an evolving area; read vendor docs.

## 11. Cloud-init at scale
* Data sources: **NoCloud** (`cidata` ISO — used in this guide), **ConfigDrive** (OpenStack), **EC2-style metadata service** (169.254.169.254, what real clouds expose), SMBIOS (`-smbios type=1,serial=ds=nocloud;s=http://...`).
* Files: `meta-data` (instance-id, hostname), `user-data` (#cloud-config or script), `network-config` (v2 netplan-like).
* **instance-id change ⇒ cloud-init treats it as a new instance and re-runs** first-boot modules; reusing it won't. `cloud-init clean --logs` inside the guest resets state for golden images.
* Debug: `cloud-init status --long`, `/var/log/cloud-init.log`, `/var/log/cloud-init-output.log`.

## 12. References
1. libvirt snapshot / backup / migration docs: https://libvirt.org/kbase/ (`incrementalbackupinternals`, `live_full_disk_backup`, `migration`).
2. QEMU docs: "Live Block Operations", "Migration framework".
3. libguestfs: https://libguestfs.org/
4. virtio-win drivers: Fedora project / Red Hat.
5. cloud-init docs.

*(URLs were not fetched.)*
