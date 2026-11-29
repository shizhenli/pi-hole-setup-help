---
title: "Does Your Router Forward DNS to Pi-hole? Check the Query Log"
description: "When clients list the router as DNS, use a timed lookup and Pi-hole’s Query Log to distinguish DNS forwarding from a bypass."
seo_title: "Check Whether a Router Forwards DNS to Pi-hole"
seo_description: "When clients list the router as DNS, use a timed lookup and Pi-hole’s Query Log to distinguish DNS forwarding from a bypass."
keywords:
  - "pi-hole router dns setting"
date: 2026-11-15T18:54:19+08:00
publishDate: 2026-11-15T18:54:19+08:00
draft: false
categories:
  - "DNS Filtering"
category_slug: "dns-filtering"
---

A client that lists the router as its DNS server tells you where the client sends a query. The router can still forward that query to Pi-hole. Test the route before changing DHCP or disabling the router's DNS proxy.

## Compare a direct query with the client's normal route

1. Open Pi-hole's **Query Log**. From one test device, run `nslookup example.com PI_HOLE_IP`, replacing `PI_HOLE_IP` with Pi-hole's LAN address. Look for a matching query in the log. This checks direct reachability to Pi-hole.
2. On the same device, run a normal lookup without a server argument. Pick a hostname you have not queried recently to reduce the chance that the router serves a cached response. Note the exact hostname and time.
3. Check the log again. If the query appears under the router's address, the router is forwarding to Pi-hole. If you only see the direct test, repeat with another uncached hostname and check the router's upstream DNS setting before concluding that normal traffic bypasses Pi-hole.

A blocked reply can be an unspecified address, NXDOMAIN, or another result depending on Pi-hole's [blocking mode](https://docs.pi-hole.net/ftldns/blockingmode/). Use the Query Log to verify which resolver handled the request.

![A laptop showing Pi-hole query logs and DNS settings](/images/service-detail-960.webp "Pi-hole query and DNS rollback check")

## Choose what to change

Keep the current forwarding setup if filtering works and you only need network-wide results. If you need individual client reporting, follow the [direct DHCP setup](/guides/pi-hole-setup-help-pi-hole-router-dns-settings-1794667328-2/). When testing alternatives, save the router's original DNS settings and avoid configuring the router and Pi-hole to use each other as upstream resolvers. See Pi-hole's [router configuration example](https://docs.pi-hole.net/routers/fritzbox/) for how these two setups differ.

If you still cannot tell which resolver handled the query, [ask for help](/#consult) and include the test time and Query Log result.
