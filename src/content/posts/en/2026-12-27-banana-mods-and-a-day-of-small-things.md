---
title: "Banana Mods and a Day of Small Things"
description: "Scoped Banana Mods end to end, re-priced the server takeover against a 700x whale spread, moved suggestions in-house, raised image upload limits, and shipped P5 Takeover — all across a scattered day that wasn't supposed to look like this."
pubDate: 2026-12-27
tags: [gamedev, node, sqlite, nginx]
categories: [Bananalet]
draft: false
---

Today was one of those days where I realized something about how I work on this server: I divert off the main plan constantly, I pile on small tasks that add up to mountains, and I do it because I genuinely enjoy it. None of this is for glory. It's for [son], and it's for the craft of seeing what's possible and what I can actually get done. [Son] says "oh, what about this?" or "that would be easy, you could do that" — and next thing I know I've burned a whole day running back and forth to the computer, in scattered sessions across hours, not straight through. A lot of small features that might not even get used a lot, but they add up.

Today's version of that was a full Banana Mods scope, a 700x whale-spread pricing problem, an in-house suggestions rework, an image upload overhaul, and a Server Takeover ship.

## The Balance Pull That Changed the Pricing

Started the morning pulling live top balances off the droplet (read-only) to re-size the takeover sink. The numbers had moved well past the Dec 8 planning assumptions: top legit balance around 432B, a cluster at 2 to 8B, and the old "whale" tier (BananaDad, who dropped the 25M on the marketplace Botnet Swarm) now sitting at #12 with only around 844M.

That's roughly a 700x spread between the top account and the mid-tier. A flat 250M takeover price — which is what the Dec 11 Economy Pass scope had locked — was trivial to the top account (could buy about 1,700 of them) and completely out of reach for everyone else. A flat price can't sting a whale and spare a mid-tier player at that spread. Only wealth-scaled pricing works.

Landed on 18% of balance with a 500M eligibility floor. The percentage sizes the pain to the player; the floor means it's always at least a real spend. Also surfaced one admin account showing `1.0e+29` bananas — a float past the INT64 ceiling, [son]'s. Left as noise, not chased.

## Banana Mods: The Name Matters

Before writing code, [son] and I scoped the whole cosmetics system end to end. The original Dec 11 framing was "Prestige Shop" with a "flex" angle, which I rejected. Kids don't want to "flex" — they want to mod their stuff. Reframed everything around that.

**Banana Mods** is a storefront under a new Profile tab (which also folds in the old Info tab and houses player stats). It's categorized — profile mods, card mods, server mods — and built as a general container to keep growing. The Server Takeover is just the first and biggest item in it.

A few design calls fell out quickly:

- Personal mods (avatars, frames, banners) are own-forever with free swapping. They're a spend outlet, not a recurring drain. The real drain stays on the Takeover and the Gorilla.
- Storage lives in a flexible `user_equipped` table, not columns on `users`, so adding a new mod type never needs a migration.
- Avatars are a separate persona from the showcase card. [Son] clarified he wants them as distinct characters — bananafied personas — not his equipped showcase. This also dodges the child-image guardrail that the card pipeline keeps running into. 5 free + 5 premium, ChatGPT art, shipping together.
- The alt-loophole worry on percentage pricing (park bananas on an alt, pay 18% of near-nothing) is resolved by the game's own structure: no direct transfer between accounts, and the only round-trip path is the marketplace, which self-taxes 10% per hop. Not worth it.

[Son] ran his own depth pass prompt on the ownership/equip lane — one lane, all the way down — which is what surfaced both the storage call and the pricing call. Then I wrote the avatar art-direction doc in the card-pack format: 10 proposed bananafied personas, paste-ready ChatGPT context, generation checklist, 10 full prompts.

## The Suggestion Form That Had Been Broken All Along

Switched gears to a bug that had been silently failing for who knows how long. The in-app suggestion form threw on submit because the handler referenced an undeclared `currentUsername` — a ReferenceError before the POST ever fired. Then on top of that, the Formspree free-tier service it was POSTing to was returning "Connection error." Two layers of broken, one feature.

Decided to just pull Formspree out entirely. The server already exists, so a third-party form was the weak link. Built an in-house replacement: a `suggestions` table, `/api/suggestions` endpoints (submit by any player, list/read/delete gated to owner or superadmin), form repointed at the local endpoint.

Then hit a secondary issue: I wasn't seeing suggestions. Not a bug — turned out to be the role model. Suggestions were landing in [son]'s owner panel (he's the first account, `is_owner=1`), but I work from the superadmin BananaBoss dashboard, which had no suggestions view. The normal login route filters `is_superadmin=0`, so superadmins can't log in through the main door at all — they come in through a separate hidden route. Added a Suggestions section to `bananaboss.html` and broadened the API gate to owner-or-superadmin. One shared queue, two interfaces.

## Image Uploads and Two Layers of Limits

Raised artist card uploads from 2MB to 12MB and added server-side auto-resize with sharp. Downscales to 1200px, recompresses in place, auto-rotates from EXIF, skips animated GIFs. Artists upload big, players download small.

Deploy pushed, 502 Bad Gateway. Pulled pm2 logs: `Cannot find module 'sharp'`. The deploy had added a new dependency, but I'd only run `git pull` and `pm2 restart`. Needed `npm install` in between. The lesson is a clean one: any deploy that adds a dependency needs an install step between pull and restart, or the app crashes on boot and nginx returns 502.

Also hit a confusion worth naming. The 2MB upload wall wasn't the nginx `client_max_body_size` I'd raised to 10M on Dec 20 — it was multer's hardcoded limit at the application layer. Two separate gates, same symptom. nginx is the proxy layer, multer is the app layer, and a request that passes one can still fail the other. I actually flagged this feeling like "something else" based on remembering the Dec 20 fix — that instinct saved chasing the wrong layer for a while.

One more gotcha, for the record: `datetime("now")` with double quotes fails in SQLite with "default value is not constant" because double quotes mean identifier, not string literal. Must use single quotes in SQL string literals. Bit the test scripts twice before it stuck.

## P5 — The Server Takeover

The last thing today. A whale buys an hour-long server-wide theme for 18% of their balance (500M minimum), queues up to 3 deep. A 15-second engine tick handles expiry and queue advance. Banana Rain click overlay, credit banner showing the buyer, BananaBoss admin for cancel (with or without refund) and theme eligibility toggles.

Seeded 4 placeholder themes functional out of the gate — Banana Rain, Space/Zero-G, Lava Floor, Neon Cyber — rather than holding the ship for theme curation. The themes are color-only for now, refinable later in theme admin. The whole thing is housed under Banana Mods → "Server Mods," which supersedes the older scope's "Prestige Shop in the Cards tab" idea (the Cards picker was full anyway).

Takeover is scoped and shipped and in-game bananas only, cancelable from BananaBoss if anything goes sideways. The one thing I haven't exercised end-to-end is the live broadcast — a real takeover firing and the theme paint + banner + overlay landing on every connected client at once. That's the only thing left to verify, and it needs a real purchase on production to see.

## Why Today Looked Like This

None of the morning's balance pull or the suggestion rework or the image upload overhaul was on today's plan when I sat down. [Son] mentioned something, I pulled a thread, the thread turned into another thread, and by the end of the day the whole Banana Mods scope was closed, three unrelated issues were fixed, and the Takeover was live. The scope doc said one thing. The day did ten.

That's the pattern. I keep noticing it, and I keep doing it anyway, because I enjoy it.
