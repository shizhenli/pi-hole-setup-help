---
title: "Pi-hole DNS Resolution Failed: Diagnose and Restore Lookups"
description: "Trace why Pi-hole DNS resolution failed after install, check upstream and listening settings, then repair and roll back safely with a clear pass test."
seo_title: "Pi-hole DNS Resolution Failed: Diagnose and Restore Checklist"
seo_description: "Trace why Pi-hole DNS resolution failed after install, check upstream and listening settings, then repair and roll back safely with a clear pass test."
keywords:
  - "pi-hole dns resolution failed"
date: "2026-11-14T19:35:14+08:00"
publishDate: "2026-11-14T19:35:14+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

If **Pi-hole DNS resolution failed** on every device at once while the admin page still loads, the most common root cause is that the Pi-hole host itself has no working upstream resolver. The DNS service listens on port 53 but cannot answer anything. Confirm that first, then work outward to the LAN handout and per-device settings.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Every device fails, Pi-hole admin UI loads | Pi-hole host has no upstream DNS or no outbound connectivity | `dig @127.0.0.1 example.com` on the Pi-hole host |
| One device fails, others work | Device has a hardcoded DNS server or stale lease | Device network settings and DHCP lease |
| Queries reach Pi-hole but return SERVFAIL | Upstream resolver unreachable, blocked, or timing out | Pi-hole query log and `/etc/resolv.conf` |
| Local hostnames fail, internet works | Conditional forwarding or local DNS records missing | Settings > DNS and Local DNS Records |
| Works on the Pi-hole host, fails on LAN | DHCP still hands out the router as DNS | Router DHCP DNS settings |

## Confirm the failure on the Pi-hole host first

SSH into the Pi-hole machine and test the resolver locally before touching any client. This separates a Pi-hole problem from a network handout problem.

```bash
# Is the DNS service listening on port 53?
sudo ss -lunp | grep ':53'

# Does Pi-hole answer locally?
dig @127.0.0.1 example.com +short

# Does the host's own resolver config point somewhere sane?
cat /etc/resolv.conf

# Can the host reach the internet at all?
ping -c 3 1.1.1.1
```

Interpret the results in order:

- No listener on port 53 means `pihole-FTL` is not running. Check `sudo systemctl status pihole-FTL` and `sudo journalctl -u pihole-FTL -n 50`.
- A listener exists but `dig @127.0.0.1` returns SERVFAIL or times out. The upstream path is broken. Read the last lines of `/var/log/pihole/pihole.log` while running the query to see which upstream was tried.
- `ping 1.1.1.1` fails. This is a routing or interface problem, not DNS. Fix the host network before continuing.
- Local resolution works but LAN clients fail. Move to the DHCP and client checks below.

On older installs the log path is `/var/log/pihole.log`. Both are worth checking if the first path is empty.

## Check upstream DNS and the host resolver

Open the admin UI at `http://<pi-hole-ip>/admin` and go to **Settings > DNS**. Confirm at least one upstream server is ticked, and that the interface selection matches your network (for example, `eth0` or `wlan0`). If the Pi-hole host uses a static IP configured through `dhcpcd.conf`, `netplan`, or NetworkManager, make sure its own DNS entry is not pointing at itself in a loop with no upstream.

A common failure pattern: the host's `/etc/resolv.conf` points to `127.0.0.1`, Pi-hole forwards upstream, and the upstream is the router, which in turn forwards back to Pi-hole. That loop produces timeouts and SERVFAIL. Point the host resolver at a public resolver such as `1.1.1.1` or `9.9.9.9`, or set Pi-hole's upstream to a resolver that does not depend on Pi-hole. If the upstream itself is slow or unreachable, see [Pi-hole Upstream DNS Timeout: Fix Internet After Installation](/guides/pi-hole-setup-help-pi-hole-upstream-dns-timeout-1794660095-7/).

If you use conditional forwarding for local names, verify the router IP and domain are correct under **Settings > DNS**. A wrong forwarding target causes local lookups to hang while public names still resolve.

## Verify the LAN handout and per-device behavior

If the Pi-hole host resolves fine but clients fail, the DHCP handout is the next suspect. On the router, confirm the DHCP DNS field lists only the Pi-hole IP. A router that still advertises itself as DNS will cause clients to bypass Pi-hole or fail when the router has no upstream. The steps for that are covered in [Router DNS Settings Override Pi-hole: Fix DHCP Handout](/guides/pi-hole-setup-help-pi-hole-router-dns-settings-1794652200-5/).

For a single failing device, check whether it has a manually set DNS server. Phones and laptops often keep a static DNS from an earlier network. Release and renew the lease, or set the device to automatic DNS, then retest. If the device still bypasses Pi-hole, the per-device walkthrough in [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/) covers the remaining cases.

## Safe repair sequence

Make one change at a time and retest after each. Before editing anything, capture the current state so you can roll back.

```bash
# Back up the files you are about to touch
sudo cp /etc/pihole/pihole.toml /etc/pihole/pihole.toml.bak
sudo cp /etc/resolv.conf /etc/resolv.conf.bak

# Restart the DNS service after a config change
sudo systemctl restart pihole-FTL

# Flush the DNS cache if you changed upstreams
pihole flush
```

Repair order that avoids chasing symptoms:

1. Fix the Pi-hole host's own resolver so it can reach a working upstream.
2. Confirm `dig @127.0.0.1 example.com +short` returns an address on the host.
3. Confirm the router DHCP DNS field points only at Pi-hole.
4. Renew leases on one test client and confirm it resolves through Pi-hole.
5. Only then roll out to the rest of the LAN.

**Verification pass condition:** from a LAN client, `dig @<pi-hole-ip> example.com +short` returns an IP address, the Pi-hole query log shows that query, and a normal browser page loads. If all three are true, resolution is restored.

## Backup and rollback

If a change makes things worse, restore the backups and restart the service:

```bash
sudo cp /etc/pihole/pihole.toml.bak /etc/pihole/pihole.toml
sudo cp /etc/resolv.conf.bak /etc/resolv.conf
sudo systemctl restart pihole-FTL
```

If the Pi-hole host is unreachable entirely, point the router's DHCP DNS back to its previous value so clients can resolve while you work on the Pi-hole machine. That is the fastest way to restore internet access without abandoning the setup.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does Pi-hole DNS resolution fail only after a reboot?

A reboot often resets `/etc/resolv.conf` or reapplies a DHCP-assigned address to the Pi-hole host. If the host gets a new IP, clients still point at the old one. Set a static IP on the Pi-hole host and confirm its resolver config survives reboot.

### Does a resolution failure mean the blocklists are broken?

No. Blocklists affect which domains are blocked, not whether lookups resolve. If queries return SERVFAIL or time out, the problem is upstream or network path. If queries resolve but ads appear, that is a blocklist issue, covered in [Pi-hole Blocklist Not Loading: Restore Ad Blocking When Queries Resolve but Ads Appear](/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/).

### Can a VPN or Docker container cause this?

Yes. A VPN client on the Pi-hole host can override `/etc/resolv.conf` and route DNS away from Pi-hole. Docker with a custom bridge network can also intercept port 53. Check `ip route` and `resolvectl status` on the host if the failure started after installing either.

### How do I test resolution without a browser?

Use `dig @<pi-hole-ip> example.com +short` from a LAN client. A returned IP confirms the resolver path. An empty result or SERVFAIL points to the Pi-hole host or upstream. For complex multi-subnet or VLAN setups, the [diagnostic kit](/diagnostic-kit/) walks through the checks in order.

If the failure persists after these steps, describe your network layout and the output of the `dig` tests through the [consultation page](/#consult) and we can narrow it down.
