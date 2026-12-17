---
title: "Router Still Advertising Its Own DNS Instead of Pi-hole: Fix the Handout"
description: "Router keeps advertising its own DNS instead of Pi-hole? Check DHCP settings, interpret results, and verify the fix with a controlled test."
seo_title: "Pi-hole Router DNS Setting: Stop Router Handing Out Its Own DNS"
seo_description: "Router keeps advertising its own DNS instead of Pi-hole? Check DHCP settings, interpret results, and verify the fix with a controlled test."
keywords:
  - "pi-hole router dns setting"
date: 2026-12-17T09:06:12+08:00
publishDate: 2026-12-17T09:06:12+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Your Pi-hole is running, but the router still hands out its own DNS address to clients instead of the Pi-hole IP.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Confirm what the router is actually advertising

Connect a client and check the DNS server it received. On Windows, run `ipconfig /all` and read the DNS Servers line. On macOS or Linux, run `cat /etc/resolv.conf` or `scutil --dns`. If the listed DNS is the router's LAN IP (for example 192.168.1.1) rather than your Pi-hole address, the DHCP handout is wrong. Next, open the router's DHCP settings and look for the DNS field. If it is blank or set to the router IP, that explains the symptom. Set it to the Pi-hole address and save. If the router offers separate primary and secondary DNS fields, put the Pi-hole IP in both; a secondary pointing elsewhere lets clients bypass filtering.

## Apply the **pi-hole router dns setting** correctly

Some routers label this as DNS Server, DNS Relay, or DHCP DNS. Disable any DNS relay or auto-DNS option that overrides your entry. If your router cannot set DHCP DNS at all, disable its DHCP server and let Pi-hole handle DHCP instead, or set DNS manually on each client as a temporary measure.

## Verification test

Renew the client lease with `ipconfig /renew` or reconnect Wi-Fi, then recheck the DNS Servers line. It should now show the Pi-hole address. Run `nslookup example.com` and confirm the answer comes from Pi-hole.

## Rollback note

If clients lose internet access after the change, restore the router's previous DNS entry, renew the lease, and confirm browsing works before retrying. For guided diagnosis, [Ask for help](/#consult).
