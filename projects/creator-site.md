---
title: Creator Site
category: web
tech: Next.js, React, TypeScript, Tailwind CSS, MariaDB, Web Push
born: 2026
status: live
summary: A full-stack Next.js site with an admin area, visitor analytics and push notifications, self-hosted on my home server.
---
A personal site for a creator, built with the Next.js App Router, React, TypeScript and Tailwind CSS on a MariaDB database. The app creates its own database and tables on first start, so deploying it needs a reachable database and nothing else.

A password-protected admin area lets the owner manage profiles and uploads, change site settings without touching code, and read visitor analytics. Visitors can sign in with X, and the site sends web push notifications and installs like an app.

It runs as a systemd service on my home server behind a Cloudflare Tunnel. It is not linked here.
