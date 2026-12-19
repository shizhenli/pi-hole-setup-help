---
title: "Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole"
description: "Trace a single device that bypasses Pi-hole by checking DHCP leases, static DNS, and IPv6 RA settings, then repair and roll back safely."
seo_title: "Pi-hole DHCP DNS Conflict: Fix One Device Bypassing Pi-hole"
seo_description: "Trace a single device that bypasses Pi-hole by checking DHCP leases, static DNS, and IPv6 RA settings, then repair and roll back safely."
keywords:
  - "pi-hole dhcp dns conflict"
date: "2026-11-16T09:04:53+08:00"
publishDate: "2026-11-16T09:04:53+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A single device that keeps resolving ads while every other client is filtered is almost always a DHCP or DNS assignment problem, not a Pi-hole filtering problem. The device is receiving a DNS server that is not Pi-hole: a stale lease, a hardcoded static DNS entry, a second DHCP server, or a router advertising itself over IPv6. The **pi-hole dhcp dns conflict** shows up as one client in the query log going quiet while the rest of the LAN keeps logging normally.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| One client has no entries in Query Log, others do | Client holds a stale lease with the old DNS server | Compare lease expiry and DNS option in `/etc/pihole/dhcp.leases` with the client's resolver |
| Client resolves fine but ads appear on that device only | Static DNS set manually on the device or in a per-device reservation | Check the client's network adapter DNS settings and any router reservation |
| Two devices answer DHCP on the LAN | Router DHCP still enabled alongside Pi-hole DHCP | Disable one DHCP server; check router LAN settings |
| IPv4 goes through Pi-hole, IPv6 does not | Router advertising itself as IPv6 DNS via RA/RDNSS | Inspect router IPv6 settings and client `resolv.conf` or adapter IPv6 DNS |
| Intermittent bypass after reboot or reconnect | Client falls back to a secondary DNS that is not Pi-hole | Look for a second DNS entry on the client or in the DHCP scope |

## Confirm the conflict before changing anything

Start on the Pi-hole host. Confirm which service is handing out leases and what DNS option it sends.

```bash
# Is Pi-hole's DHCP server active?
sudo systemctl status pihole-FTL --no-pager | head -20

# Current leases handed out by Pi-hole DHCP
cat /etc/pihole/dhcp.leases

# DHCP settings as stored by Pi-hole (range, router, DNS)
grep -E "DHCP_|PIHOLE_DNS" /etc/pihole/pihole.toml

# Recent DHCP activity
tail -n 100 /var/log/pihole/FTL.log | grep -i dhcp
```

On the affected client, read the resolver it is actually using. On Linux and macOS:

```bash
# Linux (systemd-resolved)
resolvectl status | grep -A3 "Current DNS Server"
cat /etc/resolv.conf

# macOS
scutil --dns | grep nameserver
```

On Windows, run `ipconfig /all` in an elevated Command Prompt and read the `DNS Servers` lines for both IPv4 and IPv6. If the listed server is the router's LAN address, another DNS server, or a public resolver, the client is bypassing Pi-hole. Cross-check the Pi-hole Query Log (web UI, Query Log page) filtered by that client's IP. No entries during a known browsing session confirms the bypass.

## Isolate which layer is wrong

Work outward from the client, because the fix differs by layer.

1. **Client static DNS.** A manually configured DNS server on the adapter overrides DHCP entirely. Clear it so the adapter obtains DNS automatically, then reconnect.
2. **Stale lease.** If the client still holds a lease issued before Pi-hole took over DHCP, release and renew it. On Windows: `ipconfig /release` then `ipconfig /renew`. On Linux: `sudo dhclient -r && sudo dhclient` or `sudo nmcli connection down <name> && sudo nmcli connection up <name>`.
3. **Duplicate DHCP servers.** If the router still runs DHCP, clients may get the router's DNS option instead of Pi-hole's. Disable DHCP on the router and keep only Pi-hole's DHCP server active. See [Router DNS Settings Override Pi-hole: Fix DHCP Handout](/guides/pi-hole-setup-help-pi-hole-router-dns-settings-1794652200-5/) for the router-side steps.
4. **Per-device reservation with a DNS override.** Some routers let a reservation carry its own DNS value. Check reservations for the affected MAC address.
5. **IPv6 DNS advertisement.** Even with IPv4 fixed, a router sending Router Advertisements with its own address as DNS will let clients resolve around Pi-hole. Either point IPv6 DNS at Pi-hole or disable IPv6 DNS advertisement on the router.

If the client is a guest device, IoT appliance, or a device with a locked-down network stack, it may ignore DHCP DNS entirely. That is a device limitation, not a Pi-hole fault; the practical workaround is a firewall rule that redirects outbound port 53 from that device to Pi-hole.

## Safe repair sequence

Make one change at a time and verify after each.

1. **Back up current state.** Copy the Pi-hole configuration and lease file before editing:

```bash
sudo cp /etc/pihole/pihole.toml /etc/pihole/pihole.toml.bak
sudo cp /etc/pihole/dhcp.leases /etc/pihole/dhcp.leases.bak
```

2. **Fix the DHCP authority.** Ensure exactly one DHCP server is active on the LAN. If Pi-hole runs DHCP, disable the router's DHCP server. If the router runs DHCP, set its DNS handout to the Pi-hole IP and leave Pi-hole DHCP off.
3. **Clear the client's static DNS.** Set the adapter to obtain DNS automatically, or set it explicitly to the Pi-hole IP as the only entry.
4. **Renew the lease.** Release and renew on the client, or reboot it.
5. **Handle IPv6.** Point IPv6 DNS at Pi-hole or disable IPv6 DNS advertisement on the router.

### Verification pass condition

Open the Pi-hole Query Log, filter by the client's IP, and browse to a known ad-serving domain from that device. The pass condition is: at least one new query from that client appears in the log within a minute, and the domain is blocked or forwarded according to your blocklists. If the log stays empty, the client is still bypassing Pi-hole and you have not finished the repair.

### Rollback

If a change breaks connectivity, restore the backup and restart the service:

```bash
sudo cp /etc/pihole/pihole.toml.bak /etc/pihole/pihole.toml
sudo systemctl restart pihole-FTL
```

Re-enable the router's DHCP server if you disabled it and clients lose addressing. Keep the backup until the client has held a working lease through at least one reboot.

## FAQ

### Why does only one device bypass Pi-hole after I enabled Pi-hole DHCP?

That device is holding a lease issued before the change, or it has a static DNS entry that overrides DHCP. Release and renew its lease and clear any manual DNS on the adapter. If it still bypasses, check for a per-device reservation carrying its own DNS value.

### Can a router and Pi-hole both run DHCP without breaking DNS?

They can coexist only if both hand out the same DNS server and their address ranges do not overlap. In practice, two DHCP servers cause intermittent, hard-to-reproduce bypasses. Run one DHCP server and disable the other.

### Why does IPv4 use Pi-hole but IPv6 still resolves ads?

The router is advertising itself as the IPv6 DNS server via Router Advertisements. Clients prefer IPv6 DNS when present. Point IPv6 DNS at Pi-hole or disable IPv6 DNS advertisement on the router, then reconnect the client.

### How do I confirm a device is actually using Pi-hole?

Filter the Pi-hole Query Log by the device's IP and browse from that device. New entries appearing within a minute confirm it is using Pi-hole. No entries means it is resolving elsewhere.

## Related fixes and next steps

If the client never appears in the log at all, work through [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/). If local hostnames resolve incorrectly after the DHCP change, see [Pi-hole Local DNS Record Missing: Fix a Hostname That Resolves Wrong or Not at All](/guides/pi-hole-setup-help-pi-hole-local-dns-record-missing-1794660079-3/). For networks with multiple VLANs, guest segments, or several DHCP authorities, the [diagnostic kit](/diagnostic-kit/) walks through the checks in order. If you want help reviewing a complex topology before changing DHCP, you can [book a consultation](/#consult).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")
