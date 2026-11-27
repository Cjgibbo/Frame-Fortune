---
title: 'No Backup — Fixing That'
description: 'Realized the entire game database had no backup. Set up rclone to Google Drive with daily automated backups and learned about cron jobs along the way.'
pubDate: 2026-11-10
tags: [bananalet, backup, rclone, sqlite, cron]
categories: [Bananalet]
pinned: false
toc: false
draft: false
---

## The Realization

This is what happens when you learn things as you go. All of Bananalet's user data — accounts, passwords, collections, trade history, invite codes — lives in a single SQLite file on the droplet. `bananaet.db`. No backup. No redundancy. If that file corrupts or the droplet dies, a hundred kids lose everything.

I'd always figured the base engine code for the game was fine — it's in GitHub, I can just restart the game if the droplet blows up. But then you start thinking about the redundancies, and you realize the database isn't the code. The database is everything the players built. That's when it hit me.

My first thought was backing it up to a different repo, but I've been trying to get better about saving things on different media in different places. So I figured Google Drive — simple, free for small files, and it gets the data off the droplet.

Right now it's one copy on Drive. Eventually the goal is to have another copy saving to the homelab so I've got an actual hard copy, but the homelab isn't to that point yet. Until then, one copy on Google Drive is fine. If it's ever lost, what am I really losing — a bunch of mad kids? But the thing about it is, as time goes on you realize you *can* fix these problems before catastrophes ever happen. The old 3-2-1 rule is something I've been trying to stick to, but sometimes you just don't have the hardware or the space yet. That's all coming with time, hopefully.

## Setting Up rclone

The plan was rclone to Google Drive — simplest option for this setup.

Installed rclone on the droplet via apt and started configuring a Google Drive remote. This is where it got interesting. The droplet is headless — no browser — so the OAuth flow has to happen on a local machine. Installed rclone on the Mint machine too, ran `rclone authorize "drive"` there to do the browser-based OAuth step, then pasted the token back to the droplet.

Except on the first attempt, I pasted the entire `rclone authorize "drive" ...` command text into the droplet's `config_token>` prompt instead of running it locally and pasting the output token. Saved a broken config. Fixed it with `rclone config reconnect gdrive:` to redo just the auth step properly.

Created a "Bananalet Backups" folder on Drive via rclone and confirmed the connection worked.

## The Backup Script

You can't just `cp` a live SQLite database — if sql.js is mid-flush when you copy, you get a half-written file. Had to install the `sqlite3` CLI on the droplet (the app uses sql.js which is WASM-only, no CLI) and use the `.backup` command for a safe copy.

Created the backup script at `/root/scripts/bananalet-backup.sh`:
- `sqlite3 .backup` for a safe copy of the live database
- rclone upload to Google Drive
- 30-day retention on Drive, 3 local copies
- Enough history to recover from delayed discovery of corruption, local copies for fast restore

## The rclone Config Path Problem

Ran the first manual test and it couldn't find the Drive remote. The rclone config was done under `[admin-user]`'s account, but the backup script runs via sudo/cron as root — and root has its own config path. Copied the config over: `sudo cp /home/[admin-user]/.config/rclone/rclone.conf /root/.config/rclone/rclone.conf`. Manual backup test passed — `.db` file confirmed in Google Drive.

## My First Cron Job

This was actually my first time setting up a cron job, and it's kind of cool. Set up a root crontab entry: daily at 9 AM UTC (3 AM Central), logging to `/var/log/bananalet-backup.log`. The activity volume on this game doesn't justify twice daily — worst case, you lose one day of trades.

Pasted the cron entry in nano and it landed on the wrong line, merging with the first comment line. Technically it still worked because shell treats `#` as a comment, but it left orphaned text hanging there. Cleared the crontab and re-added the single clean line.

Cron job confirmed successful. Automated daily backups running.

I have a lot of cron jobs I actually want to get set up — the 3-2-1 rule means a lot of things could be easily automated to back up once the homelab is ready. I actually need to do the same thing at work too — we've got an old NAS that's gotta be 20 years old, just living on hopes and dreams. So this was a good first step into learning about automated backups. You're just along for the ride with me figuring out all this stuff as I go.

## What's Next

- Add a health-check notification if a backup fails — a webhook or email alert so I know if the cron job silently breaks
- Eventually: second backup copy to the homelab for a real 3-2-1 setup
