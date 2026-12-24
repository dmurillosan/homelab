# Homepage: the lab's start page

One browser page that lists every machine, service, share and remote app in the homelab, with a live reachability check on each card.

## Overview

The lab has grown to two Proxmox nodes, about eighteen guests and a few apps on machines outside the cluster. Remembering which service lives on which IP and port stopped being realistic, so the first thing I open is this dashboard. It runs [gethomepage/Homepage](https://github.com/gethomepage/homepage), an open-source start page. I wrote the content: one group per host or role, a short description on every card (which guest it is, which node, which port, how it is exposed), and a status check per service.

Homepage is edited through its YAML files.

## Walkthrough

### The dashboard at a glance

![Top of the dashboard with host resources, the clock, search and the first service groups](screenshots/01-overview.png)
*The top of the page: CPU, memory and disk of the Homepage container, the date, a search box, then the Infrastructure, Homepage, Network, Ethernet Monitor, Vaultwarden and Jellyfin groups.*

The header row uses Homepage's resource, date-time and search widgets. Below it, every card is a link to the service. The small badge in each card's corner is a live site-monitor check: Homepage requests the service URL and shows the response time in milliseconds, so a dead service is obvious before I click it. The Proxmox cards say what each node hosts, which makes the page a quick inventory as well as a launcher.

### Groups per host: NAS, apps and the second node

![NAS shares, Chess, the Brazilnode2 apps, Immich, Paperless-ngx and ROOM2MP3 groups](screenshots/02-nas-and-apps.png)
*Further down: the NAS with its Cockpit admin page and four SMB shares, then the apps hosted on the second Proxmox node.*

Groups are named after the host, so the layout mirrors the network. The NAS group lists the SMB shares. The "Brazilnode2 apps" group links to Radicale, InfCloud and the Tablet Dashboard through their Tailscale HTTPS names, and its descriptions record how each one is exposed (for example "Tailscale Serve HTTPS -> 127.0.0.1:8080").

### Remote servers, storage and isolated machines

![Home Assistant, remote servers, NFS storage, untrusted network and Worklog groups](screenshots/03-remote-storage-groups.png)
*The lower half: Home Assistant, apps on two remote machines reached over Tailscale, the three NFS storage pools with ping checks, the isolated zero-trust VM and Worklog. (Tailscale addresses replaced.)*

The dashboard covers more than the cluster. Five apps on two machines outside it (Handwrite Studio, Budget Tracker, KASM, Basketball Analytics and Room Alerts) are listed by their Tailscale address and get the same status check. The three NFS storage pools use a ping check instead of an HTTP check. The zero-trust VM is on an isolated bridge, so its card has no link or status check by design. My [Worklog](https://github.com/dmurillosan/worklog) app reads this list of services every five minutes to draw the remote servers on its map, so this page is also the source of truth for that.

### Quick search

![Typing on the page opens quick search with a matching service and a web search option](screenshots/04-quick-search.png)
*Typing anywhere on the page opens quick search: "jelly" finds the Jellyfin card, with a DuckDuckGo search as the fallback.*

With this many cards, scrolling is slower than typing. Quick search filters the cards as I type and shows each match with its description.

## How it works

- **Host:** LXC 106 `homepage` on node Brazilnode1. Unprivileged Ubuntu 24.04 container, 3 vCPU, about 4 GB RAM, 8 GB disk.
- **App:** Homepage (Next.js), built from source with `pnpm` and run by a hand-written systemd unit (production mode, telemetry off). There is no Docker and no helper script.
- **Config:** `services.yaml`, `bookmarks.yaml` and `settings.yaml` in `/opt/homepage/config`. Homepage reloads them when they change.
- **Host allowlist:** `HOMEPAGE_ALLOWED_HOSTS` lists the LAN address, the container's Tailscale addresses and its MagicDNS name. Homepage rejects requests for any other host name.
- **Remote access:** `/dev/net/tun` is passed into the unprivileged container and nesting is enabled, so `tailscaled` runs inside it. `tailscale serve` publishes the dashboard on the tailnet only, with a valid HTTPS certificate, proxying to 127.0.0.1:3000.
- **Status checks:** each service card has a site-monitor (HTTP) check; the storage cards use ping checks.

## Tech stack

Proxmox LXC (unprivileged, Ubuntu 24.04) · gethomepage/Homepage · Next.js · Node.js · pnpm · systemd · Tailscale (`tailscale serve`, MagicDNS)
