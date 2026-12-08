---
title: Home Server
category: servers
tech: Linux Mint, systemd, Docker, Cloudflare Tunnel, rclone, Bash, Plex
born: 2025
status: live
summary: An old ThinkPad running Linux Mint that hosts my sites, my media and the whole Niijima stack, and mostly updates itself.
---
It's a ThinkPad L440 with 8 GB of RAM that's always on and runs Linux Mint. It hosts the 16 containers of Niijima Network, my own Node sites as systemd services, Plex and Suwayomi. The sites go online through Cloudflare Tunnels, so I didn't have to open any ports on my router.

I set it up so I don't have to babysit it. Plex updates itself every week from the official repository with a systemd timer. For Suwayomi I wrote my own update script: it backs up the database, installs the new version, and if something goes wrong it rolls back to the old one. All services start again on their own after a reboot, the logs have a size limit so they can't fill up the disk, and Google Drive is mounted with rclone for the apps that store their files there.

I can build the same kind of setup for a small business or a creator: your own services on cheap hardware, safely reachable from the internet, without paying for a cloud server every month.
