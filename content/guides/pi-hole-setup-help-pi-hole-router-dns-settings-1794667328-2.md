---
title: "Pi-hole Router DNS: Advertise Pi-hole Directly with DHCP"
description: "Set the LAN DHCP DNS option to Pi-hole, renew one client lease and verify that the client uses Pi-hole directly."
seo_title: "Set Pi-hole as LAN DHCP DNS and Verify a Client"
seo_description: "Set the LAN DHCP DNS option to Pi-hole, renew one client lease and verify that the client uses Pi-hole directly."
keywords:
  - "pi-hole router dns settings"
date: 2026-11-23T12:05:13+08:00
publishDate: 2026-11-23T12:05:13+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Use this guide when you want devices to query Pi-hole directly and appear individually in its Query Log. If a device lists the router as its DNS server, first [check whether the router forwards to Pi-hole](/guides/pi-hole-setup-help-pi-hole-router-dns-setting-1794660075-2/).

## Find the DNS option that DHCP sends to clients

Reserve a stable LAN address for Pi-hole and save a copy of the router's current settings. In the router's **LAN or DHCP server** section, set the advertised DNS server to Pi-hole's LAN address. Leave the default gateway pointing at the router. A DNS option in the router's Internet or WAN settings can change the router's own resolver without changing what DHCP advertises.

If the router also advertises IPv6 DNS servers, check those addresses separately. A client can keep using an IPv6 resolver even after its IPv4 DHCP setting changes. If the router cannot advertise a custom LAN DNS server, test one device with manual DNS before considering a network-wide change.

## Renew and verify one client

Reconnect a test device to the network so it gets a fresh DHCP lease. On Windows, use `ipconfig /all` and read the active adapter's **DNS Servers** field. On macOS, use `scutil --dns` and check the resolver used by the active network. For this setup, the client should show Pi-hole's LAN address.

Run `nslookup example.com` without specifying a server. Check Pi-hole's Query Log for the domain and the test client's address at the same time. If the client still points elsewhere, check for a second DHCP server, a manual DNS setting, a VPN or a separate IPv6 announcement before changing more settings.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Roll back if DNS stops working

Restore the previous DHCP DNS values and reconnect the test device. Confirm a known website loads before applying another change. Pi-hole's [post-install guide](https://docs.pi-hole.net/main/post-install/) explains the router DHCP option and available alternatives.

If you need help checking the current DHCP settings before changing the network, [ask for help](/#consult).
