---
title: "Pi-hole Whitelist Domain Still Blocked: Diagnose the Allow Entry"
description: "A domain added to the Pi-hole allow list is still blocked. Follow these checks to diagnose the whitelist entry, verify DNS resolution, and restore access without breaking blocking."
seo_title: "Pi-hole Whitelist Domain Not Working: Fix an Allow Entry That Still Blocks"
seo_description: "A domain added to the Pi-hole allow list is still blocked. Follow these checks to diagnose the whitelist entry, verify DNS resolution, and restore access without breaking blocking."
keywords:
  - "pi-hole whitelist domain"
date: 2026-12-01T11:05:46+08:00
publishDate: 2026-12-01T11:05:46+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a domain to the allow list on your Pi-hole home LAN, but the domain is still blocked and you are stuck before completing a controlled diagnosis.

## Confirm the exact blocked domain

Open the Pi-hole Query Log and find the blocked query. Read the exact domain shown, including subdomains. If the log shows a subdomain such as cdn.example.com, adding example.com may not cover it. Add the exact blocked name, then run `pihole restartdns` from the Pi-hole terminal so the change is loaded.

## Check which list is winning

In the Query Log, click the blocked entry and note the status and the list that matched. If the domain appears in a blocklist and your allow entry is present, the allow entry should take precedence. If the domain still shows as blocked, confirm the allow entry was saved under Domains, not under a group that is disabled. Also check that the client device is in a group where the allow rule applies.

## Test from the client

On the affected device, flush its DNS cache, then run `nslookup example.com` against the Pi-hole IP address. A successful answer that matches the expected address means the **pi-hole whitelist domain** entry is working. If the query is still blocked, compare the queried name in the log with the allow entry character by character.

## Rollback and recovery

If the change causes unexpected blocking, remove the allow entry and restart DNS to return to the previous state. Keep a note of the exact domain and time so you can retry cleanly.

If these checks do not resolve it,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with the Query Log entry and your allow entry details.
