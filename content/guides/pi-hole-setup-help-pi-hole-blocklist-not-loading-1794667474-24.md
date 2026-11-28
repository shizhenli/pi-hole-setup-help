---
title: "Pi-hole Blocklist Not Loading: Restore Ad Blocking After a Gravity Failure"
description: "Queries resolve but ads return because the Pi-hole blocklist is not loading. Check gravity, disk space, and list URLs, then verify blocking and recover safely."
seo_title: "Pi-hole Blocklist Not Loading: Fix Gravity and Restore Ad Blocking"
seo_description: "Queries resolve but ads return because the Pi-hole blocklist is not loading. Check gravity, disk space, and list URLs, then verify blocking and recover safely."
keywords:
  - "pi-hole blocklist not loading"
date: 2026-11-28T22:17:30+08:00
publishDate: 2026-11-28T22:17:30+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You are on a home LAN with router-provided DNS, queries still resolve, but known ad domains are no longer blocked, and you stopped before completing a controlled diagnosis.

## Confirm the blocklist state

Open a terminal on the Pi-hole host and run `pihole -g`. Read the final summary. If it reports zero domains on the adlists or a database error, the **pi-hole blocklist not loading** condition is confirmed. Also run `df -h` and check that the root filesystem is not at 100 percent; gravity needs free space to rebuild. Then run `pihole -q doubleclick.net` and note whether the domain appears in any list. No result means the list data is absent, not that DNS is broken.

## Check list sources and permissions

In the Pi-hole admin interface, open the adlists page and confirm each list is enabled and its URL returns content in a browser. A list that times out or returns an HTML error page will not load. On the host, run `ls -l /etc/pihole/gravity.db` and confirm the file is owned by the pihole user and readable. If you recently changed permissions or restored a backup, correct ownership with `chown pihole:pihole /etc/pihole/gravity.db` before rerunning gravity.

## Verification test

After a successful `pihole -g`, run `pihole -q doubleclick.net` again and confirm the domain is listed. From a client, query a known ad domain with `nslookup doubleclick.net` and confirm it returns the Pi-hole address rather than a public IP. Then load a page that previously showed ads and confirm they are blocked.

## Rollback note

If gravity fails after a list change, disable the newly added list, rerun `pihole -g`, and confirm blocking returns before re-enabling it. If the database is corrupted, restore the most recent backup from `/etc/pihole/` rather than deleting files blindly. If these checks do not restore blocking,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult).
