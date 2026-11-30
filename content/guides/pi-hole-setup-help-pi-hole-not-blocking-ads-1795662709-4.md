---
title: "Pi-hole Not Blocking Ads: Check the Upstream DNS Path"
description: "Fix Pi-hole not blocking ads when queries resolve but known ad domains are no longer blocked. Check upstream DNS, client DNS settings, and verify blocking."
seo_title: "Pi-hole Not Blocking Ads: Diagnose Upstream DNS Bypass"
seo_description: "Fix Pi-hole not blocking ads when queries resolve but known ad domains are no longer blocked. Check upstream DNS, client DNS settings, and verify blocking."
keywords:
  - "pi-hole not blocking ads"
date: 2026-11-30T09:05:38+08:00
publishDate: 2026-11-30T09:05:38+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Your Pi-hole resolves queries but known ad domains are no longer blocked, so you need to confirm whether clients are bypassing Pi-hole or Pi-hole is forwarding blocked domains upstream.

## Check Which DNS Server Clients Actually Use

On a client that should be filtered, run `nslookup doubleclick.net` and note the server address in the reply. If it is not your Pi-hole IP, the client is bypassing Pi-hole. On Windows, `ipconfig /all` should show only the Pi-hole IP under DNS servers; on macOS, `scutil --dns` should list Pi-hole first. If the router still hands out its own DNS or a public resolver, fix the DHCP DNS setting before changing Pi-hole.

## Confirm Pi-hole Receives and Blocks the Query

Open the Pi-hole query log and search for the ad domain. A blocked entry should show status blocked (gravity, regex, or blacklist). If the query appears as forwarded or cached, Pi-hole is not matching it. Run `pihole -g` and check for gravity database errors. Then test from the Pi-hole host: `dig @127.0.0.1 doubleclick.net` should return 0.0.0.0 or the configured blocking address. If it returns a real IP, the blocklist is not loaded or the domain is allowed.

## Verification Test

From a client, run `nslookup doubleclick.net` again. The answer should be the blocking address, and the query log should show a blocked status. Repeat with a known allowed domain to confirm normal resolution still works.

## Rollback and Recovery

If a recent blocklist or regex change caused the failure, restore the previous list or disable the last regex, then run `pihole restartdns`. If clients lose DNS after your changes, set the router DNS back to its previous value until Pi-hole responds.

If these checks show queries still bypassing Pi-hole,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with your query log excerpt and client DNS output. This is the controlled diagnosis that confirms why **pi-hole not blocking ads** before you alter more settings.
