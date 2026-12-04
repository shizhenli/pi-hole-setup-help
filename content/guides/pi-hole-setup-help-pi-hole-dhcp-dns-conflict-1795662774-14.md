---
title: "Pi-hole DHCP DNS Conflict: Why One Device Still Bypasses Pi-hole"
description: "One device still uses another DNS server despite Pi-hole? Diagnose a pi-hole dhcp dns conflict with exact checks, a verification test, and rollback steps."
seo_title: "Pi-hole DHCP DNS Conflict: Why One Device Still Bypasses Pi-hole"
seo_description: "One device still uses another DNS server despite Pi-hole? Diagnose a pi-hole dhcp dns conflict with exact checks, a verification test, and rollback steps."
keywords:
  - "pi-hole dhcp dns conflict"
date: 2026-12-04T09:06:05+08:00
publishDate: 2026-12-04T09:06:05+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You set up Pi-hole, but one device on your home LAN still resolves through the router's DNS and never appears in the query log. This points to a **pi-hole dhcp dns conflict**: the router is still handing out its own DNS address via DHCP, so that device never learns to use Pi-hole. Before changing anything else, confirm who is actually assigning DNS on your network.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the DHCP server and DNS handout

Open your router's DHCP settings and note whether DHCP is enabled and what DNS address it advertises. Then open Pi-hole's admin page, go to Settings, DHCP, and check whether Pi-hole's DHCP server is enabled. If both are enabled, you have two DHCP servers on one LAN, which is the conflict. Disable one: either turn off Pi-hole DHCP and set your router's DHCP DNS to Pi-hole's IP, or disable router DHCP and let Pi-hole handle it. If only the router serves DHCP, its advertised DNS must be Pi-hole's static IP, not the router's own address.

## Check the device's current DNS

On the affected device, inspect its network settings or run a DNS lookup and see which server answers. If it shows the router's IP or a public resolver, the device is still using the old lease. Renew its DHCP lease or reconnect it to Wi-Fi, then check Pi-hole's query log again. No queries from that device means the handout is still wrong.

## Verification test

From the device, query a domain you know Pi-hole resolves, then refresh the Pi-hole query log. A new entry from that device's IP confirms it now uses Pi-hole. If the log stays empty, the device is still bypassing Pi-hole.

## Rollback and recovery

If disabling a DHCP server leaves devices without an address, re-enable the router's DHCP first, restore internet, then correct the DNS handout before retrying. For guided diagnosis, [ask for help](/#consult).
