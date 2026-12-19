---
title: "Pi-hole Breaks Internet on One Device? Test It and Roll Back DNS"
description: "Isolate a Pi-hole DNS failure to one device, verify resolution with dig and nslookup, and roll back to your original DNS settings safely."
seo_title: "Pi-hole Breaks Internet: Single-Device Test and DNS Rollback"
seo_description: "Isolate a Pi-hole DNS failure to one device, verify resolution with dig and nslookup, and roll back to your original DNS settings safely."
keywords:
  - "pi-hole breaks internet"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

If **pi-hole breaks internet** access the moment you point a device at it, the fault is almost always DNS resolution rather than the network itself: the device is asking Pi-hole for a name, Pi-hole has no working upstream answer, and every request stalls until it times out. The fastest way to confirm that is to move exactly one device onto Pi-hole, watch what happens, and keep the original DNS settings ready to restore.

## Quick triage: what the symptom tells you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Pages fail but ping to an IP address works | DNS resolution failing, not routing | `dig @<pi-hole-ip> example.com` from the client |
| All devices lose internet at once | Router DHCP is handing out Pi-hole as the only DNS | Router DHCP DNS fields |
| One device fails, others are fine | That device has a static DNS or a VPN/DoH resolver | Client network settings and browser secure DNS |
| Resolution works, ads still appear | Blocklists not loaded, not a DNS outage | Pi-hole query log and gravity state |
| Local hostnames stop resolving | Conditional forwarding or local DNS records | Pi-hole Settings > DNS and Local DNS Records |
| Intermittent timeouts on one subnet | Upstream DNS unreachable or rate limiting | `pihole status` and `/var/log/pihole/pihole.log` |

## Before you change anything: record the working state

You cannot roll back to a configuration you did not write down. On the device you plan to test, capture the current DNS servers before touching Pi-hole.

On Windows, open Command Prompt and run:

```
ipconfig /all
```

Note the DNS Servers lines for the active adapter. On macOS, use `scutil --dns` or System Settings > Network > Details > DNS. On Linux, read `/etc/resolv.conf` and check whether it is managed by NetworkManager or systemd-resolved (`resolvectl status`).

On the Pi-hole host, take a configuration backup so you can restore the whole install if needed:

```
pihole-FTL --config -a > ~/pihole-config-backup.txt
sudo cp -a /etc/pihole /root/etc-pihole-backup-$(date +%F)
sudo cp -a /etc/dnsmasq.d /root/etc-dnsmasq-backup-$(date +%F)
```

The `pihole-FTL --config -a` output lists every setting with its current value, which is the quickest way to compare later. The directory copies preserve `setupVars.conf`, `dnsmasq.d` custom files, and the gravity database.

## Test Pi-hole on one device only

Leave the router's DHCP settings alone for now. Change DNS on a single client so a failure affects one machine, not the household.

1. Set the client's DNS server manually to the Pi-hole IP address only. Do not add a secondary public resolver; a secondary resolver lets the device bypass Pi-hole silently and hides the fault you are trying to find.
2. Flush the client's DNS cache. Windows: `ipconfig /flushdns`. macOS: `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`. Linux with systemd-resolved: `sudo resolvectl flush-caches`.
3. Query Pi-hole directly, bypassing the client's resolver logic:

```
dig @192.168.1.10 example.com +short
nslookup example.com 192.168.1.10
```

4. Load a site in a browser with secure DNS disabled, then check whether the query appears in Pi-hole.

On the Pi-hole host, confirm the service is actually answering and that upstream resolution works:

```
pihole status
pihole-FTL --test
tail -n 50 /var/log/pihole/pihole.log
```

A healthy `dig` returns an A record and a short TTL. A `SERVFAIL`, `REFUSED`, or an empty answer with a long query time points at upstream DNS, not at the client. If the query never appears in `/var/log/pihole/pihole.log`, the client is not sending traffic to Pi-hole at all, which is a separate problem covered in [Pi-hole device not using DNS: one device still bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/).

## Reading the failure correctly

Match the log line to the cause before changing settings.

- `query[A] example.com from 192.168.1.50` followed by `forwarded example.com to 1.1.1.1` and then `reply error is SERVFAIL` means Pi-hole received the query and the upstream failed. Check the upstream servers under Settings > DNS in the web interface, and test them directly with `dig @1.1.1.1 example.com`.
- `config error is REFUSED` or repeated `ignoring query from non-local network` means the client is outside the permitted interface or subnet. Review `PIHOLE_DNS_INTERFACE` and `PIHOLE_DNS_LISTENING_MODE` in `/etc/pihole/pihole.toml`.
- Queries that resolve but return the wrong local address indicate a local DNS record or conditional forwarding problem, described in [Pi-hole local DNS record missing: fix a hostname that resolves wrong or not at all](/guides/pi-hole-setup-help-pi-hole-local-dns-record-missing-1794660079-3/).
- If the client resolves names but ads still load, DNS is fine and the blocklists are the issue; see [Pi-hole blocklist not loading: restore ad blocking when queries resolve but ads appear](/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Safe repair steps

Work in this order and re-test after each change so you know which one fixed it.

1. Confirm the Pi-hole host has a working upstream path. Run `dig @1.1.1.1 example.com` and `dig @9.9.9.9 example.com` from the Pi-hole machine. If both fail, the host's own network or firewall is the problem, not Pi-hole.
2. In the Pi-hole web interface, open Settings > DNS and keep at least two upstream resolvers enabled. Remove any custom upstream that no longer responds.
3. Check that the Pi-hole host itself is not pointing at Pi-hole as its only resolver. If `/etc/resolv.conf` on the Pi-hole machine lists only `127.0.0.1`, a Pi-hole outage takes the host offline too. Point the host at a public resolver or a local stub, then restart: `sudo systemctl restart pihole-FTL`.
4. On the test client, remove any secondary DNS entry and any static DNS on a second adapter. Disable browser secure DNS (DoH) for the test, since it bypasses Pi-hole entirely.
5. If the client is on a different VLAN or subnet, confirm Pi-hole is listening on the right interface and that the firewall permits UDP and TCP port 53 from that subnet.

### Verification pass condition

The test passes when all of the following are true on the single test device: `dig @<pi-hole-ip> example.com +short` returns an address; the same query appears in the Pi-hole query log with a forwarded or cached reply; a browser loads a normal site with secure DNS off; and a blocked domain returns `0.0.0.0` or `NXDOMAIN` as configured. Only then move on to changing router DHCP for the whole network.

## Rollback procedure

If the test device loses connectivity, restore it first and diagnose afterwards.

1. On the client, set DNS back to automatic (DHCP) or to the exact servers you recorded earlier, then flush the cache again.
2. If you already changed router DHCP, restore the previous DNS values in the router's LAN/DHCP page and renew leases on clients (`ipconfig /release && ipconfig /renew` on Windows).
3. If Pi-hole itself is misbehaving, restore the configuration copies:

```
sudo systemctl stop pihole-FTL
sudo rm -rf /etc/pihole && sudo cp -a /root/etc-pihole-backup-YYYY-MM-DD /etc/pihole
sudo rm -rf /etc/dnsmasq.d && sudo cp -a /root/etc-dnsmasq-backup-YYYY-MM-DD /etc/dnsmasq.d
sudo systemctl start pihole-FTL
pihole status
```

4. Confirm the rollback by resolving a name from a client that uses the original DNS. If it resolves, the network is intact and the fault is confined to the Pi-hole configuration.

## FAQ

### Why does only one device lose internet after I point it at Pi-hole?

Because only that device is using Pi-hole. Other devices still use the router's DNS, so they are unaffected. The usual cause is that Pi-hole cannot reach its upstream resolvers, or the device is on a subnet Pi-hole is not configured to answer.

### Should I set a secondary DNS server on the client to keep internet working?

No, not while testing. A secondary public resolver lets the client bypass Pi-hole whenever the first query is slow, which hides the failure and makes results inconsistent. Fix Pi-hole first, then decide on redundancy deliberately.

### How do I know whether the problem is Pi-hole or my router?

Query Pi-hole directly with `dig @<pi-hole-ip> example.com`. If that succeeds but the client still fails, the client or router is redirecting DNS. If the direct query fails, the problem is on the Pi-hole host or its upstream path.

### Can I undo the change without reinstalling Pi-hole?

Yes. Restoring the client's original DNS settings removes Pi-hole from the path immediately. Restoring the backed-up `/etc/pihole` and `/etc/dnsmasq.d` directories returns the Pi-hole configuration to its previous state without a reinstall.

## When the single-device test is not enough

If the failure only appears with VLANs, multiple subnets, a VPN, or a router that rewrites DNS, a one-device test will not reproduce it reliably. In those environments, work through the [diagnostic kit](/diagnostic-kit/) to capture the full path before changing settings, and use the [consultation option](/#consult) if you want a second pair of eyes on the configuration. For the wider failure pattern where every client drops offline, see [Pi-hole breaks internet after install: fix DNS resolution on your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).
