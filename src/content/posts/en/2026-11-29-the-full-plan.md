---
title: 'The Full Plan'
description: 'Everything the Precision 5820 homelab is building toward — VMs, storage, networking, and the upgrade path. A living roadmap.'
pubDate: 2026-11-29
tags: [homelab, proxmox, self-hosting, roadmap, precision-5820]
categories: ['Homelab']
pinned: true
toc: true
draft: false
---

I've been posting about individual sessions — the NIC boot fix, SSH hardening, standing up the first VM — but I haven't put the whole picture in one place yet. This is that post.

It's the full roadmap for the Precision 5820 homelab. What's running, what's planned, what I'm buying, and why. Consider it a companion to the [intro post](/en/2026-10-01-what-this-is-and-how-i-got-here/) — that one explains how this blog started, this one explains what I'm actually building.

Fair warning: this will change. Plans always do. But writing it down forces me to think it through, and when something shifts I'll know what I'm shifting away from.

## The machine

A Dell Precision 5820 Tower repurposed as a home server and lab. Xeon W-2225 (4 cores/8 threads), 64 GB ECC RAM, Samsung 990 Pro 1 TB NVMe running Proxmox VE 9.2 as the hypervisor. The machine came from a hospital radiology department — arrived with a barcode sticker and six mini DisplayPorts I'll never use.

The goal is a single box that handles personal cloud storage, media, home surveillance, document management, and eventually home automation — all self-hosted, all under my control.

## Where it stands now

Proxmox is installed and stable on the NVMe. The host has been through Phase 1 security hardening: SSH locked to ed25519 key auth on a custom port, root login disabled, UFW active with default deny, and CrowdSec running for collaborative threat detection. The server is local-only with no public exposure.

Storage beyond the boot drive: a 1 TB Seagate SATA drive (used, SMART verified) as an LVM-thin pool for VM and container storage, and an 82 GB Hitachi SATA drive as a sandbox/testing pool. Both connected to motherboard SATA ports after discovering the original cables were routed through a PERC H750 RAID card that wasn't being used.

A boot issue where the NIC failed to auto-start was traced to a systemd dependency chain involving the idle RAID card — masked the deprecated settle service, blacklisted the RAID driver, and overrode the ifupdown2 pre-service. Boot time dropped from 4+ minutes to about 45 seconds. Survived an unplanned power outage, so the fix holds.

Networking: TP-Link Archer BE260 router, Netgear GS308E managed switch, static IP. Temporary Cat5e cabling across the house — permanent Cat6a through the attic is on the list.

The first VM is up. Ubuntu Server 24.04 running Docker with Nextcloud and MariaDB. The hypervisor is ready for more.

## The VM layout

Four VMs planned. CPU overcommit ratio is 1.25:1 across 8 threads — conservative for a home lab where most services idle most of the time.

### VM 101 — Docker Host (up and running)

4 vCPU, 32 GB RAM, 200 GB on NVMe. This is the workhorse. Runs all containerized services:

- **Nextcloud** — personal cloud, phone photo/video auto-sync on Wi-Fi. First service stood up. WD Red Plus 8 TB earmarked for its live data.
- **Gitea** — self-hosted Git for Compose files, configs, scripts.
- **Paperless-ngx** — document management with OCR. Runs with PostgreSQL, Redis, Gotenberg, and Tika.
- **Pi-hole** — network-wide DNS ad blocking.
- **Nginx Proxy Manager** — reverse proxy so every service gets a clean URL instead of IP:port.
- **Dozzle** — container log viewer for troubleshooting.
- **Full media stack** as a single Docker Compose deployment: Jellyfin (media server), Prowlarr (indexer manager), Sonarr (TV), Radarr (movies), Lidarr (music), Bazarr (subtitles), Jellyseerr (request UI), qBittorrent with Mullvad VPN isolation via gluetun container.
- **Immich** — self-hosted Google Photos replacement with ML-powered search. Added after Nextcloud is stable.
- **Syncthing** — peer-to-peer folder sync between machines when the need arises.

### VM 100 — Home Assistant

2 vCPU, 4 GB RAM. Full HAOS image running as a Proxmox VM with Supervisor for the add-on store, automated backups, and easy updates. Dormant until smart home devices are in place.

### VM 102 — Frigate / Surveillance

2 vCPU, 4 GB RAM. Isolated from the main Docker host because surveillance is always-on and latency-sensitive. WD Purple drive passed through for recording storage. Frigate handles real-time object detection — a Coral TPU is the eventual accelerator. Reolink and Amcrest cameras are on the shortlist. Dormant until cameras are purchased.

### VM 103 — pfSense

2 vCPU, 2 GB RAM. Replaces the TP-Link router as the network firewall. Needs a second NIC (Intel i350-T2 or similar) before this makes sense. Lowest priority.

## Storage plan

Four front bays in the 5820 chassis:

- **Bay 1**: WD Red Plus 8 TB — Nextcloud live data (planned)
- **Bay 2**: WD Purple 4 TB — surveillance recordings (deferred until cameras)
- **Bay 3**: WD Red Plus — backup snapshots via borgbackup or rsync (planned)
- **Bay 4**: Open

Backup strategy is versioned snapshots, not RAID mirroring. Nightly snapshots of live data from Bay 1 to Bay 3. Each run gets a dated restore point so any specific date can be recovered.

A secondary use case: the 5820 may also serve as a headless backup server for my day job, pulling data from a Windows machine on a schedule with incremental, non-destructive snapshots.

## Networking end state

Current: flat network, local-only access, everything on the same subnet.

Planned:

- VLANs via the managed switch for camera traffic isolation when surveillance goes in.
- Remote access via Cloudflare Tunnel pointed at an unused domain — no port forwarding, no dynamic DNS hassle.
- Permanent Cat6a run from ISP box to the office.
- Possible public-facing VM for a game server or a personal site.

## Hardware upgrade path

The W-2225 handles everything on the current roadmap. If CPU contention becomes a real problem — unlikely with home lab workloads — the upgrade path is a W-2295 (18 cores/36 threads). That would open the door to dedicated VMs for AI workloads like Ollama or splitting Immich's ML workers out of the main Docker host.

A second NVMe (Crucial P310 1 TB) is planned to separate VM storage from the Proxmox OS drive.

An Nvidia GPU is only on the table if local AI models or advanced video analytics become a priority. The W-2225 handles basic Frigate without one.

A UPS (CyberPower CP1500PFCLCD) with NUT for graceful shutdown on power loss is on the deferred list.

## The point

One machine, fully self-hosted, no subscriptions, no cloud dependencies for personal data. Phone photos sync automatically on home Wi-Fi. Documents get scanned and OCR'd. Media is organized and streamable. Cameras record locally with AI detection. The whole stack is version-controlled in Gitea and backed up with dated snapshots.

It's a home lab that does real work for the household — not a hobby project that sits there blinking.
