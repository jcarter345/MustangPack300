---
title: "Summer Events"
description: "Summer events with Cub Scout Pack 300 in Yukon, OK."
# Every page in this folder, and the /summer/ index itself, is UNLISTED: it works by link
# or QR code, but is left out of the News page, RSS feed, sitemap, and search engines.
# The index lists the event pages automatically. See HANDOFF.md.
outputs: ["html"]
build:
  render: always
  list: never
params:
  unlisted: true
cascade:
  build:
    list: local   # listed on /summer/ only
    render: always
  params:
    unlisted: true
---
