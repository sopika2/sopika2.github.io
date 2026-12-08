---
title: NeilaReacts
category: web
tech: Node, ffmpeg, VAAPI, HLS, Service Worker
born: 2025
status: live
summary: A private streaming server in one dependency-free Node file, with GPU transcoding on a ten-year-old laptop.
---
A private video and manga library I wrote and run on my home server: one Node HTTP server with no npm dependencies, about 5,700 lines, serving an installable web app behind a login. It is private, so there is no public link.

Video plays through adaptive HLS. When the source is already H.264 it is stream-copied at almost no CPU cost, and a 480p rendition is transcoded with ffmpeg on the laptop's Intel GPU through VAAPI, falling back to software encoding for that one job if the GPU path fails. Only one full transcode runs at a time, so a low-power machine stays responsive.

Thumbnails and hover previews are made with ffmpeg as cards scroll into view, through a small job queue. A background worker can generate them ahead of time, and subtitles with whisper.cpp, at the lowest CPU priority, and it pauses whenever someone is watching. Passwords are hashed with scrypt.

The manga side became NeilaReads, a reader that can ask a Suwayomi server to fetch new chapters.
