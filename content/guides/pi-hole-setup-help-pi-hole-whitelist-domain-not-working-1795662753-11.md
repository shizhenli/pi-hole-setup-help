---
title: "Pi-hole Whitelist Entry Not Unblocking a Domain: A Controlled Diagnosis"
description: "A domain on your Pi-hole allow list is still blocked. Follow these checks to confirm the block source, test resolution, and recover safely."
seo_title: "pi-hole whitelist domain not working: Fix an Allow Entry That Still Blocks"
seo_description: "A domain on your Pi-hole allow list is still blocked. Follow these checks to confirm the block source, test resolution, and recover safely."
keywords:
  - "pi-hole whitelist domain not working"
date: 2026-12-03T09:05:57+08:00
publishDate: 2026-12-03T09:05:57+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a domain to the allow list, but Pi-hole still returns a blocking response for it.

## Confirm the block is actually coming from Pi-hole

On a client, run `nslookup the-domain.com` and note the server address. If it is not your Pi-hole IP, the client is using router-provided DNS and never asks Pi-hole. In that case, fix the DHCP DNS handout first; the allow entry cannot take effect on a client that bypasses Pi-hole.

If the server is Pi-hole, run `nslookup the-domain.com 127.0.0.1` on the Pi-hole host. A `0.0.0.0` or `::` answer means Pi-hole itself is blocking. Now open Query Log, filter by the domain, and read the status. If it says blocked by gravity, the domain matches a blocklist entry; if it says blocked by regex, a regex rule is matching. An allow entry does not override a regex denial, so check regex filters next.

## Verify the allow entry and clear stale state

In Domains, confirm the entry is under Allow and is the exact domain, not a subdomain or typo. Then run `pihole restartdns` to reload lists. Flush the client cache with `ipconfig /flushdns` on Windows or `sudo resolvectl flush-caches` on Linux, and retest with the same nslookup command. A correct allow entry should now return a real IP address, not `0.0.0.0`.

If it still fails, disable regex blocking temporarily and retest to isolate the cause. This is your rollback point: re-enable regex afterward, and remove the allow entry only if you no longer need it. If the result remains unclear,

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with your Query Log status line and nslookup output so the **pi-hole whitelist domain not working** case can be diagnosed precisely.
