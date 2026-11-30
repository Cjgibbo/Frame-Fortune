---
title: "First VM — Docker Host and Nextcloud"
description: "Standing up the first virtual machine on Proxmox, the 32 MiB memory trap, and getting Nextcloud running in Docker."
pubDate: 2026-11-29
tags: [precision-5820, proxmox, docker, nextcloud, ubuntu, homelab]
categories: [Precision 5820]
---

## The Plan

With SSH locked down and CrowdSec watching the door, it was time to actually put something on this machine. First VM: a Docker host running Ubuntu Server 24.04.4, with Nextcloud as the first containerized service.

## The 32 MiB Memory Trap

Created VM 101 (`docker-host`) in Proxmox and immediately hit a wall. Every boot attempt gave me "Guest has not initialized the display (yet)." Memory usage showed 190% — 61 MiB of 32 MiB. I initially thought it was a UEFI/OVMF problem and switched to SeaBIOS. Same thing.

The actual problem: Proxmox's memory field is in MiB. I typed "32" thinking gigabytes. That gave the VM 32 megabytes of RAM. Not 32 gigs. Thirty-two megabytes. No wonder it couldn't initialize a display.

Deleted the VM, recreated with 32768 MiB. Memory dropped to 2%, CPU spiked to ~50% during installer load (normal), and everything worked. SeaBIOS ended up staying since it was already set and works fine for this use case.

## Ubuntu Server Install

Walked through the full installer: English, US keyboard, Ubuntu Server (not minimized), DHCP network, default mirror. One thing worth noting — I unchecked "Set up this disk as an LVM group." Ubuntu's default LVM allocation only gives you about half the disk. Without LVM, the full 200 GB was available immediately.

Skipped Ubuntu Pro (not needed for a homelab), enabled OpenSSH server, skipped snaps.

## Console Gotchas

**VirtIO-GPU display** — I changed the display type to VirtIO-GPU and the console tried to download a `.vv` file instead of rendering in noVNC. Had to switch back to Default/Standard VGA to get the web console working.

**ISO not ejected** — After install, the reboot failed with "Failed unmounting cdrom.mount" and asked me to remove the installation medium. Fix: in Proxmox, go to VM 101 → Hardware → CD/DVD (ide2) → Edit → "Do not use any media", then press Enter in the console.

Eventually I SSHed into the VM from the Mint desktop so I could paste in saved commands from a real terminal. Things moved a lot faster after that.

## Docker Setup

Installed `qemu-guest-agent` first so Proxmox can talk to the VM properly, then Docker via the official convenience script. Added my user to the docker group, verified with `docker run hello-world`.

Set up `/etc/docker/daemon.json` with log rotation (10 MB, 3 files), live-restore enabled, and DNS fallbacks to 1.1.1.1 and 8.8.8.8. Docker Compose v5.8.1 came bundled with the engine — no separate install needed.

## Nextcloud (and the Password Problem)

Deployed Nextcloud v35.0.3 with MariaDB 11 via docker-compose in `~/docker/nextcloud/`. Used a `.env` file for database credentials (locked down with `chmod 600`) to keep secrets out of the compose file.

And here's the thing nobody warns you about when you start self-hosting: the passwords. Every service needs a database user, a database root password, an admin account, an application secret. Nextcloud alone needed several. My list of credentials I need to track is growing faster than my list of things to SSH into, and that list was already getting long.

Bitwarden is great for browser passwords but it doesn't see what's happening in a terminal. I need a better system for organizing credentials — something where I can be descriptive about what each one is for, pull them up when I'm in a compose file or an SSH session, and not have that anxiety of wondering if I saved the right password in the right spot. That's a problem I'm going to have to solve soon because this is only the first service. It's a never-ending story.

Completed the web setup, skipped the recommended apps (Calendar, Contacts, Mail, Office, Notes, Talk) — the primary use case right now is file and phone sync. Can always install them later from the app store.

Nextcloud accessible on the LAN at port 8080. First real service running.
