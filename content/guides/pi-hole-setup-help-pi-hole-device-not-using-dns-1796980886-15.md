---
title: "One Device Still Bypasses Pi-hole: Pin Down the Unwanted DNS Server"
description: "A device on your home LAN still uses another DNS server and shows no Pi-hole queries. Follow these checks to identify the bypass and restore expected Pi-hole resolution."
seo_title: "Fix One Device Bypassing Pi-hole: Find the Other DNS Server"
seo_description: "A device on your home LAN still uses another DNS server and shows no Pi-hole queries. Follow these checks to identify the bypass and restore expected Pi-hole resolution."
keywords:
  - "pi-hole device not using dns"
date: 2026-12-19T11:05:48+08:00
publishDate: 2026-12-19T11:05:48+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Confirm the device is actually bypassing Pi-hole

You set up Pi-hole on your home LAN, but one device still resolves through another DNS server and produces no Pi-hole queries. Start by confirming that this is a **pi-hole device not using dns** issue rather than a quiet device. On the device, open its network details and record the DNS server addresses it currently uses. Then open the Pi-hole admin query log and filter by that device's IP address. If the log shows no queries from the device while it is actively browsing, the device is bypassing Pi-hole.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the device's DNS assignment

Inspect whether the device uses DHCP or a manual DNS setting. If it has a static DNS entry, it will ignore the router's Pi-hole handout. Compare the device's DNS address with the Pi-hole IP shown in your router's DHCP settings. A mismatch means the device is pointed elsewhere. Also check for per-app private DNS or secure DNS features that can override the network setting. If the device is set to obtain DNS automatically, renew its lease and recheck the addresses.

## Verify with a controlled query

After correcting the setting, flush the device's DNS cache and load a fresh site. In Pi-hole, filter the query log by the device IP again. A new query from that device confirms traffic now reaches Pi-hole. If no query appears, the device is still using another resolver.

## Roll back if needed

If the change breaks connectivity, restore the previous DNS setting on the device and renew its lease before testing again. For hands-on review, [Ask for help](/#consult).
