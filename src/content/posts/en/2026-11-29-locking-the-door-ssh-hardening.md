---
title: "Locking the Door — SSH Hardening on the Proxmox Host"
description: "Twelve sshd_config settings, a power outage mid-edit, and the difference between sshd and ssh on Debian."
pubDate: 2026-11-29
tags: [precision-5820, proxmox, ssh, security, crowdsec, homelab]
categories: [Precision 5820]
---

## The Goal

It took me a while to trust the NIC fix. Never trust the NIC. But it held, and I was ready to stop babysitting boot issues and start actually building toward the plan.

Right now the Precision 5820 is LAN-only. No ports open to the internet, nothing exposed. But the end goal is to eventually open things up — maybe host Jellyfin for family, maybe open Nextcloud for syncing stuff off the LAN. I'm trying to think about security now so I'm not retrofitting it later. That's what you're going to see in these early posts: hardening before I need it, not after.

I'm also still new to all this. I run a kids' game on a DigitalOcean droplet, so I already SSH into that too, and my list of things to SSH into is growing. Managing multiple SSH keys across multiple machines is something I need to get better at — that's probably a future post on its own. For now, basic server hardening.

Shoutout to [Jay at LearnLinuxTV](https://www.youtube.com/@learnlinuxtv) — his free courses are my go-to for learning this stuff. If you're getting into Linux and don't know where to start, that channel is it.

## Key Setup

Generated an ed25519 key pair on the OptiPlex (`id_ed25519_pve`), copied the public key over to the Proxmox host, and set up `~/.ssh/config` with an alias so I can just type `ssh pve` instead of remembering the IP and port every time.

Then locked down `/etc/ssh/sshd_config` — twelve settings total:

- Custom port
- `PermitRootLogin no`
- `PasswordAuthentication no`
- `PubkeyAuthentication yes`
- `MaxAuthTries 3`
- `LoginGraceTime 30`
- `ClientAliveInterval 300` / `ClientAliveCountMax 2`
- `AllowUsers [admin-user]`
- `PermitEmptyPasswords no`
- `KbdInteractiveAuthentication no`
- `X11Forwarding yes` (left as Proxmox default — LAN-only, no X11 clients, not worth fighting it)

Tested the new config from a second terminal on the OptiPlex before closing the working session. Always.

## The Power Outage

I'm pretty slow at all this — still learning — so I was deep into editing sshd_config in nano when my sister called. I should've saved and gotten out of the file. I didn't. Then the power went out.

Lost all unsaved changes. The file reverted to its original unedited state — 3,409 bytes, November 7 timestamp. Had to get back in, reopen nano, and redo all twelve settings from scratch. Nevertheless, everything was fine. No damage.

When nano came back up after the reboot, it threw a warning: "File is being edited by root (with nano 8.4, PID 20815)." That PID was from the killed process. The lock file was harmless — press Y to open anyway.

## ssh vs sshd (Debian Gotcha)

After redoing the config, I ran `systemctl restart sshd`. It appeared to succeed. No error. But when I checked `systemctl status sshd`, it still showed port 22 from boot time. Nothing had changed.

Root cause: on Debian (and Proxmox), the actual service name is `ssh`, not `sshd`. The `sshd` alias exists but doesn't behave identically for restart. Fix was just `sudo systemctl restart ssh`.

This is honestly one of the things that keeps me going with Linux — it's so diverse in all the different ways distributions handle things. Debian does it one way, CentOS another. You're constantly learning. The `ssh` vs `sshd` thing is exactly the kind of detail you only learn by hitting it.

## Two More Gotchas

**Blank file in nano** — After the reboot, I opened sshd_config and got a blank file. Turned out to be a typo in the file path. Verified with `ls -la /etc/ssh/sshd_config` that the real file was intact, reopened with the correct path. Easy fix but a quick spike of panic.

**`ss -tlnp` showing no process names** — Ran it to verify the new port was listening. The output showed the port but no process name. The process column requires root. `sudo ss -tlnp | grep ssh` showed everything correctly.

## Why CrowdSec Over Fail2ban

On my first droplet a while back, I went with fail2ban. It's the simplest thing for a simple setup and it works fine for what it is.

But this is my homelab. I want to go all in. CrowdSec does the same local log analysis that fail2ban does, but it also feeds into collaborative threat intelligence — the community shares blocklists, so you benefit from what other people are catching. It has a proper firewall bouncer that plugs into iptables.

I know people are divided on sending data to the "mothership." Maybe because I'm a newbie and haven't been in it very long, but I'm fine with it. I think the benefits far outweigh the tradeoffs. This is my first deployment of CrowdSec, so I'm curious to see how it works — especially since I'm eventually planning to open some ports.

Installed via the official script, added the iptables bouncer, and removed the postfix collection since there's no mail server running. Active collections: `linux`, `sshd`, and `whitelist-good-actors`.

## Firewall

Configured UFW: default deny inbound, allowed the custom SSH port and Proxmox UI (8006) from the local subnet only. Removed the stale port 22 rule.

Final SSH test from the OptiPlex after all changes — clean connection, correct port, no issues.
