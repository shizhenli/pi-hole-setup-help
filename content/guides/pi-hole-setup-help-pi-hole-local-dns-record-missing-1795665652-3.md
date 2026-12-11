---
title: "Pi-hole Local DNS Record Missing: Fix Wrong or Failed Hostname Resolution"
description: "A local hostname resolves to the wrong address or not at all because the Pi-hole local DNS record is missing. Follow these checks to diagnose and restore the expected resolution."
seo_title: "Pi-hole Local DNS Record Missing: Fix Wrong or Failed Hostname Resolution"
seo_description: "A local hostname resolves to the wrong address or not at all because the Pi-hole local DNS record is missing. Follow these checks to diagnose and restore the expected resolution."
keywords:
  - "pi-hole local dns record missing"
date: 2026-12-11T11:05:47+08:00
publishDate: 2026-12-11T11:05:47+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a local hostname in Pi-hole, but it resolves to the wrong address or not at all, and you are stuck before completing a controlled diagnosis.

## Confirm the record exists and matches the client

Open the Pi-hole admin interface and go to Local DNS Records. Check that the hostname is listed exactly as you typed it, including case and any domain suffix. Confirm the IP address matches the device's current address. If the device uses DHCP and its lease changed, the record points to an old address. Update the record to the current IP and save. If the hostname is absent, the **pi-hole local dns record missing** condition is confirmed; add it now.

## Verify the query path

From a client on the same LAN, run `nslookup yourhostname` and note the server that answers. If the answer comes from the router, the client is not using Pi-hole for DNS. Check the client's DNS settings or the router's DHCP DNS handout. If Pi-hole answers but returns the wrong address, recheck the Local DNS Records entry and clear the client DNS cache with `ipconfig /flushdns` on Windows or `sudo resolvectl flush-caches` on Linux.

## Verification test

Run `nslookup yourhostname` again after saving. The answer should show the intended IP and the Pi-hole address as the server. Then open the hostname in a browser to confirm it loads.

## Rollback note

If the change makes resolution worse, remove the edited record and re-add the previous hostname and IP exactly as they were. Keep a note of the original values before saving.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the record is present and correct but clients still fail, [ask for help](/#consult) with your query output and Local DNS Records screenshot.
