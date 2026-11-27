---
title: 'The $27 Bill and Bot Noise'
description: 'A 1 AM billing notification, a crypto mining scare that turned out to be an upsell, a forgotten password, and discovering what bot spam looks like on a kids game server.'
pubDate: 2026-11-05
tags: [bananalet, digitalocean, security, ssh, pm2]
categories: [Bananalet]
pinned: false
toc: false
draft: false
---

## The 1 AM Wake-Up Call

I don't usually hear notifications at night, which is great because plenty come in at 1 AM. But for some reason this one woke me up — a DigitalOcean bill for about $27, and the droplet hadn't even been running a full month. I put the phone down and went back to sleep, but when I woke up I was like *what is going on*.

My first thought was that someone got in. When you've got a hundred kids on a game server doing crazy stuff — spamming chat, some of them might not even be kids, deploying little bots — your mind goes straight to the worst case. I thought maybe someone had gotten into the droplet and was running crypto mining or something, running the bill up.

## Just an Upsell

After pulling the billing CSV and checking the droplet details, it was nothing like that. Flat daily charge from creation, no spikes. The droplet was just on a bigger tier than I picked — `s5-2vcpu-4gb-30gb` at about $36/month instead of the basic $6 plan.

I swear they do that intentionally. You pick the one you want, the basic six-dollar-a-month option, but somehow they upscale you before you realize it. You're just trying to check out and be done with it, and I think that's what happened.

Took a snapshot, powered off, resized down to 1 vCPU / 1 GB / 30 GB at about $17/month. Could've gone all the way to the $6 tier, but that would've meant a full rebuild from snapshot. The savings wasn't worth the migration risk. Game came back up, database intact.

## The Password Lockout

This was my first time actually back on the droplet since it deployed about three weeks prior. I'd been trying to be good about passwords — saving them, tracking them — but I was still learning about terminal work too. I realized that when you SSH in and type your password, it doesn't show up on screen. I kept getting it wrong. It turned into this whole thing.

Tried the DO web console — "All configured authentication methods failed." No root password was set for console auto-login, so the web console was just locked out entirely.

Eventually I gave up for the night. Came back the next day and actually remembered the password. Changed it with `sudo passwd [admin-user]` and stored it in Bitwarden. Since then I've been very diligent about making sure I have everything tracked correctly.

## Digging Out the Old Laptop

The real recovery path was SSH from the Windows machine — that's the one I originally created the droplet on. The key was still registered. Problem was, I didn't even use that laptop anymore. I barely still had it. Had to find it, charge it up, SSH into the droplet from there. That's when I realized I needed to set up proper keys on the Mint machine too.

Generated a new ed25519 keypair on Mint with a passphrase, installed the public key into `[admin-user]`'s `authorized_keys` on the droplet, and registered both machine keys in the DO dashboard. The lesson: the SSH key and the sudo password are separate things. Losing one doesn't mean you've lost access — but only if you've got another machine that can still get in.

## The Connection Closed Thing

The night before all this, SSH from the Mint machine had just dropped — "Connection closed." I thought fail2ban had banned me, but it showed zero bans. Honestly, I think I just didn't give it enough time — tried something too quick and hit a hiccup. Worked fine the next day. The password reset turned out unnecessary, but harmless.

## Bot Noise

While I was in there diagnosing, I found JSON `SyntaxError` entries in the PM2 error log. Traced them through the nginx access log — bots were POSTing junk to `/login`, `/api`, and `/` with fake browser user agents, all getting 404 and 405 responses. The real game endpoints were returning clean 200s.

I initially thought the bot spam was what ran the bill up, but it was just the droplet tier. The bots were a separate problem — crazy kids or automated scripts hammering the game. Set up better parameters on the moderator bot to auto-mute that stuff, which turned out to be really useful and has continued to grow as a tool since then.

## Other Housekeeping

- Applied pending apt security updates — two rounds, one reboot, game auto-recovered via PM2
- Did a full read-only architecture tour: PM2, htop, `ss -tulpn`, UFW, nginx config, access and error logs

## What's Next

- Confirm/configure unattended-upgrades
- Tune fail2ban (maxretry, bantime, findtime)
- Confirm Certbot auto-renewal timer
- Optional: move app off root, bind to `127.0.0.1:3000`
