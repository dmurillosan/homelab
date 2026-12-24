# Infrastructure

The cluster itself, its storage and the machines it hosts.

| Service | What it is |
|---|---|
| [proxmox-cluster](proxmox-cluster/README.md) | The two-node Proxmox VE 9 cluster: nodes, LVM-thin and NFS storage, networking and the Proxmox UI. |
| [nas](nas/README.md) | Samba file server in an unprivileged LXC with shares on host-mounted storage, managed through Cockpit. |
| [desktop-vms](desktop-vms/README.md) | Three stopped desktop VMs (two Linux Mint, one Windows 10), documented from their configuration. |

[Back to the homelab overview](../README.md)
