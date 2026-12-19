---
title: "Pi-hole Device Not Using DNS: One Client Still Bypasses Filtering"
description: "Trace why a single device skips Pi-hole, confirm it with query logs and client DNS settings, then repair it with a tested rollback path."
seo_title: "Pi-hole Device Not Using DNS: Find and Fix the Bypassing Client"
seo_description: "Trace why a single device skips Pi-hole, confirm it with query logs and client DNS settings, then repair it with a tested rollback path."
keywords:
  - "pi-hole device not using dns"
date: "2026-11-14T19:35:14+08:00"
publishDate: "2026-11-14T19:35:14+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A single device that keeps resolving ads while everything else on the LAN is filtered is almost always a client-side DNS setting, not a Pi-hole fault. The device is either holding a static DNS server, using a per-connection override, or running an encrypted resolver that never touches port 53. When **pi-hole device not using dns** is the symptom, the fastest path is to prove the bypass from the Pi-hole query log, then fix the client rather than the server.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Device shows no queries in Pi-hole at all | Static DNS, VPN, or DoH/DoT on the device | Client network settings and browser secure DNS |
| Queries appear, but ads still load | Cached answers or a second resolver on a different interface | `pihole -q` for the domain and the client's active resolver |
| Only one OS or one app bypasses | Per-app DNS or per-profile configuration | App-level DNS settings, split-tunnel VPN |
| Device works on Wi-Fi but not Ethernet (or reverse) | Different adapter DNS or a second DHCP scope | `ipconfig /all` or `resolvectl status` per interface |
| Queries hit Pi-hole from the router's IP only | Router is forwarding, client identity is hidden | Router DHCP DNS handout |

## Confirm the bypass before changing anything

Start on the Pi-hole host. The query log is the ground truth: if the device's IP never appears, the traffic is not reaching Pi-hole. Open the web admin at `http://<pi-hole-ip>/admin` and go to **Query Log**, then filter by the client IP. On the command line, the same data lives in `/var/log/pihole/pihole.log` (older installs use `/var/log/pihole.log`).

```bash
# Watch live queries from one client while you reproduce the problem
sudo tail -f /var/log/pihole/pihole.log | grep '192.168.1.57'

# Check whether Pi-hole has an answer for a specific domain
pihole -q doubleclick.net

# Confirm the Pi-hole host itself resolves through its own listener
dig @127.0.0.1 example.com +short
```

Now reproduce on the affected device. Load a page with known ad domains, then watch the log. Three outcomes matter:

- **No lines at all.** The device is not sending DNS to Pi-hole. Move to the client checks below.
- **Lines appear, but ads still render.** The device may be using a cached answer, a second resolver, or a browser-level DoH endpoint. Flush the client DNS cache and retest.
- **Lines appear with the router's IP as the client.** The router is forwarding on the device's behalf. That is a DHCP handout problem, covered in [Router DNS Settings Override Pi-hole: Fix DHCP Handout](/guides/pi-hole-setup-help-pi-hole-router-dns-settings-1794652200-5/).

On the client, identify the resolver actually in use:

```bash
# Windows
ipconfig /all
nslookup example.com

# macOS / Linux
scutil --dns | grep nameserver
resolvectl status
cat /etc/resolv.conf
```

If the listed nameserver is not the Pi-hole IP, you have found the cause. If it is the Pi-hole IP but the log stays empty, suspect a VPN client, a browser's secure DNS setting, or a firewall rule redirecting port 53.

## Repair the client, then verify

Work from the least invasive change upward, and change one thing at a time.

1. **Clear the client DNS cache.** Windows: `ipconfig /flushdns`. macOS: `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`. Linux with systemd-resolved: `sudo resolvectl flush-caches`.
2. **Remove static DNS on the adapter.** Set the interface to obtain DNS automatically so it takes the DHCP handout, or set the Pi-hole IP manually as the only resolver. Do not list a public resolver as a secondary; it will be used whenever Pi-hole is slow.
3. **Disable per-connection overrides.** On Windows, check each adapter under **Settings > Network & Internet** and the legacy **Network Connections** panel. On macOS, check **System Settings > Network > Details > DNS** for every service, including Thunderbolt and USB adapters.
4. **Turn off browser secure DNS** for the test. In Chrome and Edge this is **Settings > Privacy and security > Security > Use secure DNS**. Firefox uses **Settings > Privacy & Security > DNS over HTTPS**. If the device must keep DoH, point it at a resolver you control rather than disabling it permanently.
5. **Check VPN and mobile hotspot clients.** A split-tunnel VPN often pushes its own DNS. Disconnect the VPN, flush the cache, and retest to isolate it.
6. **Re-check the DHCP scope** if the device is wireless and the router hands out its own address as DNS. The DHCP conflict guide linked above covers that repair.

If the device still ignores Pi-hole after these steps, the problem may be broader than one client. [Pi-hole Not Blocking Ads: Diagnose Before You Change Anything](/guides/pi-hole-setup-help-pi-hole-not-blocking-ads-1794645816-1/) walks through server-side causes such as a stalled gravity list, and [Pi-hole Blocklist Not Loading: Restore Ad Blocking When Queries Resolve but Ads Appear](/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/) covers a blocklist that silently stopped loading.

### Verification pass condition

The repair is complete when all of the following are true at the same time:

- The device's IP appears in the Pi-hole Query Log within seconds of loading a test page.
- A known blocked domain returns the Pi-hole sinkhole address from the device: `nslookup doubleclick.net` returns `0.0.0.0` or the configured blocking IP.
- The ad-heavy test page renders without the previously observed ads after a cache flush.
- The device still reaches ordinary sites, confirming you did not break resolution while removing the bypass.

If any condition fails, do not stack more changes. Return to the triage table and re-check which signal you are actually seeing.

### Backup and rollback

Before editing client DNS, record the current values. Screenshot the adapter DNS panel or save the output of `ipconfig /all` and `resolvectl status` to a text file. On the Pi-hole host, take a configuration backup so server-side changes can be reversed:

```bash
pihole -a -t /root/pihole-backup-$(date +%F).tar.gz
```

To roll back a client, restore the recorded DNS servers, flush the cache again, and confirm the device resolves normally. To roll back Pi-hole settings, restore the teleporter archive from **Settings > Teleporter** in the web admin. Keep the backup until the device has run cleanly for a full day.

## FAQ

### Why does only one device bypass Pi-hole while others are filtered?

Because DNS settings are per device and per interface. A static entry, a VPN profile, a browser DoH setting, or a second network adapter can override the DHCP handout on that machine alone. Confirm it by filtering the Pi-hole query log for that device's IP; an empty result means the traffic never arrived.

### The device shows queries in Pi-hole but ads still appear. What now?

Check for cached answers first by flushing the client DNS cache, then verify the domain is actually on a loaded blocklist with `pihole -q`. If the query is logged and answered with a real IP, the blocklist entry is missing or gravity has not reloaded. Also check whether the browser is using its own secure DNS resolver, which bypasses the system resolver entirely.

### Does a VPN or mobile hotspot break Pi-hole filtering?

Often, yes. Many VPN clients push their own DNS servers, and phone hotspots frequently hand out the carrier resolver. Disconnect the VPN or hotspot, flush the cache, and retest. If filtering returns, configure the VPN to use the Pi-hole address or disable split-tunnel DNS for that profile.

### Should I set a public DNS server as a secondary on the client?

No. A secondary public resolver is contacted whenever Pi-hole is slow or briefly unreachable, which produces intermittent bypasses that are hard to reproduce. Use the Pi-hole IP as the only resolver, and fix Pi-hole availability separately if it is dropping queries.

## When the single-device fix is not enough

If several devices bypass Pi-hole, or the network has VLANs, multiple DHCP servers, or managed switches, the cause is usually infrastructure rather than one client. [Pi-hole DNS Resolution Failed: Restore Internet After Installation](/guides/pi-hole-setup-help-pi-hole-dns-resolution-failed-1794652185-1/) covers server-side resolution failures, and the [diagnostic kit](/diagnostic-kit/) is the right starting point for complex environments where you need to map every resolver on the LAN. If you would rather have the topology reviewed directly, you can [book a consultation](/#consult).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
