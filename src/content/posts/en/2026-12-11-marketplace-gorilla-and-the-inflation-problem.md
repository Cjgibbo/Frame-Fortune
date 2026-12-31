---
title: "Marketplace, Gorilla, and the Inflation Problem"
description: "Shipped the full marketplace in six phases, watched the first 25-million-banana sale prove the economy needs sinks, then built the first one end-to-end."
pubDate: 2026-12-11
tags: [gamedev, economy, node, sqlite]
categories: [Bananalet]
draft: false
---

The plan for today was simple: finish the marketplace. What actually happened was the marketplace shipped, a kid immediately dropped 25 million bananas on a single card, and that sale cracked open a problem I'd been ignoring — the economy is flooded and the marketplace alone can't fix it.

## Marketplace: Six Phases to Live

Picked up from the scope session on the 7th and built the whole thing across two deploy cycles:

- **Phase 1** — data model and browse endpoints
- **Phase 2** — create and cancel listings with HELD inventory (card leaves the seller's inventory on listing, returns on cancel or expire — avoids race conditions with trading and crafting)
- **Phase 3** — atomic buy transaction with a 10% seller fee that burns from the top (seller gets 90%, the residue from `Math.floor` also vanishes — explicit sink)
- **Phase 4** — 10-minute expiration reaper plus banned-seller cleanup
- **Phase 5** — full UI: Marketplace sub-panel in the Cards tab, create/buy modals, notification badge, live socket updates
- **Phase 6** — chat broadcasts with a 60-second per-player rate limit and Admin Abuse suppression (BananaBoss is silenced in persona mode — breaking that for commerce announcements would be weird)

One decision worth noting: event cards are listable on the marketplace. They're earned, and if someone wants to sell their 12th Botnet Swarm, that's their call. It opens a secondary market for cards that used to be "you had to be there" exclusive, which is fine.

Also fixed a display bug in the Events (V2) list — event cards were appending `Z` to Central-time strings, telling the browser to parse them as UTC. A 2:22 PM Central listing was rendering as 8:22 AM. The underlying data was always correct, just the display lying. Fixed by showing the raw Central string with a label.

## The 25-Million-Banana Wake-Up Call

The marketplace went live and within minutes a real sale happened. BananaDad listed a Botnet Swarm — a retired Admin Abuse Event 1 Mystical — for 25 million bananas. MasterMindset43 bought it. I pulled up sqlite to verify: seller got 22.5M (90%), 2.5M fee burned (10%), card moved atomically. Everything worked exactly right.

And that sale immediately proved something I'd been dancing around: the economy is broken. Top players are sitting on 500 to 800 million bananas, and weekly V2 events are still injecting more every Saturday. The marketplace creates circulation, but it doesn't remove anything from the system. The 10% fee burn is a trickle against that kind of inflation.

## Economy Pass: Picking the Sinks

That sale was the perfect segue into a scope session. I'd actually brainstormed three sink ideas independently before we sat down — Card Forge, Feed the Giant Gorilla, and Server-Wide Cosmetic Takeovers — and all three were already tuned to the economy data I'd been watching.

What we locked:

- **Sinks-only approach** — no income cuts, no role-pay trims. Players earned what they earned.
- **Feed the Giant Gorilla** — community sink where everyone feeds bananas into a meter. Target scales ×2 per cycle (I'd proposed ×5 initially but that ramp felt too aggressive). Completion mints a commemorative card and fires a 24-hour celebration event.
- **Server-Wide Cosmetic Takeovers** — whale-flex sink at 250M for a 1-hour server theme. Scoped but not built today.
- **Card Forge** — tabled, back to the backlog.
- **Stealth rollout** — no announcement unless I decide to use the banner system.

## Building the Gorilla

With the scope locked, I built the whole thing in three phases:

- **Phase G1** — data model (`gorilla_cycles` + `gorilla_feedings`) and a BananaBoss admin section with Start, Topoff, End, and Reset controls. No public UI yet. Tested Start → Topoff → End → auto-suggested ×2 next target, all clean.
- **Phase G2** — the public side. `POST /feed` with a 50M cap and 1-hour cooldown (preserves the leaderboard-as-game — otherwise one whale solos the meter in one click). Anonymous toggle and bot rejection. Meter widget at the top of the app, feed modal with quick-picks, leaderboard modal. Live socket updates. Tested feeding, anonymous mode from an alt account, top-5 leaderboard — all green.
- **Phase G3** — completion flow. When the meter hits target: mint a commemorative card to everyone who contributed 100K or more, create a V2 Jungle Frenzy Rampage event (24-hour celebration), and drop a Gorilla Pack in the shop (10M bananas, 10 per cycle cap, 5 Ultra-odds pulls plus 1 guaranteed Legendary). Seeded a placeholder Jungle theme and Cycle 1 commemorative card via migration so the build runs without art.

One design call: I dropped the "2× luck during Rampage" reward that was in the original scope. It would have re-inflated what the cycle just burned. Replaced it with the exclusive commemorative card and the Gorilla Pack — which is itself another sink at 10M a pop.

BananaBoss can also top off the meter from the house if a cycle gets stuck in the last 20%, bypassing both the cap and cooldown. Safety valve.

## The Silent Rollback

Then I hit the production bug of the session.

Gorilla completion was failing silently. The meter would fill, nothing would happen — no commemorative card, no Rampage event, no flag clear. The cycle just sat there with an overfilled meter.

Dug into `pm2 logs` and found it: `NOT NULL constraint failed: admin_actions.actor_id`. The admin audit log INSERT was inside the completion transaction, using `actor_id=NULL` because the system triggered it — no user in the loop. That NULL hit the NOT NULL constraint, the INSERT threw, and the entire transaction rolled back. Silently.

The fix was straightforward: pull the audit INSERT outside the transaction and wrap it in try/catch. The arc-runner module already does this correctly — I just missed the pattern when I wrote the completion flow.

The lesson is a clean one: when a system-triggered process does audit logging, put it outside any critical transaction. The audit table is schema'd for user actions, and system processes will always have that NULL gap.

After the fix, ran the full cycle: filled test cycle 4 → completion fired → V2 event created → theme applied → Gorilla Pack appeared in shop → opened one, got 6 cards, bananas debited, counter decremented. Everything clean.

Would have been embarrassing if that bug hit during Cycle 1 with [son] and his friends watching the meter fill and nothing happening.

## One More Catch

While building the Marketplace Phase 5 UI, I called `currentUser.id` and `currentUser.bananas` throughout the new code. There's no such global — the actual globals are `currentUserId` and `currentBananas`. Caught it during the sanity check before deploy. Didn't ship broken, but the kind of thing that would have been a head-scratcher in production.
