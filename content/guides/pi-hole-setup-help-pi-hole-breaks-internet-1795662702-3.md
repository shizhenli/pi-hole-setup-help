---
title: "Pi-hole Breaks Internet: Diagnose Before You Change DNS Again"
description: "Clients lose name resolution after pointing DNS to Pi-hole. Follow these checks to confirm whether Pi-hole is the cause, restore internet, and recover safely."
seo_title: "Pi-hole Breaks Internet: Diagnose DNS Before Changing Settings"
seo_description: "Clients lose name resolution after pointing DNS to Pi-hole. Follow these checks to confirm whether Pi-hole is the cause, restore internet, and recover safely."
keywords:
  - "pi-hole breaks internet"
date: 2026-11-29T11:05:06+08:00
lastmod: 2026-11-29T21:35:54+08:00
publishDate: 2026-11-29T11:05:06+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole, pointed your router's DNS at it, and now every device on your LAN has lost name resolution.

## Confirm the failure is DNS, not routing

On a client, open a terminal and run `ping 1.1.1.1`. If replies come back, the internet path is fine and DNS is the broken layer. If that fails, stop here and check the router or WAN link instead.

Next run `nslookup example.com` and read the exact result. A timeout means the client received no answer. `Non-existent domain` (NXDOMAIN) is an answer from a DNS server, possibly Pi-hole blocking or forwarding a negative response; it is not the same as no response. A response showing a different server means the client is still using another DNS server. Record the server address and result before changing anything.

## Separate the host resolver from Pi-hole's upstream

From a machine on the LAN, run `nslookup example.com <pi-hole-ip>`. If this works, Pi-hole can answer a direct query, but that does not by itself prove the router's DHCP handout is the fault; the router may still forward or rewrite DNS, or the client may have a cached/stale resolver. Check the client's actual DNS server, the router's DHCP DNS setting, and Pi-hole's query log for that client.

Inspect the Pi-hole host's own resolver separately from Pi-hole's upstream setting. `/etc/resolv.conf` or systemd-resolved controls how the host resolves names; a host pointing to Pi-hole is not automatically a loop, and changing it does not change Pi-hole's upstream configuration. In the Pi-hole admin UI, check Settings > DNS for the upstream servers Pi-hole forwards to. A loop exists only when Pi-hole forwards to a resolver that sends the query back to Pi-hole (for example, the router forwarding to Pi-hole while Pi-hole forwards to that router). Verify the actual path in the query log: look for the client query, the forwarded query, and the upstream response. If the log shows no forwarded entry, investigate the upstream setting; if it shows a forwarded query but no response, investigate the upstream resolver or network path.

Also verify the router's DHCP DNS setting is the Pi-hole IP only, not a secondary public resolver that clients can fall back to. If the router forwards DNS rather than handing Pi-hole directly to clients, confirm that forwarding path and its source address in the Pi-hole query log.

## Verification test

Renew a client's DHCP lease, then run `nslookup example.com` again. A correct answer from the Pi-hole IP confirms resolution is restored.

## Rollback

If checks do not isolate the fault, set the router's DHCP DNS back to its previous value and renew leases. Internet returns immediately while you investigate. When a **pi-hole breaks internet** situation is not resolved by these checks, include the client's `nslookup` output, the DNS server it used, the router DHCP/forwarding mode, and the matching Pi-hole query-log entry in your request.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with your `nslookup` output and router DNS settings.
