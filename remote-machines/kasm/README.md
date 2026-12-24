# KASM Workspaces (remote server)

Kasm Workspaces, a platform that streams containerized desktops and browsers to a web browser, running on a machine outside the Proxmox cluster and reachable only over Tailscale.

## Overview

Not everything I run lives on the two Proxmox nodes. A separate machine on my tailnet hosts Kasm Workspaces next to three of my own web apps: [Handwrite Studio](https://github.com/dmurillosan/handwrite-studio), [Budget Tracker](https://github.com/dmurillosan/budget-tracker) and [Basketball Analytics](https://github.com/dmurillosan/basketball-analytics). Kasm serves isolated desktop and browser sessions from Docker containers, streamed into an ordinary browser tab, so a full desktop or an isolated browser is available from any device on the tailnet.

This folder is documented from facts only. There is no saved documentation login for Kasm, and the public part of the app is just its login page.

## How it fits into the lab

- **Host:** a separate machine (not a Proxmox guest) on the tailnet. The same machine also serves Handwrite Studio, Budget Tracker and Basketball Analytics.
- **Access:** Kasm's web UI is on HTTPS port 443 and is reachable only over Tailscale. The other three apps on the machine are Tailscale-only too.
- **On the dashboard:** the [Homepage](../../self-hosted-apps/homepage/README.md) dashboard lists Kasm and the three apps in its "Remote servers" group with a live status check on each.
- **On the map:** [Worklog](https://github.com/dmurillosan/worklog) reads that Homepage list every five minutes and draws this machine as a remote server with its four apps, checking each one. Work that involves the machine is filed under a "kasm (remote)" project.

## Tech stack

Kasm Workspaces · Docker · Tailscale
