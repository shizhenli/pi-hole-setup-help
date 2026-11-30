---
title: "Pi-hole DNS Resolution Failed: Regain Internet Access After Installation"
description: "Clients lose name resolution after pointing DNS at Pi-hole. Follow these checks to confirm whether Pi-hole is forwarding queries, then restore internet access safely."
seo_title: "Pi-hole DNS Resolution Failed: Regain Internet Access After Installation"
seo_description: "Clients lose name resolution after pointing DNS at Pi-hole. Follow these checks to confirm whether Pi-hole is forwarding queries, then restore internet access safely."
keywords:
  - "pi-hole dns resolution failed"
date: 2026-11-30T11:05:38+08:00
publishDate: 2026-11-30T11:05:38+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Troubleshooting

You installed Pi-hole on your home LAN, pointed your router's DNS at it, and now every client has lost name resolution. Before changing more settings, confirm whether Pi-hole itself can resolve names. On the Pi-hole host, run `dig google.com @127.0.0.1` and read the result. If you get a valid answer, Pi-hole is resolving locally and the problem is likely upstream forwarding or client configuration. If it times out or returns SERVFAIL, Pi-hole cannot reach its upstream DNS servers; check the upstream entries under Settings > DNS and confirm the Pi-hole host has internet access. Next, from a client, run `nslookup google.com` and note the server address. If the server is not your Pi-hole IP, the router is still handing out its own DNS or another resolver. If the server is Pi-hole but the query fails, run `dig google.com @<pi-hole-ip>` from that client to isolate the path. A **pi-hole dns resolution failed** result here usually means the query never reaches Pi-hole or Pi-hole cannot forward it. As a recovery step, temporarily set one client's DNS back to the router or a public resolver so you retain internet access while diagnosing. Do not reboot the router repeatedly; it rarely fixes forwarding and obscures the test result. Once Pi-hole answers locally and clients point to it, verify with `dig google.com @<pi-hole-ip>` from two devices and confirm both return an answer. If the checks still fail,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with your dig output and upstream settings.
