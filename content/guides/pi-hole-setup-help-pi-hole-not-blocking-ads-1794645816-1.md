---
title: "Pi-hole Not Blocking Ads: Trace DNS Path Before Changing Settings"
description: "Find out why Pi-hole is not blocking ads by tracing which DNS server your devices actually use, then apply a safe fix with a clear rollback path."
seo_title: "Pi-hole Not Blocking Ads: Trace DNS Before Router Changes"
seo_description: "Find out why Pi-hole is not blocking ads by tracing which DNS server your devices actually use, then apply a safe fix with a clear rollback path."
keywords:
  - "pi-hole not blocking ads"
date: "2026-11-14T19:35:14+08:00"
publishDate: "2026-11-14T19:35:14+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

If Pi-hole is running and its query log looks healthy, but ads still load on your devices, the most common root cause is that clients are not sending DNS queries to Pi-hole at all. A router that still hands out its own DNS address, a device with a hardcoded resolver, or a browser using encrypted DNS will all produce the same symptom: **pi-hole not blocking ads** while the dashboard shows little or no traffic from the affected device.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Pi-hole query log shows no entries from the device | Router DHCP still hands out its own or a public DNS server | DHCP DNS handout on the router, or `dhclient`/`ipconfig /all` on the client |
| Queries appear in the log but ads still render | Blocklist empty, gravity not loaded, or domain allowed | `pihole -g` output and the exact ad domain in Query Log |
| Only one device is affected | Hardcoded DNS, VPN, or per-device private DNS | Client network settings and any VPN or browser secure DNS option |
| Ads blocked on Wi-Fi but not on mobile data | Device left the LAN and uses carrier DNS | Expected behavior; confirm the device is on the Pi-hole network |
| Query log fills with one client but blocking is partial | Encrypted DNS (DoH/DoT) bypassing port 53 | Browser secure DNS settings and any DoH resolver config |

## Confirm which DNS server the client is actually using

Start on the client, not on Pi-hole. The goal is to prove where DNS traffic goes before you touch router settings.

On Windows, open Command Prompt and run:

```
ipconfig /all
nslookup doubleclick.net
```

Look at the `DNS Servers` line. If it lists the router address and the router forwards to Pi-hole, that is fine. If it lists a public resolver such as `8.8.8.8` or `1.1.1.1`, the client is bypassing Pi-hole.

On macOS or Linux:

```
scutil --dns | grep nameserver
# or
cat /etc/resolv.conf
```

On the Pi-hole host, confirm the resolver is listening and answering:

```
sudo systemctl status pihole-FTL
pihole status
dig @127.0.0.1 doubleclick.net
```

A blocked domain should return `0.0.0.0` or `NXDOMAIN` depending on your blocking mode. If `dig` returns a real public IP, the domain is not on your blocklist or is explicitly allowed.

## Check the router DHCP DNS handout

This is the single most common cause of Pi-hole not blocking ads after a router change or firmware update. Log into the router admin page, usually at `http://192.168.1.1` or `http://192.168.0.1`, and find the LAN or DHCP settings. The DHCP DNS field must point only to the Pi-hole IP address. If the router lists itself as DNS and forwards upstream, clients may still resolve through the router before Pi-hole sees the query.

If the router does not allow a custom DHCP DNS server, disable its DHCP server and let Pi-hole handle DHCP, or set the Pi-hole address as the only DNS entry. When you change DHCP settings, clients keep their old lease until it expires or they reconnect. Renew the lease on a test device before judging the result. For a device that still bypasses Pi-hole after the router change, see [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/).

If Pi-hole and the router both run DHCP, you can get conflicting leases. The symptoms and fix are covered in [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/).

## Verify the blocklist and gravity state

If queries reach Pi-hole but ads still appear, check whether the blocklist actually loaded. Run:

```
pihole -g
sqlite3 /etc/pihole/gravity.db "select count(*) from gravity;"
```

A count of zero means gravity did not populate. Check `/var/log/pihole/pihole.log` and the gravity update output for download errors. If the update failed, follow [Pi-hole Gravity Update Failed: Restore Ad Blocking After a Failed Update](/guides/pi-hole-setup-help-pi-hole-gravity-update-failed-1794652196-4/).

Also check Query Log in the Pi-hole admin interface for the exact ad domain. If the domain appears as allowed, remove it from the whitelist. If it appears as forwarded, the blocklist does not contain it; add a suitable list rather than a single domain.

## Rule out encrypted DNS and VPN bypasses

Modern browsers and operating systems often enable DNS over HTTPS by default. In Chrome or Firefox, open Settings and search for Secure DNS or DNS over HTTPS. If it is set to a public provider, disable it or point it at a local resolver you control. On Android, check Private DNS in network settings; on iOS, check iCloud Private Relay and any installed VPN profile. A VPN that tunnels all traffic will bypass Pi-hole entirely unless the VPN is configured to use the local DNS server.

## Safe repair sequence and verification pass condition

Apply changes in this order so you can isolate what fixed the problem:

1. Back up router configuration and export the Pi-hole configuration with `pihole -a -t` or copy `/etc/pihole/` to a safe location.
2. Set the router DHCP DNS to the Pi-hole IP only.
3. Renew the DHCP lease on one test device and confirm `nslookup doubleclick.net` returns a blocked response.
4. Run `pihole -g` and confirm the gravity count is greater than zero.
5. Disable browser secure DNS on the test device and retest.

Verification pass condition: on the test device, the Pi-hole Query Log shows the test domain, and `nslookup` returns `0.0.0.0` or `NXDOMAIN`. Only then apply the change to other devices.

Rollback: restore the router configuration backup and set DHCP DNS back to its previous value. On Pi-hole, restore `/etc/pihole/` from your copy and run `pihole restartdns`. If the router change broke internet access, see [Pi-hole Breaks Internet After Install: Fix DNS Resolution on Your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why does Pi-hole show queries but ads still load?

Queries reaching Pi-hole does not mean the ad domain is blocked. Check whether the domain is on a blocklist, whether it is whitelisted, and whether the client is using encrypted DNS that Pi-hole cannot inspect.

### Do I need to change router DNS if I set DNS manually on each device?

No, but manual per-device DNS is easy to forget and does not cover new devices. Router DHCP is usually more reliable, provided the router hands out only the Pi-hole address.

### Why did ads start loading again after a router firmware update?

Firmware updates often reset DHCP DNS to the router or a public resolver. Reapply the Pi-hole DNS handout and renew client leases.

### Can a VPN or private DNS cause Pi-hole not to block ads?

Yes. A VPN or private DNS resolver can send queries outside your LAN, so Pi-hole never sees them. Disable it on the test device or configure it to use the Pi-hole address.

If the environment includes multiple VLANs, a managed switch, or a router that will not accept a custom DHCP DNS server, use the [diagnostic kit](/diagnostic-kit/) to map the DNS path before making changes. For a guided review of your setup, you can [request a consultation](/#consult).
