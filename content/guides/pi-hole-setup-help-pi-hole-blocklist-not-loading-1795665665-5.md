---
title: "Pi-hole Blocklist Not Loading: Restore Ad Blocking When Queries Resolve"
description: "Queries resolve but ads return? Diagnose a Pi-hole blocklist not loading on your home LAN, verify blocking, and recover safely with a backup."
seo_title: "Pi-hole Blocklist Not Loading: Fix Ad Blocking on Home LAN"
seo_description: "Queries resolve but ads return? Diagnose a Pi-hole blocklist not loading on your home LAN, verify blocking, and recover safely with a backup."
keywords:
  - "pi-hole blocklist not loading"
date: 2026-12-12T09:07:52+08:00
publishDate: 2026-12-12T09:07:52+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You're on a home LAN with router-provided DNS, queries still resolve, but known ad domains are no longer blocked, and you're stuck at the pi-hole stops blocking ads step before finishing a controlled diagnosis. Let's fix that specific failure.

## Confirm the blocklist state

Open the Pi-hole admin console and go to Lists. Check whether your adlists show as enabled and whether the domain count is zero or unexpectedly low. If the count is zero, the **pi-hole blocklist not loading** is the likely cause. Next, run `pihole -g` from the terminal and read the output. If it reports a download error, DNS failure, or an empty list, the blocklist did not load. If it completes and the domain count rises, the list is loading and the issue is elsewhere.

## Check DNS and list source

From the Pi-hole host, run `dig +short raw.githubusercontent.com` (or the hostname of your list source). No answer means Pi-hole cannot resolve the list host, often because the router's DNS is being used instead of Pi-hole. Confirm the router hands out the Pi-hole IP as DNS. If the source URL is wrong or returns a 404, correct the list URL in Lists and run `pihole -g` again.

## Verification test

After a successful gravity run, query a known ad domain from a client: `nslookup doubleclick.net` should return 0.0.0.0 or the Pi-hole IP. Then load a page that normally shows ads and confirm they are blocked. If the domain still resolves normally, the client is bypassing Pi-hole.

## Rollback and recovery

Before changing lists, export or back up `/etc/pihole/gravity.db`. If a new list breaks blocking or resolution, disable that list, restore the backup, and run `pihole -g` to return to the last known good state.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If these checks don't restore blocking, [ask for help](/#consult) with your `pihole -g` output and router DNS settings.
