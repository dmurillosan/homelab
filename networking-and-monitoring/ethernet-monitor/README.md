# Ethernet Monitor (Speedtest Tracker + SmokePing + Grafana)

A small monitoring VM that records the quality of the lab's wired internet connection around the clock: hourly throughput tests, per-minute latency and packet-loss probes, and dashboards on top.

## Overview

A single speed test tells you how the connection is doing right now; it says nothing about the dip at 3 a.m. or the slow evening hours. I wanted a history, so that when the internet "feels slow" I can check whether it actually was, and whether the problem sits in my own network, at the ISP gateway or further out on the internet.

The VM `eth-monitor` (VM 101) runs three tools that together answer those questions:

- **Speedtest Tracker** runs a full download/upload/ping test every hour and keeps every result.
- **SmokePing** pings the home gateway and three public DNS providers 20 times a minute and draws latency and loss over time.
- **Grafana** is the dashboard layer for the collected data.

All three are measured from the same wired interface (`ens18` on the VM), so the numbers describe the Ethernet path and not Wi-Fi.

## Walkthrough

### Speedtest Tracker: the hourly throughput record

![Speedtest Tracker dashboard with the latest result and the download history](screenshots/01-speedtest-dashboard.png)
*Speedtest Tracker dashboard: the latest result, the time of the next scheduled test, and a week of download results against their average.*

The public dashboard shows the most recent test (here about 369 Mbps down, 367 Mbps up, 2 ms ping, 0% loss), the time of the next scheduled run, and one chart per metric. Each chart has its own range selector (last 24 hours, week or month). Over the week shown, download and upload stay flat near 370 Mbps, which is what a healthy fiber line should look like.

![Jitter, download latency and upload latency charts over one week](screenshots/02-speedtest-jitter-latency.png)
*The lower half of the dashboard: jitter and loaded latency (average, high, low) for every hourly test.*

The more telling charts are further down. Jitter and loaded latency show what the throughput numbers hide: idle ping stays around 2 ms, but the "high" latency while the line is saturated regularly spikes past 200 ms on download and 250 ms on upload. That is bufferbloat on the ISP gateway, and it is exactly the kind of pattern that only shows up with a long history of tests.

![Speedtest Tracker results table](screenshots/03-speedtest-results.png)
*Results list in the admin panel: one row per test with server, speeds, ping, packet loss and a health check against the configured thresholds.*

Every run is stored as a result (about 440 so far, one per hour). The admin list shows the test server used, the measured values, and a "Healthy" mark from the threshold rules. The list can be sorted, filtered and exported.

### SmokePing: latency and loss to the gateway and the internet

![SmokePing graphs for the default gateway at 3 hours, 30 hours and 10 days](screenshots/04-smokeping-gateway.png)
*SmokePing for the default gateway: median round-trip time with the spread of all 20 pings shaded, over 3 hours, 30 hours and 10 days.*

SmokePing sends 20 ICMP pings every 60 seconds to each target. The green line is the median, the grey "smoke" is the spread of the 20 replies, and the line color would change with packet loss. The gateway is the baseline: it stays under 1 ms with practically no loss (0.02% on average over 10 days), so anything slow further out is not caused by my own switch or cabling. The 10-day view shows the gateway's response time stepping up and back down over several days, which is behavior of the gateway itself.

![SmokePing graphs for Cloudflare, Google and Quad9 DNS](screenshots/05-smokeping-internet-targets.png)
*External targets: Cloudflare (1.1.1.1), Google (8.8.8.8) and Quad9 (9.9.9.9), each with its own graph.*

Three public DNS providers act as internet targets. Using three independent providers separates "the internet is slow" from "one provider is slow".

![SmokePing comparison of the three internet targets](screenshots/06-smokeping-internet-compared.png)
*The comparison graph overlays all three providers; the 10-day view shows a multi-hour spike to about 100 ms that hit Cloudflare only.*

The comparison target puts all three on one graph. In the 10-day view Cloudflare rose to about 100 ms for several hours while Google and Quad9 stayed near 10 ms. That points at the route to one provider, not at my line. SmokePing also has a "Charts" page that ranks targets by median latency, maximum latency, standard deviation and loss.

### Grafana: one dashboard over the speed-test history

![Grafana Internet Speed (Speedtest) dashboard](screenshots/07-grafana-internet-speed-dashboard.png)
*Grafana's "Internet Speed (Speedtest)" dashboard over the last 7 days: latest and average results on top, then download/upload speed, idle ping and jitter, and latency under load.*

Grafana is the dashboard layer on top of the other two tools. The "Internet Speed (Speedtest)" dashboard, set as Grafana's home page and filed in an "Ethernet Monitor" folder, turns Speedtest Tracker's hourly results into one screen: six tiles for the latest download, upload, ping and jitter and the average download and upload over the selected range, a "Download & upload speed" graph that also plots the slowest test in each period, and side-by-side "Ping & jitter (idle line)" and "Latency under load (bufferbloat)" panels. Over the week shown, both directions hold at about 370 Mb/s, idle ping stays around 2 ms, and loaded latency sits clearly higher, which is the same bufferbloat pattern visible in Speedtest Tracker's own charts.

On the data side, Speedtest Tracker's Prometheus integration is switched on and its metrics endpoint is limited to the VM's internal container network, so the results are scraped from inside the VM's container network rather than over the LAN. A link at the top of the dashboard jumps to a companion "Ping & Packet Loss (SmokePing)" dashboard, so throughput and latency can be checked side by side, while SmokePing's own smoke graphs (above) remain the detailed latency view.

Grafana now asks for a login I do not keep among my documentation logins, so the image above comes from an earlier capture of the same dashboard rather than a fresh one.

## How it works

- **Host:** VM 101 `eth-monitor` on Proxmox node Brazilnode1. Ubuntu Server 26.04, 2 vCPU (2 sockets x 1 core), about 4.7 GB RAM, 32 GB disk on `local-lvm`, one virtio NIC on bridge `vmbr0` with the Proxmox firewall enabled.
- **Services:** Grafana, Speedtest Tracker and SmokePing run on the VM, each behind its own web port.
- **Data flow:** Speedtest Tracker runs a scheduled test every hour against a nearby test server and stores each result; its Prometheus endpoint exposes the results inside the VM's Docker network, and Grafana's "Internet Speed (Speedtest)" dashboard charts them next to a "Ping & Packet Loss (SmokePing)" dashboard. SmokePing writes its own RRD files and renders the graphs itself. Targets are grouped into "Local Network" (the ISP gateway) and "Internet" (Cloudflare, Google, Quad9, plus a comparison graph).
- **Customization:** Speedtest Tracker and SmokePing are both branded "Ethernet Monitor", SmokePing's home page documents the measurement method (interface, ping count, interval), and the targets are organized so the gateway acts as the baseline for the internet targets.
- **Access:** LAN only. Nothing on this VM is published to the internet.

## Tech stack

`Proxmox VE (QEMU VM)` · `Ubuntu Server 26.04` · `Speedtest Tracker` · `SmokePing + RRDtool` · `Grafana` · `Prometheus metrics export`
