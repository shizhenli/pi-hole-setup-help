---
title: "Pi-hole Whitelist Domain Not Working: Why an Allow Entry Still Blocks"
description: "Trace why an allow entry still blocks a domain: check regex denies, CNAME chains, client bypass, and cache, then verify and roll back safely."
seo_title: "Pi-hole Whitelist Domain Not Working: Fix Allow List Entry"
seo_description: "Trace why an allow entry still blocks a domain: check regex denies, CNAME chains, client bypass, and cache, then verify and roll back safely."
keywords:
  - "pi-hole whitelist domain"
date: "2026-11-14T19:35:14+08:00"
publishDate: "2026-11-14T19:35:14+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A domain you added to the allow list still returns the blocked address, or the page still fails to load. The most common root cause is not the allow entry itself but a competing rule that wins: a regex deny, a blocked parent domain, a CNAME target on a blocklist, or a client that never asked Pi-hole in the first place.

This guide walks through **pi-hole whitelist domain** troubleshooting in the order that produces answers fastest: confirm what Pi-hole actually decided, find the rule that outranked your allow entry, repair it, then verify and keep a rollback path.

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Allow entry exists, query log still shows "Blocked (regex deny)" | A regex deny matches the domain or a parent | Query Log detail pane for the matched regex |
| Allow entry exists, log shows "Blocked (exact/gravity)" | Domain is still on a subscribed blocklist and the allow entry was not applied | `pihole -q example.com` and the allow list file |
| Allow entry exists, log shows "Forwarded" but the site still fails | CNAME target or third-party subdomain is blocked | Query Log filtered by the client during page load |
| No log entry at all for the client | Client bypasses Pi-hole (hardcoded DNS, DoH, VPN, or wrong DHCP lease) | Client DNS settings and router DHCP handout |
| Works on one device, fails on another | Per-client group assignment excludes the allow entry | Group management for that client |
| Fixed for minutes, then blocked again | Stale browser/OS DNS cache or Pi-hole cache | Flush client cache, then re-query |

## Confirm what Pi-hole actually decided

The Query Log is the source of truth. Open the admin console at `http://<pi-hole-ip>/admin`, then go to **Query Log** and filter by the domain. Read the status column before changing anything.

Useful statuses and what they mean:

- **Blocked (gravity)** — the domain is on a blocklist. Your allow entry either is not saved, is in the wrong list, or the client is in a group that does not include it.
- **Blocked (regex deny)** — a regex rule matched. Regex denies are evaluated and can override an exact allow depending on configuration and rule order.
- **Blocked (exact blacklist)** — an explicit deny entry exists for that exact name.
- **Forwarded / Cache** — Pi-hole allowed the query. If the page still fails, the problem is downstream: a CNAME target, a subdomain, or the client's resolver.

From the terminal, confirm the rule set directly:

```bash
# Is the domain on any blocklist, and does an allow entry exist?
pihole -q example.com

# Show allow and deny entries (paths vary slightly by install type)
sudo grep -n "example.com" /etc/pihole/whitelist.txt 2>/dev/null
sudo grep -n "example.com" /etc/pihole/allow.txt 2>/dev/null
sudo grep -n "example.com" /etc/pihole/blacklist.txt 2>/dev/null
sudo grep -n "example.com" /etc/pihole/deny.txt 2>/dev/null

# List regex rules
sudo grep -rn "example" /etc/pihole/regex.list 2>/dev/null

# Check the FTL log for the decision trail
sudo tail -n 200 /var/log/pihole/pihole.log | grep -i example.com
```

On newer releases the allow and deny files are `allow.txt` and `deny.txt`; older installs use `whitelist.txt` and `blacklist.txt`. Check both so you do not edit a file the running FTL process ignores.

## Find the rule that outranks your allow entry

Work through these in order. Each one is a common reason an allow entry appears to do nothing.

**1. Regex deny match.** A regex such as `(^|\.)example\.com$` or a broad pattern like `ads` can match the domain or a parent. Test the pattern against the name before deleting it:

```bash
# Test a regex against a domain (grep -E mirrors PCRE closely enough for triage)
echo "sub.example.com" | grep -E '(^|\.)example\.com$'
```

If it matches, either narrow the regex or add an exact allow and confirm the allow takes precedence in your version. Broad regexes are the single most frequent cause of "the allow entry does nothing."

**2. Blocked parent domain.** Allowing `cdn.example.com` does not allow `example.com`, and blocking `example.com` can still affect subdomains that resolve through it. Check the parent with `pihole -q example.com` and allow the specific host you need rather than the whole parent.

**3. CNAME target on a blocklist.** Many sites load assets from a CNAME that points at a tracker or CDN host. Pi-hole can block the resolved target even when the original name is allowed. In the Query Log, look for the CNAME chain in the detail pane, then allow the target host explicitly.

**4. Group assignment.** If you use groups, an allow entry applies only to the groups it is assigned to. Open **Group Management > Domains**, find the allow entry, and confirm the client's group is checked. A device in a group without the allow entry will keep getting blocked.

**5. Client bypass.** If the Query Log shows no entry for the client at all, the device is not using Pi-hole. Check the client's DNS settings, any DoH/DoT configuration in the browser or OS, and the router's DHCP handout. If one device is the outlier, see [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/). If the router is handing out its own DNS, see [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/).

**6. Stale cache.** After a rule change, the client or Pi-hole may still serve the old answer. Flush the client cache and restart FTL:

```bash
sudo systemctl restart pihole-FTL
# On Windows clients
ipconfig /flushdns
# On macOS
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## Safe repair steps

Back up before editing so you can return to a known-good state.

```bash
sudo cp -a /etc/pihole /root/pihole-backup-$(date +%F-%H%M)
```

Then apply the smallest change that addresses the cause you found:

1. **Narrow or remove the offending regex** in **Group Management > Regex** (or edit `/etc/pihole/regex.list`), rather than deleting unrelated rules.
2. **Add the exact allow entry** in **Group Management > Domains** with type **Allow**, and assign it to the correct groups.
3. **Allow the CNAME target** if the Query Log shows the block landed on the resolved host.
4. **Fix the client or DHCP path** if the device never reached Pi-hole.
5. **Reload rules** so FTL picks up the change:

```bash
pihole reloaddns
sudo systemctl restart pihole-FTL
```

### Verification pass condition

The repair is complete only when all of these hold:

- The Query Log shows the domain as **Forwarded** or **Cache** for the affected client, with no block status.
- `pihole -q example.com` no longer lists the domain as blocked for that client's group.
- The page or application loads on the affected device after a cache flush.
- A second query from a different device in the same group also resolves, confirming the rule applies broadly and not just to one cached session.

If any check fails, return to the Query Log and re-read the status; do not stack more allow entries on top of an unresolved conflict.

### Rollback

If the change causes new failures, restore the backup and reload:

```bash
sudo rm -rf /etc/pihole
sudo cp -a /root/pihole-backup-YYYY-MM-DD-HHMM /etc/pihole
pihole reloaddns
sudo systemctl restart pihole-FTL
```

Confirm resolution returns to the pre-change state before investigating further. If the environment has multiple VLANs, per-client groups, or upstream forwarders, the [diagnostic kit](/diagnostic-kit/) covers the collection steps that make those cases tractable.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does my allow entry not override a blocklist entry?

Usually because the allow entry is not assigned to the client's group, or a regex deny is matching the domain and taking precedence. Check the Query Log status first: "Blocked (regex deny)" points at a regex, while "Blocked (gravity)" points at a blocklist entry the allow did not cover.

### Do I need to allow subdomains separately?

Yes. Allowing `example.com` does not automatically allow `cdn.example.com` or a CNAME target. Add each host the page actually requests, using the Query Log to see which names were blocked during load.

### Why did the fix stop working after a while?

Either a gravity update re-added a blocklist entry, a client cache served the old answer, or a scheduled list refresh changed the matched rule. Re-check `pihole -q` and the Query Log after each gravity run. If the update itself is failing, see [Pi-hole Gravity Update Failed: Restore Ad Blocking After a Failed Update](/guides/pi-hole-setup-help-pi-hole-gravity-update-failed-1794652196-4/).

### The allow entry works on my laptop but not my phone. Why?

The phone is likely in a different group, using a different DNS server, or resolving through a private DNS/DoH setting that bypasses Pi-hole. Confirm the phone's DNS points at Pi-hole and that its group includes the allow entry.

If the conflict persists after these checks, the [consultation option](/#consult) is available for environments with layered DNS, multiple subnets, or managed clients.
