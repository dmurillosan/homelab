# NAS (Samba file server with Cockpit)

A container that shares the lab's bulk storage over SMB to computers on the LAN, managed from a web console instead of hand-edited config files.

## Overview

I wanted one network drive for media and shared files that every computer in the house can open, without running a dedicated NAS appliance. The NAS is an unprivileged LXC on Brazilnode1 that runs Samba and serves folders that Proxmox mounts into it from a USB drive and from NFS-backed storage. Cockpit provides a browser-based admin console, and the 45Drives File Sharing module lets me manage the shares there.

## Walkthrough

### Overview in Cockpit

![Cockpit overview of the NAS container](screenshots/01-overview.png)
*Cockpit's overview for the NAS: Ubuntu 24.04, 1 CPU and 1 GiB of RAM, with health, usage and configuration at a glance (machine ID hidden).*

Cockpit is the management console for the container. The overview shows the OS, current CPU and memory use, uptime, and the last login. Cockpit opens in limited-access mode by default; administrative access (sudo) has to be switched on per session before system settings or shares can be changed.

### Samba shares

![Samba share configuration listing the admin, media and shared shares](screenshots/02-samba-shares.png)
*File Sharing (45Drives module): the three SMB shares and their paths under `/mnt/nas`, with the Samba service running and enabled at boot.*

The File Sharing page lists the shares: `media` (read/write for all NAS users), `shared` (shared files for all NAS users) and a restricted share. The shares are stored in Samba's registry rather than in `smb.conf`, which is what lets this module list and edit them. The page also shows the global Samba settings and the state of the Samba service.

### Where the data comes from

![Proxmox resources of CT 108 with its mount points](screenshots/03-proxmox-mounts.png)
*Proxmox view of CT 108: the USB media drive bind-mounted at `/mnt/nas/media`, a 200 GB NFS-backed volume at `/mnt/nas/extra`, and `/dev/net/tun` for Tailscale.*

The container itself owns no data. Proxmox bind-mounts the host's USB media drive at `/mnt/nas/media` (the same folder Jellyfin reads read-only) and attaches a 200 GB volume from the `nfs-hdd500` storage at `/mnt/nas/extra`, which is included in Proxmox backups. A host script on Brazilnode1 lays out the `media`, `shared` and `admin` folders on the USB drive with ownership that matches the container's mapped NAS groups.

## How it works

- **Host:** LXC 108 on Proxmox node Brazilnode1. Unprivileged Ubuntu 24.04, 1 vCPU, 1 GiB RAM, 100 GB root disk, `nesting=1`, DHCP address on `vmbr0` with the Proxmox firewall enabled.
- **File serving:** `smbd` on TCP 445 serves the shares under `/mnt/nas` to LAN clients. Share definitions live in the Samba registry.
- **Provisioning script:** I wrote `nas-setup.sh`, an idempotent Bash script (`set -euo pipefail`) that creates the NAS groups and accounts with randomly generated passwords and defines the shares in the registry. It is safe to re-run and has a `--no-dirs` mode.
- **Management:** Cockpit with the 45Drives `cockpit-file-sharing` module.
- **Storage on the host:** the USB drive is mounted with an fstab `nofail` entry and a udev rule triggers `usb-nas-remount.service` when it is re-plugged; a daily `disk-wear-check` timer watches the USB drives for head parking, spin-downs and new bad sectors.
- **Remote access:** Tailscale runs inside the container through `/dev/net/tun` passthrough, and Tailscale Serve publishes the management console on the tailnet only.

## Tech stack

`Proxmox VE LXC (unprivileged)` · `Ubuntu 24.04` · `Samba (registry shares)` · `Cockpit + 45Drives File Sharing` · `NFS-backed Proxmox storage` · `Bash` · `Python secrets` · `Tailscale Serve`
