---
title: "Pi-hole Allow List Entry Still Blocks a Domain: Router DNS Override Check"
description: "A domain on your Pi-hole allow list is still blocked? Check whether your router's DNS handout is bypassing Pi-hole, then verify and recover safely."
seo_title: "Pi-hole Whitelist Domain Not Working: Fix Router DNS Override"
seo_description: "A domain on your Pi-hole allow list is still blocked? Check whether your router's DNS handout is bypassing Pi-hole, then verify and recover safely."
keywords:
  - "pi-hole whitelist domain not working"
date: 2026-12-10T11:03:34+08:00
publishDate: 2026-12-10T11:03:34+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Troubleshooting

You added a domain to the allow list, but it still resolves as blocked on a home LAN where the router hands out DNS settings. Before changing anything else, confirm which DNS server your client actually uses. On the affected device, run `nslookup example.com` (or `dig example.com`). If the answer comes from your router's LAN IP rather than the Pi-hole address, the allow entry is not the problem: the client never asked Pi-hole. Next, open the Pi-hole Query Log and search the domain. No recent query means the device is bypassing Pi-hole; a query marked blocked means the allow entry did not match. Check the allow entry for a typo, a leading `www.` mismatch, or a subdomain that needs its own entry. If the domain appears in a regex deny rule, a plain allow entry will not override it; disable that regex temporarily and retest. This is the controlled diagnosis step for **pi-hole whitelist domain not working** before you touch router settings. Verification test: after correcting the entry or the DNS handout, flush the client cache (`ipconfig /flushdns` on Windows, `sudo resolvectl flush-caches` on Linux), then repeat the lookup. A reply from the Pi-hole IP and a page that loads confirm the fix. Rollback note: if you changed the router's DHCP DNS option, restore the previous value and renew the client lease if the domain breaks again. If the query log still shows no traffic from that device, [ask for help](/#consult) with the lookup output and the query log timestamp.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
