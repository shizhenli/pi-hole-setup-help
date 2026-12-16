---
title: "Router DNS Override: Stop Your Router Handing Out Its Own DNS Instead of Pi-hole"
description: "Fix the router DNS override that makes your router hand out its own DNS instead of Pi-hole. Step-by-step checks, verification, and rollback for home LANs."
seo_title: "Router DNS Override: Stop Your Router Handing Out Its Own DNS Instead of Pi-hole"
seo_description: "Fix the router DNS override that makes your router hand out its own DNS instead of Pi-hole. Step-by-step checks, verification, and rollback for home LANs."
keywords:
  - "pi-hole router dns settings"
date: 2026-12-16T09:06:10+08:00
publishDate: 2026-12-16T09:06:10+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You set Pi-hole as your DNS server, but the router keeps handing out its own DNS address to clients. That means the **pi-hole router dns settings** override is still active somewhere in the DHCP path. Before changing anything else, confirm where the override lives.

## Check the DHCP DNS Handout

Open your router's DHCP/LAN settings and find the DNS server field. If it shows the router's LAN IP, a public resolver, or is blank (which often means "use router"), the router is overriding Pi-hole. Change it to the Pi-hole device's static LAN IP only. Save and apply. If your router has separate fields for primary and secondary DNS, leave secondary blank or set it to the same Pi-hole IP; a public secondary lets clients bypass Pi-hole when the primary times out.

## Check for a Separate DNS Override

Some routers have a DNS page distinct from DHCP. Look for settings labeled DNS Relay, DNS Proxy, or Static DNS. If DNS Relay is enabled, the router intercepts queries and answers with its own resolver. Disable it so DHCP hands out the Pi-hole address directly.

## Verify the Handout

Renew a client's lease (disconnect/reconnect Wi-Fi, or run ipconfig /renew on Windows). Then check the client's DNS server: it must show the Pi-hole IP, not the router. Query a known blocked domain; it should return Pi-hole's block page or 0.0.0.0. If the client still shows the router IP, the override persists.

## Rollback if Needed

If clients lose internet after the change, restore the previous DNS field value and re-enable DNS Relay, then reboot the router. This returns you to the prior working state while you diagnose.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the handout still ignores Pi-hole after these checks, [Ask for help](/#consult).
