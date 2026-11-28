---
title: "Pi-hole Breaks Internet After Install: Quick Restore Steps"
description: "Clients lose name resolution after pointing DNS to Pi-hole. Follow these checks to diagnose and restore internet access quickly."
seo_title: "Pi-hole Breaks Internet After Install: Restore DNS Fast"
seo_description: "Clients lose name resolution after pointing DNS to Pi-hole. Follow these checks to diagnose and restore internet access quickly."
keywords:
  - "pi-hole breaks internet after install"
date: 2026-11-28T21:49:44+08:00
publishDate: 2026-11-28T21:49:44+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole, pointed your clients' DNS to it, and now name resolution fails across your home LAN.

## Check Pi-hole's Upstream DNS

First, confirm Pi-hole can reach the internet. SSH into your Pi-hole or open a terminal and run:

```
ping -c 3 1.1.1.1
```

If this fails, your Pi-hole has no upstream connectivity. Check its network cable, Wi-Fi, and router gateway. If it succeeds, test DNS resolution directly:

```
dig @127.0.0.1 google.com
```

A timeout or SERVFAIL means Pi-hole's upstream DNS servers are unreachable or misconfigured. In the Pi-hole admin interface, go to Settings > DNS and verify at least one upstream resolver is selected and reachable.

## Verify Client DNS Settings

On a client that lost internet, check its DNS server. It should list only the Pi-hole IP. If the router still hands out its own DNS via DHCP, clients may bypass Pi-hole or receive conflicting answers. Temporarily set a static DNS on one client to the Pi-hole IP and test:

```
nslookup google.com
```

If this resolves, the issue is DHCP handout, not Pi-hole itself.

## Confirm Pi-hole Is Listening

Run `pihole status` on the Pi-hole host. You want to see DNS service enabled and listening on port 53. If it reports blocked or stopped, restart with `pihole restartdns`.

## Recovery Note

If you cannot restore resolution quickly, revert the client or router DNS to its previous setting to bring the household back online, then troubleshoot Pi-hole separately. This is common when **pi-hole breaks internet after install** due to an unreachable upstream or a DHCP conflict.

## Verification Test

From a client using Pi-hole DNS, run `nslookup example.com` and confirm it returns an IP address. Then load a website. If both work, resolution is restored.

Still stuck after these checks?

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult).
