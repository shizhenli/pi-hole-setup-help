---
title: "Pi-hole Not Blocking Ads: Verify Clients Use Pi-hole DNS"
description: "Queries resolve but ads load? Learn to check whether clients still use Pi-hole DNS, interpret test results, and restore blocking without guesswork."
seo_title: "Pi-hole Not Blocking Ads: Fix Client DNS Bypass"
seo_description: "Queries resolve but ads load? Learn to check whether clients still use Pi-hole DNS, interpret test results, and restore blocking without guesswork."
keywords:
  - "pi-hole not blocking ads"
date: 2026-12-06T09:06:07+08:00
publishDate: 2026-12-06T09:06:07+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You are on a home LAN with router-provided DNS, and Pi-hole has stopped blocking ads even though queries still resolve.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Confirm the client's DNS server
On a computer that shows ads, run `nslookup example.com` or `dig example.com` and read the Server line. If it shows your router's LAN IP instead of Pi-hole's IP, the client is bypassing Pi-hole. That is why you see **pi-hole not blocking ads** while browsing still works.

## Check the router's DNS handout
Open the router's DHCP settings and look for DNS server entries. If they list the router itself or a public resolver, clients receive the wrong DNS. Change the LAN DHCP DNS to Pi-hole's IP only, then renew the client lease with `ipconfig /release` and `ipconfig /renew` on Windows, or reconnect Wi-Fi on other devices.

## Interpret the result
After renewal, run the same lookup. The Server line must show Pi-hole's IP. If it still shows the router, the router is overriding the handout; disable its DNS proxy or set Pi-hole as the upstream DNS there. If it shows Pi-hole but ads remain, check Pi-hole's query log for that domain and confirm it appears as blocked, not forwarded.

## Verification test
From the client, query a known ad domain such as `doubleclick.net`. A blocked reply returns 0.0.0.0 or a Pi-hole block page address. Then load a page that previously showed ads and confirm the query log records blocked entries for that client.

## Rollback note
If you changed router DNS and internet access fails, restore the previous DNS entries, renew the lease, and confirm resolution before retrying. Keep a note of the original values.

If the client still bypasses Pi-hole after these checks, [ask for help](/#consult).
