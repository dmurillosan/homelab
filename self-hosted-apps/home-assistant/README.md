# Home Assistant: smart-home hub

Home Assistant OS in a Proxmox VM that runs the lights, speaker and fan at home locally, with remote access over Tailscale.

## Overview

Each smart device came with its own vendor app and cloud account. Home Assistant puts them in one place, runs automations on my own hardware and keeps working when a vendor's cloud is slow or down. The VM is new (created in December 2026), so the setup is small and growing: a smart outlet on a schedule, a home-theater speaker, an air purifier/heater fan, and a music server on top.

This documentation has no screenshots of the dashboard: there is no saved documentation login for this instance. Everything below comes from the VM's configuration and from the work log of setting it up.

## What it runs

### Balcony light on a schedule

The balcony lamp is plugged into a TP-Link Kasa smart outlet, exposed in Home Assistant as a switch. An automation turns it on and off on a daily schedule.

### Bose SoundTouch 300

The living-room soundbar is added as a media player through Home Assistant's SoundTouch integration. Music Assistant is also installed and plays to the same speaker over AirPlay, with internet radio through its Radio Browser provider. Spotify is linked to Home Assistant through the Spotify integration; connecting it to Music Assistant as a provider is the next step.

### Dyson fan through a custom integration

The Dyson in the living room is a combined heater and air purifier. It is connected through the community `dyson_local` integration, installed from Home Assistant's built-in integration marketplace. It talks to the fan on the local network and exposes:

- a fan entity for power and speed, and a climate entity for heat mode,
- switches for night mode and continuous monitoring,
- sensors for temperature, humidity, PM2.5, PM10, VOC and NO2 indexes, and HEPA and carbon filter life.

The filter-life sensors are the most useful part: they show when replacements are due without opening the Dyson app.

### Remote access with the Tailscale add-on

The community Tailscale add-on joins the VM to my tailnet, so Home Assistant is reachable away from home over HTTPS without opening any port on the router. On the LAN, Home Assistant uses a simplified local URL.

## How it works

- **VM:** VM 116 `homeassistant` on node Brazilnode2, running the official Home Assistant OS image. UEFI (OVMF) with the q35 machine type and host CPU type, 4 vCPU, 4 GiB RAM with ballooning off, and a 64 GB disk with discard, an IO thread and SSD emulation. It starts at boot as startup order 2 with a 30-second delay, after the first-order guests.
- **Inside HAOS:** the Supervisor runs Home Assistant Core and its plugin containers (DNS, audio, multicast, CLI, observer) in Docker, plus the Tailscale and Music Assistant add-ons.
- **Configuration:** YAML in the Core config directory, with `automations.yaml` included from `configuration.yaml`. Integrations such as Dyson are config entries managed by Home Assistant.
- **Administration:** changes go through the Supervisor CLI with a config check in front of every restart.
- **Planned:** the VM notes name it as the future hub for Frigate (camera detection), ESPHome devices and the Home Assistant Voice Preview Edition. None of them runs as an add-on on the VM yet.

## Tech stack

Proxmox VE (QEMU/KVM, OVMF, q35) · Home Assistant OS · Home Assistant Core · Supervisor and add-ons · Music Assistant · Tailscale add-on · TP-Link Kasa · Bose SoundTouch · Dyson (`dyson_local` custom integration)
