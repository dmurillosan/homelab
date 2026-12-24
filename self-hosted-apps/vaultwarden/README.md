# Vaultwarden: self-hosted password manager

A Bitwarden-compatible password vault in a small container, served over HTTPS by Caddy so the same instance works from the home network and from anywhere on my Tailscale network.

## Overview

I wanted my passwords on hardware I control instead of a third-party cloud vault, without giving up the Bitwarden apps and browser extensions. Vaultwarden is a lightweight, open-source server that speaks the Bitwarden API, so the official clients work with it unchanged. It is not exposed to the internet: devices reach it on the LAN or over Tailscale.

The interesting part of this setup is a reverse-proxy fix. Vaultwarden is configured with one canonical URL, but I use it under two different host names, and out of the box that broke the web vault on one of them. The fix is described below.

No screenshots of the vault itself are taken for this documentation, and I never sign in for it.

## How it works

### Container and storage

- **Host:** LXC 109 `vaultwarden` on node Brazilnode1. Unprivileged Ubuntu 24.04 container, 1 vCPU, 1 GB RAM, 8 GB disk, with nesting enabled so Docker can run inside it.
- **App:** a single-service Docker Compose stack using the `vaultwarden/server` image, with `restart: unless-stopped`.
- **Network exposure:** the container port is published only on loopback. Nothing on the network can reach Vaultwarden directly; everything goes through Caddy.

### Caddy as the HTTPS front end

Bitwarden clients and the web vault require HTTPS. Caddy serves it over HTTPS for both the LAN and the tailnet names. It uses Caddy's internal certificate authority (`tls internal`), compresses responses with zstd or gzip, and passes the client address upstream in `X-Real-IP`. A few global options adapt Caddy to this private setup.

### The fix: rewriting `/api/config` per requesting host

Vaultwarden's `DOMAIN` setting is the container's Tailscale HTTPS name. The web vault starts by fetching `/api/config`, and the response tells the browser which URL to send every later API call to. On the tailnet that is correct. On the LAN it is not: the browser loaded the page from the LAN address and was then told to talk to the Tailscale name, so the web vault loaded blank.

Instead of running two instances or giving up one of the access paths, Caddy rewrites that one response:

1. A `handle /api/config` block intercepts the request.
2. Caddy's `templates` directive fetches the real response from Vaultwarden through an internal proxy path.
3. Inside the template, `httpInclude` pulls in that response and `replace` swaps the Tailscale URL for the URL the browser actually used. The result is returned as `application/json`.
4. Every other request goes straight to Vaultwarden.

So one instance, one data directory and one configured domain serve correct URLs to every client, whichever name it used. The comments in the Caddyfile record why the block exists.

### Tailscale

`/dev/net/tun` is passed into the unprivileged container so `tailscaled` runs inside it, giving the vault its own tailnet address and MagicDNS name. Phones and laptops away from home use that name; devices at home can use either.

## Tech stack

Proxmox LXC (unprivileged, Ubuntu 24.04) · Docker and Docker Compose v2 · Vaultwarden · Caddy (internal CA, templates, HTTP/3) · Tailscale · systemd
