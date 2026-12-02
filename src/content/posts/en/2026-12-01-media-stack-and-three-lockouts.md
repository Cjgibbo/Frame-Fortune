---
title: 'Media Stack and Three Lockouts'
description: 'Deployed the full media stack — Jellyfin, Sonarr, Radarr, Seerr, gluetun VPN — and fought through permissions, auth lockouts, and Docker networking to get it all talking.'
pubDate: 2026-12-01
tags: [homelab, docker, jellyfin, radarr, sonarr, seerr, gluetun]
categories: ['Homelab']
pinned: false
toc: false
draft: false
---

The media stack went in today. Jellyfin, Sonarr, Radarr, Prowlarr, Lidarr, Bazarr, qBittorrent behind gluetun for VPN isolation, and Seerr as the request frontend. All running on VM 101 as a single Docker Compose deployment.

Getting it deployed was the easy part. Getting it all talking to each other was three separate problems.

## Jellyseerr is dead, long live Seerr

If you're following any homelab media stack guide written before February 2026, it'll tell you to use Jellyseerr. Jellyseerr was deprecated in Feb 2026 — the official successor is Seerr (`ghcr.io/seerr-team/seerr:latest`). Same feature set, new image name.

## Problem one: Seerr permissions

Seerr runs as the `node` user (UID 1000) inside its container, but Docker created the config directory with root ownership on first run. The container threw `EACCES` on `/app/config/logs/` and wouldn't start.

Fix: `chown -R 1000:1000` on the Seerr config directory, restart the container. Standard Docker UID mismatch — if you've run containers before, you've seen this one.

## Problem two: Radarr auth lockout

I think this happened when I shut down the media stack to swap over to Seerr — something lost its connection in the background, and when Radarr came back up it wouldn't let me in.

The usual fix is to edit `config.xml` and set `AuthenticationMethod` to `None` — but that alone didn't work. There's a second gate: `AuthenticationRequired` is a separate XML key that silently blocks access even when the auth method is disabled. Had to change both.

It still didn't let me in at first. Turned out the browser was trying to reload the old URL with the authentication settings in the query string. Once I trimmed the URL back to just the Radarr address and refreshed, it let me right in without auth. Reset my password from there.

Worth remembering for anyone running the *arr stack: always check for secondary auth gates in the config files, and test in a clean browser session when troubleshooting auth. After getting back in, I re-enabled auth through the UI — this time with `AuthenticationRequired` set to `Enabled` with Forms auth, which avoids needing to fill in Allowed Hosts.

## Problem three: Seerr can't reach the *arr containers

This was the most interesting one, and it's a Docker networking concept worth understanding.

Radarr and Sonarr share gluetun's network namespace — that's how VPN isolation works. They don't have their own network interface; they ride on gluetun's. Seerr sits on the default Docker Compose network. So when Seerr tries to reach Radarr at the host IP or the Docker gateway IP, it fails — those ports aren't published to the host because they're inside gluetun's namespace.

Only took a couple tries to figure out. I'd already been using `gluetun` as the hostname for everything else in the stack — no idea why this one was different. Switched it to `gluetun` in Seerr's server config and it connected on the first try.

If you're running any VPN-isolated container setup and another container on the default network needs to talk to it, this is the pattern: address the network-owning container by name, not the host.

## Why this matters

About four hours from start to finish — terminal work, browser config, and research. From everything I looked at, this is the most hands-off media setup you can build. Zero file management. Each of the *arr services handles grabbing, fetching, and organizing automatically. Seerr is the front door — family members can request titles, and over time things just appear in Jellyfin. That's the goal anyway. The closest thing to a self-hosted Netflix.

Nothing has actually processed and landed in Jellyfin yet, so this is all still theoretical. I might need to come back and update this post in a few months once I know if everything is actually working end to end. Also need to figure out if the stack is kid-friendly out of the box or if that needs configuration — another thing to check at the three or six month mark.

## Where it stands

Seerr is connected to Jellyfin, Radarr, and Sonarr. Eight media services flipped from planned to running. Bazarr still needs subtitle providers configured and auth set up. Pi-hole is next whenever — still not blocking anything.
