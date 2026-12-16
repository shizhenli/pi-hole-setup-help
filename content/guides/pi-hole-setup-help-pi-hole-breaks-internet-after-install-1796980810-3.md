---
title: "Pi-hole Breaks Internet After Install: Fix Router DNS Loop"
description: "Clients lose name resolution after pointing DNS at Pi-hole. Fix the router DNS loop, verify resolution, and restore internet access."
seo_title: "Pi-hole Breaks Internet After Install: Router DNS Loop Fix"
seo_description: "Clients lose name resolution after pointing DNS at Pi-hole. Fix the router DNS loop, verify resolution, and restore internet access."
keywords:
  - "pi-hole breaks internet after install"
date: 2026-12-16T11:05:49+08:00
publishDate: 2026-12-16T11:05:49+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

**pi-hole breaks internet after install**. You installed Pi-hole and pointed your clients' DNS at it, but now every device on the LAN fails to resolve names and the internet appears dead. This usually happens because the router is still handing out its own DNS address, creating a loop that Pi-hole cannot resolve.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the Router's DNS Handout

Log in to your router and find the DHCP DNS setting. If it lists the router's own LAN IP as the DNS server, clients are asking Pi-hole, which then asks the router, which asks Pi-hole again. The query never leaves your network. Change the DHCP DNS entry to the Pi-hole's LAN IP only. Save and reboot the router, then reconnect one client so it receives the new DNS address.

## Confirm Pi-hole Upstream Is Reachable

On the Pi-hole device, run `ping -c 3 1.1.1.1`. If this fails, Pi-hole has no internet path and cannot forward queries. Check the Pi-hole's gateway and cable or Wi-Fi connection. If the ping succeeds, run `dig @127.0.0.1 example.com`. A status of NOERROR with an A record means Pi-hole is resolving; SERVFAIL or timeout means the upstream DNS setting in Pi-hole is wrong or unreachable.

## Verification Test

From a client, run `nslookup example.com`. If it returns an address, name resolution is restored. Then open a browser and load a site. If the page loads, the internet breaks after pi-hole installation issue is resolved for that client.

## Rollback and Recovery

If clients still fail, set the router's DHCP DNS back to the router's LAN IP to restore immediate internet access, then retry the Pi-hole DNS change during a quiet period. For guided diagnosis, [Ask for help](/#consult).
