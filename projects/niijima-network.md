---
title: Niijima Network
category: servers
tech: Docker, Traefik, Cloudflare Tunnel, Node, Matrix Synapse, Outline, Zipline, Uptime Kuma
born: 2026
status: live
summary: A Persona 5–themed hub of sixteen self-hosted services on one domain, all in Docker behind Traefik and a Cloudflare Tunnel.
link: niijimasisters.com | https://niijimasisters.com
link: landing page on GitHub | https://github.com/sopika2/Project-Niijima-landing-page
link: Treasury on GitHub | https://github.com/sopika2/project-niijima-treasure
link: design package on GitHub | https://github.com/sopika2/Niijima-Design
---
A Persona 5–themed set of sites and services on one domain. The apps I wrote myself: a landing page that lists everything and shows what is up, a home page, an archive, a calendar, and Treasury, a finance tracker with Discord login that keeps its data in Google Drive.

Next to them run open-source tools I configured and connected: Zipline for image hosting, with a converter I added that turns Twitter GIFs into real files; an Outline wiki with Discord sign-in and file storage on Cloudflare R2; Matrix Synapse with Element for chat; and Uptime Kuma for monitoring.

Sixteen containers in Docker Compose, behind Traefik as the reverse proxy and a Cloudflare Tunnel, so the server has no open ports. Every site shares one design package of CSS tokens, fonts and components; one change there restyles all of them.

In December 2026 I moved the whole stack from a Google Cloud VM to my own home server, with every image pinned by digest, and switched traffic over by moving the tunnel, with near-zero downtime. Synapse is tuned to fit in the memory it shares with everything else.
