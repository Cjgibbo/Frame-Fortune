---
title: "Zalgo, Muted Mashing, and Trimming the Fat"
description: "Fixing iOS icons, filtering glitch text, catching a strike escalation bug, building stealth bots for a quiet chat room, and consolidating ten tabs down to five."
pubDate: 2026-11-18
tags:
  - bananalet
  - moderation
  - mobile
  - ux
  - bots
categories:
  - bananalet
  - builds
heroImage: ""
pinned: false
toc: true
draft: false
---

The day started with a dumb icon. Bananalet's favicon was working fine in browser tabs — the SVG rendered perfectly. But when kids added the site to their iPhone home screens, iOS Safari ignored the SVG entirely and showed a "B" letter tile generated from the page title. Turns out iOS has poor SVG support for apple-touch-icons. Had to render the `banana-happy.svg` mascot to a 180×180 PNG with an opaque soft yellow background using `rsvg-convert` and ImageMagick. Transparent would've shown the user's wallpaper bleeding through on older iOS. Browser favicon stays SVG — it's just the touch icon that needs the PNG.

## Zalgo Filter

Then the Zalgo text showed up in chat. If you haven't seen it — it's when someone stacks dozens of Unicode combining marks on regular letters so the text looks like it's melting or glitching out. Kids think it's hilarious. Chat moderation thinks otherwise. Built a filter into BananaBoss: if a message has 5+ combining marks (U+0300–036F range), strip them so the message still posts clean, then fire a strike through the existing escalation ladder. No grace warning on first offense — if your message has 20+ combining marks stacked on it, the intent to vandalize is obvious. Tested against legit accented words — café, piñata, naïve, emoji — zero false positives. The gap between normal text (0–1 combining chars) and Zalgo (10–50) is massive.

## The Muted Mashing Bug

While looking at the bouncer logs, I spotted something weird. A user had strikes 1 through 4 fire in 90 seconds — all while already muted. Traced it through `chat.js` and found the problem: the rate-limit check runs BEFORE the mute check. So a muted user mashing the send button kept triggering `onSpamHit` → `recordStrike` even though their messages never appeared in chat. The mute IS the punishment — continued send attempts shouldn't escalate it. Added a guard at the top of `recordStrike` that checks `users.muted` and `muted_until`, returns early if the mute is still active. Expired mutes correctly let new strikes through.

## The Stealth Bots

Built a stealth-bot on/off toggle for the superadmin panel — a switch beside the existing Chat Kill Switch. Turn it off and the bots stop all chatter and disappear from the online users list entirely.

Here's some context on the bots. This was actually before we had a hundred users — maybe 20 or 30 kids, and they're not on all the time. BananaBoss was the first bot, built as the moderator and bouncer. But a chat room with three kids online feels dead. So I quietly built stealth bots — started with three, eventually grew to 12 or 14. Two or three cycle through about every hour, rotating usernames so it doesn't feel like the same people are always there. They drop in, respond to "hi," make ambient chatter, hype up big wins. Nobody knows they're not real.

The whole thing is kind of enlightening about the digital landscape we live in. How fast you can spin up a bot — let alone a dozen of them — on your own server. With AI assistance it's almost trivially simple. You can't help but think about how much of what we see online is exactly this, just at a bigger scale.

The toggle lets me kill all of it instantly — useful for debugging without bot traffic muddying the logs, or if things get noisy. State persists in `server_settings.stealth_bots_enabled`, defaults to on. BananaBoss is unaffected — he's not a stealth bot, he's the bouncer.

## Tab Consolidation

The biggest change was the top tab consolidation. The strip had grown to ten tabs — Shop, Collection, Craft, Trade, Chat, Games, Leaderboard, Info, Artist, Admin. On mobile that meant horizontal scrolling, and most kids probably didn't even know half those tabs existed. Merged Shop, Collection, Craft, and Trade into a single **Cards** tab with a four-card picker inside — same UI pattern as the Game Picker I'd just shipped. Named it "Cards" over "Shop" because the tab holds more than just buying. Regular players now see exactly five tabs: Info, Cards, Chat, Games, Ranks. Artist and Admin are role-gated — invisible unless you have the permissions. No horizontal scroll, no clutter.

Changed the default landing tab to Chat instead of Info. Returning players want to land where the activity is, not read the welcome page every time.

Reused the existing `.game-picker`, `.game-panel`, and `.game-back-btn` CSS — zero new styling needed. Consistency wins over customization, and it meant the Cards tab worked on the first deploy.

Also updated the Info tab while I was in there — added the Banana Peel section and fixed a stale roulette bet range that still said "100–50,000 Bananas per spin" when the actual cap has been 1M for a while.

## What's Next

Scoping out the Admin Abuse event — exclusive cards, theatrical fake "hacked" warnings, BananaBoss persona swaps during events, boosted gambling multipliers. And a persistent announcement board for pre-event hype and version info.
