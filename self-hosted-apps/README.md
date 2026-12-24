# Self-hosted apps

Services that replace cloud products, each in its own guest.

| Service | What it is |
|---|---|
| [homepage](homepage/README.md) | The lab's start page (gethomepage). |
| [vaultwarden](vaultwarden/README.md) | Bitwarden-compatible password manager in Docker behind a customized Caddy proxy, for both LAN and tailnet. |
| [radicale](radicale/README.md) | Radicale CalDAV/CardDAV server for calendars and contacts, reachable only over the tailnet. |
| [jellyfin](jellyfin/README.md) | Jellyfin media server with iGPU passthrough for transcoding and a read-only media library. |
| [immich](immich/README.md) | Immich photo and video library in Docker Compose, with NAS-backed media and a host watchdog for the NFS mount. |
| [paperless-ngx](paperless-ngx/README.md) | Paperless-ngx document archive with OCR, plus Tika and Gotenberg for Office and email files, stored on the NAS. |
| [home-assistant](home-assistant/README.md) | Home Assistant OS VM, the smart-home hub, with remote access through the Tailscale add-on. |

[Back to the homelab overview](../README.md)
