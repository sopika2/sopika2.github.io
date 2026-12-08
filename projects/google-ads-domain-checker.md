---
title: Google Ads Domain Checker
category: data
tech: TypeScript, Apify SDK, got-scraping, vitest
born: 2026
status: live
summary: Give it a list of domains and see which ones are running Google Ads right now, one row per domain. Available on the Apify Store.
link: on the Apify Store | https://apify.com/saekoto/google-ads-domain-check
link: source on GitHub | https://github.com/sopika2/google-ads-domain-checker
---
You give it a list of domains and it checks each one in Google's public Ads Transparency Center. For every domain you get one row: whether it's advertising right now, who the advertiser is, Google's estimate of how many ads it has, when an ad was last shown, how long the longest ad has been running, and how many are text, image or video ads.

If you run it on a schedule, it also tells you which ads are new and which ones stopped since the last run, so you can keep an eye on what a competitor is doing.

It only uses plain HTTP requests, no browser and no login, so it's fast and cheap: $3 per 1,000 domains and $1 per 1,000 ad rows, and you don't pay for domains that failed. Written in TypeScript with the Apify SDK, covered by 107 tests and MIT licensed.
