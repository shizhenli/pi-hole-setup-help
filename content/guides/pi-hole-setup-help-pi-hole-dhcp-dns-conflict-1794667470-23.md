---
title: "Fix a Device Bypassing Pi-hole When Router DNS and DHCP Conflict"
description: "Troubleshoot a single device that still uses another DNS server despite Pi-hole being set up. Check DHCP leases, router DNS handouts, and client overrides to restore expected Pi-hole queries."
seo_title: "Fix a Device Bypassing Pi-hole When Router DNS and DHCP Conflict"
seo_description: "Troubleshoot a single device that still uses another DNS server despite Pi-hole being set up. Check DHCP leases, router DNS handouts, and client overrides to restore expected Pi-hole queries."
keywords:
  - "pi-hole dhcp dns conflict"
date: 2026-11-28T22:17:30+08:00
publishDate: 2026-11-28T22:17:30+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

One device on your home LAN keeps using another DNS server and never appears in Pi-hole queries, even though other devices work fine.

## Check the device's actual DNS server
On the affected device, open network settings and note the DNS server it is using. If it shows your router's LAN IP instead of the Pi-hole IP, the device received DNS from the router's DHCP, not from Pi-hole. If it shows a public resolver, the device has a manual DNS override.

## Inspect DHCP and router DNS handouts
Log in to your router and open the DHCP settings. Confirm the DHCP server is either Pi-hole or the router, but not both. If the router is handing out DNS, set the DNS server in the router's DHCP options to the Pi-hole IP. If Pi-hole is the DHCP server, disable the router's DHCP server. This is the classic **pi-hole dhcp dns conflict** that leaves one device on the wrong resolver.

## Check for per-device overrides
On the device, look for static DNS entries, private DNS, or a VPN profile. Clear any manual DNS and set it to automatic. Reconnect Wi-Fi or renew the lease. On the router, check for a static DNS reservation for that device and remove it.

## Verification test
On the device, visit a site, then open Pi-hole's Query Log and filter by the device's IP. You should see queries appear within a minute. If the log stays empty, the device is still bypassing Pi-hole.

## Rollback note
If you changed the router's DHCP DNS and other devices lose internet, restore the previous DNS value and reboot the router before retrying.

If the device still bypasses Pi-hole after these checks, [ask for help](/#consult).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
