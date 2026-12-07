---
title: "Pi-hole Device Not Using DNS: Fix One Device That Bypasses Pi-hole"
description: "One device still uses another DNS server and shows no Pi-hole queries? Follow these checks to find why the device bypasses Pi-hole and restore expected DNS behavior."
seo_title: "Pi-hole Device Not Using DNS: Fix One Device That Bypasses Pi-hole"
seo_description: "One device still uses another DNS server and shows no Pi-hole queries? Follow these checks to find why the device bypasses Pi-hole and restore expected DNS behavior."
keywords:
  - "pi-hole device not using dns"
date: 2026-12-07T09:06:11+08:00
publishDate: 2026-12-07T09:06:11+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Your Pi-hole is running, but one device on your home LAN still uses another DNS server and shows no queries in the Pi-hole dashboard.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the device's DNS configuration

On the affected device, open its network settings and note the DNS server it is using. If it shows your router's IP or a public resolver instead of the Pi-hole IP, the device is not sending queries to Pi-hole. This is the classic sign of a **pi-hole device not using dns** correctly.

## Check DHCP and static settings

If the device uses DHCP, confirm your router hands out the Pi-hole IP as the only DNS server. If the device has a manual DNS entry, it will ignore DHCP. Remove any manual DNS entries and set DNS to automatic. For devices with a static IP, set the DNS field to the Pi-hole IP manually.

## Check for device-level DNS features

Some devices enable private DNS, secure DNS, or a built-in VPN that overrides local DNS. Disable private DNS or set it to automatic, and turn off any VPN during testing. Also check that the device is on the same LAN and not on a guest network that bypasses Pi-hole.

## Verification test

From the device, visit a site you know is blocked by Pi-hole. Then open the Pi-hole query log and filter by the device's IP. If you see new queries from that IP, DNS is now flowing through Pi-hole. If the log stays empty, the device is still bypassing Pi-hole.

## Rollback note

If a change breaks connectivity, revert the device's DNS setting to automatic and reconnect to Wi-Fi. If the problem persists, [ask for help](/#consult).
