# Immich

A self-hosted photo and video library that replaces a cloud photo service. It runs as a Docker Compose stack inside an unprivileged LXC, keeps the media on NAS storage, and is reached privately over Tailscale.

`LXC 112` `node: Brazilnode2` `Debian 13` `Docker Compose` `NFS storage` `Tailscale`

> This service is documented from its configuration only. I chose not to sign in for these docs, so there are no screenshots of the library itself.

## Overview

Immich is an open-source alternative to Google Photos. It handles uploads from phones and the browser, builds timelines and albums, and runs machine-learning features such as smart search and face recognition. Those features run on my own hardware, not a cloud service.

I run it so photos and videos stay on hardware I control, stored on the lab's 2 TB NAS share instead of a subscription service. An existing file share on the same NAS is also mounted read-only, so Immich can see those files without being able to change them.

## How it works

### Container and resources

Immich runs in LXC 112 on the Proxmox node Brazilnode2. The container is unprivileged Debian 13 with 4 vCPU, 6 GB of RAM and a 40 GB root disk on the node's local LVM-thin pool. It starts automatically at boot. The `nesting` and `keyctl` features are enabled so Docker CE and the Compose plugin can run inside an unprivileged LXC, which avoids the overhead of a full VM.

### Docker Compose stack

The stack is the upstream Immich Compose project in `/opt/immich`, with my storage changes. It runs four containers, and all of them report healthy:

| Container | Role |
|---|---|
| `immich_server` | Web UI and API. It mounts the upload location and the read-only file share. |
| `immich_machine_learning` | Smart search and face recognition with CPU inference. Downloaded models are kept in a named volume. |
| `immich_postgres` | Immich's PostgreSQL 14 image with the VectorChord and pgvecto.rs vector extensions, pinned by digest. |
| `immich_redis` | Valkey 9, a Redis-compatible store used as the cache and job queue. |

### Storage: NAS media, local database

- The NFS share `/mnt/hdd2tb` (NAS at 192.168.1.x) is defined in Proxmox as the cluster storage `nfs-hdd2tb` and mounted on the host.
- Two directories from that share are passed into the LXC as Proxmox bind mounts:
  - `/mnt/immich` is **read-write**. It is Immich's media and upload storage: originals, thumbnails and encoded video.
  - `/mnt/files` is **read-only**. It is an existing file share that is passed through again, still read-only, into `immich_server`, where it can be used as an external library.
- The PostgreSQL database stays on the container's local disk, as Immich recommends: databases should not run on network shares.

### NAS watchdog on Brazilnode2

If the node boots and starts LXC 112 before the NFS share is mounted, Immich sees empty folders where its storage should be. I wrote a small watchdog on the Proxmox host to catch this case:

- The systemd timer `immich-nas-watchdog.timer` runs 3 minutes after boot and then every 5 minutes.
- The check relies on the `.immich` marker file that Immich writes into each of its storage folders. The script first makes sure the share is mounted on the host and that the marker is there. If the NAS is not available yet, it waits and does nothing.
- Once the NAS is available, the script starts the container if it is stopped (for example, if it failed to start at boot because the share was missing). If the container is running but cannot see its markers, the script restarts it so it picks up the mount.
- A 15-minute **cooldown** means it never acts more than once in that window, so a lasting fault cannot cause a reboot loop.
- A **pause file** turns it off while I stop the container on purpose.
- A **dry-run** mode logs what it would do without doing it. Every action is logged to the journal under its own tag.

### Remote access

`/dev/net/tun` is passed into the LXC, so the container runs its own Tailscale node and joins the tailnet directly. Tailscale Serve publishes the Immich UI over HTTPS on the tailnet only. It is also reachable on the LAN. No router ports are forwarded.

## Tech stack

Immich, Docker CE, Docker Compose, PostgreSQL 14 (VectorChord, pgvecto.rs), Valkey 9, Proxmox VE unprivileged LXC, Debian 13, NFSv4, systemd timers, Bash, Tailscale (Serve).

## Screenshots

None, by choice: I did not sign in to Immich for these docs. Everything above comes from the container configuration, the Compose stack and the host's systemd units.
