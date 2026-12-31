---
title: "Master Card Catalog"
description: "Shipped the full 207-card catalog in four phases, rebuilt the astronomical image system to live locally, and hit a filename collision that quietly ate a player's card."
pubDate: 2026-12-20
tags: [gamedev, nginx, node, sqlite]
categories: [Bananalet]
draft: false
---

Today was a Catalog day. The whole feature — 207 cards searchable, filterable, and visible to every player — shipped in four phases. But before any of that could happen, I had to get the astronomical cards' images under control, and that meant a trip through nginx.

## The nginx Trudge

Astronomical card uploads were failing with a 413 "Request Entity Too Large" error. The fix is a one-line config change, but nginx is still one of those topics that's a slow trudge for me. Lots of Googling, lots of documentation that assumes more context than I have, and this one had an extra wrinkle: the bananalet site has two server blocks in its config — a port-443 SSL block where the app actually runs, and a port-80 redirect block. The `client_max_body_size` directive defaults to 1M, and it has to go in the 443 block, not the 80 one.

Which meant several rounds of back-and-forth over phone screenshots of a nano session. I'd put it in a block, deploy, upload would still 413, and we'd figure out it was in the wrong place. Classic right-directive-wrong-block debugging. Eventually landed in the 443 block, raised to 10M, uploads started working.

## Why Astronomicals Needed Fixing First

The astronomical cards have become a quiet problem on the server. Originally they were supposed to be owner-only grants — the rarest tier, handed out by me for specific things, never pulled from a pack. Over time they kind of got wrapped into the general system. The issue is that when their images were originally created, a lot of them were saved as external links (ChatGPT share URLs, mostly), and links go bad. Over time, enough of them had broken that it was a real content problem.

With 207 cards in the system and most of them user-generated in some form, you can't go back and fix every broken link. You make a judgment call: once a link's gone, you either re-create the art or you accept the card is gone. Today I accepted several were gone, and that meant deletions — which I'll come back to.

The Catalog was going to expose every one of those broken images to every player, so cleaning up the astronomical image state had to come first. I bundled it as Phase C0.

## Catalog C0 — Astronomical Image System

Swapped the pasted-URL admin form for a proper multer file upload, saving images to `public/img/astronomical/{slug}-{id}.{ext}`. A one-shot background migration ran on server startup to download the 14 of 15 remaining external URLs to local storage. One was already a dead ChatGPT share link and got flagged `image_broken=1`. Added a reusable `imageDownload.js` utility for future use, plus admin tools for astronomical delete and update-image (both owner-only, inventory-aware).

The migration runs async from server startup, background and non-blocking, rather than inside `init.js` — because `init.js` is synchronous and the fetch needs to `await`.

## Catalog C1 — Backend

`GET /api/catalog` with server-side status derivation: active, retired, event-active, event-retired, not-released. Plus an admin-vs-player filter that hides unreleased cards from regular players — same release-gate logic as the rest of the pull paths. 207 cards total surfaced through the endpoint.

## Catalog C2 — Frontend

New Catalog sub-card under the Cards tab, filter bar, responsive grid with greyscale treatment for unowned cards, detail modal on tap. Auto-posted a launch news entry on first open so players knew what they were looking at.

## Catalog C3 — Polish

Sticky filter bar, sort dropdown (including a "Group chromas" option that pairs each chroma with its base by matching emoji name prefix — no foreign key on chromas, so string-grouping was the cleanest approach). Per-filter owned/total count badges that recompute fresh on each catalog open since owned counts change as players pull. Astronomical cards got an "owner-granted" badge to make their origin clear.

## The Filename Collision That Ate a Card

During cleanup, I hit a real bug. Two cards had both been named "Orange" pre-fix. Both resolved to `orange.png`, so when the migration downloaded them, the second one silently overwrote the first. Nobody noticed at the time — the duplicate just sat there with one shared image.

Then I deleted one of the Orange rows during astronomical cleanup. The delete endpoint unlinked the file. The surviving Orange row still existed in the database, still pointed to that same file, now pointed at nothing. Players holding that card suddenly had a blank in their inventory.

Fixed two ways. First, all filenames now carry the row ID as a suffix, so two cards with the same name can't collide. Second, the delete endpoint now checks whether any other row references the same file before unlinking it. Both fixes were needed — the first prevents future collisions, the second handles the ones already in the data.

## Force-Deleting 4 Astronomicals

While cleaning up the Orange situation, I force-deleted 4 already-broken astronomicals through the delete UI: Orange, Highland cow, Sean Casey, Reed Timmer. Those cards had dead images, no way to recover them, and it was time to stop pretending they still existed. The force-delete removed 38 player-held inventory copies in total.

That number was higher than I'd braced for, and it surfaced that the force-delete UI needed a clearer inventory-count warning before the confirm — which it now shows. All intentional, nothing broken, but it's the kind of thing you want to see before you click, not after.

## What's Left

One Orange card (id 64) still has a broken image and needs a re-upload through the new Update Image admin panel. Low priority — 1 of 207. The Catalog feature itself is complete across C0–C3. Remaining backlog from today: a possible BananaBoss panel listing all `image_broken=1` rows for bulk re-upload down the line.
