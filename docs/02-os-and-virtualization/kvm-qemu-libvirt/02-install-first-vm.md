# 02 · Install the stack and boot your first VM

> Level: beginner. All commands in this file are **not executed here** (no KVM host); they follow documented behaviour. Debian/Ubuntu and Fedora/RHEL variants are given.

## Contents
1. [Prerequisites](#1-prerequisites)
2. [Install packages](#2-install-packages)
3. [Permissions and daemons](#3-permissions-and-daemons)
4. [Verify](#4-verify)
5. [First VM, path A: virt-install + cloud image](#5-first-vm-path-a-virt-install--cloud-image)
6. [First VM, path B: ISO install](#6-first-vm-path-b-iso-install)
7. [First VM, path C: define it from XML (what an IaaS does)](#7-first-vm-path-c-define-it-from-xml)
8. [Day-1 virsh commands](#8-day-1-virsh-commands)
9. [Connecting to the guest](#9-connecting-to-the-guest)
10. [References](#10-references)

## 1. Prerequisites
* x86-64 CPU with VT-x/AMD-V enabled in firmware (or ARM64 with virtualization extensions); `grep -Ec '(vmx|svm)' /proc/cpuinfo` > 0.
* ≥ 8 GiB RAM and 40 GiB disk for comfortable labs.
* Root/sudo.

## 2. Install packages

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install -y qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients \
     virtinst bridge-utils ovmf swtpm cloud-image-utils libguestfs-tools

# Fedora / RHEL / Rocky / Alma
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager libguestfs-tools \
     edk2-ovmf swtpm cloud-utils
# RHEL-family: the QEMU binary may live at /usr/libexec/qemu-kvm  (verify)
```

Package roles: `qemu-system-x86` the emulator binary; `qemu-utils` gives `qemu-img`; `libvirt-daemon-system` the daemon(s); `libvirt-clients` gives `virsh`; `virtinst` gives `virt-install`; `ovmf` UEFI firmware; `swtpm` virtual TPM; `cloud-image-utils` gives `cloud-localds`; `libguestfs-tools` gives `virt-customize` etc.

## 3. Permissions and daemons

```bash
sudo systemctl enable --now libvirtd          # monolithic daemon (older/default on many distros)
# Newer distros ship modular daemons; socket-activated (verify your distro):
#   virtqemud, virtnetworkd, virtstoraged, virtnodedevd, virtnwfilterd, virtinterfaced, virtsecretd, virtproxyd
sudo systemctl status libvirtd

sudo usermod -aG libvirt,kvm $USER            # Debian: group 'libvirt'; some distros 'libvirtd'
newgrp libvirt                                # or log out/in
```

Two **connection URIs** — the single biggest beginner confusion:

| URI | Who runs the VM | Network | When to use |
|-----|-----------------|---------|-------------|
| `qemu:///system` | system daemon, QEMU runs as `libvirt-qemu`/`qemu` user | libvirt networks (virbr0), bridges | servers, anything real |
| `qemu:///session` | your own user's daemon | usermode networking only (slirp/passt), no bridges | quick dev, no root |

```bash
export LIBVIRT_DEFAULT_URI=qemu:///system    # put in ~/.bashrc, else virsh may default to session
virsh uri
```

## 4. Verify

```bash
virt-host-validate qemu
# Expect lines like:  QEMU: Checking for hardware virtualization : PASS
#                     QEMU: Checking if device /dev/kvm exists   : PASS
virsh version
virsh net-list --all             # 'default' network (virbr0, 192.168.122.0/24)
virsh pool-list --all            # 'default' storage pool -> /var/lib/libvirt/images
virsh nodeinfo
```

If `default` network is inactive: `virsh net-start default && virsh net-autostart default`.

## 5. First VM, path A: virt-install + cloud image

Cloud images are pre-installed disks that configure themselves on first boot via **cloud-init** — the same mechanism public clouds use.

```bash
cd /var/lib/libvirt/images
sudo wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img   # example URL (verify current)

# 1) make a COW overlay so the base stays pristine, and grow it
sudo qemu-img create -f qcow2 -F qcow2 -b jammy-server-cloudimg-amd64.img web1.qcow2 20G

# 2) cloud-init user-data (no YAML tools needed, just a file)
cat > user-data <<'YAML'
#cloud-config
hostname: web1
users:
  - name: dev
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... you@laptop
package_update: true
packages: [qemu-guest-agent]
runcmd: [systemctl enable --now qemu-guest-agent]
YAML
echo "instance-id: web1" > meta-data

# 3) seed ISO labelled 'cidata' (cloud-init NoCloud datasource looks for this label)
sudo cloud-localds seed-web1.iso user-data meta-data

# 4) create + boot
sudo virt-install --name web1 --memory 2048 --vcpus 2 \
  --cpu host-passthrough \
  --disk path=/var/lib/libvirt/images/web1.qcow2,bus=virtio \
  --disk path=/var/lib/libvirt/images/seed-web1.iso,device=cdrom \
  --osinfo ubuntu22.04 \
  --network network=default,model=virtio \
  --graphics none --import --noautoconsole
```

Notes: `--osinfo` (older: `--os-variant`) picks sane defaults from the libosinfo DB; list with `virt-install --osinfo list` **(verify flag spelling on your version)**. Newer virt-install can generate the seed itself with `--cloud-init` **(verify)**.

## 6. First VM, path B: ISO install

```bash
sudo virt-install --name lab-iso --memory 4096 --vcpus 4 --cpu host-passthrough \
  --disk size=30,format=qcow2,bus=virtio \
  --cdrom /var/lib/libvirt/images/debian-12-netinst.iso \
  --osinfo debian12 --network network=default \
  --graphics vnc,listen=127.0.0.1
# attach with:  virt-viewer lab-iso     (or virt-manager, or ssh -L 5900:127.0.0.1:5900 ...)
```

## 7. First VM, path C: define it from XML

This is what an IaaS compute agent does: **XML in → `define` → `start`**. The repo's `domgen` package generates the XML. Real output (executed under `go test`) for a minimal spec — name `demo`, 1024 MiB, 2 vCPUs, host-passthrough, guest agent channel, one virtio disk `vda`, network `default`:

```xml
<domain type="kvm">
  <name>demo</name>
  <memory unit="MiB">1024</memory>
  <currentMemory unit="MiB">1024</currentMemory>
  <vcpu placement="static">2</vcpu>
  <os>
    <type arch="x86_64" machine="q35">hvm</type>
    <boot dev="hd"></boot>
  </os>
  <features>
    <acpi></acpi>
    <apic></apic>
  </features>
  <cpu mode="host-passthrough" check="none" migratable="on"></cpu>
  <clock offset="utc"></clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-x86_64</emulator>
    <disk type="file" device="disk">
      <driver name="qemu" type="qcow2" cache="none" io="native" discard="unmap"></driver>
      <source file="/var/lib/libvirt/images/demo.qcow2"></source>
      <target dev="vda" bus="virtio"></target>
    </disk>
    <interface type="network">
      <source network="default"></source>
      <model type="virtio"></model>
    </interface>
    <serial type="pty">
      <target port="0"></target>
    </serial>
    <console type="pty">
      <target type="serial" port="0"></target>
    </console>
    <channel type="unix">
      <target type="virtio" name="org.qemu.guest_agent.0"></target>
    </channel>
    <memballoon model="virtio"></memballoon>
    <rng model="virtio">
      <backend model="random">/dev/urandom</backend>
    </rng>
  </devices>
</domain>
```

(Go's `encoding/xml` prints empty elements as `<x></x>`; libvirt accepts that. Note `libvirt` will add many more elements — PCI addresses, controllers, USB — when you `virsh dumpxml` it later.)

```bash
virsh define demo.xml        # persists to /etc/libvirt/qemu/demo.xml, state: shut off
virsh start demo
virsh list --all
```

## 8. Day-1 virsh commands

```bash
virsh list --all                   # all domains + state
virsh start|shutdown|reboot NAME   # shutdown = ACPI request; needs guest cooperation
virsh destroy NAME                 # hard power-off (NOT delete!)
virsh undefine NAME [--nvram] [--remove-all-storage]   # delete definition
virsh autostart NAME               # start on host boot
virsh dominfo NAME ; virsh domstate NAME --reason
virsh dumpxml NAME                 # full live XML
virsh edit NAME                    # edit persistent XML (validated on save)
virsh console NAME                 # serial console; leave with Ctrl+]
virsh domifaddr NAME               # IP from DHCP lease (--source agent needs guest agent)
virsh domblklist NAME ; virsh domiflist NAME
virsh suspend|resume NAME          # pause vCPUs (memory stays)
virsh save NAME file ; virsh restore file   # memory to disk
virsh screenshot NAME out.png
```

Persistent vs transient: `define` makes it **persistent** (XML on disk). `virsh create file.xml` starts a **transient** domain that vanishes when stopped.

## 9. Connecting to the guest
* SSH: `virsh domifaddr web1` → `ssh dev@192.168.122.x` (from host; NAT'd network).
* Serial: `virsh console web1` (cloud images log in on `ttyS0`).
* Graphics: `virt-viewer web1`, VNC/SPICE (bind to 127.0.0.1 and tunnel over SSH; don't expose VNC).

## 10. References
1. libvirt `virsh` manual: https://libvirt.org/manpages/virsh.html
2. virt-install man page (`man virt-install`).
3. cloud-init NoCloud docs: https://cloudinit.readthedocs.io/
4. Distro cloud-image download pages.

*(URLs were not fetched.)*
