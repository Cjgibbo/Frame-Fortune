---
title: "Rogue Packs, the Community Pool, and an Image Loss Scare"
description: "Split the card system into two pools so user-generated cards get their own clean lane, shipped the Rogue Pack, chased missing images that turned out to have never been backed up, and hardened the nightly backup to actually cover the uploads."
pubDate: 2026-12-29
tags: [gamedev, sqlite, node, backups]
categories: [Bananalet]
draft: false
---

Today picked up where yesterday's chroma rename left off, but at a deeper layer. Yesterday I cleaned up the labeling confusion in the UI. Today I got to do something even better: skip the chroma complexity entirely for a new pool of cards, by giving user-generated cards their own home.

Then the image loss scare happened, which turned out to be the real story of the night.

## The Two-Pool Divide

The card system has been accumulating a muddled identity. Curated cards that [son] and I make live alongside Level 1–5 artist cards uploaded by other players — the community art — all mixed into the same pool, all subject to the same chroma/shiny/rainbow machinery, all pulling from the same packs. That setup worked when there were a dozen community cards. It doesn't work when there are 50, and it especially doesn't work when some of those uploads are broken.

Split the system in two today. Added a `community` flag to characters. Every Banana pull path now filters `community = 0` — packs, bulk, chroma bases, bot seeding, crafting outputs — so the curated side stays curated. New artist-card approvals route straight to `community = 1`.

Then built the **Rogue Pack**: a community-only bulk pack, 10 cards for 40,000 bananas, its own shop section, sparse-pool fallback for when the pool is thin. The user-generated cards get their own lane.

The nice thing — the thing I was quietly proud of — is that we just didn't use the shiny/rainbow chroma flagging for the community pool at all. The Rogue Pack pulls community cards flat. No chroma base selection, no auto-generated variants, no labeling complexity. The user uploads a card, it goes in, players pull it. Clean.

That label problem still haunts me from the early days of this project. Yesterday's rename settled the display side; today the Rogue Pack got to sidestep it structurally. Same instinct, two different layers. I'll take both wins.

## The Chroma Leak

A smoke test caught a gap in the split. Pulled a broken "🌈 Chick" out of a Banana pack. Chick is a community card, and Banana packs shouldn't have been touching community content at all.

Traced it to the chroma base selection. Four chroma base-card pulls live inline in `openPack` and `openBulkPack`, and those weren't excluding community cards. So a Banana chroma roll could pick an artist card as its base — and since artist cards don't have chroma image variants, the result was a card that looked right in the roll but showed broken in the inventory.

Fix: `COALESCE(community,0)=0` added to all 4 chroma base queries. Then ran a cleanup migration to delete legacy artist-derived Shiny/Rainbow variants that had been generated before the fix.

This was the gap left by bite A of the split — the main pull paths had the filter, but the inline chroma queries didn't. Lesson for the next bite: when you're adding a filter to a pull system, grep for every query that touches the character pool, not just the obvious ones.

## The Image Loss Scare

Then things got serious. Players started reporting missing card images. First guess was wrong: I assumed `git clean` had wiped untracked uploads somehow. Ran `git reflog` to check. Only fast-forward pulls in the history — no clean, no reset, no clone. Killed that theory.

The real cause was uglier. DB/disk drift. The November-era artist cards' database records had reached the droplet (via some migration or restore), but their image files — phone photos with names like `IMG_0242.jpeg` — had never actually been uploaded alongside the DB entries. Only 4 December uploads were on disk. Everything from November that got restored was pointing at images that didn't exist.

Then the deeper problem revealed itself: the nightly cron backed up only the database. Images had never been in any backup. Which means a DB restore would always bring back card records pointing at images that don't exist. The whole backup strategy was missing half the data for every artist card ever made.

## The Cleanup

Had to make a judgment call. Chase the lost art, or delete the broken cards and start fresh? The originals live on kids' phones and aren't worth recovering now that the community pool gives us a clean setup going forward. Decided to delete.

~49 cards had missing image files. Deleted 44 of them — 14 community bases plus 30 broken chroma variants.

Dry-ran the delete script before touching anything live, and that caught something. 5 astronomicals turned up in the broken-image list, not the 1 I'd expected. Astronomicals are the rarest owner-made cards, and nuking 5 of them because of broken links felt wrong. Updated the script to protect astronomicals by default, with an `--include-astronomical` flag to override. Those 5 get re-uploaded later through the existing astro fixer.

## Hardening the Backup

The real fix — the one that matters past tonight — was the backup overhaul. Nightly backup now covers uploaded card images, not just the database. Image backup runs via `rclone sync` with `--backup-dir` instead of daily tarballs: live mirror plus dated archive, incremental, and a deleted image stays recoverable for 30 days.

Also moved the backup script into the repo and wired it via symlink, so it deploys by `git pull` instead of being a hand-edited loose file on the droplet that could drift from whatever's in version control. One source of truth.

Hit one gotcha writing the script: with `set -euo pipefail`, the image-archive prune would abort the whole script on the first run because the archive folder doesn't exist on Drive yet. Guarded those cleanup lines with `|| true` so the run completes cleanly on a fresh setup.

## What's Still Open

Three threads carry forward:

- Re-upload the 5 protected astronomicals through the astro fixer.
- Divide airtightness check: confirm the surviving artist cards actually sit in the community pool. Some November cards may have slipped the backfill through broken `artist_cards` links and could still leak into the Banana pool.
- Bite C of the split: catalog/collection view needs a Banana vs Community split with per-pool completion, which means adding the `community` field to the catalog feed.

End of a long multi-thread night. The scare turned into the fix, which is the best outcome when a scare happens: the real problem gets named out loud and gets dealt with in the same session.
