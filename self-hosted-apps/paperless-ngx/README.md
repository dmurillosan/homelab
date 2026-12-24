# Paperless-ngx

A self-hosted document archive. Paper and digital documents are OCR'd, indexed and made searchable. It runs as a Docker Compose stack inside an unprivileged LXC, stores the files on NAS storage, and is reached privately over Tailscale.

`LXC 113` `node: Brazilnode2` `Debian 13` `Docker Compose` `NFS storage` `Tailscale`

> This service is documented from its configuration only. I chose not to sign in for these docs, so there are no screenshots of the archive itself.

## Overview

Paperless-ngx turns a pile of scanned letters, receipts and PDFs into a searchable archive. A file dropped into the consume folder is picked up, run through OCR, indexed and stored. After that it can be found by its text, not just its filename.

I run it to go paperless at home without handing my documents to a cloud service. I added Apache Tika and Gotenberg to the stack, so Office files and emails can be ingested as well as PDFs and scans. The documents live on the lab's 2 TB NAS share, not on the container's small root disk.

## How it works

### Container and resources

Paperless-ngx runs in LXC 113 on the Proxmox node Brazilnode2. The container is unprivileged Debian 13 with 2 vCPU, 3 GB of RAM and a 20 GB root disk on local LVM-thin storage. It starts automatically at boot. The `nesting` and `keyctl` features are enabled so Docker CE and Compose run inside the unprivileged container. I installed it by hand, not with a helper script.

### Docker Compose stack

One Compose project in `/opt/paperless` runs five containers:

| Container | Role |
|---|---|
| `paperless-webserver-1` | Paperless-ngx web UI, API, and the consumer and OCR workers. Published on the container's LAN address. |
| `paperless-db-1` | PostgreSQL 18 holding the document metadata. |
| `paperless-broker-1` | Valkey 9, the Redis-compatible task broker for background jobs. |
| `paperless-tika-1` | Apache Tika 3.3, which extracts text and metadata from Office documents and emails. |
| `paperless-gotenberg-1` | Gotenberg 8.38, which converts Office documents and `.eml` files to PDF. JavaScript is disabled in its Chromium. |

### Storage: NAS documents, local database

- The documents come from the cluster storage `nfs-hdd2tb`, which is mounted on the Proxmox host.
- Three directories are passed into the LXC as Proxmox bind mounts and then bind-mounted into the webserver container:
  - `media`: the stored originals and archived PDFs.
  - `consume`: the inbox folder. Anything placed here is ingested automatically.
  - `export`: the target for Paperless's document exporter.
- I changed the upstream Compose example's local `./consume`, `./export` and media volume to these NAS paths, so documents sit on the 2 TB HDD.
- The PostgreSQL data, the broker data and the application data use Docker named volumes on the container's local disk, so the database never runs over NFS.

### Remote access

`/dev/net/tun` is passed into the LXC, so the container runs its own Tailscale node. Tailscale Serve publishes the UI over HTTPS on the tailnet only. The UI is also available on the LAN. The mail service listens on loopback only. No router ports are forwarded.

## Tech stack

Paperless-ngx, Docker CE, Docker Compose, PostgreSQL 18, Valkey 9, Apache Tika, Gotenberg, Proxmox VE unprivileged LXC, Debian 13, NFSv4, Tailscale (Serve).

## Screenshots

None, by choice: I did not sign in to Paperless-ngx for these docs. Everything above comes from the container configuration and the Compose stack.
