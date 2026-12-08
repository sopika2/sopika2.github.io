---
title: Home Server
category: servers
tech: Linux Mint, systemd, Docker, Cloudflare Tunnel, rclone, Bash, Plex
born: 2025
status: live
summary: A ten-year-old ThinkPad running Linux Mint that serves my sites, my media and the whole Niijima stack, and updates itself.
---
A ThinkPad L440 with 8 GB of RAM, always on, running Linux Mint. It hosts the sixteen containers of the Niijima Network, my own Node sites as systemd services, Plex and Suwayomi. Several Cloudflare Tunnels put the sites on the internet without opening a single port on the router.

It is built to look after itself. Plex updates every week from the official repository on a systemd timer. For Suwayomi I wrote an updater that backs up the database, installs the new release and rolls back to the previous version if the update fails. Services come back on their own after a reboot, logs are capped so they cannot fill the disk, and Google Drive is mounted with rclone for the apps that keep their files there.

This is the kind of setup I can build for a small business or a creator: your own services on cheap hardware, safely reachable from the internet, without paying for a cloud server every month.
