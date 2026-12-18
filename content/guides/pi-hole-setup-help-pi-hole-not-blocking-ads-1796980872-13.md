---
title: "Pi-hole Not Blocking Ads: Verify Client DNS Before Changing Blocklists"
description: "Queries resolve but ads return? Follow a controlled check of client DNS, router DHCP, and Pi-hole blocking status to restore ad blocking."
seo_title: "Pi-hole Not Blocking Ads: Confirm Clients Use Pi-hole DNS"
seo_description: "Queries resolve but ads return? Follow a controlled check of client DNS, router DHCP, and Pi-hole blocking status to restore ad blocking."
keywords:
  - "pi-hole not blocking ads"
date: 2026-12-18T11:05:47+08:00
publishDate: 2026-12-18T11:05:47+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You are on a home LAN where the router hands out DNS, and Pi-hole has stopped blocking ads even though pages still load. Before touching blocklists, confirm which DNS server each client actually uses. On a computer, run `nslookup doubleclick.net` (Windows) or `dig doubleclick.net` (macOS/Linux). If the answer comes from your router's LAN IP rather than Pi-hole's IP, the client is bypassing Pi-hole, which explains the **pi-hole not blocking ads** symptom. Check the router's DHCP settings next: the DNS handed to clients must be Pi-hole's LAN IP, and any secondary DNS should also be Pi-hole, not a public resolver. On the Pi-hole admin page, open Query Log and look for the test domain; if it never appears, the query is not reaching Pi-hole. Also confirm blocking is enabled under Settings and that the domain is not on the whitelist.

## Verification test

After correcting the DNS handout, renew the client lease or reconnect Wi-Fi, then repeat the lookup. The answer should now come from Pi-hole's IP, and the domain should appear in Query Log as blocked. Load a page with known ad slots and confirm they no longer resolve.

## Rollback and recovery

If clients lose resolution after the change, restore the previous DHCP DNS value on the router, reconnect one client, and verify normal browsing before retrying. Keep a note of the original setting so you can revert quickly.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the lookup still bypasses Pi-hole after these checks, stop changing settings and [Ask for help](/#consult) with your router model and Query Log result.
