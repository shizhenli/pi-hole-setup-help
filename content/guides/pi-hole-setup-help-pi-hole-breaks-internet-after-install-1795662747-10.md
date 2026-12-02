---
title: "Pi-hole Breaks Internet After Install: Fix DNS Resolution"
description: "Clients lose internet after pointing DNS to Pi-hole? Follow these checks to restore name resolution and get back online."
seo_title: "Pi-hole Breaks Internet After Install: Fix DNS Resolution"
seo_description: "Clients lose internet after pointing DNS to Pi-hole? Follow these checks to restore name resolution and get back online."
keywords:
  - "pi-hole breaks internet after install"
date: 2026-12-02T11:05:37+08:00
publishDate: 2026-12-02T11:05:37+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole and pointed your clients' DNS to it, but now they can't resolve names and the internet appears broken. This is a common stopping point, and the fix is usually a simple DNS check.

## Check Pi-hole's Upstream DNS

First, confirm Pi-hole itself can resolve names. SSH into your Pi-hole or use the web console and run:

```
dig google.com @127.0.0.1
```

If this times out or returns SERVFAIL, Pi-hole has no working upstream. Go to Settings > DNS in the Pi-hole admin and select a public upstream (for example, 1.1.1.1 or 8.8.8.8). Save and retest. If it resolves, your router's DNS was not reachable from Pi-hole; using a public resolver fixes it.

## Check Client DNS Handout

If Pi-hole resolves but clients don't, verify what DNS your clients actually received. On a client, run `nslookup google.com` (Windows) or `dig google.com` (macOS/Linux). If the server shown is not your Pi-hole IP, your router is still handing out its own DNS via DHCP. Either set the router's DHCP DNS to the Pi-hole IP, or disable router DHCP and let Pi-hole handle it. This is often why **pi-hole breaks internet after install** appears to happen.

## Verification Test

From a client, run `nslookup pi-hole.net` and confirm it returns an IP using your Pi-hole as the server. Then open a website. If both work, resolution is restored.

## Rollback Note

If you need immediate internet, set the client's DNS back to automatic (router-provided) or point it to 1.1.1.1 until you finish the checks. For guided help,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult).
