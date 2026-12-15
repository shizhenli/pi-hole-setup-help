---
title: "Whitelist Entry Not Unblocking a Domain: Check Before You Change DNS"
description: "A whitelisted domain is still blocked in Pi-hole. Run these checks to confirm whether the allow entry is active, then verify with a query test."
seo_title: "Whitelist Entry Not Unblocking a Domain: Check Before You Change DNS"
seo_description: "A whitelisted domain is still blocked in Pi-hole. Run these checks to confirm whether the allow entry is active, then verify with a query test."
keywords:
  - "pi-hole whitelist domain"
date: 2026-12-15T09:06:12+08:00
publishDate: 2026-12-15T09:06:12+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a domain to the allow list, but Pi-hole still returns a blocking response for it on your home LAN.

## Confirm the entry is actually active

Open the Pi-hole admin interface and go to Domains. Find your entry under the allow list and confirm it is enabled and spelled exactly as the queried name, including any subdomain. A wildcard entry such as `example.com` does not automatically cover `www.example.com` in every configuration, so add the exact hostname if that is what your device requests. If the entry appears under the block list instead, remove it there first.

## Check which list is winning

Run a query from a client: `nslookup the-domain.com` or `dig the-domain.com`. Then open Query Log and locate that request. Read the status column carefully. If it says blocked by gravity, the domain is still on a subscribed blocklist and your allow entry may not be matching the exact name. If it says forwarded or allowed, the client is receiving the correct answer and the problem is local caching. In that case, flush the client DNS cache or restart the browser, then repeat the query.

## Verify the fix

After correcting the entry, run the same query again. A successful result shows the domain resolved with an allowed or forwarded status in Query Log, and the page loads without the block page. Test from the same device that reported the failure, not from the Pi-hole host.

## Roll back if needed

If your changes make resolution worse, disable the new allow entry, restart the Pi-hole DNS resolver, and confirm normal browsing returns before trying a different spelling or wildcard form.

If the query log still shows a block after these checks, stop changing settings and

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

[Ask for help](/#consult) with the exact query log line and your **pi-hole whitelist domain** entry so the mismatch can be diagnosed.
