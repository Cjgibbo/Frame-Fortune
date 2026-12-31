---
title: "AA Weekly Pipeline: 58 Cards Shipped in One Sitting"
description: "The whole AA Weekly Card Pipeline — scope, code, 58 cards generated and seeded, deploy, two bug fixes — came together in one day to hit a Dec 26 first drop and land ILOVEYOU on Valentine's weekend."
pubDate: 2026-12-24
tags: [gamedev, content, node, sqlite]
categories: [Bananalet]
draft: false
---

Christmas Eve, and the goal was to get the Admin Abuse Weekly Card Pipeline live before the Saturday event. Scope, code, 58 cards generated and seeded, deploy, two bug fixes — it all came together in one sitting, because the alternative was missing the calendar year I'd already lined up in the scoping doc.

## Why the Rush

This is the pack that made me realize I really enjoy making these cards. It's all for [son] in the end, but somewhere in the middle of generating 47 images on the 15th and scoping another 58 for the AA roster, the work itself became something I was looking forward to. The craft of it.

The time crunch was self-imposed but real. I'd scoped the AA roster for a full calendar year — 58 weekly cards, one per Saturday event, running the whole way through 2027. If the pipeline started firing Dec 26, the schedule lined up so that `aa-wk-008` would land on Saturday Feb 13 — the day before Valentine's. And I wanted ILOVEYOU to be that card.

ILOVEYOU is the 2000 email worm — Visual Basic script, spread through Outlook, did billions in damage globally. Fits the Admin Abuse hacker/cyberattack theme perfectly. Reordering the roster so it landed on Valentine's weekend was a small touch but exactly the kind of thing that makes the whole calendar feel intentional instead of random. Moved ILOVEYOU to slot 008, pushed DDOS Dragon out to slot 030, re-sequenced the rest for an even chase rhythm (Legendary ~every 7 weeks, Bananarang weeks 15/29/44/58).

That whole timeline only works if the pipeline starts firing this Saturday. Which meant everything had to ship today.

## Clearing the Path First

Before I could build, I did a quick alignment review of the three "ready to build" items against everything that had shipped since they were scoped. Three different situations fell out:

- **Takeovers** — the Prestige Shop would now be the 7th Cards-tab tile, not the 6th (Catalog took the 6th on Dec 20). And the sink pricing was set against 2-week-stale whale balances, which may not hold anymore.
- **Level 5 Pack Creator** — the Dec 15 global-pool pivot broke its season-scoped-pack assumption. Needs a re-scope before any build.
- **AA Weekly** — clean. Cleared to build.

Also checked three new feature ideas against the Economy Pass scope and added two of them to the backlog (avatars + cosmetic equips, buy-cards-to-complete-a-set). The third was already covered by Takeovers.

Two gaps worth logging before moving on:

**Gorilla reward gap.** Pulled up the code to answer "is this all we get after feeding the gorilla?" and confirmed the Gorilla Pack has no exclusive content — 5 normal Ultra-odds pulls plus 1 guaranteed Legendary. The scoped "10% Mystical bonus pool" was never actually built. Parked as a reward-design gap for later.

**Rarity frames don't escalate legibly.** Common, rare, epic, and legendary share one plain-border frame — only the border hue differs, and the first three have no glow at all. A legendary pull reads visually like a common. Logged as backlog #12, CSS-only fix when I get to it.

## The Pipeline

With the path cleared, the build itself:

- **Arc-runner queue hook** — when a weekly card-drop event activates, fire the next queued `aa-wk` card by flipping its `release_at` to now and storing a pointer. Retire it and clear the pointer on deactivation. Empty queue fires the event cardless.
- **Tunable swap rate** — replaced the hardcoded `0.5` in `gacha.js` with a `server_setting` (`aa_swap_rate`, default `0.50`). Walked back the earlier per-rarity scaling decision from the Dec 15 scope. The scarcity on these cards isn't the pull odds — it's the 33-minute window and the card retiring after. 50% is roughly an 88% chance to get it within 3 Ultra opens, which is the right feel.
- **Queue state rides the existing `release_at` gate** (next = lowest-numbered future-dated card) — no new DB column needed.

## Generating 58 Images

Received all 58 card images in 6 batches today. Every batch got md5-dupe-checked on the way in — the lesson from the Christmas pack intake duplicate — and each image cross-checked against its scene direction and frame color before seeding (purple = Mystical, gold = Legendary, rainbow = Bananarang). Saved to `public/img/admin-abuse/weekly/`. Idempotent seed rows appended.

One batch said "11 cards" but arrived as 10. ILOVEYOU was the 10th, and Melissa (intended for slot 031) never uploaded. Caught it by mapping each image to its expected card; Melissa came in the following batch.

All 58 landed in correct order, no dupes.

## The Silent Seed Failure

First deploy, the pipeline looked live but had seeded zero cards. The migration had created the "Admin Abuse" season with a `description` column — but the `seasons` table uses `theme`. The INSERT threw inside the seed block's try/catch, aborted the whole block, and the server booted fine with no visible crash. Zero cards in the DB.

Caught it by grepping pm2 logs before enabling card-drops — the failure was sitting in `bananalet-error.log`. Fixed by matching the existing pattern: `INSERT INTO seasons (name, theme)`.

Two lessons out of this one:

1. Check the real table schema. Don't assume column names, even for tables you've touched before.
2. pm2's error log is cumulative — a stale failure line persists even after a good run. Verifying success via the error tail isn't reliable. Check the out log success line (`seeded 58...`) or do a direct DB count.

## The Git Pull That Asked for a Password

Second bug, different flavor. `git pull` on the droplet suddenly prompted for a GitHub username. The repo's remote was an HTTPS URL, and GitHub no longer accepts passwords for git operations.

The droplet already had a working deploy key — `ssh -T git@github.com` returned the repo-scoped "Hi Cjgibbo/Bananalet! You've successfully authenticated" reply, which is the signature of a deploy key rather than a user key. The HTTPS remote just wasn't using it.

Fixed with `git remote set-url origin git@github.com:Cjgibbo/Bananalet.git`. No more prompts, permanent. Also noticed GitHub had quietly renamed the repo from `bananalet` to `Bananalet` at some point.

## Firing Dec 26

Deployed, enabled Event Cards on the Weekly AA event for Dec 26, left the whole pipeline ready to fire its first card (Cyberdeck Banana, `aa-wk-001`) on Saturday at 2:22pm Central. The far-future placeholder release date on the other 57 cards (`2099-01-01`) renders in the BananaBoss panel as "12/31/2098, 6:00:00 PM" because of the Central time offset. Looks alarming but it's the intended "PRE-STAGED" queue state — each card's date flips to "now" the week it fires.

Confirmation command for Saturday:

```
grep "AA queue fired" ~/.pm2/logs/bananalet-out.log
```

If that line's there, the queue works. If it isn't, something in the hook isn't firing and we've got until next Saturday to figure out what.
