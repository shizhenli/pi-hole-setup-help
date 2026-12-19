---
title: "Pi-hole Conditional Forwarding Loop: Local Names Fail to Resolve"
description: "Trace and stop a Pi-hole conditional forwarding loop so LAN hostnames resolve again, with triage steps, verification, and rollback."
seo_title: "Fix Pi-hole Conditional Forwarding Loop and Missing Local DNS"
seo_description: "Trace and stop a Pi-hole conditional forwarding loop so LAN hostnames resolve again, with triage steps, verification, and rollback."
keywords:
  - "pi-hole conditional forwarding loop"
date: "2026-11-17T08:09:21+08:00"
publishDate: "2026-11-17T08:09:21+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

Local hostnames stop resolving after you enable conditional forwarding, and the query log fills with the same name repeating against the same upstream server. The most common root cause is a **pi-hole conditional forwarding loop**: Pi-hole forwards a private reverse lookup to a router that is itself handing out Pi-hole as its DNS server, so the router sends the query straight back. Nothing is broken in the blocklists or the upstream resolvers; the two devices are simply pointing at each other.

## Quick triage before you change a setting

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Query log shows the same PTR name repeating every few seconds | Router forwards back to Pi-hole | Compare the conditional forwarding IP with the router's WAN/LAN DNS |
| `nslookup 192.168.1.50` times out but `nslookup example.com` works | Reverse lookups only are looping | Test a forward lookup and a reverse lookup separately |
| Local names resolve on the Pi-hole host but not on laptops | Clients use a different DNS server | Check the DHCP DNS handout on the router |
| Query log shows `forwarded` to a LAN address, never `reply` | Loop between Pi-hole and router | Confirm the conditional forwarding target is not Pi-hole itself |
| Everything works until you enable conditional forwarding | Configuration, not connectivity | Disable the feature and retest to confirm the change caused it |

## How the loop forms

Conditional forwarding tells Pi-hole: for a specific private domain, send queries to a chosen server instead of your normal upstreams. That is normally the router, so Pi-hole can learn names like `nas.lan` or `printer.home.arpa` that only the router knows.

The loop appears when the router's DNS setting points at Pi-hole. A client asks Pi-hole for `192.168.1.50`. Pi-hole sees a reverse lookup for a private range, forwards it to the router. The router does not hold that record, so it forwards to its configured DNS server, which is Pi-hole. Pi-hole forwards to the router again. The query bounces until it times out, and the client reports a failure.

Forward lookups for public domains usually keep working, which is why the problem looks selective. Only names that depend on the router's local table fail.

## Diagnostic and reproduction steps

Start by confirming the loop exists rather than assuming it. Run these from a client on the LAN, not from the Pi-hole host.

```bash
# Forward lookup should succeed
nslookup example.com 192.168.1.10

# Reverse lookup for a LAN address is the one that loops
nslookup 192.168.1.50 192.168.1.10

# Ask the router directly to see whether it knows the name
nslookup 192.168.1.50 192.168.1.1
```

If the third command also fails, the router does not hold the record and the loop is confirmed. If it succeeds, the router knows the name and the problem is elsewhere.

Next, read the Pi-hole query log. In the web interface, open **Query Log** and filter by the failing name. Look at the status column: repeated `forwarded` entries to a LAN address with no `reply` indicate the loop. On the command line, the log lives at `/var/log/pihole/pihole.log` on current releases and `/var/log/pihole.log` on older installs.

```bash
tail -f /var/log/pihole/pihole.log | grep -i "192.168.1.50"
```

Then check the configuration that drives the behavior. Conditional forwarding is stored in `/etc/pihole/pihole.toml` under the `misc.dnsmasq_lines` or the dedicated conditional forwarding keys, depending on version. Older installs keep it in `/etc/pihole/setupVars.conf` as `REV_SERVER`, `REV_SERVER_DOMAIN`, `REV_SERVER_TARGET`, and `REV_SERVER_CIDR`. Read the values before editing anything.

```bash
grep -i "REV_SERVER" /etc/pihole/setupVars.conf
grep -n "revServer\|conditional" /etc/pihole/pihole.toml
```

Finally, confirm what the router hands out. Log into the router's DHCP settings and note the DNS server it advertises. If that address is the Pi-hole, and the conditional forwarding target is the same router, you have the loop.

## Safe repair steps

Pick one of two clean designs. Do not mix them.

**Option A: Router stays the DNS server for local names only.** Keep conditional forwarding pointed at the router, but stop the router from using Pi-hole as its own upstream. Set the router's WAN DNS to a public resolver such as `1.1.1.1` or your ISP's server. The router then answers local names from its own table and forwards public names outward, never back to Pi-hole. Clients still use Pi-hole for filtering because DHCP hands out the Pi-hole address.

**Option B: Pi-hole owns local names.** Disable conditional forwarding entirely and add static entries under **Local DNS Records** in the Pi-hole interface. This is the better choice for a small, stable set of devices. It removes the dependency on the router's table and eliminates the loop by design.

Whichever option you choose, apply it in one place. If you change the router's WAN DNS, do not also leave conditional forwarding pointed at a server that forwards to Pi-hole.

After the change, flush caches so stale negative answers do not confuse the test.

```bash
# On the Pi-hole host
pihole restartdns

# On a Windows client
ipconfig /flushdns

# On macOS
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## Verification pass condition

Consider the fix complete only when all of these hold at once:

- A reverse lookup for a known LAN address returns a name within two seconds.
- The Pi-hole query log shows a single `forwarded` entry followed by a `reply`, not a repeating chain.
- A public domain lookup still resolves and still shows as filtered or allowed as expected.
- A client that previously failed now resolves the local name without a manual hosts entry.

If any of these fail, revert to the previous configuration before trying the other option.

## Backup and rollback

Before editing, copy the files you intend to change.

```bash
sudo cp /etc/pihole/pihole.toml /etc/pihole/pihole.toml.bak
sudo cp /etc/pihole/setupVars.conf /etc/pihole/setupVars.conf.bak
```

Record the router's original WAN DNS values in a text file or a note. If the change causes resolution failures across the LAN, restore the backup files, run `pihole restartdns`, and put the router's DNS values back. A rollback should return you to the exact state before the edit, including the loop if that was the prior state; that is expected and confirms the rollback worked.

If the loop persists after both options, the environment likely has more than one DHCP server or a second router acting as a DNS relay. The [diagnostic kit](/diagnostic-kit/) covers multi-router and VLAN setups where a single change is not enough.

## Related fixes worth checking

A loop often hides a second problem. If local names still fail after the loop is gone, review [Pi-hole Local DNS Record Missing: Fix a Hostname That Resolves Wrong or Not at All](/guides/pi-hole-setup-help-pi-hole-local-dns-record-missing-1794660079-3/) for record-level issues. If clients ignore Pi-hole entirely, see [Pi-hole Device Not Using DNS: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/). And if the router and Pi-hole are both handing out DHCP, [Pi-hole DHCP DNS Conflict: One Device Still Bypasses Pi-hole](/guides/pi-hole-setup-help-pi-hole-dhcp-dns-conflict-1794660083-4/) explains which one to disable.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## FAQ

### Why do only local hostnames fail while websites still load?

Because the loop only affects queries that Pi-hole forwards to the router. Public names go to your upstream resolvers and never touch the router's local table, so they resolve normally. The failure is confined to private reverse lookups and router-held names.

### Can I keep conditional forwarding and still stop the loop?

Yes, if the router does not use Pi-hole as its own DNS server. Point the router's WAN DNS at a public resolver, keep DHCP handing out the Pi-hole address to clients, and leave conditional forwarding aimed at the router. The router answers local names itself and forwards public names outward.

### How do I know the loop is gone and not just cached?

Flush the client cache and the Pi-hole cache, then run a reverse lookup for an address you have not queried recently. Check the query log for a single forwarded entry followed by a reply. A cached answer would show as a local reply with no forwarding at all.

### Does disabling conditional forwarding break anything?

It removes automatic discovery of router-held names. If you rely on those names, add them as static entries under Local DNS Records first, then disable conditional forwarding. Devices that use public names are unaffected.

If you have tried both designs and the loop returns, [book a short session](/#consult) with the configuration files and router DNS settings in hand rather than guessing at more changes.
