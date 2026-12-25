---
title: 'Wiring the Event Engine'
description: 'Built the V2 arc-runner to automate event lifecycles, caught an end_at=NULL bug before Saturday, and deployed to a droplet I forgot I moved.'
pubDate: 2026-12-07
tags: [gamedev, events, node, sqlite]
categories: [Bananalet]
pinned: false
toc: true
draft: false
---

## V2 Architecture Decision

The V2 event system needed to coexist with V1 without a full rewrite. I had three options on the table: Option A was a bridge that just delegated to V1's existing `isActive` flag. Option B was a full parallel rewrite — new engine, new everything. Option C was to extend V1's `isActive` into granular feature helpers so V2 events could control individual behaviors (persona, rebalance, bulk block, event cards) independently through config.

Went with C. It keeps V2 config-driven without touching the gameplay engine. V1's toggle still works on its own — the two systems are aware of each other but don't depend on each other. The helpers are straightforward: `isPersonaActive`, `isRebalanceActive`, `isBulkBlockActive`, `isEventCardsActive`, plus `isV1Active` and `getV1EventName` so the V1 toggle button in the BananaBoss panel doesn't light up for V2 events.

Added a 5-second cache on the V2 event DB query so the gameplay hot paths — roulette, peel, packs — aren't hitting the database on every request. The arc-runner calls `invalidateV2Cache()` on activate and deactivate so changes reflect immediately when they matter.

## The Arc-Runner

This is the piece that makes events automatic. `server/events/arcRunner.js` — a module that polls every 60 seconds, checks if any event's `start_at` has passed, activates it, then deactivates it when `end_at` arrives. Weekly recurring events get handled with just-in-time recurrence: when this week's event deactivates, the next week's row gets written automatically with a date-suffixed slug. No pre-populating dozens of future rows — config edits take effect immediately because only the next occurrence exists.

The time math was something I had to think about. Server time is UTC, but events should fire at wall-clock times in Central. If I schedule something for Saturday at 2:22pm, I want it at 2:22pm whether we're in CDT or CST. That stuff is still confusing to me honestly — even the cron jobs that back up the database daily, the dates are right but the times are always offset and it takes a second to figure out what's what. UTC, local time, server time — I still don't fully understand all of it. But we used `Intl.DateTimeFormat` for Central-time wall-clock math, which means 2:22pm Saturday stays 2:22pm after DST spring-forward and fall-back. At least for the events, we got it figured out.

Also added a `showCompromisedBanner` field on the event-mode broadcast. Celebration-type V2 events — the ones without a villain persona — shouldn't light up the red "SYSTEM COMPROMISED" banner. The frontend defaults to true for V1 compatibility.

## The Droplet I Forgot I Moved

Time to deploy. SSH'd in, `cd /root/Bananalet` — no such file or directory.

Turns out I'd migrated to a new $6 DigitalOcean Basic plan droplet between sessions. Code now lives at `/home/chris/Bananalet` and PM2 runs as the chris user, not root. The old path, the old user, the old plan — all gone. I just didn't have it written down anywhere I could find.

This is something I keep running into. I'll make a change — move a directory, switch a user, change a port — and then three days later I'm staring at a terminal wondering why nothing is where I left it. I'm not organized enough about documenting these things yet. It's not a hard problem — `find / -type d -iname "bananalet*"` located the real path in seconds, and `pm2 list` as chris showed the running process. But I keep wasting minutes on things I should already know. It's a habit I need to build.

Updated the project memory and Claude project instructions so future sessions don't repeat the same mistake.

## The end_at Bug

Everything deployed clean. Created a test event in the BananaBoss panel, set a start time, waited for it to fire.

Nothing happened.

Opened up `bananaet.db` with sqlite3 and looked at the event row. `end_at` was empty. Completely blank. The admin form has fields for `start_at` and `duration_minutes` but no `end_at` field. The backend normalizer was just passing through whatever the form body sent — which was nothing.

The arc-runner's activation query requires `end_at IS NOT NULL`, so the event sat there with a valid start time and no end time, and the runner correctly skipped it. The fix was straightforward: auto-compute `end_at` from `start_at + duration_minutes` server-side in `normalizeEventBody`. If an API client ever provides an explicit `end_at`, it still wins. Extracted the Central-time helpers into a shared `server/utils/centralTime.js` so the superadmin panel and arc-runner stay in sync on the format.

Would have been bad to discover this on Saturday with [son] and his friends waiting for the first real V2 event.

## Full Lifecycle Confirmed

Deleted the broken test event, created a fresh one with a near-future start time. Within 60 seconds of `start_at`, the arc-runner picked it up — event activated, red banner fired, bulk packs locked out. At `end_at`, everything reverted. The full activate/deactivate lifecycle working end-to-end.

Five commits, one real bug caught, and a deploy-path lesson. The first live V2 event is scheduled for Saturday December 13 at 2:22pm Central — 33 minutes, cardless, just proving the mechanics and the persona and the theme firing without needing new art. If weekly recurrence works, next week's event will auto-write itself when this one deactivates.
