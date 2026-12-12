---
title: "Pi-hole Blocklist Not Loading: Fix Whitelist Entry That Still Blocks a Domain"
description: "A whitelisted domain is still blocked in Pi-hole. Follow these checks to confirm whether the blocklist is loading, fix the allow entry, and verify the domain resolves."
seo_title: "Pi-hole Blocklist Not Loading: Why a Whitelist Entry Still Blocks a Domain"
seo_description: "A whitelisted domain is still blocked in Pi-hole. Follow these checks to confirm whether the blocklist is loading, fix the allow entry, and verify the domain resolves."
keywords:
  - "pi-hole blocklist not loading"
date: 2026-12-12T11:08:15+08:00
publishDate: 2026-12-12T11:08:15+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a domain to the allow list, but it is still blocked, and you want to confirm whether the problem is a **pi-hole blocklist not loading** or a whitelist entry that is not being applied.

## Confirm the allow entry is active

Open the Pi-hole admin console and go to Domains. Find your domain under the allow list. Check the exact spelling, including any subdomain. A wildcard entry such as `example.com` does not automatically cover `www.example.com` unless you use the correct wildcard syntax. If the entry is listed but the domain still fails, continue below.

## Check whether the blocklist is actually loaded

Go to Tools and then Update Gravity. Run the update and read the result. If it reports a failure, the blocklist did not load, and the allow list cannot override rules that are not present. A successful run shows the number of domains processed. If the count is zero or the update fails, fix the gravity step first, then retest the allow entry.

## Verify the block source

Use Query Log to search for the domain. Look at the status column. If it shows blocked by gravity, the allow entry is not matching. If it shows blocked by regex, a regex rule is overriding your allow entry. Disable the matching regex temporarily, then retest.

## Run a verification test

From a client on the LAN, run `nslookup example.com` against the Pi-hole IP. A successful result returns the real IP, not 0.0.0.0. Then load the domain in a browser. If it still fails, flush the client DNS cache and retest.

## Rollback and recovery

If a change makes things worse, remove the allow entry you added, restore the previous regex state, and rerun Update Gravity. Keep a note of the original settings so you can return to them.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the checks above do not resolve it, [ask for help](/#consult) with your Query Log status and gravity output.
