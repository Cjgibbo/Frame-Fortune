---
title: "The NIC That Wouldn't Wake Up"
description: "Five reboots, three fix attempts, and a dependency chain three layers deep — all to get a network card to come up at boot."
pubDate: 2026-11-28
tags: [precision-5820, proxmox, networking, systemd, homelab]
categories: [Precision 5820]
---

## The Setup

The Precision 5820 is on the other side of the house right now. I still need to run ethernet to my office, so for the time being it's parked in a back room. I'd been putting off booting it up for a couple weeks because of that — every time I need to touch it, I'm walking back and forth across the house.

Quick background on this machine: I picked it up used, and I'm pretty sure it came out of a hospital. It has a barcode label (MXT 8700) and six mini DisplayPorts — probably lived in a radiology department running imaging workstations. It already had automatic boot-on-power-loss configured, which makes sense for a hospital machine that can't stay down. It also came with a PERC H750 RAID card, which was about to cause problems.

## The Problem

Every single time I rebooted, the NIC wouldn't come up. No network, no SSH, no Proxmox web UI. I'd have to walk to the back room, log in at the console, manually bring the interface up and restart networking, then walk back to the Mint box and SSH in.

Once or twice, fine. But this was happening every boot — half a dozen times before I finally sat down to fix it. I set up an extra monitor, keyboard, and mouse back there (luckily I had spares) and committed to solving it. The area was already cluttered, so it was pretty junky back there, but functional enough.

About two hours of going back and forth, rebooting, checking logs, trying fixes.

## The Root Cause (Three Layers Deep)

This one took a while to untangle. The RAID card being in there from its hospital days was already working against us — the system was configured around hardware I wasn't using anymore. The dependency chain:

1. **`zfs-import-cache.service`** pulls in the deprecated `systemd-udev-settle.service`
2. **udev queue never empties** because the idle PERC H750 sitting in SLOT4 with no drives keeps the queue populated
3. **`ifupdown2-pre.service`** has its own internal `udevadm settle` call that times out independently
4. **`networking.service`** has a hard `Requires=` dependency on ifupdown2-pre — so when that fails, networking fails, and everything downstream goes dark

Two-minute timeout, every boot, no network. You're kind of going in blind when you're trying to run Proxmox and all these configurations are already working against you.

## Three Attempts

**Attempt 1** — Masked `systemd-udev-settle.service`. Fixed the systemd path but ifupdown2-pre still had its own internal `udevadm settle` call. Still broken.

**Attempt 2** — Blacklisted the `megaraid_sas` driver and rebuilt initramfs. The idea was to stop udev from hanging on the idle RAID card. Didn't fix the queue issue. Still broken.

**Attempt 3** — Created a systemd drop-in override at `/etc/systemd/system/ifupdown2-pre.service.d/override.conf` replacing ExecStart with `/bin/true`. Made the service report success instantly, satisfying the dependency chain without running the broken settle call.

That was the fix. Two clean reboots, zero failed services, SSH accessible immediately. I did an extra reboot just to be sure — since the plan is to power it down and get it out of the way until the ethernet is run, I wanted confidence it'd come back clean.

Boot time dropped from 4+ minutes to about 45 seconds.

## The Drives

While I was in there, I discovered the SATA cables were plugged into the PERC H750 instead of the motherboard SATA ports. Moved them over. The RAID card can be physically pulled later — it's just sitting idle in SLOT4 with no drives and a blacklisted driver. That'll free up a PCI slot.

I'd dropped in two used drives since there were empty bays in the Precision:

- **1TB Seagate** → `vmstore` (VM and container storage) — about 12 years old, only 1 year of actual runtime
- **83GB Hitachi** → `sandbox` (testing and scratch) — from a ~20-year-old machine, 3 years of runtime

Both passed SMART checks before provisioning. Everything else looked good. They're old drives, but for a homelab scratch and VM store, they should be fine for a long time. The 83GB was really just an "I have empty bays, why not" situation — a scratch drive for testing.

Proxmox made provisioning dead simple. Setting up the LVM-thin pools was basically one click each. I was actually surprised how smooth that was. Worth it just to know that when I drop a proper drive in later, flashing it will take seconds.

## Small Wins

- Caught a typo before it bit me — typed `blacklist-raid.config_` instead of `blacklist-raid.conf`. Modprobe only reads `.conf` files, so that would've been a silent no-op.
- Kept both the udev-settle mask and the megaraid blacklist in place even though the override was the real fix. Belt and suspenders.
