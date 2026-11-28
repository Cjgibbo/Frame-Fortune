---
title: "Thanksgiving Cards, Duplicate Suppression, and a Three-Game Blitz"
pubDate: 2026-11-26
tags: [bananalet, gacha, mini-games, chess, battleship, tic-tac-toe, bug-fix]
categories: [bananalet]
description: "625 cards and zero Thanksgiving pulls. Duplicate suppression for the gacha system. Then three mini-games built and shipped in a single session — tic-tac-toe, battleship, and chess."
heroImage: ""
pinned: false
toc: true
draft: false
---

The day started with a mystery. [son] had ripped open 625 bulk pack cards and pulled zero Thanksgiving cards. Not a single one.

Turned out it wasn't a bug — it was architecture working exactly as designed. Bulk packs are hard-coded to Ultra Pack, which is Season 1 (War of the Worlds). The Thanksgiving cards live in their own season — "Banana Holidays: Thanksgiving" — with a dedicated Feast Pack in the shop. Two completely separate pools. The bulk pack was never going to drop Thanksgiving cards because it was never looking at that season's table.

Once that was clear, the fix wasn't a fix — it was communication. Added a persistent Thanksgiving banner to the dashboard announcing the Feast Pack. Warm amber gradient with a glow animation, matching the existing banner pattern. Client-side expiry check so it auto-hides after December 1st — just a `new Date()` comparison on each dashboard load, no server call needed.

## Duplicate Suppression

With the Thanksgiving detour handled, moved to a backlog item that had been sitting there: drop rate rebalancing. Two of three sub-items had already shipped — Ultra Pack steepness and intra-tier 50/30/20 weights. The third was common card duplicate frequency. Kids were pulling the same commons over and over, which kills the excitement of opening packs.

Built duplicate suppression: owned cards in common, rare, and epic tiers get a 90% weight reduction on future pulls. Not a hard block — hard-blocking would deplete common tiers entirely and you'd need pity logic to keep things from breaking. The suppression applies to both the base gacha pull and event card pulls, and bulk packs track newly-pulled cards within the batch so the suppression stays accurate mid-opening. Pure logic change in `server/gacha.js`, no database migration needed.

Kept legendary and above fully random. Those are the chase cards — the ones kids trade and talk about. If you suppress those, you kill the economy.

Also consolidated the backlog docs while I was in there. Found parked ideas living in both the backlog and the V2 scope doc, creating drift. Migrated everything into one single-source-of-truth document with cross-references. Deleted a duplicate Droplet Operations doc that was an obsolete stub sitting at root level while the current version lived in `claude/`.

## The Three-Game Blitz

As I've mentioned before — these kids always want more. More games, more nuance, more new things. Nothing's ever enough, and everybody has their input. In all honesty, I enjoy it. Figuring out how to please all these kids has turned into its own hobby. It's something where you can actually build a thing and get real feedback, which is rare. If you're doing paid work for a customer who spent real money, it's hard to get honest constructive criticism. But kids playing a free game on their phones? They'll tell you exactly what they don't like. That feedback loop is genuinely valuable.

They wanted more games. I decided to knock out all three in one session. It was a lot. But it felt right to just commit to it and ship them all.

Backlog item #6: Mini-Games. Three games scoped. Three games shipped. One day.

### Tic-Tac-Toe

Started with the smallest game to gauge effort. 3×3 classic, best-of-3 matches, real-time PvP. Reused the existing RPS/War challenge-and-accept pattern so the UI felt familiar. Added a moderate bot — hunt-and-target logic (take win → block loss → random) — so there's always someone to play against.

Shipped it, smoke-tested, found four issues immediately. The "Challenge [name]" prefix was cluttering player chips. No online indicator. Bots needed to stay stealth. And a "won with 3-in-a-row but called draw" report that turned out to be working as designed — in a 1-1-1 best-of-3, nobody hit 2 wins, so it's a match tie even if you won the last game. Added explanatory text to the overlay instead of changing the rule.

The online indicator created an interesting problem: my first implementation would have blown the bots' cover. They don't maintain socket connections, so they'd show as offline while humans showed green dots. Fixed it by feeding the active stealth bot list into the "online" set so they appear alongside real players. Stealth preserved.

### Battleship

Went with a 6×6 grid instead of classic 10×10. Kid attention spans. Classic battleship has too many early turns of just missing — 6×6 compresses matches to around 10 minutes. Three ships (one 3-cell, two 2-cell), click-to-place with rotation toggle instead of drag-and-drop because drag-drop with overlap detection on mobile is a tar pit.

Built the whole thing — roughly 450-line route file, placement UI with ship picker and random auto-place button, dual-grid match view, hunt-and-target bot, 30-second turn timer with auto-fire fallback. One discoverability issue: the rotation button ("Rotate: H") isn't obvious enough. Logged it for a polish pass.

### Chess

Saved the big one for last. Full classical rules — not a variant. Used chess.js as the rules engine so I'm not reimplementing check, castling, en passant, and promotion from scratch. Async turn-based pacing with 3-day-per-move timeout, matching chess.com's default correspondence format. Real-time would require 20-40 minutes of co-presence, which would kill the game for kids who pop on and off.

Built it in four phases:
- **Phase 1**: Schema, skeleton routes, chess.js dependency
- **Phase 2**: Move logic, resign, draw-offer flow
- **Phase 3**: Minimax depth-3 bot with 1-2 second artificial "thinking" delay
- **Phase 4**: Full frontend UI with in-browser chess.js for legal-move highlighting

The bot plays around 1200 ELO — losable by kids with practice, still a real opponent. Went with minimax over Stockfish because this is a friend group, not a chess training app. Stockfish would add a 10MB WASM dependency for overkill.

Capped it at 3 simultaneous active matches per player. Without the cap, one kid would challenge 15 people and lose track of everything.

Do I really think these kids are going to be on there playing chess games? Probably not. But honestly, this one was more for me — being able to scope it, build it, and get it live in one session. That's the thing about this whole project. It's as fulfilling for me to build as it is for [son] to come up with the next idea. He enjoys dreaming up what should come next, I enjoy figuring out how to make it real. It works.

## The Bugs

Chess Phase 2 took the site down. `MODULE_NOT_FOUND` for chess.js. The dependency had been added in Phase 1's deploy, and `npm install` appeared to succeed, but chess.js never actually landed in `node_modules`. Nobody caught it because Phase 1's route file didn't `require('chess.js')` yet — the first import came in Phase 2, and the server crashed on boot. Lesson learned: when adding a new npm dependency, include at least one trivial `require()` in the same phase that adds it to `package.json`, so the first deploy fails fast instead of silently.

Then `git pull` got blocked by a local `package-lock.json` diff on the droplet. The earlier `npm install` had modified the lock file locally, which blocked the merge. Quick fix — `git stash`, pull, reinstall. Lock file regenerates anyway.

Also cleaned up a stale nginx symlink from an earlier session — `bananalet.bak` sitting in `sites-enabled` was a leftover from pre-SSL config. Nginx loads every file in that directory regardless of name, creating duplicate server blocks. Removed it, reloaded.

## Decisions Worth Remembering

- **No banana wagers on any of the new games.** Tic-tac-toe is a solved game at 3×3 — wagers would encourage exploit-hunting. Kept battleship and chess the same for consistency. Economy integration gets its own scope pass later.
- **Click-to-place over drag-and-drop.** Mobile-first. Always.
- **90% weight reduction over hard-block for duplicates.** Hard-blocking creates its own problems. Soft suppression keeps the system stable without needing escape valves.
- **6×6 battleship over 10×10.** Build for who's actually playing.
- **Depth-3 minimax over Stockfish.** This is a friend group, not a chess training app.
