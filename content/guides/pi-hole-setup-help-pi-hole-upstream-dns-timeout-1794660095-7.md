---
title: "Pi-hole Upstream DNS Timeout: Why Queries Stall After Install"
description: "Trace Pi-hole upstream DNS timeouts to the real cause, apply a safe repair, and verify resolution with a rollback path if the change fails."
seo_title: "Pi-hole Upstream DNS Timeout: Diagnose Stalled Queries"
seo_description: "Trace Pi-hole upstream DNS timeouts to the real cause, apply a safe repair, and verify resolution with a rollback path if the change fails."
keywords:
  - "pi-hole upstream dns timeout"
date: "2026-11-16T12:17:47+08:00"
publishDate: "2026-11-16T12:17:47+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

If Pi-hole answers some queries but others hang for several seconds and then fail, the problem is usually upstream: the forwarder Pi-hole is configured to use is unreachable, refused, or too slow to reply. A **pi-hole upstream dns timeout** is a forwarding failure, not a filtering failure, and it is the most common reason a fresh install looks like it broke the internet.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| All queries time out, LAN and local host both | Upstream unreachable from the Pi-hole host (firewall, wrong subnet, dead resolver) | `dig @127.0.0.1 example.com` on the Pi-hole host, then `dig @<upstream> example.com` |
| Only some domains time out, others resolve fast | One of several upstream servers is down or rate-limiting | Compare per-server response times in the query log |
| Timeouts began after editing `/etc/pihole/setupVars.conf` or the web UI | Upstream list contains a typo, a private IP, or a DoH/DoT endpoint Pi-hole cannot use | Read `PIHOLE_DNS_` lines in `setupVars.conf` |
| Local names fail, public names work | Conditional forwarding pointing at a router that does not answer on that port | Check the conditional forwarding settings and the router's DNS listener |
| Timeouts only from client devices, not from the Pi-hole host | Client is bypassing Pi-hole or hitting a second resolver | Confirm the DHCP handout and per-device DNS |
| `SERVFAIL` in the log rather than a timeout | Upstream answered with an error, often DNSSEC validation | Check `dnsmasq` log lines for `SERVFAIL` and DNSSEC settings |

## Reproduce the timeout before changing anything

Work on the Pi-hole host first. If the host itself cannot resolve, no client fix will help.

```bash
# 1. Does Pi-hole's own resolver answer?
dig @127.0.0.1 example.com +stats

# 2. Ask each configured upstream directly, bypassing Pi-hole
dig @1.1.1.1 example.com +stats
dig @9.9.9.9 example.com +stats

# 3. Watch the forwarder in real time while a client retries
sudo tail -f /var/log/pihole/pihole.log | grep -E "forwarded|reply|timeout"
```

On older installs the log path is `/var/log/pihole.log`. In the web UI, the same information appears under **Query Log**, filtered by status. A timeout shows as a query with no reply, or a `reply error is REFUSED` / `no servers could be reached` line from `dig`.

Next, confirm what Pi-hole is actually configured to forward to. The authoritative file is `/etc/pihole/setupVars.conf`; look for every `PIHOLE_DNS_` entry. The web UI equivalent is **Settings > DNS**, where the upstream checkboxes and custom fields live. If the list contains an address on your own LAN that is not a working resolver, or a hostname that only resolves through Pi-hole itself, you have found the loop or dead-end causing the timeout.

Finally, check whether the host can reach the upstream at all:

```bash
ip route get 1.1.1.1
sudo ss -lunp | grep ':53'
sudo ufw status 2>/dev/null || sudo nft list ruleset 2>/dev/null | head -40
```

If `ip route get` shows no route, or the firewall drops outbound UDP 53, the timeout is a network problem, not a Pi-hole problem. Some networks and ISPs block outbound port 53 entirely; in that case you need an upstream that answers on a permitted path, or a local recursive resolver.

## Safe repair, verification, and rollback

Back up before editing. Two files matter:

```bash
sudo cp /etc/pihole/setupVars.conf /etc/pihole/setupVars.conf.bak
sudo cp /etc/dnsmasq.d/01-pihole.conf /etc/dnsmasq.d/01-pihole.conf.bak
```

Then apply one change at a time:

1. **Reduce the upstream list to two known-good resolvers** in **Settings > DNS**, for example one public resolver plus one alternative. Remove any LAN address that is not a confirmed working DNS server.
2. **Save and restart the resolver** with `pihole restartdns`. A restart is required; the web UI save alone does not always reload the forwarder.
3. **Re-test from the host** with `dig @127.0.0.1 example.com +stats`. Repeat three times and confirm each query returns in well under a second with `status: NOERROR`.
4. **Re-test from a client** with `nslookup example.com <pi-hole-ip>` and then a normal browser load.

**Pass condition:** every query in the Pi-hole log for a known-good domain shows a reply, `dig` reports `NOERROR` with a query time under roughly 100 ms on a normal connection, and a client resolves both a public domain and a local hostname without a multi-second stall. If any of those still fail, do not proceed to further edits — revert and re-diagnose.

**Rollback:** restore the backups and restart:

```bash
sudo cp /etc/pihole/setupVars.conf.bak /etc/pihole/setupVars.conf
sudo cp /etc/dnsmasq.d/01-pihole.conf.bak /etc/dnsmasq.d/01-pihole.conf
pihole restartdns
```

If clients lost internet entirely during the change, point one device's DNS back to the router temporarily so you can keep working. The procedure for that is covered in [Pi-hole Breaks Internet After Install: Fix DNS Resolution on Your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).

## When timeouts are really a routing or forwarding problem

Two adjacent faults produce the same stalled-query symptom and are worth ruling out before you touch upstream settings again.

Conditional forwarding sends reverse lookups for your LAN to the router. If the router does not answer DNS on the address you configured, every local lookup stalls until it times out. That pattern is described in [Pi-hole Conditional Forwarding Loop: Fix Missing Local DNS Records](/guides/pi-hole-setup-help-pi-hole-conditional-forwarding-loop-1794660098-8/).

If timeouts appear only on some devices while the Pi-hole host resolves fine, the device is likely using a different resolver. Check the DHCP handout and per-device settings using [Router DNS Settings Override Pi-hole: Fix DHCP Handout](/guides/pi-hole-setup-help-pi-hole-router-dns-settings-1794652200-5/).

For environments with multiple VLANs, VPN clients, or a second resolver on the same subnet, the interaction between these layers is easier to map with the checks in the [diagnostic kit](/diagnostic-kit/). If you would rather have the configuration reviewed directly, you can [book a consultation](/#consult).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does Pi-hole time out only for some domains?

Usually one upstream in the list is unhealthy or rate-limiting. Pi-hole forwards to the configured servers and waits; if the first server does not reply, the query stalls until the timeout expires. Test each upstream individually with `dig @<server> <domain>` and remove the failing one.

### Can an upstream DNS timeout be caused by DNSSEC?

Yes, but the symptom is usually `SERVFAIL` rather than a clean timeout. If the upstream does not support DNSSEC validation and Pi-hole has it enabled, queries for signed domains fail. Check the log for `SERVFAIL` lines before disabling anything, and change one setting at a time.

### Does restarting Pi-hole fix upstream timeouts permanently?

No. A restart clears a stuck forwarder state and can restore service briefly, but if the upstream address is wrong, unreachable, or blocked by a firewall, the timeout returns. Treat a restart as a diagnostic step, not a repair.

### What if my ISP blocks outbound DNS on port 53?

Then every public upstream will time out from the Pi-hole host regardless of configuration. Confirm with `dig @1.1.1.1 example.com` from the host. If it fails while normal web traffic works, you need an upstream reachable on a permitted port or a local recursive resolver, not another public IP.
