---
title: "Pi-hole Gravity Update Failed: Fix the Blocklist Download Error"
description: "Diagnose a failed Pi-hole gravity update, repair the blocklist download, verify the new list, and roll back safely if blocking stays broken."
seo_title: "Pi-hole Gravity Update Failed: Diagnose and Repair Blocklists"
seo_description: "Diagnose a failed Pi-hole gravity update, repair the blocklist download, verify the new list, and roll back safely if blocking stays broken."
keywords:
  - "pi-hole gravity update failed"
date: "2026-11-15T18:54:19+08:00"
publishDate: "2026-11-15T18:54:19+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A **pi-hole gravity update failed** message usually leaves you with an old or empty blocklist, so ads return even though DNS still resolves. The most common root cause is a download problem during `pihole -g`: the container or host cannot reach the blocklist URLs, DNS resolution inside Pi-hole is broken, or the disk is full. The second most common cause is a malformed or unreachable list entry in your adlists.

Work through the checks below in order. Each step narrows the fault before you change configuration, which matters because a failed gravity run can be caused by anything from a dead upstream mirror to a full `/etc/pihole` partition.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `pihole -g` ends with "Unable to update gravity" and a curl/wget error | Host cannot reach the list URL (DNS, proxy, firewall, TLS) | Run `curl -I` against one adlist URL from the Pi-hole host |
| Gravity completes but `gravity.db` stays the same size or count drops to zero | All lists failed to download, or adlists table is empty | `sqlite3 /etc/pihole/gravity.db "select count(*) from adlist;"` |
| Update fails with "No space left on device" | Full root or `/etc/pihole` filesystem | `df -h / /etc/pihole` |
| Fails only for one list, others succeed | Single dead or malformed list entry | Check the per-list output in `/var/log/pihole/pihole_updateGravity.log` |
| Works manually but fails on schedule | Cron job runs as a user without network or permissions | Inspect `/etc/cron.d/pihole` and the cron log |

## Reproduce the failure and read the real error

Run gravity manually so you see the full output instead of a truncated web UI message:

```bash
sudo pihole -g
```

On Pi-hole v6 the log lives at `/var/log/pihole/pihole_updateGravity.log`. On v5 it is `/var/log/pihole.log` plus the gravity output on stdout. Read the tail:

```bash
sudo tail -n 80 /var/log/pihole/pihole_updateGravity.log
```

Look for the exact failing stage: DNS lookup of the list host, TLS handshake, HTTP status code, or the SQLite write at the end. A `Could not resolve host` line points at Pi-hole's own resolver, not the list. A `403` or `404` points at the list URL. A `database is locked` or `disk I/O error` points at storage.

Confirm the host can resolve and fetch a list directly:

```bash
# Replace with a URL from your adlists table
curl -sSIL --max-time 20 https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts | head -n 5
```

If that fails, the problem is network or DNS on the Pi-hole host. If it succeeds but `pihole -g` fails, the problem is inside Pi-hole's configuration or storage.

Check the adlist table and disk space:

```bash
sqlite3 /etc/pihole/gravity.db "select id, enabled, address from adlist;"
df -h / /etc/pihole
```

## Repair the download path

Fix the layer that actually failed, in this order.

1. **DNS on the Pi-hole host.** If the host resolves through itself and its own upstream is down, gravity cannot fetch anything. Temporarily point the host's resolver at a working upstream in `/etc/resolv.conf` or your network manager, then rerun `pihole -g`. If DNS resolution is broadly broken, see [Pi-hole DNS Resolution Failed: Restore Internet After Installation](/guides/pi-hole-setup-help-pi-hole-dns-resolution-failed-1794652185-1/).
2. **Proxy or firewall.** If your network requires an HTTP proxy, set it for the gravity process and confirm outbound 443 is allowed. Corporate filters that block raw GitHub content will fail every run.
3. **Bad list entries.** Disable suspect lists in the web UI under **Lists** (v6) or **Group Management > Adlists** (v5), then rerun gravity. Re-enable one at a time to isolate the offender.
4. **Disk space.** Free space on `/` and `/etc/pihole`. Gravity writes a temporary database and swaps it in, so it needs headroom roughly equal to the current `gravity.db` size.
5. **Permissions.** Ensure `/etc/pihole` and `/etc/pihole/gravity.db` are owned by the `pihole` user and writable. A previous run as root can leave root-owned files that block the scheduled job.

If the failure is intermittent and only affects some clients, the blocklist may be fine and the real issue is client-side. Check [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/) before assuming gravity is at fault.

## Verify the repair and roll back if needed

A gravity update is only successful when three conditions hold: the command exits 0, the domain count in `gravity.db` is non-zero and close to the previous count, and a known blocked domain returns the Pi-hole sinkhole address.

```bash
sudo pihole -g; echo "exit=$?"
sqlite3 /etc/pihole/gravity.db "select count(*) from gravity;"
dig +short doubleclick.net @127.0.0.1
```

Pass condition: exit code 0, a domain count in the tens of thousands or more (depending on your lists), and `dig` returning `0.0.0.0` or your configured blocking IP. If the count dropped to zero or `dig` returns a real address, blocking is not restored.

Back up before you change lists or run a large update:

```bash
sudo cp -a /etc/pihole/gravity.db /root/gravity.db.bak
sudo cp -a /etc/pihole/adlists.list /root/adlists.list.bak 2>/dev/null || true
```

To roll back, stop the resolver, restore the database, and restart:

```bash
sudo systemctl stop pihole-FTL
sudo cp -a /root/gravity.db.bak /etc/pihole/gravity.db
sudo chown pihole:pihole /etc/pihole/gravity.db
sudo systemctl start pihole-FTL
```

If blocking still fails after a clean gravity run, the problem has moved downstream. Work through [Pi-hole Blocklist Not Loading: Restore Ad Blocking When Queries Resolve but Ads Appear](/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/) to check group assignment and client matching.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does pihole -g fail with "Unable to update gravity" but curl works?

Because gravity runs as the `pihole` user with its own environment. A proxy variable set only in your shell, a missing CA bundle, or root-owned files in `/etc/pihole` will break the job while your manual `curl` succeeds. Run the command with `sudo -u pihole` to reproduce the same context.

### Can a failed gravity update break DNS for the whole network?

No. A failed update leaves the previous `gravity.db` in place, so resolution continues. If clients lose internet at the same time, the cause is elsewhere, typically an upstream or DHCP change. See [Pi-hole Breaks Internet After Install: Fix DNS Resolution on Your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).

### How do I know which adlist is failing?

The gravity log prints each list URL before attempting it. The last URL before the error is the failing one. Disable it in the Lists page and rerun to confirm the rest complete.

### Is it safe to delete gravity.db and rebuild?

It is recoverable but you lose the current blocklist until the rebuild finishes. Back it up first, then run `pihole -g`. If the rebuild also fails, restore the backup so blocking continues while you diagnose.

## When the failure is environmental

If gravity fails repeatedly across multiple lists, the host itself may be the problem: a container with restricted egress, a router-level DNS hijack, or a VPN that drops long-lived connections. For those setups, the [diagnostic kit](/diagnostic-kit/) walks through the network path end to end. If you would rather have the environment reviewed directly, you can [book a consultation](/#consult) and bring the gravity log along.
