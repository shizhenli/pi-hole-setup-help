---
title: "Router Still Hands Out Its Own DNS Instead of Pi-hole"
description: "Your router keeps giving clients its own DNS instead of Pi-hole. Follow these checks to verify the DHCP DNS handout and restore the expected pi-hole router dns setting."
seo_title: "Pi-hole Router DNS Setting: Stop the Router Handing Out Its Own DNS"
seo_description: "Your router keeps giving clients its own DNS instead of Pi-hole. Follow these checks to verify the DHCP DNS handout and restore the expected pi-hole router dns setting."
keywords:
  - "pi-hole router dns setting"
date: 2026-11-28T21:49:44+08:00
publishDate: 2026-11-28T21:49:44+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Check what the router actually hands out

You set Pi-hole as DNS on the router, but clients still receive the router's own address, so you are stuck before any controlled diagnosis.

First confirm the symptom from a client, not the router admin page. On a computer, run `nslookup example.com` and read the Server line. If it shows the router's LAN IP, the DHCP handout is still wrong. If it shows the Pi-hole IP, the problem is elsewhere and you can stop here.

## Inspect the DHCP DNS field

Open the router's DHCP or LAN settings. Find the field labelled DNS server, DNS relay, or DHCP DNS. It must contain only the Pi-hole address, for example 192.168.1.10. If it lists the router address first, or is blank with a relay enabled, clients will use the router. Set it to the Pi-hole IP alone and save. Then look for a separate WAN or upstream DNS field; changing that does not fix the LAN handout.

## Renew and verify

On the test client, release and renew the lease, or reconnect Wi-Fi. Run `nslookup example.com` again. The Server line should now show the Pi-hole IP. As a second check, open the Pi-hole query log and confirm the client's lookup appears there. If it does, the **pi-hole router dns setting** is correct and the handout is fixed.

## Rollback if clients lose resolution

If clients cannot resolve after the change, set the router DHCP DNS back to its previous value, renew leases, and confirm internet access returns. Then retry with Pi-hole reachable and its own upstream DNS working. If the router refuses a custom DNS value,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) before making further changes.
