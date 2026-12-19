---
title: "Pi-hole Breaks Internet After Install: Fix LAN DNS Resolution"
description: "Diagnose why Pi-hole breaks internet after install, check upstream DNS and DHCP settings, then repair or roll back safely with clear verification steps."
seo_title: "Pi-hole Breaks Internet After Install: Restore LAN DNS Fast"
seo_description: "Diagnose why Pi-hole breaks internet after install, check upstream DNS and DHCP settings, then repair or roll back safely with clear verification steps."
keywords:
  - "pi-hole breaks internet after install"
date: "2026-11-15T18:54:19+08:00"
publishDate: "2026-11-15T18:54:19+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

When **pi-hole breaks internet after install**, the usual cause is not a broken Pi-hole service but a DNS handoff problem: clients are pointed at the Pi-hole host while that host has no working upstream resolver, or the router is still handing out a different DNS server. The result looks like a total outage because every page load starts with a DNS lookup that never completes.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| All devices lose internet right after the router DNS change | Pi-hole host has no reachable upstream DNS | Run `dig @127.0.0.1 example.com` on the Pi-hole host |
| Pi-hole host itself browses fine, other devices fail | Router still hands out its own DNS via DHCP | Inspect the DHCP DNS handout on the router |
| Some devices work, one or two fail | Static DNS set on the failing device | Check the device's manual DNS settings |
| Queries appear in the Pi-hole log but never resolve | Upstream timeout or blocked port 53 | Check `pihole.log` for `SERVFAIL` or timeouts |
| Local hostnames stop resolving | Conditional forwarding misconfigured | Review conditional forwarding in Pi-hole settings |

## Confirm the failure before changing anything

Work from the Pi-hole host first. If the host cannot resolve, no client behind it will.

```bash
# On the Pi-hole host
systemctl status pihole-FTL --no-pager
pihole status
cat /etc/resolv.conf

dig @127.0.0.1 example.com +short
dig @1.1.1.1 example.com +short
```

Interpret the output plainly:

- `dig @127.0.0.1` fails but `dig @1.1.1.1` succeeds: Pi-hole is running but its upstream resolver is wrong or unreachable.
- Both fail: the host has no outbound DNS or no route to the internet. Fix networking before touching Pi-hole.
- `/etc/resolv.conf` points to `127.0.0.1` and the host has no other resolver: expected on a Pi-hole host, but it means Pi-hole must have a valid upstream.

Next, check the query log for what clients are actually asking:

```bash
sudo tail -n 50 /var/log/pihole/pihole.log
sudo grep -iE "SERVFAIL|timeout|refused" /var/log/pihole/pihole.log | tail -n 20
```

Then verify the DHCP handout from a client. On Windows use `ipconfig /all`; on macOS or Linux use `scutil --dns` or `resolvectl status`. If the listed DNS server is the router and not the Pi-hole IP, the router is still overriding your change. That specific case is covered in [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/).

## Repair steps that keep the network usable

1. Set a known-good upstream in the Pi-hole admin UI under **Settings > DNS**. Choose at least two providers, for example `1.1.1.1` and `9.9.9.9`, and save.
2. If the host itself cannot reach the internet, temporarily set a manual resolver on the host so you can finish configuration:

```bash
sudo cp /etc/resolv.conf /etc/resolv.conf.bak
sudo sh -c 'echo "nameserver 1.1.1.1" > /etc/resolv.conf'
```

3. Restart the resolver and confirm local resolution:

```bash
sudo systemctl restart pihole-FTL
dig @127.0.0.1 example.com +short
```

4. Only after the host resolves, point clients at the Pi-hole IP. Prefer changing the DHCP DNS handout on the router rather than editing each device. If you must test first, follow [Test Pi-hole on One Device and Restore the Original DNS](/guides/pi-hole-setup-help/).
5. If local names such as `nas.lan` stop resolving, review conditional forwarding settings rather than adding static records blindly. The loop pattern is described in [Pi-hole Conditional Forwarding Loop: Fix Missing Local DNS Records](/guides/pi-hole-setup-help-pi-hole-conditional-forwarding-loop-1794660098-8/).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Verification pass condition

Treat the repair as complete only when all of these hold:

- `dig @127.0.0.1 example.com +short` on the Pi-hole host returns an IP address.
- A client device shows the Pi-hole IP as its DNS server in `ipconfig /all` or `resolvectl status`.
- A client can load a normal website and the query appears in the Pi-hole log.
- No `SERVFAIL` or timeout entries appear in the last 50 lines of `pihole.log` during a fresh page load.

If queries resolve but ads still appear, the problem has shifted to blocklists; see [Pi-hole Blocklist Not Loading: Restore Ad Blocking When Queries Resolve but Ads Appear](/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/).

## Backup and rollback procedure

Before making further changes, capture the current state:

```bash
sudo cp /etc/pihole/setupVars.conf /etc/pihole/setupVars.conf.bak
sudo cp /etc/pihole/pihole.toml /etc/pihole/pihole.toml.bak 2>/dev/null || true
pihole -a -t > ~/pihole-teleporter-backup.tar.gz
```

To roll back, restore the router's original DHCP DNS handout first, then restore the Pi-hole configuration files and restart the service. If the host's resolver file was edited, restore it with `sudo cp /etc/resolv.conf.bak /etc/resolv.conf`. Rolling back the router handout is the fastest way to restore internet for every device while you investigate.

For environments with multiple VLANs, managed switches, or a separate DHCP server, the interaction between DNS and routing is harder to isolate from a single host. The [diagnostic kit](/diagnostic-kit/) covers those layouts, and you can [request a review of your setup](/#consult) if the rollback path is unclear.

## FAQ

### Why does Pi-hole break internet on all devices but not on the Pi-hole host?

The host resolves through its own loopback resolver, while clients depend on the router's DHCP handout. If the handout still lists the router or an old DNS server, clients bypass Pi-hole or fail. Check the DHCP DNS setting on the router before changing Pi-hole.

### Can I fix this by editing /etc/resolv.conf on the Pi-hole host?

Only as a temporary step. Pi-hole expects the host to use `127.0.0.1`, and many systems overwrite `resolv.conf` on reboot. The durable fix is a valid upstream DNS entry in the Pi-hole admin UI under Settings > DNS.

### What does SERVFAIL in pihole.log mean after installation?

It means Pi-hole accepted the query but could not get an answer from its upstream. Common causes are an unreachable upstream IP, a firewall blocking outbound port 53, or a VPN or container network that intercepts DNS traffic. Test the upstream directly with `dig @<upstream> example.com`.

### How do I restore internet immediately while I troubleshoot?

Change the router's DHCP DNS handout back to its original value or to a public resolver, then renew leases on clients. This restores connectivity without uninstalling Pi-hole, and you can reapply the Pi-hole DNS setting once the host resolves correctly.
