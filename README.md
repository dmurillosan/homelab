# Homelab

A three-node Proxmox VE 9 cluster with 24 guests. It runs self-hosted replacements for cloud services, network monitoring, a smart-home hub, several web apps I wrote, and an isolated malware analysis lab on its own node. Storage is backed by NFS, and all remote access is private over Tailscale.

`3 Proxmox nodes` `24 guests (16 LXC, 8 VM)` `20 running` `0 router port forwards`

## Overview

The cluster is called "Brazil". It is a three-node Proxmox VE 9 cluster on Debian 13, built from small, low-power AMD Ryzen machines. The third node is dedicated to a malware analysis lab and is kept apart from everything else. Most guests replace a cloud service with a self-hosted one:

- Vaultwarden for passwords
- Immich for photos
- Paperless-ngx for documents
- Radicale for calendars and contacts
- Jellyfin for media
- Samba for file sharing

Home Assistant OS is the smart-home hub. NetAlertX and an Ubuntu monitoring VM (Grafana, SmokePing, Speedtest Tracker) watch the network. Three desktop VMs are provisioned but kept stopped.

Next to the stock services, several guests run apps I wrote myself: Resume Tailor, ROOM2MP3, the tablet dashboard, Chess-64, Worklog, SoundRoom and Dedup (a NAS organizer). Each of those apps has its own repository, listed under [Projects](#projects).

The same patterns repeat across the lab:

- Running guests join Tailscale directly, using TUN passthrough into the unprivileged LXCs.
- Web apps are published tailnet-only with Tailscale Serve.
- Services run under systemd units and timers I wrote, several of them sandboxed.
- Bulk data sits on NFS storage shared across the cluster and bind-mounted into the containers.

![The Homepage dashboard, the lab's start page, with every service grouped by host](self-hosted-apps/homepage/screenshots/01-overview.png)
*The Homepage dashboard: the lab's start page, with every service grouped by host.*

## Architecture

```mermaid
flowchart TB
  subgraph Brazilnode1["Brazilnode1 (Ryzen 5 5500U)"]
    eth["101 ethernet-monitor<br/><small>VM: Grafana, SmokePing, Speedtest</small>"]
    nax["102 netalertx<br/><small>LXC: Docker</small>"]
    chess["105 Chess-64<br/><small>LXC: own repo</small>"]
    home["106 homepage<br/><small>LXC: dashboard</small>"]
    nas["108 nas<br/><small>LXC: Samba + Cockpit</small>"]
    vw["109 vaultwarden<br/><small>LXC: Docker + Caddy</small>"]
    jf["110 jellyfin<br/><small>LXC: iGPU passthrough</small>"]
    dd["122 dedup<br/><small>LXC: own repo</small>"]
    dvm["103 / 104 / 107 desktop-vms<br/><small>VMs, stopped</small>"]
  end
  subgraph Brazilnode2["Brazilnode2 (Ryzen 3 5300U)"]
    rad["100 radicale<br/><small>LXC: CalDAV/CardDAV</small>"]
    tab["111 tablet-dashboard<br/><small>LXC: own repo</small>"]
    imm["112 immich<br/><small>LXC: Docker Compose</small>"]
    pap["113 paperless-ngx<br/><small>LXC: Docker Compose</small>"]
    r2m["114 ROOM2MP3<br/><small>LXC: own repo</small>"]
    rt["115 Resume Tailor<br/><small>LXC: own repo</small>"]
    ha["116 home-assistant<br/><small>VM: Home Assistant OS</small>"]
    wl["117 worklog<br/><small>LXC: Python + SQLite</small>"]
    sr["118 SoundRoom<br/><small>LXC: own repo</small>"]
    wd["immich NAS watchdog<br/><small>host systemd timer</small>"]
  end
  subgraph node3["node3 (Ryzen 3 5300U), malware lab"]
    mgw["119 malab-gw<br/><small>LXC: fake internet + sensors</small>"]
    mvic["120 malab-victim<br/><small>VM: isolated, no uplink</small>"]
    mana["121 malab-analyst<br/><small>VM: RE + forensics</small>"]
    mgam["123 malab-games<br/><small>VM: second victim, stopped</small>"]
  end
  subgraph Storage["Shared NFS storage (about 2.5 TB)"]
    nfs[("nfs-hdd2tb / nfs-hdd500 / nfs-hdd160")]
  end
  subgraph Remote["Other machines on the tailnet"]
    kasm["kasm<br/><small>Kasm Workspaces</small>"]
    apps["Budget Tracker, Handwrite Studio,<br/>Basketball Analytics, Room Alerts<br/><small>own repos</small>"]
  end
  ts(("Tailscale tailnet"))

  nfs --- imm
  nfs --- pap
  nfs --- nas
  wd -. checks mount .-> imm
  ts --- Brazilnode1
  ts --- Brazilnode2
  ts --- Remote
  mvic --- mgw --- mana
  style dvm stroke-dasharray: 5 5
```

### Compute

There are three Proxmox VE 9 nodes in a corosync/knet cluster:

- **Brazilnode1**: Ryzen 5 5500U (12 threads), a 256 GB NVMe and two HDDs (500 GB and 2 TB). It hosts 11 guests: the monitoring VM, NetAlertX, Chess-64, Homepage, the Samba NAS, Vaultwarden, Jellyfin, Dedup and the three stopped desktop VMs.
- **Brazilnode2**: Ryzen 3 5300U (8 threads), a 256 GB NVMe and a 160 GB HDD. It hosts 9 guests: Radicale, the tablet dashboard, Immich, Paperless-ngx, ROOM2MP3, Resume Tailor, Worklog, SoundRoom and the Home Assistant OS VM.
- **node3**: Ryzen 3 5300U (8 threads) and a 256 GB NVMe. It hosts only the guests of the [malware lab](https://github.com/dmurillosan/malware-lab) (the three described there and a second victim VM that is kept stopped), so detonations never share hardware with the other services.

Guest root disks are on each node's local LVM-thin pool.

### Storage

Three NFS storages (`nfs-hdd2tb`, `nfs-hdd500` and `nfs-hdd160`, about 2.5 TB combined) are mounted on Brazilnode1 and Brazilnode2. They are scoped away from node3, so the malware lab cannot reach the NAS. Services that need bulk storage get it through Proxmox bind mounts into unprivileged LXCs:

- Immich gets read-write media storage plus a read-only file library.
- Paperless-ngx gets its media, consume and export folders.
- The Samba NAS gets a 200 GB volume.

The databases stay on local disk. A USB media drive on Brazilnode1 is shared read-write to the NAS and read-only to Jellyfin, and a udev-triggered remount brings it back after it is reconnected. On Brazilnode2, a watchdog timer restarts the Immich container if it came up before the NFS share was mounted.

### Networking and access

Each node has a flat bridge on the home LAN. node3 also has two bridges with no uplink and no host address for the malware lab's detonation and analysis networks. Remote access goes only through Tailscale: the unprivileged LXCs get `/dev/net/tun` passed through, and Home Assistant uses the Tailscale add-on. Most web UIs are published tailnet-only over HTTPS with Tailscale Serve. Vaultwarden also sits behind a customized Caddy reverse proxy, so one instance works on both the LAN and the tailnet.

### Application layer

- Immich (4 containers), Paperless-ngx (5 containers) and Vaultwarden run as Docker Compose stacks inside LXCs. NetAlertX runs as a standalone Docker container.
- My own apps run directly under systemd, most of them as dedicated users with `NoNewPrivileges` and `ProtectSystem=strict`.
- Custom timers handle app backups, daily yt-dlp updates, weekly Tailscale certificate renewal and the Immich NAS watchdog.

## Highlights

- **Private-by-default remote access**: Every running guest that needs remote access runs its own Tailscale node. Several apps bind only to loopback and are reachable only through Tailscale Serve HTTPS. Nothing is port-forwarded on the router.
- **NFS-backed storage that handles failures**: Media goes on HDD-backed NFS and databases stay on local disk. File libraries are mounted read-only into Immich and Jellyfin. Host-side automation covers the edge cases: the Immich watchdog has a cooldown, a pause file and a dry-run mode, and the USB media drive remounts through udev.
- **Docker inside unprivileged LXCs**: Multi-container Compose stacks run in lightweight containers instead of full VMs, using `nesting` and `keyctl`. I changed the upstream Compose files to use the NAS storage.
- **One Vaultwarden for LAN and tailnet**: A Caddy rule adapts the vault's config response to the requesting host, so a single instance serves both networks over HTTPS.
- **Sandboxed systemd services**: My apps run as dedicated users with a read-only system and a single writable path. They use `CAP_NET_BIND_SERVICE` instead of root.
- **Customized stock services**: Jellyfin has iGPU render-node passthrough with GID mapping and a read-only media mount. The Samba NAS is built by an idempotent provisioning script, with shares that can be edited in Cockpit.
- **Isolated malware lab**: A dedicated node runs a victim VM with no route out, a gateway that fakes the whole internet (DNS, any IP and port, HTTPS with per-host certificates) while capturing everything, and an analyst VM for reverse engineering, memory forensics and replay. Host-side firewall rules and a self-test enforce the isolation. See [malware-lab](https://github.com/dmurillosan/malware-lab).
- **Apps I wrote, hosted here**: Python/FastAPI, Node.js and TypeScript apps, each with its own repository (see [Projects](#projects)). Worklog connects the machines in the lab and keeps a searchable record of the work done across them.

## Services

The services are grouped by role. Each one has its own folder with a README, and screenshots where there is something to show.

```text
homelab/
├── infrastructure/
│   ├── proxmox-cluster/
│   ├── nas/
│   └── desktop-vms/
├── networking-and-monitoring/
│   ├── ethernet-monitor/
│   └── netalertx/
├── self-hosted-apps/
│   ├── homepage/
│   ├── vaultwarden/
│   ├── radicale/
│   ├── jellyfin/
│   ├── immich/
│   ├── paperless-ngx/
│   └── home-assistant/
└── remote-machines/
    └── kasm/
```

### [Infrastructure](infrastructure/README.md)

The cluster itself, its storage and the machines it hosts.

| Service | What it is |
|---|---|
| [proxmox-cluster](infrastructure/proxmox-cluster/README.md) | The two-node Proxmox VE 9 cluster: nodes, LVM-thin and NFS storage, networking and the Proxmox UI. |
| [nas](infrastructure/nas/README.md) | Samba file server in an unprivileged LXC with shares on host-mounted storage, managed through Cockpit. |
| [desktop-vms](infrastructure/desktop-vms/README.md) | Three stopped desktop VMs (two Linux Mint, one Windows 10), documented from their configuration. |

### [Networking and monitoring](networking-and-monitoring/README.md)

The home network, and the tools that watch internet quality and the devices on the LAN.

| Service | What it is |
|---|---|
| [ethernet-monitor](networking-and-monitoring/ethernet-monitor/README.md) | Ubuntu VM that tracks wired internet quality with Grafana dashboards, SmokePing latency graphs and scheduled Speedtest Tracker runs. |
| [netalertx](networking-and-monitoring/netalertx/README.md) | NetAlertX network presence monitor that watches devices joining and leaving the home LAN. |

### [Self-hosted apps](self-hosted-apps/README.md)

Services that replace cloud products, each in its own guest.

| Service | What it is |
|---|---|
| [homepage](self-hosted-apps/homepage/README.md) | The lab's start page (gethomepage). |
| [vaultwarden](self-hosted-apps/vaultwarden/README.md) | Bitwarden-compatible password manager in Docker behind a customized Caddy proxy, for both LAN and tailnet. |
| [radicale](self-hosted-apps/radicale/README.md) | Radicale CalDAV/CardDAV server for calendars and contacts, reachable only over the tailnet. |
| [jellyfin](self-hosted-apps/jellyfin/README.md) | Jellyfin media server with iGPU passthrough for transcoding and a read-only media library. |
| [immich](self-hosted-apps/immich/README.md) | Immich photo and video library in Docker Compose, with NAS-backed media and a host watchdog for the NFS mount. |
| [paperless-ngx](self-hosted-apps/paperless-ngx/README.md) | Paperless-ngx document archive with OCR, plus Tika and Gotenberg for Office and email files, stored on the NAS. |
| [home-assistant](self-hosted-apps/home-assistant/README.md) | Home Assistant OS VM, the smart-home hub, with remote access through the Tailscale add-on. |

### [Remote machines](remote-machines/README.md)

Services on machines outside the cluster, reached over Tailscale.

| Service | What it is |
|---|---|
| [kasm](remote-machines/kasm/README.md) | Kasm Workspaces, which streams containerized desktops and browsers. It runs on a separate machine on the tailnet. |

## Projects

These apps have their own repositories. Some are hosted in this cluster (Chess-64, the tablet dashboard, ROOM2MP3, Resume Tailor, Worklog, SoundRoom, Dedup and the malware lab); the others run on separate machines on the tailnet.

| Project | What it is |
|---|---|
| [malware-lab](https://github.com/dmurillosan/malware-lab) | A Linux malware detonation and analysis lab on its own cluster node: an isolated victim VM, a gateway that fakes the internet and records everything, and an analyst workstation for reverse engineering, forensics and replay. |
| [basketball-analytics](https://github.com/dmurillosan/basketball-analytics) | A basketball stats app: live stat logging, lineups, shot charts, player comparison, a coach view and exported game reports. |
| [budget-tracker](https://github.com/dmurillosan/budget-tracker) | A personal budgeting app with budgets, recurring items, trends, goals, transaction review and reports. |
| [handwrite-studio](https://github.com/dmurillosan/handwrite-studio) | Turns a blank worksheet into an answer key: it inspects the page, labels each block and builds a packet to send to an LLM. |
| [room-alerts](https://github.com/dmurillosan/room-alerts) | An options-alerts app: a redesigned 3D chart front end (Room Alerts Beta) on top of a research backend that paper-trades and validates every strategy. |
| [resume-tailor](https://github.com/dmurillosan/resume-tailor) | A FastAPI job-search workbench with a browser extension (Firefox, Chrome and Edge) that collects job postings, indexes them and tailors resume drafts. |
| [room2mp3](https://github.com/dmurillosan/room2mp3) | A FastAPI and yt-dlp web app that turns video links into MP3 or MP4 files, with a job queue and a download library. |
| [tablet-dashboard](https://github.com/dmurillosan/tablet-dashboard) | A Python wall-tablet display with calendar, weather and commute times, served over Tailscale. |
| [chess-64](https://github.com/dmurillosan/chess-64) | A TypeScript/Vite chess video studio with beat-synced audio and a server-side render queue. |
| [worklog](https://github.com/dmurillosan/worklog) | My Python and SQLite web app that connects the lab, documents the work done across it by project and draws a live map of the homelab. |
| [soundroom](https://github.com/dmurillosan/soundroom) | A beginner-friendly music workstation that runs in the browser, styled like an 80s-90s home studio. |
| [dedup](https://github.com/dmurillosan/dedup) | A "NAS Organizer" web app that finds duplicates, look-alike photos, junk and empty folders on the NAS and proposes a tidier folder structure. |

## Skills

- **Virtualization and infrastructure**: Proxmox VE 9 clustering (corosync/knet), unprivileged LXC containers (nesting, keyctl, device passthrough, GID mapping), QEMU/KVM VMs (VirtIO SCSI with I/O threads), LVM-thin storage, GPU render-node passthrough.
- **Storage**: NFS shared storage, Proxmox bind mounts (read-write and read-only), Samba, Cockpit, udev rules and `nofail` mounts for removable media.
- **Networking and access**: Tailscale (in-container nodes, Serve, certificates, MagicDNS), Caddy reverse proxy with internal-CA TLS, loopback-only service binding.
- **Linux and automation**: Debian 13 and Ubuntu 24.04 administration, systemd services, timers and sandboxing, Bash (idempotent provisioning, watchdogs), Python automation.
- **Containers**: Docker CE inside LXC, Docker Compose multi-container stacks, PostgreSQL (with vector extensions), Valkey, Apache Tika, Gotenberg.
- **Software development**: Python (FastAPI, Uvicorn, Pydantic, Alembic), SQLite and FTS5, TypeScript and Vite, Node.js, vanilla JavaScript single-page apps, Firefox WebExtensions, yt-dlp and FFmpeg, Tesseract OCR, Playwright end-to-end tests, Git worktrees.
- **Security and malware analysis**: network isolation design (no-uplink bridges, host-enforced Proxmox firewall, nftables redirection), INetSim, mitmproxy, Zeek, Suricata with ET Open, Sysmon for Linux, auditd, honeytokens, Volatility 3 with custom kernel symbols, Ghidra, capa, FLOSS, YARA, Sleuth Kit, tcpreplay.
- **Self-hosted applications**: Vaultwarden, Immich, Paperless-ngx, Jellyfin, Home Assistant OS, Radicale, NetAlertX, Grafana, SmokePing, Speedtest Tracker, gethomepage, Kasm Workspaces.

---
<sub>Private IP addresses are masked as 192.168.1.x.</sub>
