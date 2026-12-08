---
title: Site Archive
category: data
tech: Python, Playwright, python-docx, openpyxl
born: 2026
status: live
summary: One command saves a whole website before a redesign: the text, screenshots, a sitemap and the broken links.
link: source on GitHub | https://github.com/sopika2/site-archive
---
I made this for the moment right before a website gets rebuilt and nobody has a proper record of what was on it. You point it at a site and get back a Word document with the text of every page in reading order, full-page screenshots as PDFs for desktop and mobile, an Excel sitemap with the title, URL, parent page, depth and word count of every page, a broken-link report that also shows which pages link to each dead URL, and an offline HTML index that ties it all together.

I also offer this as a website audit service for site owners and agencies planning a redesign. Delivery takes one to four days, depending on how big the site is.

It's written in Python with Playwright. The biggest run so far was 194 pages, and it found four broken links.
