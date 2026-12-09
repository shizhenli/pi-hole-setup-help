---
title: "Router DNS Settings Override Pi-hole: Stop the DHCP Handout"
description: "Fix the router handing out its own DNS instead of Pi-hole. Step-by-step checks for DHCP DNS settings, verification, and rollback."
seo_title: "Router DNS Settings Override Pi-hole: Stop the DHCP Handout"
seo_description: "Fix the router handing out its own DNS instead of Pi-hole. Step-by-step checks for DHCP DNS settings, verification, and rollback."
keywords:
  - "pi-hole router dns settings"
date: 2026-12-09T11:05:48+08:00
publishDate: 2026-12-09T11:05:48+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Check the DHCP DNS handout first

Your router is still advertising its own DNS address to clients, so they never query Pi-hole. Before changing firewall rules or Pi-hole upstreams, confirm what the router actually sends. Open the router admin page and find the LAN DHCP settings, not the WAN DNS fields. Look for a DNS server or DNS override option. Set it to the Pi-hole's static LAN IP, for example 192.168.1.10. If the router only allows its own address, disable the router's DHCP server and let Pi-hole handle DHCP, or add Pi-hole as the sole DNS entry. Save and reboot the router so the new lease options propagate.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Interpret the result correctly

On a client, renew the DHCP lease, then check the assigned DNS. On Windows, run ipconfig /all and read the DNS Servers line. On macOS or Linux, inspect the resolver configuration. If the client still lists the router IP, the router is overriding the handout. That means the **pi-hole router dns settings** change did not apply to the LAN DHCP scope, or the client kept an old lease. Release and renew again before assuming failure.

## Verification test

From a client, query Pi-hole directly and compare it with the router. A direct query to the Pi-hole IP should return an answer and appear in the Pi-hole query log. Then browse a known ad domain; it should be blocked. If the log stays empty, clients are still using the router.

## Rollback and recovery

If clients lose internet after the change, set the router DNS back to automatic or its previous value, renew leases, and confirm browsing works. Then reapply the Pi-hole address and test one client at a time. If the router refuses to hand out Pi-hole, use Pi-hole DHCP or a conditional forwarder. For guided help, [ask for help](/#consult).
