---
title: 'Tearing It Down and Getting It Right'
description: 'Ripped out yesterday''s LVM-thin setup, passed the drive through raw, migrated Nextcloud to bind mounts, and got phone photos syncing to the server.'
pubDate: 2026-11-30
tags: [homelab, proxmox, nextcloud, docker, ssh, ubuntu]
categories: ['Homelab']
pinned: false
toc: false
draft: false
---

Yesterday I set up LVM-thin on the 1 TB Seagate as a Proxmox storage pool for VMs. Today I tore it all down.

When we built the LVM-thin pool, the thinking was VM storage — thin-provisioned volumes managed at the Proxmox level. What we didn't think through was that this same disk was about to become Nextcloud's data drive. That's not a Proxmox storage pool job — that's a raw disk passed through to the VM so Nextcloud can write to it directly. So I sat down to deploy Nextcloud, realized the disk was set up for the wrong purpose, and started over. Removed the Proxmox storage entry, then `lvremove` → `vgremove` → `pvremove` → `wipefs`. Clean slate.

One day apart. That's the homelab learning curve — you set something up, actually use it the next day, and find out it needs to be different. I don't mind it. The teardown taught me more about LVM than the setup did.

## SSH hardening — the VM this time

The host was already locked down from the last session. This was VM 101, the Docker host, running Ubuntu Server 24.04 — and Ubuntu 24.04 has opinions about SSH that Debian on the Proxmox host didn't.

This is one of the harder parts of running a homelab. Ideally every machine would be the same OS, same version, same config paths. But they're not. The Proxmox host is Debian, the VM is Ubuntu, and SSH works differently between them in ways that aren't obvious until something doesn't do what you expect. Every time it happens you have to stop and reorient — wait, which machine am I on, what OS is this, where does this distro keep that config? It's a lot of small inconsistencies that add up.

Two gotchas worth documenting:

**ssh.socket overrides sshd_config.** Ubuntu 24.04 uses socket-activated SSH. Setting `Port` in `sshd_config` does nothing because systemd's `ssh.socket` controls the listening port. The fix is a systemd override for `ssh.socket` that sets `ListenStream` to your custom port. If you're coming from Debian or an older Ubuntu, this will trip you up.

**cloud-init overrides PasswordAuthentication.** Even after setting `PasswordAuthentication no` in `sshd_config`, password auth stayed enabled. A file called `50-cloud-init.conf` in `/etc/ssh/sshd_config.d/` was quietly overriding it. Had to sed that file too. Ubuntu Server cloud images ship with this, and it'll silently undo your hardening if you don't catch it.

After that: ed25519 key-only auth on a custom port, root login disabled, UFW configured, fail2ban installed. Added the `dockerhost` entry to the OptiPlex SSH config so I can just `ssh dockerhost` from my desk.

## Raw passthrough and the Nextcloud migration

With the LVM stack gone, I passed the raw 1 TB HDD through to VM 101 from the Proxmox host using its `by-id` path. One thing to know: the VM has to be stopped first. Proxmox won't let you add a raw disk passthrough with the VM running.

Inside the VM: GPT partition table, ext4 with `noatime` (reduces unnecessary writes on a spinning disk), mounted at `/mnt/data`, and an fstab entry using UUID for auto-mount on boot.

Then the actual migration. Nextcloud and MariaDB were running on Docker named volumes — which means the data lived on the NVMe system disk. That's fine for testing, but long-term the data belongs on the dedicated HDD. So I:

- Stopped the containers
- Copied data from named volumes to bind mount paths on the HDD (`/mnt/data/nextcloud/app` and `/mnt/data/nextcloud/db`)
- Fixed ownership — `www-data:www-data` for Nextcloud app data, `999:999` for MariaDB
- Updated `docker-compose.yml` to use bind mounts instead of named volumes
- Brought everything back up and verified

## The payoff

Enabled Nextcloud auto-upload on my phone, watched photos land on the HDD, and that was the moment. Proxmox host → Ubuntu VM → Docker containers → Nextcloud → phone syncing photos to a physical hard drive sitting in the server across the house.

The whole stack works. First real end-to-end service deployment, from bare metal to a phone in my pocket.

## What's next

Media stack is up next — Jellyfin and the *arr suite with gluetun for VPN isolation, all on VM 101. Pi-hole whenever — it's not blocking anything else.
