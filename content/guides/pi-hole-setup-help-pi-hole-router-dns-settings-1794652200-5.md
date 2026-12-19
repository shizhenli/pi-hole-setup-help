---
title: "Router DNS Settings Override Pi-hole: Fix the DHCP Handout"
description: "Trace why your router still hands out its own DNS instead of Pi-hole, then fix the DHCP setting and verify clients actually use Pi-hole."
seo_title: "Router DNS Override: Fix Pi-hole DHCP Handout"
seo_description: "Trace why your router still hands out its own DNS instead of Pi-hole, then fix the DHCP setting and verify clients actually use Pi-hole."
keywords:
  - "pi-hole router dns settings"
date: "2026-11-15T18:54:19+08:00"
publishDate: "2026-11-15T18:54:19+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Clients keep resolving through the router even though Pi-hole is running, and the query log stays nearly empty. The most common root cause is that the router's DHCP server is still advertising its own address as DNS, so every device that renews a lease gets pointed away from Pi-hole. Fixing **pi-hole router dns settings** means changing what the DHCP server hands out, not just what the router itself uses upstream.

## Quick triage: which layer is overriding Pi-hole

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Pi-hole query log shows almost no traffic from LAN clients | Router DHCP still hands out router IP as DNS | DHCP DNS field on the router's LAN settings page |
| One device bypasses Pi-hole, others are fine | Static DNS set on that device, or a second DHCP server | `ipconfig /all` or `resolvectl status` on the affected device |
| Router WAN DNS was changed, LAN clients unchanged | WAN DNS only affects the router itself, not DHCP clients | Compare DHCP DNS field against WAN DNS field |
| Clients get Pi-hole but resolution fails | Pi-hole upstream or firewall issue, not the handout | Pi-hole query log and `/etc/resolv.conf` on the Pi-hole host |
| Queries appear in Pi-hole but ads still load | Blocklist or client-side DoH, not the DHCP handout | Pi-hole blocklist status and browser secure DNS setting |

## Confirm what the router is actually handing out

Before touching the router, capture what clients receive. On Windows, run:

```powershell
ipconfig /all | findstr /i "DHCP DNS Servers Lease"
```

On macOS or Linux:

```bash
scutil --dns | grep nameserver
resolvectl status | grep -A2 "DNS Servers"
```

If the DNS Servers line shows the router's LAN address (commonly `192.168.1.1`) instead of the Pi-hole address, the DHCP handout is the problem. If it shows the Pi-hole address but Pi-hole logs nothing, the client is bypassing DNS another way — see [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/).

Also check the Pi-hole host itself. On the Pi-hole machine:

```bash
cat /etc/resolv.conf
pihole status
```

`/etc/resolv.conf` should point at a real upstream resolver (or `127.0.0.1` if Pi-hole manages it locally), never at the router if the router is looping back to Pi-hole. A loop here produces timeouts rather than empty logs; [Pi-hole Upstream DNS Timeout: Fix Internet After Installation](/guides/pi-hole-setup-help-pi-hole-upstream-dns-timeout-1794660095-7/) covers that path.

## Change the DHCP DNS handout on the router

Menu names vary by vendor, but the field is always under the LAN DHCP server section, not the WAN or Internet section.

- **OpenWrt / LuCI:** Network → Interfaces → LAN → Edit → DHCP Server → Advanced Settings → DHCP-Options. Add `6,192.168.1.10` (your Pi-hole IP).
- **pfSense / OPNsense:** Services → DHCP Server → LAN → DNS servers. Enter the Pi-hole IP and remove any other entries.
- **Asus (Merlin or stock):** LAN → DHCP Server → DNS Server 1. Set the Pi-hole IP; leave DNS Server 2 blank.
- **Fritz!Box:** Home Network → Network → Network Settings → IPv4 Addresses → DNS Server. Enter the Pi-hole IP.
- **ISP-provided gateways:** look for LAN Setup → DHCP → DNS, or the equivalent. Some firmware hides this field; if so, disable the router's DHCP server and let Pi-hole serve DHCP instead, which is covered in [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/).

Two rules matter more than the menu path. First, enter only the Pi-hole address in the DHCP DNS field — a second entry gives clients a fallback that skips filtering. Second, leave the router's WAN DNS alone unless you have a reason to change it; WAN DNS controls what the router resolves for itself, not what it hands to clients.

## Safe repair sequence

1. Record the current DHCP DNS values and any DHCP options in a text file before editing.
2. Apply the Pi-hole address as the sole DHCP DNS entry and save.
3. Renew leases on one test device rather than rebooting the whole network:

```bash
# Linux
sudo nmcli connection down "Wired connection 1" && sudo nmcli connection up "Wired connection 1"
# Windows
ipconfig /release && ipconfig /renew
# macOS
sudo ipconfig set en0 DHCP
```

4. Confirm the test device now lists the Pi-hole IP as its DNS server.
5. Generate a few queries from that device and watch the Pi-hole query log (Tools → Query Log in the web UI, or `pihole -t` over SSH).

### Verification pass condition

The repair is complete when all of the following hold: the test device's DNS server equals the Pi-hole IP, the Pi-hole query log shows that device's queries within a minute of browsing, and a known blocked domain returns the Pi-hole block page or a `0.0.0.0` answer. If queries reach Pi-hole but resolution fails, the handout is fixed and the remaining problem is upstream — see [Pi-hole Breaks Internet After Install: Fix DNS Resolution on Your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).

### Backup and rollback

Keep the recorded DHCP DNS values. To roll back, restore the previous DNS entry (or clear the DHCP option you added), save, and renew leases on affected devices. If you switched DHCP serving to Pi-hole, re-enable the router's DHCP server first, then disable Pi-hole's, so clients are never left without a lease source. Roll back one change at a time and re-test with a single device before touching the rest of the LAN.

## FAQ

### Why do clients still use the router DNS after I changed the WAN DNS setting?

WAN DNS only tells the router which resolver to use for its own lookups. DHCP clients receive whatever is configured in the LAN DHCP DNS field. Change that field, then renew the client lease — existing leases keep the old value until they expire or are renewed.

### How long until every device picks up the new DNS server?

It depends on the DHCP lease time configured on the router, often 12 to 24 hours. Renewing manually on each device is faster. Devices that are asleep or offline will pick up the change on their next lease renewal.

### Should I put two DNS servers in the DHCP handout?

No, if the goal is consistent filtering. A second entry acts as a fallback that clients may use at any time, silently bypassing Pi-hole. Use the Pi-hole address alone and fix Pi-hole availability instead.

### Pi-hole shows queries from the router IP only — is the handout wrong?

Usually yes. When the router forwards all client DNS to Pi-hole, every query appears to come from the router, which breaks per-client stats and group blocking. Setting the DHCP DNS field to the Pi-hole IP makes clients query Pi-hole directly. If you intentionally use router forwarding, configure conditional forwarding so local names still resolve; [Pi-hole Conditional Forwarding Loop: Fix Missing Local DNS Records](/guides/pi-hole-setup-help-pi-hole-conditional-forwarding-loop-1794660098-8/) explains the loop that appears when it is misconfigured.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## When the router will not cooperate

Some ISP gateways lock the DHCP DNS field, run a second DHCP server on the same subnet, or force their own resolver through TR-069. In those environments, document the router model, firmware version, and the exact field that is missing or greyed out. A [diagnostic kit](/diagnostic-kit/) helps capture the DHCP offer, client resolver state, and Pi-hole logs in one pass so the override point is unambiguous. If you would rather walk through the topology with someone before changing DHCP serving, you can [book a consultation](/#consult) and bring the captured output.
