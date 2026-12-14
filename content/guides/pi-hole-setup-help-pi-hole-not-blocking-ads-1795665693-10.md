---
title: "Pi-hole Not Blocking Ads: Check DNS Handout Before You Change Anything"
description: "Pi-hole resolves queries but stops blocking ads? Check which DNS server your router hands out, run a controlled client test, and restore blocking without changing lists."
seo_title: "Pi-hole Not Blocking Ads: Fix Router DNS Handout"
seo_description: "Pi-hole resolves queries but stops blocking ads? Check which DNS server your router hands out, run a controlled client test, and restore blocking without changing lists."
keywords:
  - "pi-hole not blocking ads"
date: 2026-12-14T09:06:16+08:00
publishDate: 2026-12-14T09:06:16+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

**pi-hole not blocking ads**. You are on a home LAN with router-provided DNS, and queries still resolve, but known ad domains are no longer blocked, so you are stuck at the pi-hole stops blocking ads step before a controlled diagnosis.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the DNS server your router hands out

On a client that should be filtered, open a terminal or command prompt and run `nslookup doubleclick.net`. Read the Server line. If it shows your router's LAN address, the router is still advertising itself as DNS, so clients may query the router, not Pi-hole. If it shows Pi-hole's LAN address, the client is pointed correctly and the problem is downstream.

## Run one controlled client test

Set a single test device's DNS manually to Pi-hole's LAN address, then flush its DNS cache and retry `nslookup doubleclick.net`. If Pi-hole answers with 0.0.0.0 or a blocked response, Pi-hole is filtering and the router handout is the fault. If the domain still resolves normally, check Pi-hole's Query Log for that client's IP; no entry means the query never reached Pi-hole, while an entry marked OK means the domain is not on a blocklist.

## Restore the expected outcome

On the router, disable any secondary or fallback DNS and set the DHCP-advertised DNS to Pi-hole only, then renew the client lease. Do not add a public resolver as a backup, because clients will use it and bypass filtering. If you changed blocklists or whitelist entries during testing, revert those edits before retesting.

## Verify

Renew the lease again and confirm `nslookup doubleclick.net` returns a blocked answer on two clients. If it still resolves, [ask for help](/#consult) with the Query Log output and router DNS page.
