---
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: '{{ .Date }}'
# Stays off the live site until this is false (Cloudflare builds without drafts).
draft: true
categories:
  - music-production
tags: []
# summary: One or two sentences for the post list and link previews.
# cover:
#   image: cover.jpg   # a file next to index.md
#   alt: What the image shows
---

Write here. Put images next to this file and use them with ![alt text](image.jpg).
