---
title: "Gravity Update Failed and Ads Are Back: A Step-by-Step Recovery"
description: "Ads are back after a failed gravity update? Follow these checks to diagnose the failure and restore Pi-hole's blocking without breaking DNS."
seo_title: "Gravity Update Failed and Ads Are Back: A Step-by-Step Recovery"
seo_description: "Ads are back after a failed gravity update? Follow these checks to diagnose the failure and restore Pi-hole's blocking without breaking DNS."
keywords:
  - "pi-hole gravity update failed"
date: 2026-12-02T09:05:54+08:00
publishDate: 2026-12-02T09:05:54+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

**pi-hole gravity update failed**. You're on a home LAN with router-provided DNS, and after a gravity update failed, queries still resolve but known ad domains are no longer blocked. This article walks through one specific failure: the gravity database didn't rebuild, so Pi-hole has no blocklists loaded.

## Check the gravity database state

SSH into your Pi-hole and run:

```
pihole -g
```

Read the output carefully. If you see `[✗] Downloading lists`, `database is locked`, or `Permission denied` on `/etc/pihole/gravity.db`, the update never completed. A successful run ends with `[✓] Gravity update complete` and a non-zero domain count.

Next, inspect the database directly:

```
sqlite3 /etc/pihole/gravity.db "SELECT COUNT(*) FROM gravity;"
```

If the count is 0 or the command errors, the blocklist table is empty—this confirms the failure. If the count is healthy but ads still load, the issue is client DNS, not gravity.

## Fix the failed update

If the database is locked, stop the resolver briefly:

```
sudo systemctl stop pihole-FTL
sudo pihole -g
sudo systemctl start pihole-FTL
```

If permissions are wrong, correct ownership:

```
sudo chown pihole:pihole /etc/pihole/gravity.db
```

Then rerun `pihole -g` and confirm the success line and a non-zero domain count.

## Verification test

From a client, query a known ad domain:

```
nslookup doubleclick.net 192.168.1.10
```

Replace the IP with your Pi-hole address. A response of `0.0.0.0` or your Pi-hole IP means blocking is restored. A public IP means the client is bypassing Pi-hole—check the router's DNS handout.

## Rollback note

Before editing, copy the database: `sudo cp /etc/pihole/gravity.db /root/gravity.db.bak`. If the fix worsens resolution, restore it and restart pihole-FTL. If the update still fails after these steps, [ask for help](/#consult) with the full `pihole -g` output.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
