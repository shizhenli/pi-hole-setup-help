---
title: "Pi-hole DNS Resolution Failed: What to Check Before You Panic"
description: "Clients lose name resolution after pointing DNS at Pi-hole. Follow these checks to isolate the failure and restore internet without guesswork."
seo_title: "Pi-hole DNS Resolution Failed: What to Check Before You Panic"
seo_description: "Clients lose name resolution after pointing DNS at Pi-hole. Follow these checks to isolate the failure and restore internet without guesswork."
keywords:
  - "pi-hole dns resolution failed"
date: 2026-12-06T11:05:45+08:00
publishDate: 2026-12-06T11:05:45+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole, pointed your router's DNS at it, and now every device on your home LAN has lost name resolution.

## Confirm the Failure Scope

First, verify the symptom from a client. Run `nslookup example.com` (or `dig example.com` on Linux/macOS). If it times out or returns "server can't find," DNS is failing. Next, test the Pi-hole host itself: `nslookup example.com 127.0.0.1`. If that works locally but not from clients, the problem is between clients and Pi-hole, not upstream. If it fails locally too, Pi-hole's upstream DNS is misconfigured or unreachable.

## Check the Three Common Causes

1. Upstream DNS on Pi-hole: In Settings > DNS, confirm at least one upstream resolver is selected and reachable. A common mistake is leaving no upstream checked after installation.
2. Router DHCP DNS handout: Your router may still advertise itself as DNS. Clients then query the router, which forwards to Pi-hole but may fail if the router's own DNS is broken. Set the router's DHCP DNS to Pi-hole's IP only.
3. Firewall or port blocking: Ensure TCP/UDP port 53 is open on the Pi-hole host and not blocked by a local firewall.

## Verification Test

From a client, run `nslookup example.com <Pi-hole-IP>`. A valid IP response means resolution works when forced. Then run plain `nslookup example.com` to confirm the client is actually using Pi-hole. If the forced query succeeds but the plain one fails, DHCP is still handing out the wrong DNS server.

## Rollback if Needed

If you cannot restore resolution quickly, point your router's DHCP DNS back to its previous setting (often the router itself or your ISP). This restores internet while you diagnose. A **pi-hole dns resolution failed** state is recoverable; do not leave the LAN without DNS while troubleshooting.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If these checks do not isolate the cause, [ask for help](/#consult) with your `nslookup` output and Pi-hole DNS settings.
