---
title: "Pi-hole Conditional Forwarding Loop: Fix a Missing Local DNS Record"
description: "A local hostname resolves to the wrong address or not at all because a local DNS record is missing. Follow these checks to diagnose the pi-hole conditional forwarding loop and restore the expected record."
seo_title: "Pi-hole Conditional Forwarding Loop: Local DNS Record Missing Fix"
seo_description: "A local hostname resolves to the wrong address or not at all because a local DNS record is missing. Follow these checks to diagnose the pi-hole conditional forwarding loop and restore the expected record."
keywords:
  - "pi-hole conditional forwarding loop"
date: 2026-12-13T09:06:11+08:00
publishDate: 2026-12-13T09:06:11+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## What You Are Seeing

You are on a home LAN with Pi-hole handling DNS and your router providing DHCP, and one local hostname now resolves to the wrong address or not at all because a local DNS record is missing.

## Check the Local DNS Records Page

Open the Pi-hole admin interface and go to Local DNS Records. Look for the exact hostname that is failing. If it is absent, that alone explains the symptom. If it exists, confirm the IP address matches the device's current lease in your router's DHCP table. A stale address counts as missing for practical purposes.

## Check Conditional Forwarding

In Settings, DNS, review Conditional Forwarding. It should point to your router's LAN IP with the correct local domain, for example lan. If the domain is blank or wrong, Pi-hole cannot map short hostnames reliably. This misconfiguration is the usual cause of a **pi-hole conditional forwarding loop**, where queries bounce between Pi-hole and the router without a usable answer.

## Add the Missing Record

Add the hostname and its current IP under Local DNS Records, then save. Keep the domain suffix consistent with what clients use. Do not add duplicate entries for the same name.

## Verification Test

From a client, run nslookup hostname against the Pi-hole IP, then ping the hostname. The answer must show the expected LAN address and the ping must reach the device. Also run nslookup hostname router-ip to confirm the router agrees.

## Rollback Note

If the new record causes conflicts, delete only the entry you added and flush the client DNS cache. Pi-hole resumes its previous behavior immediately.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If the record still will not resolve after these checks, [ask for help](/#consult) with your DHCP table and Conditional Forwarding settings.
