# Radicale (private calendar and contacts sync)

A self-hosted CalDAV/CardDAV server that keeps my calendar and task list in sync across devices, reachable only over my Tailscale network.

## Overview

Calendars and contacts are some of the most personal data a phone syncs to the cloud. Radicale replaces Google or iCloud sync with a small server I control: phones and desktop clients talk to it over the standard CalDAV and CardDAV protocols, so any normal calendar app works with it. The server is not on the open internet and not even reachable from the LAN directly; only devices signed in to my tailnet can connect.

It is also the kind of service that should be boring: small, low-maintenance, and up all the time. It runs in a 512 MB container and needs nothing else.

## Walkthrough

### Signing in

![Radicale sign-in page](screenshots/01-sign-in.png)
*Radicale's built-in web interface asks for the account's username and password before showing anything.*

Radicale ships a small web interface for managing collections. It is protected by the same account that calendar clients use, so there is no separate admin login to keep track of.

### Collections

![Radicale collections page with a calendar and a task list](screenshots/02-collections.png)
*The account's collections: a calendar with 22 entries and an empty task list, each with the URL a client subscribes to (tailnet name hidden).*

After signing in, the web UI lists the account's collections. Each card shows the collection type (Calendar, Tasks), how many items it holds, and the CalDAV URL to paste into a client. The URLs point at the container's Tailscale HTTPS name, which is the only address clients use. Creating, uploading or editing collections is also possible here; day-to-day the calendar is used from phone and desktop calendar apps.

## How it works

- **Host:** LXC 100 on Proxmox node Brazilnode2. Unprivileged Debian 13 (trixie), 1 vCPU, 512 MB RAM, 4 GB disk, `nesting=1`, starts on boot.
- **Service:** Radicale from the Debian package, running as the `radicale` systemd service. I changed its config so it listens only on loopback.
- **Access path:** Tailscale runs inside the container. Tailscale Serve listens on port 443 on the container's tailnet addresses only, terminates HTTPS with the tailnet certificate, and proxies to the local Radicale port. Nothing listens for Radicale on the LAN interface.
- **Authentication:** Radicale's own user accounts with hashed passwords.
- **Other:** SSH for administration.

## Tech stack

`Proxmox VE LXC (unprivileged)` · `Debian 13` · `Radicale (CalDAV/CardDAV)` · `Python 3.13` · `systemd` · `Tailscale Serve (HTTPS)` · `htpasswd + bcrypt`
