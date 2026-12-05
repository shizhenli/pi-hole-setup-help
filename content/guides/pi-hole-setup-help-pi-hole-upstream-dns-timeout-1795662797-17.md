---
title: "Pi-hole Upstream DNS Timeout: Diagnose Before Changing Settings"
description: "Clients lost name resolution after pointing DNS at Pi-hole. Run a controlled upstream DNS timeout check, interpret the results, and restore internet access safely."
seo_title: "Pi-hole Upstream DNS Timeout: Fix Name Resolution After Install"
seo_description: "Clients lost name resolution after pointing DNS at Pi-hole. Run a controlled upstream DNS timeout check, interpret the results, and restore internet access safely."
keywords:
  - "pi-hole upstream dns timeout"
date: 2026-12-05T09:05:56+08:00
publishDate: 2026-12-05T09:05:56+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You pointed your clients at Pi-hole, and now name resolution fails across the LAN, leaving you stuck before you have a controlled diagnosis.

## Confirm the failure is upstream, not local

On the Pi-hole host, run:

`dig @127.0.0.1 example.com`

If this returns an answer, Pi-hole is resolving locally and the problem is client-side or router DHCP. If it hangs or returns status SERVFAIL, continue below.

Next, query the upstream server directly. Find it under Settings > DNS in the Pi-hole admin page, then run:

`dig @<upstream-ip> example.com`

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If this times out, the upstream server is unreachable. If it answers, Pi-hole's forwarding path is misconfigured. A **pi-hole upstream dns timeout** usually means the router-provided DNS address is not reachable from the Pi-hole host, often because the router only answers on its LAN interface or blocks queries from non-DHCP clients.

## Isolate the cause

1. From the Pi-hole host, ping the upstream IP. No reply means routing or firewall trouble.
2. Check that the upstream address matches the router's actual LAN IP, not a WAN or guest-network address.
3. Temporarily set a public resolver such as 1.1.1.1 in Settings > DNS, save, and retest with the dig command above.

## Verification test

After any change, run `dig @127.0.0.1 example.com` again, then test one client with `nslookup example.com`. Both should return answers within a second or two.

## Rollback

If resolution still fails, point clients back to the router's DNS to restore internet access, then revisit the upstream setting. For a guided review, [ask for help](/#consult).
