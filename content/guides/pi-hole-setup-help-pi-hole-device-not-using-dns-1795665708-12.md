---
title: "One Device Still Bypasses Pi-hole: Check Its DNS Lease Before You Change Anything"
description: "One device still uses another DNS server and shows no Pi-hole queries. Check its DHCP lease and DNS settings before changing anything else."
seo_title: "pi-hole device not using dns: Fix One Device Bypassing Pi-hole"
seo_description: "One device still uses another DNS server and shows no Pi-hole queries. Check its DHCP lease and DNS settings before changing anything else."
keywords:
  - "pi-hole device not using dns"
date: 2026-12-14T11:05:48+08:00
publishDate: 2026-12-14T11:05:48+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Your laptop or phone still resolves ads while every other device on the LAN shows queries in Pi-hole, so you are stuck at the step where a device bypasses pi-hole.

## Confirm the device's actual DNS server

On the affected device, open its network settings and find the DNS server field. If it shows your router's LAN IP, the router is handing out itself as DNS and forwarding queries elsewhere. If it shows a public resolver such as 8.8.8.8 or 1.1.1.1, the device has a static DNS entry overriding DHCP. Either way, Pi-hole will show no queries from that device.

## Check the DHCP lease

On the router's admin page, open the DHCP client list and locate the device. A lease that lists a DNS server other than Pi-hole confirms the handout is wrong. If the device is missing from the list, it has a static IP and DNS configured locally.

## Fix the source, not the symptom

For a static entry, set the device's DNS to the Pi-hole IP or back to automatic. For a wrong lease, correct the router's DHCP DNS field to the Pi-hole IP, then release and renew the lease on the device. Do not add firewall rules yet; they hide the cause.

## Verify

Renew the lease, then run a query from the device and check Pi-hole's query log for its IP. A matching entry means the fix holds. No entry means the device is still bypassing.

## Rollback

If the device loses connectivity after the change, set its DNS back to automatic and reboot it before adjusting the router again.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the lease still refuses to update, [ask for help](/#consult) with the router model and the device's DNS field. This **pi-hole device not using dns** case is almost always a lease or static entry, not a Pi-hole fault.
