---
title: "Pi-hole Breaks Internet: Diagnose DNS After Router-Provided Installation"
description: "Clients lose name resolution after pointing DNS to Pi-hole on a router-provided LAN. Follow these checks to restore internet access."
seo_title: "Pi-hole Breaks Internet: Fix DNS After Installation"
seo_description: "Clients lose name resolution after pointing DNS to Pi-hole on a router-provided LAN. Follow these checks to restore internet access."
keywords:
  - "pi-hole breaks internet"
date: 2026-12-05T11:05:40+08:00
publishDate: 2026-12-05T11:05:40+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You installed Pi-hole on your home LAN with router-provided DNS, pointed a client's DNS at the Pi-hole, and now that client cannot resolve names—so the internet appears broken.

## Check Pi-hole's Upstream DNS

Open the Pi-hole admin console and go to Settings > DNS. Confirm at least one upstream resolver is enabled and reachable. If the list is empty or all entries are unchecked, Pi-hole has nowhere to forward queries. Select a reliable public resolver, save, and retry.

## Test Resolution From the Pi-hole Host

On the Pi-hole machine, run `nslookup example.com 127.0.0.1`. A valid IP address means Pi-hole resolves locally. A timeout or SERVFAIL means the upstream path is failing—recheck the upstream settings and the host's own network connection.

## Test From the Client

On the affected client, run `nslookup example.com <pi-hole-IP>`. If this succeeds but normal browsing fails, the client is still using another DNS server. Check the client's DNS settings and renew its DHCP lease so it receives the Pi-hole address.

## Verify the Fix

From the client, run `nslookup example.com` without specifying a server. The answer should come from the Pi-hole IP. Then load a known site; if it opens, resolution is restored.

## Rollback if Needed

If clients remain offline, temporarily set the client or router DNS back to the previous resolver to restore access, then revisit the upstream and DHCP settings before pointing DNS at Pi-hole again.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the **pi-hole breaks internet** pattern persists after these checks, [ask for help](/#consult) with your Pi-hole version, upstream DNS list, and the exact nslookup output.
