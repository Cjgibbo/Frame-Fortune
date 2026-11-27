---
title: "New Game, New Problems — Banana Peel and the Broadcast Flood"
description: "Building a Minesweeper-lite minigame, shipping a big-win broadcast that immediately flooded chat, and the moment I realized these kids think Bananas are real money."
pubDate: 2026-11-17
tags:
  - bananalet
  - gamedev
  - node
  - sqlite
  - debugging
categories:
  - bananalet
  - builds
heroImage: ""
pinned: false
toc: true
draft: false
---

By this point Bananalet already had a few games running — Potassium War (basically War with card draws), Banana Roulette (the crowd favorite), and Rock Paper Scissors where you can challenge someone online or send a pick and wait for them to respond. The games were what kept kids coming back. They might not care about collecting or trading or the shop — but they'll play games all day.

So we kept adding. Banana Peel was the next one — Minesweeper-lite with bananas. A 3×3 grid, seven Golden Bananas and two Rotten Peels hidden underneath. Click squares, build a multiplier from 1.2× up to 25× if you clear the whole board, and cash out whenever your nerve runs out. Full-clear jackpot is roughly 1-in-84 odds.

I deliberately loosened the odds compared to anything you'd see in an actual casino. These are kids — they're here to win. If they're losing constantly, they stop playing. And that led to one of the funniest moments in this whole project. [son] and one of his friends were talking about wanting to bet more and win more, and one of them asked — "who's paying these people? Where do the Bananas come from?" I said "the Banana Bank." They both looked at me dead serious — "where's that?" That's when it hit me. They genuinely think they're winning something. The tokens are completely made up. You could have infinity of them. But to these kids, they're real. And honestly, that's how every game economy works for kids — the money we give them to play games, the coins and gems and whatever else — they're paying for air. We know that as adults. They don't. Banana Peel was the eye-opening moment where I realized this thing was going to keep growing. There would always be another game to build.

## The Build

The build itself was straightforward. Server-side board generation so nobody could inspect the page source and cheat. An in-memory `activeGames` Map so if a kid refreshes mid-game, they jump right back in. Five endpoints — start, click, cashout, history, and an active-game recovery route. A new `banana_peel_results` table added with a non-destructive migration. Frontend with animated reveals when you click a square. Bet range matches roulette — 100 to 1M Bananas.

First bug was a bet-cap mismatch. The HTML slider maxed at 50k but the server allowed 1M. Turned out roulette had the same dead fallback in its HTML — the JavaScript overrides it on load. Fixed Peel the same way: raised the HTML max and added the dynamic clamp.

## Big Win Broadcast (and the Flood)

Then I built the Big Win Broadcast. When someone hits a jackpot, announce it in chat. 50× or 100× on roulette, 25× full-clear on Peel. Stealth bots and shadow-banned accounts excluded so the feed stays real.

Deployed it. And then the chat flooded.

I'd also set a catch for any payout over 100k Bananas. Way too loose. At 1M bet levels, nearly every non-bust spin cleared that threshold. Dozens of "just banked" and "Huge payday" messages stacking up. With close to a hundred kids playing, chat became unusable. Stripped the payout-floor trigger entirely and kept only the multiplier-based ones — 0.5% chance on roulette, 1.2% on Peel. Rare enough to feel special.

Cleaning up the flood messages taught me the SQLite gotcha again. The database runs as a sql.js singleton with a 30-second autosave. If you write to the disk file while the server is running, the in-memory copy clobbers your changes on the next save. Correct sequence: `pm2 stop` → run your SQL cleanup → `git pull` → `pm2 start`.

## Game Picker

Same session, I built the Game Picker — a card grid that shows up when you open the Games tab instead of dumping you straight into one game. Two columns on mobile, three on iPad. Each card has the mascot art, game name, and a one-line tagline. If you've got an active Peel game, it skips the picker and jumps you back to your board. War challenges auto-navigate you to the War panel on both the incoming and result socket events.

## Favicon (Finally)

Also realized the site had no favicon at all — every browser tab showed the default globe. Added an SVG icon and an apple-touch-icon pointing at the existing `banana-happy.svg` mascot. Two lines in the HTML head, no new files. Favicons cache hard though — returning users keep the old icon until they force-refresh.

## What's Next

The top tab strip — Shop, Collection, Craft, Trade, Chat, Games, Leaderboard, Info, Artist, Admin — is getting crowded, especially on mobile. Need to think about a hamburger menu or hiding admin-only tabs behind a role check.
