---
title: "Pi-hole Local DNS Record Missing: Why a Hostname Resolves Wrong"
description: "Diagnose a missing or wrong Pi-hole local DNS record: check the hosts file, dnsmasq config, DHCP leases, and conditional forwarding, then verify and roll back."
seo_title: "Pi-hole Local DNS Record Missing: Fix Wrong or Blank Hostnames"
seo_description: "Diagnose a missing or wrong Pi-hole local DNS record: check the hosts file, dnsmasq config, DHCP leases, and conditional forwarding, then verify and roll back."
keywords:
  - "pi-hole local dns record missing"
date: "2026-11-16T08:04:53+08:00"
publishDate: "2026-11-16T08:04:53+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A hostname on your LAN resolves to the wrong address, or not at all, and the Pi-hole admin panel shows no matching entry under Local DNS Records. The most common root cause is that the record was never written to the file Pi-hole actually reads, or it was added in the web UI but the DNS service was never restarted, so the running resolver still serves the old answer.

This guide covers how to confirm which of those two situations you are in, how to repair it without breaking name resolution for the rest of the network, and how to roll back if the change makes things worse. If you are chasing a **pi-hole local dns record missing** symptom across several clients, work through the checks in order rather than editing files at random.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `dig host.lan @<pi-hole-ip>` returns NXDOMAIN | Record absent from the active config, or wrong domain suffix | `grep -r "host.lan" /etc/pihole/ /etc/dnsmasq.d/` |
| Web UI shows the record but clients still get the old IP | dnsmasq not reloaded after the edit | `systemctl status pihole-FTL` and check the restart timestamp |
| Record resolves on the Pi-hole itself but not on laptops | Client is using a different DNS server (router or ISP) | `nslookup host.lan` on the client, note the server line |
| Hostname resolves to a public IP instead of the LAN IP | Conditional forwarding or an upstream search domain is answering first | Check Settings > DNS > Conditional forwarding and `/etc/pihole/dnsmasq.d/` |
| Only DHCP clients are missing from local DNS | Lease-derived names not enabled, or the client never renewed its lease | `/etc/pihole/dhcp.leases` and `pihole-FTL dhcp-discover` |

## Confirm what Pi-hole is actually serving

Before editing anything, establish the current answer from the resolver's point of view. Run these on the Pi-hole host itself so you remove client-side DNS settings from the equation.

```bash
# Ask Pi-hole directly, bypassing any local stub resolver
dig @127.0.0.1 printer.lan +short
dig @127.0.0.1 printer.lan ANY +noall +answer

# Confirm which process owns port 53 and whether FTL is healthy
sudo ss -lunp | grep ':53'
systemctl status pihole-FTL --no-pager

# Show every place a local record could be defined
grep -rn "printer.lan" /etc/pihole/ /etc/dnsmasq.d/ 2>/dev/null
```

Three outcomes matter:

- **NXDOMAIN from `127.0.0.1`** means the record is genuinely absent from the running configuration. Move to the repair section.
- **A correct answer from `127.0.0.1` but a wrong answer from a client** means the record exists and the client is not using Pi-hole. That is a separate problem covered in [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/).
- **A public IP answer** means something upstream is answering before your local record. Check conditional forwarding and any `server=` lines in `/etc/dnsmasq.d/`.

Also check the query log at **Query Log** in the admin UI, or tail it from the shell:

```bash
sudo tail -f /var/log/pihole/pihole.log | grep -i printer.lan
```

If the query never appears in the log, the client is not sending it to Pi-hole at all. If it appears with status `NXDOMAIN` or `FORWARDED`, the record is missing or being overridden.

## Where local DNS records live

Pi-hole stores custom records in `/etc/pihole/hosts/custom.list` on current versions, and older installs may still use `/etc/pihole/custom.list` or entries inside `/etc/dnsmasq.d/`. The web UI at **Local DNS > DNS Records** writes to the active file, but only after you click Add and the service reloads.

Check which file your install uses:

```bash
ls -l /etc/pihole/hosts/ /etc/pihole/custom.list 2>/dev/null
sudo cat /etc/pihole/hosts/custom.list 2>/dev/null || sudo cat /etc/pihole/custom.list
```

Each line is a plain `IP hostname` pair. A record that exists in the file but not in the running resolver almost always means the reload did not happen or failed. Confirm with:

```bash
sudo pihole restartdns
sudo journalctl -u pihole-FTL -n 50 --no-pager
```

Read the last lines for parse errors. A single malformed line in `custom.list` or a file in `/etc/dnsmasq.d/` can cause dnsmasq to reject the whole configuration, which makes every local record disappear at once.

## Safe repair steps

1. **Back up the current configuration.** Copy the record file and the dnsmasq drop-ins before touching them.

```bash
sudo cp /etc/pihole/hosts/custom.list /root/custom.list.bak 2>/dev/null
sudo cp -r /etc/dnsmasq.d /root/dnsmasq.d.bak
```

2. **Add or correct the record.** Use the web UI at **Local DNS > DNS Records** for a single entry, or append to the file directly. Keep the hostname lowercase and avoid trailing dots unless you intend a fully qualified name.

```bash
echo "192.168.1.40 printer.lan" | sudo tee -a /etc/pihole/hosts/custom.list
```

3. **Validate the configuration before reloading.** A syntax check catches the mistake while the old config is still live.

```bash
sudo pihole-FTL --test
```

4. **Reload the resolver.**

```bash
sudo pihole restartdns
```

5. **Re-test from the Pi-hole, then from a client.** Both must agree.

```bash
dig @127.0.0.1 printer.lan +short
# then on a client
nslookup printer.lan
```

### Verification pass condition

The repair is complete only when all of the following are true: `dig @127.0.0.1 printer.lan +short` returns the intended LAN IP; the same query from at least one client returns the same IP; the query appears in the Pi-hole query log with a local answer rather than `FORWARDED`; and `sudo pihole-FTL --test` reports no errors. If any one of those fails, do not proceed to further edits — return to the triage table.

### Rollback

If the change breaks resolution for other names, restore the backups and reload:

```bash
sudo cp /root/custom.list.bak /etc/pihole/hosts/custom.list
sudo rm -rf /etc/dnsmasq.d && sudo cp -r /root/dnsmasq.d.bak /etc/dnsmasq.d
sudo pihole restartdns
```

Then confirm that a known-good name still resolves before investigating the original problem again. If the whole network lost internet after the edit, the recovery path is described in [Pi-hole Breaks Internet After Install: Fix DNS Resolution on Your LAN](/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/).

## When the record exists but clients still miss it

Two configuration patterns commonly make a correct record look missing. First, conditional forwarding can send queries for your LAN domain to the router, which answers with its own view of the network or with NXDOMAIN. If your local domain is `lan` or `home.arpa` and conditional forwarding is enabled for that domain, Pi-hole may forward before consulting local records. Review **Settings > DNS > Conditional forwarding** and the loop behaviour described in [Pi-hole Conditional Forwarding Loop: Fix Missing Local DNS Records](/guides/pi-hole-setup-help-pi-hole-conditional-forwarding-loop-1794660098-8/).

Second, DHCP-assigned names only appear in local DNS if Pi-hole is the DHCP server and the client has renewed its lease. Check `/etc/pihole/dhcp.leases` for the hostname, and confirm the client is not still holding an address from the router. A mixed DHCP setup is covered in [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/).

If your environment has multiple VLANs, several Pi-hole instances, or a router that rewrites DNS responses, the single-host checks above will not be enough. The [diagnostic kit](/diagnostic-kit/) collects the resolver state, lease table, and client-side answers in one pass so you can compare them side by side. For a network where local name resolution is business-critical, you can also [book a short consult](/#consult) to review the topology before making changes.

## FAQ

### Why does my Pi-hole local DNS record disappear after a reboot?

Records added through the web UI are written to disk and survive reboots. If a record vanishes, it was probably added to a temporary dnsmasq drop-in that gets regenerated, or the file has a syntax error that causes dnsmasq to discard the whole configuration on start. Run `sudo pihole-FTL --test` after a reboot and check `journalctl -u pihole-FTL` for parse errors.

### Do I need to restart Pi-hole after adding a local DNS record?

Yes. The web UI triggers a reload when you save, but manual edits to `custom.list` or files in `/etc/dnsmasq.d/` require `sudo pihole restartdns`. Without it, the running resolver keeps serving the previous answer, which is why a record can look missing in client tests while the file clearly contains it.

### Why does a hostname resolve on the Pi-hole but not on my laptop?

That pattern means the record is fine and the client is querying a different DNS server. Check the client's configured DNS, the router's DHCP handout, and whether the client has a hardcoded resolver or a VPN that overrides DNS. Confirm with `nslookup hostname` on the client and read the server line.

### Can I use a local DNS record for a name that also exists on the internet?

You can, but the local record wins for clients that query Pi-hole, which can break access to the public service. Use a distinct internal suffix such as `.lan` or `.internal` for local hosts, and keep public names out of `custom.list` unless you deliberately want to override them.
