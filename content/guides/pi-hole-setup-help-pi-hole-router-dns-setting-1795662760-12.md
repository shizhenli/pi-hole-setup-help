---
title: "Router Still Sends Its Own DNS Instead of Pi-hole: Fix the Handout"
description: "Your router keeps advertising its own DNS instead of Pi-hole. Follow these checks to confirm the DHCP handout, fix the pi-hole router dns setting, and verify clients use Pi-hole."
seo_title: "Pi-hole Router DNS Setting: Stop the Router Handing Out Its Own DNS"
seo_description: "Your router keeps advertising its own DNS instead of Pi-hole. Follow these checks to confirm the DHCP handout, fix the pi-hole router dns setting, and verify clients use Pi-hole."
keywords:
  - "pi-hole router dns setting"
date: 2026-12-03T11:05:51+08:00
publishDate: 2026-12-03T11:05:51+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You set Pi-hole as your DNS server, but the router still hands out its own DNS address to every device on the LAN.

## Confirm what the router is actually advertising

On a client, run `nslookup pi-hole.example.lan` or check the DHCP lease details. If the DNS server shown is the router's LAN IP (for example, 192.168.1.1) rather than the Pi-hole address, the DHCP handout is still wrong. Also open the router's DHCP page and look for the primary and secondary DNS fields; if they are blank or set to the router itself, clients will use the router.

## Fix the **pi-hole router dns setting**

In the router's DHCP settings, set the primary DNS to the Pi-hole IP and leave the secondary blank if the router allows it. If a secondary is required, use the Pi-hole IP again, not a public resolver, otherwise clients may bypass Pi-hole. Save and apply, then reboot the router so the new lease options are sent. On the Pi-hole side, confirm the DHCP range does not overlap the router's own DHCP server; two DHCP servers will produce inconsistent handouts.

## Verification test

Renew a client lease with `ipconfig /release` then `ipconfig /renew` (or reconnect Wi-Fi), and check the DNS server again. It should now list the Pi-hole address. Query a known blocked domain; it should return the Pi-hole block page or 0.0.0.0.

## Rollback note

If clients lose internet after the change, set the router DNS back to automatic, renew leases, and confirm connectivity before retrying. For a controlled diagnosis,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult).
