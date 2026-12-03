---
title: "Pi-hole Blocklist Not Loading: Fix a Whitelist Entry That Won't Unblock a Domain"
description: "A whitelist entry isn't unblocking a domain on your Pi-hole home LAN. Follow these checks to confirm the blocklist state and restore expected allow behavior."
seo_title: "Pi-hole Blocklist Not Loading: Fix a Whitelist Entry That Won't Unblock a Domain"
seo_description: "A whitelist entry isn't unblocking a domain on your Pi-hole home LAN. Follow these checks to confirm the blocklist state and restore expected allow behavior."
keywords:
  - "pi-hole blocklist not loading"
date: 2026-11-29T09:05:03+08:00
publishDate: 2026-11-29T09:05:03+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a domain to the allow list, but Pi-hole still blocks it, and you want to fix this before changing anything else.

## Check the blocklist state first

Open the Pi-hole admin console and go to Tools > Gravity. Look at the status line for the blocklist database. If it shows an error, a stale timestamp, or zero domains, the **pi-hole blocklist not loading** condition is the real cause. A whitelist entry cannot override a blocklist that failed to load correctly, so fix the list before touching the allow entry.

## Confirm the allow entry is active

Go to Domains and find your entry under the allow list. Confirm the domain is spelled exactly as the blocked request, including subdomain. Check that the entry is enabled and saved. If it appears under the deny list instead, remove it there and re-add it as an allow entry.

## Run a controlled verification test

From a client on your LAN, run `nslookup example.com` against the Pi-hole IP. A reply of 0.0.0.0 or the Pi-hole address means the domain is still blocked. Then run `pihole -q example.com` on the Pi-hole host. If the query lists the domain under a blocklist, the allow entry is not being applied. If it lists nothing, the block is coming from upstream DNS or the router.

## Rollback and recovery

If you changed multiple entries, restore the previous allow list from a backup or re-add only the one domain. Then run `pihole restartdns` and repeat the verification test. If the domain still resolves as blocked after a clean restart, stop editing and

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with the output of your checks.
