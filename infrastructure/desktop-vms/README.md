# Desktop VMs

Three desktop virtual machines on Brazilnode1: two Linux Mint VMs and one Windows 10 VM. All three are provisioned but stopped. They are documented here from their Proxmox configuration only.

`QEMU 103 / 104 / 107` `node: Brazilnode1` `stopped`

## Overview

These VMs give the lab full graphical desktops on demand, alongside the always-on LXC services. They stay stopped until needed, so they use no CPU or RAM while idle. None of them has Proxmox notes or tags recording its purpose, and because they were stopped, nothing was collected from inside them. Where the purpose is not recorded, this page says so plainly.

| VM | Name | OS (install media attached) | vCPU | RAM | Disk | Purpose |
|---|---|---|---|---|---|---|
| 103 | zero-trust | Linux Mint 22.3 XFCE | 4 (1 socket x 4 cores) | 4 GB | 60 GB | Not recorded. The name suggests a workstation for zero-trust networking experiments, but nothing confirms this. |
| 104 | Mintbox | Linux Mint 22.3 XFCE | 2 (2 sockets x 1 core) | about 4 GB (4000 MB) | 32 GB | Not recorded. It looks like a general-purpose Linux desktop. |
| 107 | Windows1 | Windows (x64) | 4 (1 socket x 4 cores) | about 8 GB (8096 MB) | 32 GB | Not recorded. It looks like a general-purpose Windows desktop, for example for Windows-only software. |

## How they are configured

All three share the same layout:

- QEMU/KVM guests on Brazilnode1 with CPU type `x86-64-v2-AES`.
- The system disk is on the node's local LVM-thin pool, attached through VirtIO SCSI with an I/O thread.
- One VirtIO network card on the LAN bridge `vmbr0`, with the Proxmox firewall enabled on the interface.
- The QEMU guest agent is enabled in the VM configuration.
- The OS installer ISO is still attached as a virtual CD-ROM. Whether the installs were finished cannot be confirmed while the VMs are stopped.

No links to other guests or services are recorded for them, and none of their disks are on the NFS storage.

## Tech stack

Proxmox VE (QEMU/KVM), Linux Mint XFCE, Windows, VirtIO SCSI and VirtIO networking, LVM-thin storage, Proxmox firewall.
