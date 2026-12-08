---
title: NeilaReacts
category: web
tech: Node, ffmpeg, VAAPI, HLS, Service Worker
born: 2025
status: live
summary: A private streaming server written in plain Node with no dependencies, with GPU transcoding on a ten-year-old laptop.
---
NeilaReacts is a private video and manga library that I wrote and run on my home server. It's a single Node HTTP server with no npm dependencies (around 5,700 lines), and it serves an installable web app behind a login. Since it's private, there's no public link.

Videos play over adaptive HLS. If a video is already H.264, it just gets copied into the stream, which costs almost no CPU. For the 480p version it transcodes with ffmpeg on the laptop's Intel GPU using VAAPI, and if the GPU fails on a video, it falls back to software encoding for that one. Only one full transcode runs at a time, so the laptop stays responsive.

Thumbnails and hover previews are made with ffmpeg when the cards scroll into view, through a small job queue. There's also a background worker that can make them in advance and generate subtitles with whisper.cpp. It runs at the lowest CPU priority and pauses whenever someone is watching something. Passwords are hashed with scrypt.

The manga part turned into NeilaReads, a reader that can ask a Suwayomi server to download new chapters.
