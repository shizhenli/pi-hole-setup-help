---
title: "Pi-hole Gravity Update Failed: Restore Ad Blocking on Your LAN"
description: "Troubleshoot a failed Pi-hole gravity update that leaves known ad domains unblocked. Step-by-step checks, verification, and recovery."
seo_title: "Pi-hole Gravity Update Failed: Fix Ad Blocking"
seo_description: "Troubleshoot a failed Pi-hole gravity update that leaves known ad domains unblocked. Step-by-step checks, verification, and recovery."
keywords:
  - "pi-hole gravity update failed"
date: 2026-12-15T11:05:47+08:00
publishDate: 2026-12-15T11:05:47+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

You are on a home LAN with router-provided DNS, and after a **pi-hole gravity update failed**, queries still resolve but known ad domains are no longer blocked. This article fixes that specific failure.

## Check the gravity database and update log

SSH into your Pi-hole and run `pihole -g`. Read the final lines. If you see `database is locked` or `unable to update gravity`, the blocklist database did not refresh. Next, check disk space with `df -h /etc/pihole`. If usage is above 90%, the update cannot write the new database. Also run `ls -lh /etc/pihole/gravity.db`. A size of 0 bytes or a timestamp older than your last update confirms the failure.

## Clear the lock and retry

Stop the blocking engine: `pihole disable`. Remove stale lock files: `sudo rm -f /etc/pihole/gravity.db-journal /etc/pihole/gravity.db-wal`. Then run `pihole -g` again. If it completes with `Gravity update completed`, re-enable blocking with `pihole enable`.

## Verification test

From a client, run `nslookup doubleclick.net` and `nslookup google.com`. The first should return 0.0.0.0 or your Pi-hole IP; the second should resolve normally. Then open a page with known ads and confirm they are blocked. If doubleclick.net still resolves, the client may be using router DNS directly; check that the router hands out only the Pi-hole IP.

## Rollback note

If the retry fails, restore the previous database: `sudo cp /etc/pihole/gravity.db.bak /etc/pihole/gravity.db` (if a backup exists) and run `pihole restartdns`. This returns you to the last working blocklist while you investigate.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

If these steps do not restore blocking, [Ask for help](/#consult) with your `pihole -g` output and disk usage.
