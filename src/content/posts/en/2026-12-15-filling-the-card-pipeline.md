---
title: "Filling the Card Pipeline"
description: "Shipped Storm Chasers, seeded 12 Gorilla commemoratives under time pressure, scoped a 58-card annual roster, patched release-gate leaks, and handled a CVE side-quest."
pubDate: 2026-12-15
tags: [gamedev, content, node, sqlite, security]
categories: [Bananalet]
draft: false
---

Today was a content pipeline day — less architecture, more production. Storm Chasers needed to ship, Gorilla commemoratives needed to exist before Cycle 5 filled, and the AA weekly card system needed its roster scoped. By the end of it I'd generated 47 card images, scoped 58 more, and started thinking seriously about how to automate the whole process.

## Plugging the Leaks First

Before any new content could go in, I found holes in what was already there. The main gacha pull paths in `gacha.js` were clean — they respected the release-gate filter — but six auxiliary queries didn't. Crafting (single, bulk, and chroma paths), bot starter inventory, and the pack browser previews were all missing the `event_name IS NULL AND (release_at IS NULL OR release_at <= datetime('now'))` filter. That meant AA Event cards could theoretically appear in crafting output or pack previews before their event even fired.

Not a live problem yet since no AA cards existed, but it would have been the moment they did. Added the uniform WHERE clause across all six sites.

## Storm Chasers: 35 Cards to the Global Pool

Generated all 35 Storm Chasers variants myself in ChatGPT — Base, Shiny, and Rainbow for Commons through Legendary, single-variant for Mystical and Bananarang. Seeded them across three migration commits: Commons, Rares, then the Epic/Legendary/Mystical/Bananarang top tier.

A couple of things came up during the art generation. The doc had three cards tagged "Uncommon," which isn't a rarity that exists in Bananalet (the tiers are Common, Rare, Epic, Legendary, Chroma, Mystical, Bananarang, Astronomical). Would have failed the DB seed. Reassigned them — Weather Radar to Common, Supercell and Lightning Strike to Rare — keeping the pyramid intact at 5C/4R/1E/1L/1M/1Br.

The Dominator card was a fight. ChatGPT kept generating generic armored trucks with exposed wheels instead of the real Dominator 3's fully enclosed stealth-jet silhouette. Took explicit prompting — "FULLY ENCLOSED," "NO exposed tires," "wheel wells covered completely," F-117 comparison — to get it right. Also had to strip brand logos that kept appearing from the reference photo.

The Storm Chasers cards went live in the global pool rather than getting their own shop pack. That was a deliberate architecture decision — as seasons accumulate, per-season shop packs would create clutter. The global pool dilutes per-card odds intentionally, which actually solves the problem of players stacking 100+ copies of the same card. AA, Gorilla, and holiday packs stay independent via event_name filtering.

## Global-Pool Shop Architecture

To make that work, I built the plumbing: added a `packs.global_pool` column, flipped the existing War of the Worlds Standard/Premium/Ultra packs to `global_pool=1`, and refactored the `pickWeightedCharacter` function signature from `(db, seasonId, rarity, ...)` to `(db, pack, rarity, ...)`. Updated both chroma paths in `openPack` and `openBulkPack`. Now any new season's cards flow into the shared pool automatically.

## Gorilla Commemoratives: 12 Cycles Under the Wire

Built the commemorative card doc, generated all 12 cycle images, and seeded them in one migration. The first version of the doc missed the mark — I'd built a reference doc with a "pick-a-scene" template, but what I actually wanted was simple numbered prompts matching the Storm Chasers workflow: open the doc, paste prompt #1 to ChatGPT, get the image, move to #2. Workflow preference over documentation elegance. Rebuilt it with 12 fully-written cycle prompts ready to drop in order.

The time pressure was real. Gorilla Cycle 5's live meter was at 80.2% when the seed shipped. If I'd been 10 minutes slower, that cycle would have completed without a commemorative card to mint. The image would have been missing forever — there's no retroactive minting.

## The Art Generation Groove

This session was 47 images generated in one sitting — 35 Storm Chasers variants plus 12 Gorilla commemoratives — and I've genuinely gotten to enjoy the process. There's a flow to it now. But the AA pipeline I scoped today is 58 cards, and that's what got me thinking about how I actually generate these. Sitting there babysitting ChatGPT through 58 prompts one at a time isn't going to scale. I ended up building a bash script later that types in the next card number, presses enter, sleeps long enough for generation, and cycles through the whole batch. It takes over the computer, so I can't be doing anything else, but the pack runs in the background while I'm away from the desk. Changed the workflow completely.

## AA Weekly Card Pipeline

Pivoted the Admin Abuse card scope from 3-to-5 cards per event batch to a 1-card-per-week queue model. Lighter prep load — I can generate at my own pace without weekly pressure. If the queue's empty when an event fires, the event still runs with full theatrics but no card drop. Keeps the rhythm going.

The roster locked at 58 cards annually: 46 Mystical, 8 Legendary, 4 Bananarang. Swap rates scale with rarity — 50% for Mystical, 15% for Legendary, 2% for Bananarang. A flat 50% would have broken Bananarang scarcity; every Ultra opened during a Bananarang week would have had coin-flip odds. The rarity scaling keeps the "if you pulled this you were there" feeling intact.

Dropped Tor Circuit and Silk Road from the roster as duplicates with Onion Router. Created a standalone pipeline doc — paste-ready ChatGPT context with the full 58-card roster and pre-filled scene directions.

## CVE Side-Quest

Showed up at the end as a login MOTD: cloud-init CVE-2026-122155. The package was already patched from a prior upgrade, but it turned into a maintenance side-quest anyway — rotated root and chris passwords, applied 5 pending apt updates, rebooted the droplet, confirmed Bananalet auto-recovered via PM2. The password rotation had a hiccup — first attempt didn't stick, probably mismatched entries at the two "new password" prompts, which silently aborts. Old password still worked, confirming nothing changed. Re-ran it carefully.

One decision from the CVE work: don't lock the root account after rotation. DigitalOcean's Recovery Console needs an escape hatch, and root with a strong random password in the password manager is that hatch.
