---
title: "Router Still Hands Out Its Own DNS Instead of Pi-hole: Fix the DHCP Override"
description: "Your router keeps advertising its own DNS instead of Pi-hole. Follow these checks to fix the DHCP DNS handout and verify clients now receive the Pi-hole address."
seo_title: "Pi-hole Router DNS Setting: Stop the Router Handing Out Its Own DNS"
seo_description: "Your router keeps advertising its own DNS instead of Pi-hole. Follow these checks to fix the DHCP DNS handout and verify clients now receive the Pi-hole address."
keywords:
  - "pi-hole router dns setting"
date: 2026-12-11T09:06:13+08:00
publishDate: 2026-12-11T09:06:13+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Your router is still advertising its own DNS address to clients instead of the Pi-hole IP, so devices bypass filtering even though Pi-hole itself looks healthy. This is a DHCP handout problem, not a Pi-hole service problem, and you should confirm it before changing anything else.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Confirm what the router is actually handing out

On a client, check the current DNS server. On Windows, run `ipconfig /all` and read the DNS Servers line under the active adapter. On macOS, open System Settings, Network, Details, DNS. On Linux, run `resolvectl status` or inspect `/etc/resolv.conf`. If the listed address is the router's LAN IP (commonly 192.168.1.1) rather than the Pi-hole address, the router is overriding Pi-hole as expected from your symptom. If the Pi-hole address appears, stop here: the fault is on the client, not the router.

## Fix the DHCP DNS handout

Log in to the router's DHCP server settings, not its WAN or upstream DNS fields. Find the LAN DHCP DNS option and set the primary DNS to the Pi-hole static IP; leave the secondary blank if the router allows it, otherwise use the Pi-hole address again. Save and apply. Then force clients to renew their lease: disconnect and reconnect Wi-Fi, or run `ipconfig /release` followed by `ipconfig /renew`. The **pi-hole router dns setting** must point to Pi-hole in the DHCP pool, or every new lease repeats the old address.

## Verify the result

Re-run the same client DNS check. You should now see only the Pi-hole IP. Then browse to a known ad domain and confirm Pi-hole's query log records the request.

## Rollback

If clients lose internet access after the change, restore the router's previous DNS value and renew the lease again; connectivity returns immediately. For guided diagnosis, [ask for help](/#consult).
