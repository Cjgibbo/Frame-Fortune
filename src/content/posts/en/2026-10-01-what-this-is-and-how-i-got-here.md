---
title: 'What This Is and How I Got Here'
description: 'From railroad engineer to Linux boxes and home servers — how a printing company, an old OptiPlex, and a kid who wanted a game led to all of this.'
pubDate: 2026-10-01
tags: [intro, homelab, linux, self-hosting]
categories: [General]
pinned: true
toc: false
draft: false
---

## The Short Version

I'm Chris. I'm not a software engineer. I didn't go to school for any of this. I worked on the railroad for about eight years as an engineer, then family came along and I started working at a small printing and publishing company in Arkansas. That's where this all started — not with code, but with Excel spreadsheets.

## How It Started

Around 2014 I started offering to build quoting systems for the print shop in Excel. Big calculators — you punch in the quantity, page count, trim size, paper stock, binding type, and it spits out a customer quote. The business never had anything like that. There was just something about building those systems that I really enjoyed. Figuring out where the calculations live, how the variables connect, how to make it so someone who doesn't care about the formula can just use it.

That kept morphing over ten years. I started helping with computer upgrades, working on the NAS, troubleshooting switch problems and commercial printer issues. None of it was in my job description — it was just stuff I was drawn to. I'd hit a wall and think *why is this so difficult*, but I knew deep down it had to be simple. I just didn't know the systems involved yet.

## The Linux Moment

Up until this point, the only computer I had was a Lenovo Edge 15 laptop the company bought me back around 2014 or 2015. Eight gigs of RAM. I kept it clean and up-to-date for years, but it had gotten slow and I was just kind of living with it. That's all I had.

Meanwhile I had this old OptiPlex 7050 Micro sitting around gathering dust — little thing with a 128 GB M.2 in it. I honestly thought it was a shit box.

The real turning point was realizing everything I thought I knew about Linux was wrong. I had it in my head that Linux was only for software engineers and people running big enterprises. Once I realized that was completely false, I downloaded Linux Mint onto that OptiPlex just to try it.

And then I'm like — wait a minute. This is *nice*. This is easy. It's fast. There are some nuances, sure, but all those barriers I imagined were just not there. That was the mustard seed.

That "shit box" became my daily driver. I went from an aging Windows laptop I was nursing along to a machine that runs better than anything I've had. And that was another awakening — all the stuff we're just meant to believe about Windows. Everybody has to have Windows. You have to retire your machine. You have to get something new, get the latest version. I realized that was all part of the same falsehood. You don't have to do any of that.

## Building Things

By that point I'd already been teaching myself web development as I went. No foundation — just figuring it out. I built a supplement calculator, a lotto calculator, a customer call log. All web applications, mostly running static on GitHub. I wouldn't say I wanted to build them just to see if I could — it was more like I knew I could, I just had to figure out the networking and hosting parts.

Eventually I realized I had the full stack of things. My base knowledge had grown to where I knew what I could do. You still learn every day — how to store things differently, how to make things faster — it's a continuous process. But I had enough to be dangerous.

## The Precision 5820

Then I came across a used Precision 5820 workstation and realized the upgrade path on that box is insane. It takes Xeon processors upgradable to 20 cores, and with the second-gen motherboard you can go up to 512 GB of RAM. I found one with 64 gigs already in it, no drives. Put a Samsung 990 Pro in there, loaded it with Proxmox, and that's when things really opened up.

All those web apps I'd been running on GitHub could live on my own VMs. My own database, my own backups, everything under my control. That's when homelab started coming into the picture — home automation, Home Assistant, self-hosting Jellyfin, running Paperless-ngx with a scanner tied to my own storage. Then hardware — ESP32 boards, vibration modules, relay modules.

You just have to love the game. I don't think you really do it to save money. It's more like a hobby that keeps compounding. You set up a system, realize you've got an extra bay for a hard drive or an extra node, and next thing you know you've got IP cameras around the house storing footage on your own local drives. No cloud. Your own stuff on your own hardware.

## Why "Frame & Fortune" (and Why It Doesn't Matter)

If you're wondering about the domain name — frameandfortuneusa.com — it's a leftover. I grabbed it free a while back when I was kicking around ideas for a print product venture. Never built it. Never used it. It just sat there.

When I decided to start this devlog, I could've gone and registered something new. But that felt like exactly the kind of thing that stops people from starting. You don't need the perfect domain. You don't need the perfect name. You need to ship something. So I dusted off what I already had and put it to work.

If anything, it's proof of concept for the whole blog — I've been dabbling long enough to have leftover domains lying around. And the "FF" ended up standing for something better anyway: **Fail Forward**. That's what this whole thing is about. Build, break, fix, keep going. The name can always change later. The work is what matters.

## Why a Devlog

I've always read other people's build logs and technical blogs when I'm figuring something out. Individual people just documenting what they did — homelab setups, web hosting, whatever. It was always helpful, and I realized the base is very broad. Some go deep, some stay surface level. I always thought the things I do would never be helpful to someone else, but I threw that to the wind.

Honestly, the devlog is for me first. I'm not naturally organized, and I thought having a chronological map of everything I'm working on would help. It would've been nice to have started from the very beginning, but I figured — start now. Document it. Put my own little tidbits of what I'm doing out there and just let it be what it is.

Maybe it's not helpful on the technical side — I'm not that great at the technical stuff, I just learn as I go. But maybe it inspires someone to put Linux on an old computer and start dabbling. Or start a home server. Or realize that life isn't as complicated as it seems and you can find something interesting in whatever you want to do.

That's the whole point, really. Hopefully it inspires somebody to be passionate about something.

## What You'll Find Here

This site documents everything I'm actively building:

- **Bananalet** — A game I built for my son that started on localhost and ended up with a hundred kids on a DigitalOcean droplet
- **Precision 5820 Homelab** — Proxmox, VMs, self-hosted services, the whole stack
- **Security Audit Toolkit** — A Python-based scanner I built to audit my own projects
- **ESP32 Projects** — Hardware sensors and monitors for around the house
- And whatever else I get into next

Every entry is a real session — what happened, what broke, what I learned, what's next. No tutorials, no polished how-tos. Just the actual build log.
