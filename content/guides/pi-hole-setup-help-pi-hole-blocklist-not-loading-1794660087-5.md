---
title: "Pi-hole Blocklist Not Loading: Fix Empty Gravity Lists Safely"
description: "Diagnose why Pi-hole blocklists stay empty or fail to download, rebuild gravity safely, and verify blocking with a rollback plan before you change DNS."
seo_title: "Pi-hole Blocklist Not Loading: Rebuild Gravity and Verify Lists"
seo_description: "Diagnose why Pi-hole blocklists stay empty or fail to download, rebuild gravity safely, and verify blocking with a rollback plan before you change DNS."
keywords:
  - "pi-hole blocklist not loading"
date: "2026-11-16T10:04:56+08:00"
publishDate: "2026-11-16T10:04:56+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Pi-hole resolves queries normally but ads still appear, and the blocklist page shows zero domains or a list that never finishes downloading. The most common root cause is a failed or incomplete gravity run — the blocklist database was never rebuilt, so the filter engine has nothing to match against even though DNS itself is healthy.

This guide walks through confirming that **pi-hole blocklist not loading** is a gravity problem rather than a DNS routing problem, then repairing it with a backup you can roll back.

## Quick triage: which failure are you actually looking at?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Blocklist page shows 0 domains or a stale count | Gravity never completed after install or update | `pihole -g` output and `/var/log/pihole/pihole.log` |
| Gravity update hangs on one list, then aborts | Unreachable list URL, TLS failure, or DNS on the Pi itself | `curl -I` the list URL from the Pi-hole host |
| Lists download but blocking still fails | Client bypassing Pi-hole, or a whitelist/regex override | Query log source IP for the affected device |
| Blocklist count looks right, ads still load | Ads served from domains not on any subscribed list | Query log for the ad domain and its actual hostname |
| Gravity fails only after a Pi-hole upgrade | Disk full, permissions on `/etc/pihole`, or broken SQLite file | `df -h` and `ls -l /etc/pihole/gravity.db` |

## Confirm the failure is gravity, not DNS routing

Before touching blocklists, prove that the device in question is actually sending queries to Pi-hole. If a client uses a hardcoded DNS server or the router hands out a different resolver, no blocklist will ever apply to it. Check the query log for the affected device's IP; if you see no entries at all, work through [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/) first and come back here afterward.

If queries do arrive but nothing is blocked, the filter database is the suspect. Run the gravity update manually and read the output rather than trusting the web UI spinner:

```bash
# Run gravity in the foreground and capture the full output
pihole -g 2>&1 | tee /tmp/gravity-run.log

# Check the resulting database size and domain count
ls -lh /etc/pihole/gravity.db
sqlite3 /etc/pihole/gravity.db "SELECT COUNT(*) FROM gravity;"

# Confirm the Pi itself can resolve and reach the list hosts
dig raw.githubusercontent.com +short
curl -sI https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts | head -n 5
```

A healthy run ends with a summary line reporting the number of domains added and the total in the database. If the count is zero, or the run stops with a download error, the problem is upstream of the filter engine: the Pi cannot fetch the lists.

## Read the logs to find the failing list

Gravity writes its progress to the terminal and to the Pi-hole log. The lines that matter are the per-list download results and any `[i]` or `[✗]` markers.

```bash
# Recent gravity and FTL activity
tail -n 200 /var/log/pihole/pihole.log

# If you run the containerised install, use the container logs instead
docker logs pihole --tail 200
```

Common failure signatures and what they mean:

- **`Could not resolve host`** — the Pi-hole host's own DNS is broken. Fix resolution first; see [Pi-hole DNS Resolution Failed: Restore Internet After Installation](/guides/pi-hole-setup-help-pi-hole-dns-resolution-failed-1794652185-1/).
- **`SSL certificate problem`** — clock skew or a missing CA bundle on the host. Check `date` and `timedatectl`.
- **`No space left on device`** — the gravity database cannot be written. Check `df -h /etc/pihole`.
- **A single list timing out while others succeed** — remove or replace that list URL; one dead source can abort the whole run on older versions.
- **`database is locked`** — another process (often a second gravity run or a backup job) holds the SQLite file.

## Safe repair sequence

Work in this order so you can tell which change fixed the problem.

1. **Back up the current state.** Copy the configuration and database before any repair:

```bash
sudo mkdir -p /root/pihole-backup
sudo cp -a /etc/pihole /root/pihole-backup/etc-pihole-$(date +%F)
sudo cp -a /etc/dnsmasq.d /root/pihole-backup/dnsmasq-$(date +%F)
```

2. **Free disk space if needed.** Gravity needs room for a temporary database roughly the size of the final one. Clear old logs with `sudo pihole flush` only after you have copied the logs you need.
3. **Fix host resolution.** Confirm `dig` and `curl` work from the Pi-hole host itself. If they do not, repair `/etc/resolv.conf` or the container's DNS setting before retrying gravity.
4. **Prune suspect lists.** In the web UI under **Lists**, disable any list that failed to download, then re-run `pihole -g`. Re-enable lists one at a time to isolate the offender.
5. **Rebuild from scratch if the database is corrupt.** Stop the resolver, move the database aside, and regenerate:

```bash
sudo systemctl stop pihole-FTL
sudo mv /etc/pihole/gravity.db /etc/pihole/gravity.db.broken
sudo pihole -g
sudo systemctl start pihole-FTL
```

6. **Restart the resolver** with `sudo systemctl restart pihole-FTL` and reload the admin page.

### Verification pass condition

The repair is complete only when all of the following hold:

- `pihole -g` exits with a summary showing a non-zero domain total.
- `sqlite3 /etc/pihole/gravity.db "SELECT COUNT(*) FROM gravity;"` returns a number consistent with your subscribed lists.
- A known ad domain returns `0.0.0.0` or the Pi-hole IP: `dig @<pi-hole-ip> doubleclick.net +short`.
- The query log shows that lookup as **blocked** with the client's real IP as the source.

If the count is correct but the domain still resolves, the block is being overridden — check the whitelist and regex entries before assuming gravity failed again.

### Rollback

If the rebuild makes things worse, restore the backup and restart:

```bash
sudo systemctl stop pihole-FTL
sudo rm -rf /etc/pihole
sudo cp -a /root/pihole-backup/etc-pihole-<date> /etc/pihole
sudo systemctl start pihole-FTL
```

Keep the backup until you have confirmed blocking works from at least two client devices.

## When the list loads but ads still appear

A populated database does not guarantee every ad is blocked. Ad networks rotate hostnames, and some ads are served first-party from the site's own domain. Open the query log, filter by the affected client, and look for the domain the browser actually requested. If it is absent from the database, add a list that covers it or create a regex entry. If the domain is present but permitted, review your allow list and any regex exceptions.

For a structured pass over the remaining causes, see [Pi-hole Not Blocking Ads: Diagnose Before You Change Anything](/guides/pi-hole-setup-help-pi-hole-not-blocking-ads-1794645816-1/). If gravity keeps failing after a version upgrade, the upgrade-specific steps in [Pi-hole Gravity Update Failed: Restore Ad Blocking After a Failed Update](/guides/pi-hole-setup-help-pi-hole-gravity-update-failed-1794652196-4/) cover the migration cases.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does Pi-hole show zero domains after a fresh install?

Gravity has not completed successfully. The installer runs it once, but if the host had no working DNS at that moment the download failed silently. Run `pihole -g` manually and read the output; fix whatever error appears before retrying.

### Can a single broken blocklist stop all the others from loading?

Yes, on some versions a list that times out or returns an error aborts the run. Disable the failing list in the web UI, re-run gravity, then re-enable lists one at a time to find the culprit.

### Does a full disk cause the blocklist to stop loading?

It does. Gravity builds a temporary database before swapping it in, so it needs free space beyond the current file size. Check `df -h /etc/pihole`; if usage is near capacity, clear old logs and retry.

### Why do ads return right after a gravity update?

Either the update failed and the old database was left in place, or the client stopped using Pi-hole. Confirm the domain count, then check the query log for the client's IP to see whether its requests are reaching the Pi-hole host at all.

## Escalation

If gravity fails repeatedly with no clear log error, or you run Pi-hole behind a VPN, container network, or split-horizon DNS setup, the checks in the [diagnostic kit](/diagnostic-kit/) cover the environment-specific cases. For hands-on help with a stubborn deployment, you can [book a session](/#consult) and walk through the logs together.
