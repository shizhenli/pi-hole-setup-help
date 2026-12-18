---
title: "Pi-hole Breaks Internet: Confirm the Upstream DNS Before You Change Anything"
description: "Clients lose name resolution after pointing DNS at Pi-hole. Check Pi-hole's upstream DNS and router-provided DNS, then run a controlled dig test and roll back if needed."
seo_title: "Pi-hole Breaks Internet: Fix Upstream DNS After Installation"
seo_description: "Clients lose name resolution after pointing DNS at Pi-hole. Check Pi-hole's upstream DNS and router-provided DNS, then run a controlled dig test and roll back if needed."
keywords:
  - "pi-hole breaks internet"
date: 2026-12-18T09:06:13+08:00
publishDate: 2026-12-18T09:06:13+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Start with the upstream DNS setting

You installed Pi-hole, pointed a client's DNS at it, and now that client cannot resolve names; before changing firewall rules or reinstalling, check whether Pi-hole has a working upstream DNS server. In the Pi-hole admin interface, open Settings and look at the upstream DNS servers. If the list is empty, or contains only an address your router does not actually serve, Pi-hole has nowhere to forward queries. Set it to a known public resolver, such as 1.1.1.1 or 8.8.8.8, and save. Then confirm the router is still handing out its own DNS address to other clients, so only the test client points at Pi-hole.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Run one controlled query

From the affected client, run `nslookup example.com` (or `dig example.com`). If it returns an address, name resolution is restored. If it times out, run the same query directly against Pi-hole's LAN IP. A timeout there means Pi-hole itself is not answering; an answer there but not through the client means the client still has a stale DNS setting. This is the common way **pi-hole breaks internet** access for a single machine while the rest of the LAN stays online.

## Verify and recover

After saving the upstream setting, restart Pi-hole's DNS service and repeat the query. A successful answer confirms the fix. If queries still fail, point the client's DNS back to the router address to restore its internet access immediately, then compare the router's DNS handout with Pi-hole's upstream list. For a guided review of your exact settings, [Ask for help](/#consult).
