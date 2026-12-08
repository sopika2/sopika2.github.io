---
title: Niijima Network
category: servers
tech: Docker, Traefik, Cloudflare Tunnel, Node, Matrix Synapse, Outline, Zipline, Uptime Kuma
born: 2026
status: live
summary: A Persona 5 themed hub of 16 self-hosted services on one domain, running in Docker behind Traefik and a Cloudflare Tunnel.
link: niijimasisters.com | https://niijimasisters.com
link: landing page on GitHub | https://github.com/sopika2/Project-Niijima-landing-page
link: Treasury on GitHub | https://github.com/sopika2/project-niijima-treasure
link: design package on GitHub | https://github.com/sopika2/Niijima-Design
---
Niijima Network is a group of sites and services on one domain, all with a Persona 5 theme. Some of the apps I wrote myself: the landing page that lists everything and shows what's online, a home page, an archive, a calendar, and Treasury, a finance tracker where you log in with Discord and the data is stored in Google Drive.

The rest are open-source tools that I set up and connected: Zipline for image hosting (I added a converter for Twitter GIFs), an Outline wiki with Discord login and Cloudflare R2 for file storage, Matrix Synapse with Element for chat, and Uptime Kuma for monitoring.

Everything runs in Docker Compose, 16 containers in total, behind Traefik as a reverse proxy and a Cloudflare Tunnel, so the server doesn't have any open ports. All the sites use the same design package (CSS tokens, fonts and components), so when I change something there, every site gets the update.

In December 2026 I moved the whole thing from a Google Cloud VM to my home server. I pinned every image to an exact version, copied the data over and then switched the tunnel, so there was almost no downtime. I also had to tune Synapse so it fits in the RAM it shares with everything else.
