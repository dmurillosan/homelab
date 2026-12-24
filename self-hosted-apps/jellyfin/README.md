# Jellyfin (media server)

A self-hosted media server in an unprivileged container, prepared for GPU transcoding, with a read-only view of the media drive and a curated set of plugins installed by a script I wrote.

## Overview

Jellyfin is the open-source alternative to Plex or a streaming subscription: it organizes a local movie and TV library and streams it to browsers, TVs and phones. In the lab it is the playback side of the media drive that the NAS shares on the network: files land on the drive through the NAS, and Jellyfin only reads them. With Tailscale inside the container it is reachable from my own devices away from home, without port forwarding.

At the time of capture no media library had been added to Jellyfin yet, so the home screen was empty and there are no library or title screenshots here. The server, plugins and container setup are in place.

## Walkthrough

### Plugins

![Jellyfin plugin page listing the installed plugins](screenshots/01-plugins.png)
*Installed plugins: metadata (AudioDB, Fanart, MusicBrainz, OMDb, ListenBrainz, Studio Images), Intro Skipper, Local Intros, Merge Versions, Open Subtitles, Playback Reporting and Reports, all active; the list continues below the visible area.*

Rather than clicking through the plugin catalog, I install plugins with a Python script (`install_plugins.py`). It reads three plugin manifests (the official Jellyfin repository, Intro Skipper's and danieladov's), picks the version of each plugin that matches the server's ABI, verifies each download against its MD5 checksum, and only then stops Jellyfin, backs up `system.xml` with a timestamp and installs. The plugins in the screenshot come from that script, including Intro Skipper (skip-intro buttons), Merge Versions (one entry for several copies of a title) and Playback Reporting and Reports (usage statistics); its install list also includes TMDb Box Sets and Trakt.

### GPU passthrough to the container

![Proxmox resources for CT 110 with the read-only media mount and /dev/dri devices](screenshots/02-proxmox-gpu-passthrough.png)
*Proxmox view of CT 110: 4 cores and about 5 GB RAM, the media drive mounted read-only at `/media`, `/dev/net/tun` for Tailscale, and the iGPU's `renderD128` and `card1` devices with group IDs 993 (render) and 44 (video).*

The host's AMD Radeon iGPU is passed into the unprivileged container as individual device nodes, with group IDs mapped so Jellyfin's user can open them. This is the setup Jellyfin needs for VA-API hardware transcoding. In Jellyfin's own playback settings, hardware acceleration is still set to "None", so transcoding currently runs on the CPU until that option is switched to VA-API.

The media folder is mounted with `ro=1`, so Jellyfin can scan and stream files but can never rename or delete them; the NAS container has the writable mount of the same folder.

## How it works

- **Host:** LXC 110 on Proxmox node Brazilnode1 (AMD Ryzen 5 5500U with Radeon graphics). Unprivileged Ubuntu 24.04, 4 cores, about 5 GB RAM, 32 GB root disk, `nesting=1`.
- **App:** Jellyfin from the Ubuntu `jellyfin` package, running as a systemd service. Cache, metadata and transcodes live on the container's root disk.
- **Media:** host path `/mnt/usb-media` (the USB media drive) bind-mounted read-only at `/media`.
- **GPU:** `/dev/dri/renderD128` (gid 993) and `/dev/dri/card1` (gid 44), mode 0660.
- **Remote access:** `/dev/net/tun` passthrough lets `tailscaled` run in the container, which joins the tailnet as its own node.
- **Plugins:** managed by `install_plugins.py` as described above.

## Tech stack

`Proxmox VE LXC (unprivileged)` · `Ubuntu 24.04` · `Jellyfin` · `AMD iGPU via /dev/dri passthrough` · `Python 3` · `systemd` · `Tailscale`
