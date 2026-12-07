---
title: "Pi-hole Allow List Entry Not Unblocking a Domain: Check These Before Changing Anything"
description: "A domain added to Pi-hole's allow list is still blocked. Follow these checks to diagnose why a whitelist entry isn't unblocking it and restore expected behavior."
seo_title: "Pi-hole Whitelist Domain Still Blocked: Fix Allow List Entry"
seo_description: "A domain added to Pi-hole's allow list is still blocked. Follow these checks to diagnose why a whitelist entry isn't unblocking it and restore expected behavior."
keywords:
  - "pi-hole whitelist domain"
date: 2026-12-07T11:05:44+08:00
publishDate: 2026-12-07T11:05:44+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

**pi-hole whitelist domain**. You added a domain to Pi-hole's allow list, but it is still being blocked—before you change more settings, run a controlled diagnosis.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Check the Exact Domain Format

Open your Pi-hole admin console and go to Domains > Allow. Confirm the entry matches the blocked domain exactly. A whitelist entry for example.com does not automatically allow sub.example.com. If the block is on a subdomain, add that subdomain separately. Also remove any leading http://, https://, or trailing slash—Pi-hole expects a bare domain.

## Verify the Blocking Source

Go to Query Log and filter by the domain. Look at the Status column. If it says Blocked (gravity), the domain is on a blocklist. If it says Blocked (regex), a regex rule is matching it. A whitelist entry only overrides gravity blocks, not regex blocks. If you see Blocked (external), another device or upstream DNS is blocking it, not Pi-hole.

## Confirm Client DNS and Cache

The client must be using Pi-hole for DNS. On the affected device, check its DNS server address—it should be your Pi-hole IP, not the router. Then flush the local DNS cache (ipconfig /flushdns on Windows, sudo dscacheutil -flushcache on macOS). Pi-hole caches answers; restarting FTL with pihole restartdns clears it.

## Verification Test

From the client, run nslookup example.com (replace with your domain). A successful reply from your Pi-hole IP confirms the allow entry is working. If it still fails, check the Query Log again—the status should now show Allowed.

## Rollback Note

If you added a broad wildcard or regex allow entry during troubleshooting, remove it and re-test with the exact domain. Keep a copy of your original allow list before making changes. If the domain remains blocked after these checks, [ask for help](/#consult) with your Query Log status and client DNS settings.
