---
title: 'From F to A+ — Fixing the Scanner and Closing Layer One'
description: 'Fixed the SPA false positive problem, added a secret body scanner, squashed six bugs, then ran the updated toolkit against Bananalet and closed Layer 1 at 98/100.'
pubDate: 2026-12-03
tags: [pen-testing, security, python, nginx]
categories: [Homelab]
pinned: false
toc: true
draft: false
---

## The Problem That Started This

The [first security scan](/en/2026-11-21-first-real-security-scan/) ended with an F and a confession: the scanner itself was the problem. Bananalet is a single-page app. Every route returns HTTP 200 with the same React shell, so the scanner was flagging dozens of paths as CRITICAL or LOW findings when nothing was actually exposed. The grade was meaningless.

That was the number one thing to fix. This session was about going back into `security_audit.py`, fixing that and everything else I found, then running the whole thing for real.

## Fixing the SPA Catch-All

The old detection was too crude — it just checked for `<html` in the first 600 characters of the response. That caught some catch-all routes but let plenty through as individual findings, and each one dragged the score down.

The fix is pretty standard for this kind of thing, but it was all new to me. Fetch the homepage body once as a baseline, then compare every probed path's response against it. Exact match first, then fuzzy matching — length ratio between 0.9 and 1.1 plus a `<title>` tag comparison. If a response looks like the homepage, it's a catch-all. Instead of forty-something individual findings, the scanner now collapses them into a single INFO line: "SPA catch-all detected on N paths." Done.

It's kind of a rookie mistake in hindsight — if you're scanning SPAs, you have to account for the fact that they return the same shell for everything. But that's how this whole thing works. The problems show up, you fix them, and next time you just know.

## The Bug Sweep

While I was in there I figured I'd do a dry run through the full script — 868 lines at that point — and see what else shook loose. Six bugs came back:

- **Result accumulation**: No `RESULTS.clear()` at the top of `main()`, so running the script twice in one session would stack findings from the previous run on top of the new one
- **Rate limiting tested against the homepage**: Completely meaningless. Rate limiting matters on `/login` and `/api/` endpoints, not static content. Fixed it to probe those first and fall back to the homepage as a last resort
- **Cookie check only hit the homepage**: Expanded to four endpoints — homepage plus `/login`, `/api/auth`, and `/api/login` — with cookie name deduplication
- **`/health` endpoint flagged as MEDIUM**: Health checks are expected. Load balancers and uptime monitors hit them. Downgraded to INFO
- **`/bananalet.db` hardcoded in the generic scanner**: That's target-specific. Pulled it out of the `SECRET_PATHS` list so the scanner stays generic
- **Python 3.12 deprecation warnings**: The TLS legacy protocol test was throwing `DeprecationWarning` noise. Wrapped it in `warnings.catch_warnings()` to keep the output clean

All small, all independent, all worth doing in one pass rather than cherry-picking.

## The Secret Body Scanner

This was the main new feature. Up until now the scanner could tell you that a file was reachable — `/env`, `/.git/config`, whatever — but it couldn't tell you what was actually in it. Knowing a path is exposed is one thing. Knowing it's leaking your AWS credentials is another.

Built a 14-pattern regex scanner that inspects the response body of any exposed file and flags what it finds: passwords, API keys, AWS credentials, database connection strings, private keys, Stripe keys, JWT secrets. It reports *what* leaked, not just that something is reachable. Matched secrets get truncated to 40 characters in the report — enough to identify the type of leak without logging actual credential values.

Validated all 14 patterns before committing: every regex compiles, 9 sample secrets match correctly, 3 normal HTML pages produce zero false positives. One catch during validation — the AWS credential regex expected `aws_access=` right after the stem, but real environment variables are `aws_access_key_id=`. Added `\w*` after the stem to handle the actual variable names. Caught it before it shipped, which is exactly why you validate.

Final state: 958 lines, 24 functions, zero duplicates. Pushed to `urban-memory-audit` as commit `df8d84c`.

## Running It For Real

Time to point the updated scanner at Bananalet and see if the grade actually means something now.

### Getting Set Up

First thing — switched the `urban-memory-audit` repo remote from HTTPS to SSH on the OptiPlex. The first time I cloned this repo I just logged in with username and password because I hadn't set up SSH keys for GitHub yet. I recently generated keys and got my SSH config file set up, so now it's just `ssh` and whatever keyword I put in the host config. No remembering port numbers and IPs. I'm trying to get better about doing that everywhere — once you learn how SSH config files work, there's no going back.

Then hit the pip wall again. Needed `dnspython` for the scanner's DNS checks, ran `pip install`, and got blocked by PEP 668 — Linux Mint won't let you pip install system-wide. I still forget about this. Every time. It's one of those small things where you have to redo a step, and it's annoying in the moment, but eventually one day you just remember it and don't even remember the days you couldn't. `sudo apt install python3-dnspython` and move on.

I actually tried running the scan from the cloud workspace first — that would've been convenient since I was already working there on the script. But the outbound network is restricted to package registries and GitHub. The scanner couldn't reach bananalet.com at all and came back with a C grade full of connection failures. So it had to run from the OptiPlex.

### First Scan: 96/100

**A+. Ninety-six out of a hundred.** Two LOWs: CSP `unsafe-inline` and no rate limiting on `/login`.

After that first scan a few weeks ago — the one that came back as an F — seeing A+ felt real. The SPA catch-all fix did exactly what it was supposed to. No more phantom findings from the React shell. The grade reflected what was actually there.

CSP `unsafe-inline` is an accepted risk. The SPA framework requires it — you can't remove it without breaking the app. Documented and moved on.

The rate limiting was fixable.

### The Toddler in the Config

Went over to the Bananalet project and added Nginx rate limiting — `limit_req_zone` in the http block, `limit_req` in the location blocks for the auth endpoints. Restarted Nginx, came back to the OptiPlex terminal, ran the scan again.

All 25 test requests came back 200. Rate limiting not detected.

Went back to the Nginx config to figure out what went wrong. Found three dots sitting in the middle of the config block. Just `...` on a line by themselves, right in the new rate limiting section. I'm pretty sure my daughter got to the keyboard after I hit enter — she's a toddler and she's always reaching for whatever I'm working on. The dots threw off the whole config for that section. It was a weird one to find because the rest of the syntax was fine — Nginx just quietly ignored the rate limiting directive because the block was malformed.

Pulled the dots out, saved, reloaded Nginx.

### Second Scan: 98/100

**A+. Ninety-eight out of a hundred.** Rate limiting confirmed — mixed 200 and 503 responses on `/login`. One accepted LOW remaining: CSP `unsafe-inline`, which isn't going anywhere.

The scanner also correctly skipped DNS and email checks — Bananalet has no MX records because it's a game server, not an email domain. The scanner only checks SPF/DKIM/DMARC when MX records exist. That was a nice validation that it's being smart about what it tests.

## Layer 1: Closed

All four completion criteria for Layer 1 (External Posture) in the Security Toolkit Scope Doc are met:

- Scanner runs clean against the target
- All findings either fixed or accepted with documentation
- Rescan confirms the fixes
- Hardening reference covers every check

This is the first layer done. The toolkit started as a side project to audit one game server, turned into its own codebase, broke, got fixed, and now produces a grade I actually trust. From F to A+ — not by gaming the score, but by fixing both the target and the tool.

## What's Next

Layer 2: Host & Container — internal scanning of the droplet itself. Layer 3: Application — deeper application-level checks. Both still on Phase 1 (Bananalet) before the toolkit moves to Phase 2 (the Precision 5820).
