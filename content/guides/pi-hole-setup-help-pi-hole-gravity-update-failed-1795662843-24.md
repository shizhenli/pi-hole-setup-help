---
title: "Pi-hole Gravity Update Failed: Fix Ad Blocking Without Breaking DNS"
description: "Queries resolve but ads are no longer blocked after a gravity update failure? Follow these exact checks to restore Pi-hole ad blocking on your home LAN."
seo_title: "Pi-hole Gravity Update Failed: Fix Ad Blocking Without Breaking DNS"
seo_description: "Queries resolve but ads are no longer blocked after a gravity update failure? Follow these exact checks to restore Pi-hole ad blocking on your home LAN."
keywords:
  - "pi-hole gravity update failed"
date: 2026-12-09T09:06:03+08:00
publishDate: 2026-12-09T09:06:03+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

## Troubleshooting

You ran a gravity update, it failed, and now known ad domains resolve instead of being blocked on your home LAN. Start by confirming the gravity database is actually the problem, not DNS. From a client, run `nslookup doubleclick.net 192.168.1.10` using your Pi-hole IP. If it returns a normal public address, Pi-hole is answering but its blocklists are empty or stale. Next, SSH into the Pi-hole and run `pihole -g` in the foreground. Read the final lines: a successful run ends with "Gravity Done" and a nonzero domain count. If you see "database is locked" or a download error, the update failed and left the gravity database incomplete. Check disk space with `df -h /`; above 90 percent used is a common cause. Also run `pihole -q doubleclick.net` to see whether the domain appears in any active list. No result means the list did not load. If the failure is a locked database, stop the resolver briefly with `pihole restartdns stop`, rerun `pihole -g`, then start it with `pihole restartdns start`. If a list URL is unreachable, disable that one list in the web interface and rerun gravity. This is where a **pi-hole gravity update failed** message usually points to a single broken source rather than a full outage. After the update completes, verify with `pihole -q doubleclick.net`; it should now show the matching list and domain. Then retest from the client with `nslookup doubleclick.net 192.168.1.10`; it should return 0.0.0.0 or your Pi-hole address. If you changed list settings and blocking still fails, re-enable the original list and restore your previous gravity backup from `/etc/pihole/` before making further changes. If these checks do not restore blocking, [ask for help](/#consult).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
