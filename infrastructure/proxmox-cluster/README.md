# Proxmox VE cluster ("Brazil")

Three small Proxmox VE 9 nodes joined into one cluster: two run every everyday service in the lab, and the third is dedicated to an isolated malware lab. 24 guests, shared NFS storage, and a handful of host-level scripts that keep storage and containers healthy.

## Overview

The homelab runs on low-power mini PCs instead of one large server. Clustering them gives me a single web UI and API for all of them, storage definitions that are shared between them, and the option to move guests between nodes. Most services run as unprivileged LXC containers, which are light enough that two laptop-class CPUs can host a password manager, a photo library, a document archive, a media server, network monitoring and several apps I wrote myself.

## Walkthrough

### Datacenter overview

![Datacenter summary with cluster health, guest counts and combined resources](screenshots/01-datacenter-summary.png)
*Datacenter summary: the "Brazil" cluster is quorate with both nodes online, 15 guests running, and the combined CPU, memory and storage of both nodes.*

The datacenter view is the top of the tree. Health shows the cluster name and quorum, the guest panel counts running and stopped VMs and containers (the three stopped VMs are desktop VMs I start only when needed), and the resource gauges add up both nodes: 20 CPU threads, about 27 GiB of RAM and 2.8 TiB of storage.

![Datacenter search view listing every guest with resource usage](screenshots/02-guest-list.png)
*Every guest, node and storage in one sortable list, with disk, memory and CPU usage and uptime.*

The search view lists every resource in the cluster. It is the quickest way to see which guest is busy: here Chess-64 is using its full CPU allocation while every other container sits near idle.

### The nodes

The datacenter screenshots above were taken before node3 joined; the node summaries below include it.

![Brazilnode1 summary](screenshots/03-node1-summary.png)
*Brazilnode1: Ryzen 5 5500U with 12 threads and about 13.5 GiB of RAM, hosting 11 guests.*

![Brazilnode2 summary](screenshots/04-node2-summary.png)
*Brazilnode2: Ryzen 3 5300U with 8 threads and about 13.5 GiB of RAM, hosting 9 guests.*

Brazilnode1 is the larger machine and carries the heavier services (Jellyfin, the NAS, Chess-64, Vaultwarden, the monitoring guests and the stopped desktop VMs). Brazilnode2 runs Radicale, Immich, Paperless-ngx, Home Assistant, Worklog and most of my own apps. Both run Proxmox VE 9 on Debian 13 and boot via EFI from a 256 GB NVMe drive.

![node3 summary](screenshots/10-node3-summary.png)
*node3: Ryzen 3 5300U with 8 threads and about 13.5 GiB of RAM, hosting only the four guests of the malware lab.*

node3 joined later as a dedicated host for the [malware analysis lab](https://github.com/dmurillosan/malware-lab). Detonations run on separate hardware, so they never share a kernel, memory or disks with the password vault or the photo library. The VM and container boundaries on node3 are the main line of defense: node3 is a full cluster member, so a complete escape to its host would still reach the cluster.

### Storage

![Datacenter storage list with local, LVM-thin and three NFS storages](screenshots/05-datacenter-storage.png)
*Cluster storage: each node's local directory and LVM-thin pool, plus three NFS storages shared by both nodes.*

Guest root disks live on each node's local LVM-thin pool on NVMe. Bulk data lives on three NFS storages that are defined once for the cluster and mounted on Brazilnode1 and Brazilnode2 (they are scoped away from node3, so the malware lab never sees the NAS): `nfs-hdd2tb` and `nfs-hdd500` are exported from the 2 TB and 500 GB hard drives in Brazilnode1, and `nfs-hdd160` from a 160 GB drive in Brazilnode2. Together they add about 2.5 TB and hold container volumes and the large media libraries.

### Networking

![Brazilnode1 network configuration](screenshots/06-node1-network.png)
*Brazilnode1 networking: the wired NIC bridged as `vmbr0` on the LAN, plus an internal bridge `vmbr1` with no uplink (MAC-based interface names replaced).*

Each node has one Linux bridge (`vmbr0`) on its wired NIC, and every guest attaches to it, so guests get ordinary LAN addresses. Brazilnode1 also has an isolated bridge (`vmbr1`) with no physical port, available for lab networks that should not touch the LAN. Wi-Fi and the second NIC are unused. node3 adds two bridges, `vmbr66` and `vmbr67`, that have no physical port and no host address (IPv6 is turned off on them too); they carry only the malware lab's detonation and analysis traffic. Remote access does not go through the nodes: each guest runs its own Tailscale client, and nothing is port-forwarded from the internet.

### How containers get storage and devices

![CT 108 resources with two mount points and a TUN device](screenshots/07-ct108-resources.png)
*The NAS container (CT 108): a host USB drive bind-mounted at `/mnt/nas/media`, a 200 GB volume on NFS storage at `/mnt/nas/extra`, and `/dev/net/tun` for Tailscale.*

![CT 110 resources with a read-only media mount and GPU devices](screenshots/08-ct110-resources.png)
*Jellyfin (CT 110): the same media folder mounted read-only, plus the iGPU's render and card devices passed through with mapped group IDs.*

![CT 112 resources with NFS bind mounts](screenshots/09-ct112-resources.png)
*Immich (CT 112) on the other node: its photo storage and a read-only file library both come from the 2 TB NFS share.*

The container resource pages show the pattern I use across the lab. Containers stay unprivileged, and data reaches them through Proxmox mount points instead of network shares inside the guest. The same media folder is writable for the NAS and read-only for Jellyfin, so the media server can never delete files. Devices are passed in individually: `/dev/net/tun` for Tailscale in nearly every container, and the AMD iGPU's `/dev/dri` nodes for Jellyfin, with group IDs mapped so the container's render and video groups can use them.

## How it works

- **Cluster:** three nodes in a corosync/knet cluster named "Brazil" (config version 2), one vote each, linked over the LAN. No HA groups, replication, Ceph or ZFS; guests run from local LVM-thin and bulk data is on NFS.
- **Hardware:** Brazilnode1 has an AMD Ryzen 5 5500U (12 threads), 256 GB NVMe, a 500 GB and a 2 TB HDD. Brazilnode2 has a Ryzen 3 5300U (8 threads), 256 GB NVMe and a 160 GB HDD. node3 has a Ryzen 3 5300U (8 threads) and a 256 GB NVMe. All three have about 13.5 GiB of RAM.
- **Guests:** 15 unprivileged LXC containers and 7 QEMU VMs (eth-monitor, Home Assistant OS, three desktop VMs that are normally stopped, and the malware lab's victim and analyst VMs). Docker runs inside a few containers (Immich, Paperless-ngx, Vaultwarden, NetAlertX) with `nesting=1`.
- **Host scripts I wrote:**
  - `setup-usb-media.sh` on Brazilnode1 mounts the USB media drive with an fstab `nofail` entry, lays out the NAS share folders with the right container UID/GID ownership, and installs a udev rule; `usb-nas-remount.service` then remounts the drive and refreshes the containers when it is re-plugged.
  - `disk-wear-check.timer` runs daily and checks the NAS USB drives for head parking, spin-downs and new bad sectors.
  - `paperless-feed.timer` copies documents into the Paperless-ngx consume folder twice a day at idle I/O priority.
  - `immich-nas-watchdog.timer` on Brazilnode2 restarts the Immich container if it started before the NFS share was mounted. It checks a marker file inside the container, has a cooldown to prevent reboot loops, a pause file and a dry-run mode.
- **Firewall:** the datacenter firewall is on with accept-all defaults, so ordinary guests are unaffected; only the malware lab's management NICs carry rules (internet only, LAN blocked), enforced on the host.
- **Access:** the Proxmox web UI is reachable only from private networks.

## Tech stack

`Proxmox VE 9.1` · `Debian 13` · `Linux 6.17` · `corosync/knet` · `LXC (unprivileged)` · `QEMU/KVM` · `LVM-thin` · `NFS v4` · `Linux bridges` · `systemd timers` · `udev` · `Bash` · `Python` · `Tailscale`
