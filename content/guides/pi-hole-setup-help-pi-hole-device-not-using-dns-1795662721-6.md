---
title: "Pi-hole Device Not Using DNS: Stop One Device Bypassing Pi-hole"
description: "One device still uses another DNS server and shows no Pi-hole queries? Follow these checks to confirm and fix a pi-hole device not using dns on your LAN."
seo_title: "Pi-hole Device Not Using DNS: Fix One Device Bypass"
seo_description: "One device still uses another DNS server and shows no Pi-hole queries? Follow these checks to confirm and fix a pi-hole device not using dns on your LAN."
keywords:
  - "pi-hole device not using dns"
date: 2026-12-01T09:05:53+08:00
publishDate: 2026-12-01T09:05:53+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

One device on your home LAN keeps resolving through another DNS server while every other device shows queries in Pi-hole.

## Confirm the device's actual DNS server

On the affected device, open its network settings and note the DNS servers it lists. If they are not your Pi-hole address, the device is bypassing Pi-hole. On Windows, run `ipconfig /all` and read the DNS Servers line for the active adapter. On Android, check the private DNS setting; if it is set to a hostname, the device ignores DHCP-provided DNS. On iOS, check Wi-Fi details for Configure DNS. Interpret the result strictly: a non-Pi-hole address or a private DNS hostname means the device is not using Pi-hole, regardless of router settings.

## Check DHCP and router handout

Log in to your router and confirm the DHCP DNS option points only to the Pi-hole IP. Then renew the lease on the device (toggle Wi-Fi off and on, or run `ipconfig /release` then `ipconfig /renew`). Recheck the DNS servers. If they still show the old address, the device has a manually assigned DNS entry or a saved static configuration that overrides DHCP.

## Remove manual overrides

Set the device's DNS to Automatic, disable private DNS or iCloud Private Relay for that network, and reconnect. This is the usual cause of a **pi-hole device not using dns**.

## Verification test

From the device, visit a site you know is blocked by a Pi-hole blocklist. It should fail to load. Then open Pi-hole Query Log and filter by the device's IP; new queries should appear within a minute.

## Rollback note

If the device loses connectivity after these changes, set DNS back to Automatic and reconnect to the router's default DNS, then reapply one change at a time.

If queries still do not appear,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult).
