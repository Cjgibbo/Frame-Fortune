---
title: "Admin Abuse — Bananalet's First Live Event (and the Jackpot That Wiped Two Accounts)"
description: "Building a theatrical 'hacked' event for ~100 kids, shipping it live with no staging environment, watching it break in twenty minutes, and what building a game for your kid actually does for you."
pubDate: 2026-11-22
tags:
  - bananalet
  - gamedev
  - events
  - node
  - sqlite
  - debugging
  - parenting
categories:
  - bananalet
  - builds
heroImage: ""
pinned: false
toc: true
draft: false
---

This was the big one. Admin Abuse Event 1 — or AA, as the kids call it (which means something very different in the adult world).

Here's the backstory. [son] plays a bunch of these knockoff collectible games online — and by the way, Bananalet is a knockoff too, I just didn't fully realize it at first. But these games all do the same thing: they throw around words like "hacked" and "compromised" and "admin abuse" constantly. The kids don't really understand what hacking actually is — they use the words loosely, and they've been hearing them for years from these other games. "You don't realize how good of a hacker he is" — that's the kind of thing I'd hear. It took me a while to realize everything [son] was telling me about hacking and admin abuse was coming from games he was playing. It was all theater that the game developers were feeding them, and they ate it up.

So when [son] started talking about admin abuse events, I realized — oh, we can absolutely do that. And that's what this build is.

Part of what this whole blog is about is hopefully inspiring people — parents especially — to do something they're passionate about, whether it's digital or whatever else. I don't want to get into personal details about [son] and our life, but I will say that this project — the Banana project specifically — has brought me closer to him. It's helped me see the things he's dealing with online in a way I wouldn't have understood otherwise. It's given us this different layer in our lives where I can actually be a part of his world instead of just watching from the outside. I've felt closer to him because of it, and that's been worth more than anything technical I've built.

## The Build

The concept: a villain called Glitch404 "hacks" the site. BananaBoss goes silent, the banner turns red and says "SYSTEM COMPROMISED," gambling odds get rigged in the players' favor, and exclusive event-only cards show up in the packs. Pure theater, but for kids, theater is everything.

The build took multiple phases. Phase 2 was the gameplay shifts — roulette slot weights tilted toward bigger wins, Banana Peel switched to 1-peel mode (8 safe tiles instead of 7, way better odds), Ultra Packs got a 50% chance to swap in event cards, and bulk packs were blocked entirely during the event. Phase 3 was the theatrics — BananaBoss silenced, Glitch404 taunting chat on a randomized 5–15 minute schedule (respecting quiet hours), and Big Win Broadcast messages rewritten with menacing templates under the villain's name. Phase 4 was the UI — a public event-status API endpoint, Socket.io live toggle, the red banner, a "COMPROMISED" overlay on bulk packs, and EVENT EXCLUSIVE badges with red corner marks on the cards themselves.

[son] deployed it to the droplet Thursday morning. Friday at noon, I flipped it on.

## Twenty Minutes In

About twenty minutes after the event went live, two accounts had their Bananas wiped to NULL. BananaBoss user panel crashed with "Failed to load."

Here's what happened. The Banana Peel MULTIPLIERS array had indices 0 through 7. In event mode, the board has only 1 peel instead of 2 — meaning 8 safe tiles. When a player cleared all 8, the jackpot code read `MULTIPLIERS[8]`, which was `undefined`. JavaScript being JavaScript, `Math.floor(bet * undefined)` returns `NaN`. The database UPDATE statement — `SET bananas = bananas + NaN` — wrote NULL into those accounts. And the audit row that should've logged the jackpot? sql.js's prepared-statement bind threw silently on the NaN and skipped the INSERT entirely. So the corruption persisted but the audit trail didn't. Asymmetric failure — the worst kind.

Fixed it by extending the MULTIPLIERS array to index 8 (same 25× jackpot cap) and adding `Number.isFinite` guards on both the jackpot and cashout paths. One-line hardening so the same bug class can't recur regardless of how many modes get added later.

Then I had to restore the two corrupted accounts. First attempt: ran a sql.js script to UPDATE the balances while pm2 was still running. Watched my changes vanish within 30 seconds — the server's in-memory singleton autosaved its stale NULL copy right over my disk writes. This is literally in the project's own instructions. I'd hit the same pattern before during the broadcast flood cleanup. Correct sequence, for the third time: `pm2 stop` → run the restore → `pm2 start`.

## Expanding the Event

Saturday morning I dropped Batch 2A — five additional event cards (3 Legendary, 2 Mystical). The workflow for adding cards without an admin upload UI: drop PNGs into chat, save them to `public/img/admin-abuse/event-1/` with slug filenames, add an idempotent SQL insert block to `server/db/init.js`, commit, push, `git pull` + `pm2 restart` on the droplet. Per-card existence checks instead of "seed if table is empty" so the migration is safe to run alongside existing batches. Saturday night I pushed Batch 2B — five more cards including the headline Mainframe Banana (a Bananarang rarity, roughly 3.3% per Ultra pull during the event versus the normal 0.5%). Over-generous on purpose for the event climax.

Event pool hit 15 cards total — 1 Bananarang, 9 Legendary, 5 Mystical.

## Wind-Down

Sunday morning around 9:50 I ran the wind-down theatrics and toggled Event Mode off. All 15 event cards auto-retired — permanently unavailable. If you got them, you got them. If you didn't, they're gone. That scarcity is what makes future events worth showing up for.

## What I Learned

This is an interesting build because there are a lot of working parts that all have to tie together — gameplay shifts, bot behavior, UI state, card systems, broadcast messages — and right now I don't have a staging environment. When I update, it's live immediately. Once I have my homelab running I can test in a container before pushing to production, but for now it's all on the fly. Honestly, that's part of why I enjoy it.

The feedback loop with kids is something I didn't expect to find so valuable. They're brutally open about what they don't like, way more than adults would be. It makes fixing and iterating fast. On top of everything else I like to do, building a game for kids has turned into one of those odd passions that gets pulled out of you.

The V2 scope is about making all of this automatic — not so manual. Once I run a few more events by hand and have a solid base, the goal is an automated system that can run events for holidays, weekly AAs, whatever. But you have to do it manually first to really understand what the system needs to handle.
