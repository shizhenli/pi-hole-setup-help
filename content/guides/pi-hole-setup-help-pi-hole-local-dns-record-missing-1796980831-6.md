---
title: "Local Hostname Points to Wrong IP: Fix the Missing Pi-hole DNS Record"
description: "A local hostname resolves to the wrong address or not at all because a Pi-hole local DNS record is missing. Follow these steps to diagnose and restore it."
seo_title: "Pi-hole Local DNS Record Missing: Fix Wrong Hostname Resolution"
seo_description: "A local hostname resolves to the wrong address or not at all because a Pi-hole local DNS record is missing. Follow these steps to diagnose and restore it."
keywords:
  - "pi-hole local dns record missing"
date: 2026-12-17T11:05:47+08:00
publishDate: 2026-12-17T11:05:47+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You added a local hostname in Pi-hole, but another device on your LAN still gets the wrong address or no resolution at all.

## Confirm the record exists in Pi-hole

Open the Pi-hole admin console and go to Local DNS Records. Check that the hostname is listed with the exact IP you expect. If it is absent, that explains the symptom: the **pi-hole local dns record missing** entry means Pi-hole has nothing to answer with, so clients fall back to router-provided DNS or fail. Add the record, save, and restart the DNS resolver from Settings.

If the record is present, compare its IP character by character. A typo such as 192.168.1.20 instead of 192.168.1.200 will send clients to the wrong host.

## Check which DNS server the client uses

On the affected client, run `nslookup hostname` (Windows) or `dig hostname` (Linux/macOS). Read the Server line. If it shows your router's address rather than the Pi-hole IP, the client is bypassing Pi-hole. Fix the DHCP DNS handout on the router so Pi-hole is primary, then renew the client lease.

## Verify resolution

Flush the client DNS cache, then query again. The answer should return the exact IP from the Local DNS Records page, and the Server line should show the Pi-hole address. A correct answer confirms the record is now served.

## Rollback note

If you changed the record and resolution worsens, restore the previous IP or remove the entry, restart the resolver, and retest. Keep a note of the original value before editing.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the client still ignores Pi-hole after these checks, [Ask for help](/#consult) with the query output and your DHCP settings.
