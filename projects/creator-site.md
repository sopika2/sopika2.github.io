---
title: Creator Site
category: web
tech: Next.js, React, TypeScript, Tailwind CSS, MariaDB, Web Push
born: 2026
status: live
summary: A full-stack Next.js site with an admin panel, visitor analytics and push notifications, hosted on my home server.
---
A personal site for a creator, built with Next.js (App Router), React, TypeScript and Tailwind CSS, with a MariaDB database. The app creates its own database and tables the first time it starts, so to deploy it you only need a database it can connect to.

There's a password-protected admin panel where the owner can manage profiles and uploads, change site settings without touching the code, and look at visitor analytics. Visitors can log in with X, and the site can send push notifications and be installed like an app.

It runs as a systemd service on my home server behind a Cloudflare Tunnel. I'm not linking it here.
