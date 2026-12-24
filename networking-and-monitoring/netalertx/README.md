# NetAlertX (network presence monitor)

A self-hosted inventory of everything on the home network: which devices exist, which are online right now, when each one came and went, and how they connect.

## Overview

A home LAN collects devices quickly: phones, laptops, smart plugs, speakers, a wall tablet, and in my case a dozen Proxmox guests with their own addresses. I wanted one place that lists all of them, flags anything new or unknown, and keeps a history of when each device was present. NetAlertX does this by scanning the LAN on a schedule and turning every change into an event.

It runs in LXC 102 and I reach it on the LAN or remotely over Tailscale.

Names of family members' devices are replaced in the screenshots ("Person A", "Desktop PC 2"), and MAC addresses of personal devices are masked after the vendor prefix.

## Walkthrough

### Device list

![NetAlertX device list with summary tiles and presence chart](screenshots/01-device-list.png)
*Devices page: summary tiles, the online/offline count over the day, and the device table (names replaced, MACs masked).*

The landing page answers "what is on my network right now": 43 known devices, 27 connected, 9 new ones not yet reviewed, none down. The stacked bar chart shows how many devices were online or offline at each scan through the day. Below it, the table lists each device with its type, last IP, status, MAC and the scanner that found it. I gave the devices names and types (Gateway, Hypervisor, Server, Smart Appliance, Speaker, Phone) so the list reads as an inventory rather than a list of MAC addresses; the "(unknown)" and "New" entries are the ones still waiting to be identified.

### Presence over time

![Presence page with the device presence chart and a week timeline per device](screenshots/02-presence-overview.png)
*Presence: the online count over the day and a per-device week timeline (green = online now, blue = past sessions).*

The presence page shows each device as a row on a calendar timeline. Always-on equipment such as the gateway is a solid bar, while devices that come and go (the wall tablet, phones, smart plugs) show as separate sessions. The view switches between day, week, month and year.

### Events

![Events list showing connect, disconnect and new-device events](screenshots/03-events.png)
*Event log for today: connections, disconnections and newly discovered devices, with owner and IP (names replaced).*

Every change becomes an event: Connected, Disconnected or New Device. The tiles above the table summarize the period (here 74 events and 5 new devices today). This is where a device I do not recognize would first appear, and where alerts are generated from.

### One device in detail

![Device details page for the wall tablet](screenshots/04-device-details.png)
*Device details for the wall tablet: identity, notification settings and its place in the network tree (MAC masked, Tailscale address replaced).*

Opening a device shows everything NetAlertX knows about it: MAC, IP, name, owner, type, vendor and group, per-device alert settings, and its parent node in the network hierarchy. Each field shows where its value came from (a scanner plugin such as ARPSCAN, a new-device default, or a manual edit). I use the comments field as documentation: this entry notes that it is the wall tablet running the tablet dashboard over Tailscale and that it uses a randomized MAC.

![Sessions table for the device](screenshots/05-device-sessions.png)
*Sessions tab: each connection with its start, end, duration and IP.*

![Presence calendar for the device](screenshots/06-device-presence.png)
*Presence tab: the same sessions laid out on a month calendar.*

![Events for the device](screenshots/07-device-events.png)
*Events tab: this device's own connect and disconnect history.*

The Sessions, Presence and Events tabs turn the scan history into a per-device record. For the wall tablet the sessions run for one to two days at a time with short gaps when it reconnects, which is what an always-on wall display should look like. Day-to-day presence of family phones and laptops is tracked the same way, but those views are kept out of this documentation.

### Network map

![Network tree from the internet through the gateway to devices and Proxmox guests](screenshots/08-network-map.png)
*Network view: the gateway and the devices behind it, with the Proxmox guests grouped under their node (names replaced).*

I assigned parent nodes so the network view draws the real topology: the ISP gateway, the client devices behind it, and the Proxmox node Brazilnode1 with its guests (Chess, eth-monitor, Homepage, NAS, NetAlertX, Vaultwarden) as children. The tabs below the tree list the devices attached to each node.

## How it works

- **Host:** LXC 102 on Proxmox node Brazilnode1. Unprivileged Ubuntu 24.04, 1 vCPU, about 1 GB RAM, 8 GB disk, on bridge `vmbr0` with the Proxmox firewall enabled and a DHCP LAN address. The guest started from a Proxmox VE community helper script.
- **App:** NetAlertX runs as the official Docker container inside the LXC (Docker CE with `nesting=1`), with a web UI and an API server. The listening pattern (no published Docker ports) indicates host networking, which NetAlertX needs to send layer-2 ARP scans on the LAN.
- **Discovery:** scans run on a timer. ARPSCAN finds devices; NBTSCAN, NSLOOKUP and DIGSCAN plugins resolve their names. An internet check plugin tracks the internet connection as its own "device".
- **Data:** devices, sessions and events are stored in NetAlertX's SQLite database inside the container.
- **Remote access:** Tailscale runs inside the LXC through `/dev/net/tun` passthrough, so the dashboard is reachable from my devices away from home without exposing it to the internet.

## Tech stack

`Proxmox VE LXC (unprivileged)` · `Ubuntu 24.04` · `Docker CE` · `NetAlertX` · `SQLite` · `arp-scan / nbtscan / nslookup / dig` · `Tailscale`
