---
title: 'First Real Security Scan — F Grade, Earned'
description: 'Built my own security audit toolkit, set up the OptiPlex as a scan box, ran the first real audit of Bananalet, and learned what an F actually means.'
pubDate: 2026-11-21
tags: [security, bananalet, optiPlex, ubuntu, nginx, python]
categories: [Homelab]
pinned: false
toc: false
draft: false
---

## Why Build My Own Scanner

I know there are security scanning tools out there already. This wasn't about reinventing the wheel — I just wanted something in my own repo that I could clone and deploy against my own boxes. The whole toolkit started as a collaboration and took a while to get to this point, but having it under my control and understanding every piece of it was the point.

## A Little About Bananalet

Bananalet.com is the reason any of this security work exists. It started many months ago as a simple game for my son — he just wanted to see if he could have his own game, and I thought sure, no problem. For a long time it just ran on localhost:3000 on my local machine. As long as he was at the house and on the same network, he could play. It's a simple kids game, not a lot to it.

Then he started going to school and telling his friends about it. He wanted them to play too, and honestly I was interested in trying to make that happen. So I went the droplet route — just a basic six-dollar-a-month DigitalOcean droplet. One gig of RAM, one vCPU. It was supposed to be 25 GB of storage but somehow I wound up with 30 and a few extra dollars a month, and I just never switched it to a cheaper one.

He loves being the "owner" of a game. He's got admin authority, the whole deal. It's grown into this little thing he just likes playing, and next thing you know there's about a hundred kids on there using it. That's what prompted all of this — once you've got a hundred kids on a droplet running a game your son told his friends about, you start thinking about basic hardening. Making sure the ports are closed, the server's not leaking information. That's where the security audit toolkit came from, and that's what this entry is about.

## The Setup

The scanner needed a machine outside the target network to run from — scanning your own server from the same box it runs on doesn't tell you much. My OptiPlex 7050 got the job. It's become my new daily driver running Linux Mint, and I've been enjoying it so far, but that's a whole other side story. For this session it was the scan box.

Fresh Ubuntu 24.x install, so the first stretch was just getting it ready to work:

- Installed Python 3.12 venv, pip, and git — none of which were on the box yet
- Hit the PEP 668 wall immediately — Ubuntu 24.x won't let you pip install system-wide anymore. Created a venv at `~/audit-env` instead
- Had to install the `python3.12-venv` package separately — the venv module isn't bundled by default
- Cloned the `urban-memory-audit` repo. SSH key auth wasn't set up on the OptiPlex and the host key prompt timed out, so I switched to HTTPS with a PAT. Faster path than configuring SSH keys right then.

## The First Scan

This is my first droplet, so walking through the whole process of whitelisting my home IP in fail2ban before pointing the scanner at it was a good exercise. I've been in fail2ban for a bit now, done things here and there — eventually I'll probably move to CrowdSec for new droplets and VMs, whether they're on the Precision 5820 or other droplets. CrowdSec is a really interesting application as long as you're OK with sending stuff to the mothership.

Pointed the scanner at bananalet.com and let it run.

**Baseline grade: F. Zero out of a hundred.** Five HIGH findings, five MEDIUM, forty-eight LOW, seventeen PASS.

My first reaction was *oh dang*. But after I actually looked into what the scanner was flagging, it wasn't as bad as you'd think an F would be. A little easier on my heart once I understood what I was looking at. Most of the LOWs were noise (more on that below), and the HIGHs were real but fixable.

## Fixing What It Found

I switched over to the Bananalet project to apply the fixes there — the scanner identifies problems, but the target project owns the fixes. I also didn't want security header configs living in the scanner repo. I'm still pretty new at this side of things, and I'm trying to be careful about sanitizing everything. Last thing I want is to accidentally push secret keys to a public repo.

- **Nginx security headers**: Added HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, COOP, and CORP
- **Server identity leaks**: Set `server_tokens off` in Nginx, disabled Express `x-powered-by`
- **CSP**: Added a Content-Security-Policy header
- **DNS**: Set a CAA record for Let's Encrypt

## Second Scan

Ran it again. **3 HIGH, 3 MEDIUM, 42 LOW, 26 PASS.** Nine findings flipped to PASS in one round. I was really glad to see the whole scan-fix-rescan loop actually work — this was my first time building a Python script for this kind of purpose, so validating that the cycle does what it's supposed to was a big deal.

## The SPA Problem

Here's where I realized the real issue was my own tool. The scanner probes paths like `/phpinfo.php`, `/wp-admin`, and other known-bad endpoints. Any 200 response counts as a finding. But Bananalet is a single-page app — it returns 200 with the app shell for *every* route, including routes that don't exist.

That means 40+ LOW findings were false positives. The scanner sees a 200 and thinks it found an exposed admin panel or a PHP info page. It actually found the same React app shell it gets on every other path. The whole PHP info thing was a ride if you've been following along.

This is the number one bug to fix in the scanner — it needs to compare the response body against the homepage to tell real exposures from catch-all routes. Without that, the grade is meaningless for any SPA target. So now the tool that was supposed to audit my projects has become its own side project to fix.

## What's Next

- Fix the SPA catch-all scoring in `security_audit.py` — highest priority
- Cookie flag checks on login/auth endpoints
- SPF/DKIM/DMARC record checks
- SSL certificate chain validation
- Later: subdomain enumeration, DNS zone transfer tests, open redirect testing, CNAME dangling detection
