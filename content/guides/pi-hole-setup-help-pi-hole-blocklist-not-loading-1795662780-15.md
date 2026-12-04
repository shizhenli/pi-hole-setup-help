---
title: "Pi-hole Blocklist Not Loading: Restore Ad Blocking on a Home LAN"
description: "Pi-hole resolves queries but known ad domains are no longer blocked. Check gravity, list status, and DNS routing to restore ad blocking on a home LAN."
seo_title: "Pi-hole Blocklist Not Loading: Restore Ad Blocking on a Home LAN"
seo_description: "Pi-hole resolves queries but known ad domains are no longer blocked. Check gravity, list status, and DNS routing to restore ad blocking on a home LAN."
keywords:
  - "pi-hole blocklist not loading"
date: 2026-12-04T11:05:53+08:00
publishDate: 2026-12-04T11:05:53+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You are on a home LAN with router-provided DNS, and Pi-hole resolves queries but known ad domains are no longer blocked. Let's check why the **pi-hole blocklist not loading** and restore blocking.

## Check gravity and list status

SSH into Pi-hole and run:

`pihole -g`

Read the output. If it reports `Gravity database not updated` or shows zero domains, the blocklist did not load. Then run:

`pihole -q doubleclick.net`

If it returns no match, the domain is not in the active gravity database. A match means the list loaded and the problem is elsewhere.

## Confirm lists are enabled

Open the Pi-hole admin page, go to Group Management > Adlists. Every list you rely on must have a green check. If a list shows disabled or has a red status, enable it and run `pihole -g` again. Also check Tools > Audit for gravity warnings.

## Verify DNS routing

On a client, run `nslookup doubleclick.net`. If the answer comes from your router's IP instead of Pi-hole, the client is bypassing Pi-hole. Set Pi-hole as the only DNS server in the router's DHCP settings, then renew the client lease.

## Verification test

After a successful `pihole -g`, run `pihole -q doubleclick.net` again. You should see it listed as blocked. Then browse to a known ad-heavy page and confirm the query log shows blocked entries.

## Rollback note

If a newly added list caused the failure, disable that list in Adlists, run `pihole -g`, and confirm blocking returns before re-enabling it. If gravity still fails, restore the previous gravity backup from `/etc/pihole/` and rerun the update.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If these checks do not restore blocking, [ask for help](/#consult) with your `pihole -g` output and query log excerpt.
