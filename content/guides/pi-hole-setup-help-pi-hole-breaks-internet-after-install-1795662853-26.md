---
title: "Pi-hole Breaks Internet After Install: Check Upstream DNS First"
description: "Clients lose name resolution after pointing DNS at Pi-hole. Check upstream DNS and connectivity to restore internet after a Pi-hole install."
seo_title: "Pi-hole Breaks Internet After Install: Fix Upstream DNS"
seo_description: "Clients lose name resolution after pointing DNS at Pi-hole. Check upstream DNS and connectivity to restore internet after a Pi-hole install."
keywords:
  - "pi-hole breaks internet after install"
date: 2026-12-10T09:03:44+08:00
publishDate: 2026-12-10T09:03:44+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole, pointed your clients at it, and now every device on the LAN fails to resolve names.

## Confirm the symptom

On a client, run `nslookup example.com 192.168.1.10` (use your Pi-hole IP). If it times out or returns SERVFAIL, the client is reaching Pi-hole but Pi-hole cannot answer. That points to upstream DNS, not the client.

## Check Pi-hole's upstream path

SSH into the Pi-hole host and run `dig example.com @127.0.0.1`. If that fails too, Pi-hole itself has no working upstream. Next run `dig example.com @1.1.1.1`. If this succeeds, the Pi-hole host has internet but its configured upstream is wrong or unreachable. In the Pi-hole admin UI, open Settings > DNS and confirm at least one upstream resolver is enabled and reachable from the host. If your router was the only upstream and it refuses queries from the Pi-hole IP, switch to a public resolver temporarily.

## Check the host's own resolution

Run `cat /etc/resolv.conf` on the Pi-hole host. If it points to 127.0.0.1 and Pi-hole is down, the host cannot resolve anything, including upstream names. Set a temporary external resolver on the host, restart Pi-hole with `pihole restartdns`, then retest.

## Verification test

From a client, run `nslookup example.com 192.168.1.10` again. A valid A record means resolution is restored. Then load a normal website to confirm browsing works.

## Rollback note

If clients still fail, set the client DNS back to the router or a public resolver to restore internet immediately, then diagnose Pi-hole separately. This is the safe recovery step when **pi-hole breaks internet after install** and you need working access now.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the upstream checks pass but clients still fail, [ask for help](/#consult) with your `dig` output and Pi-hole DNS settings.
