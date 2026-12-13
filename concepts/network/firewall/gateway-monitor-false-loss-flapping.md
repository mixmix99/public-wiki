---
type: concept
title: Multi-WAN gateway monitor target can report false packet loss
description: A healthy WAN line can be marked down and flap if its monitor IP drops or rate-limits ICMP; how to prove it and fix it.
tags: [opnsense, gateway, multi-wan, dpinger, failover]
status: draft
resource:
created: 2026-12-13T13:26:13Z
updated: 2026-12-13T13:26:13Z
generated:
  by: claude/sonnet-5.5
  at: 2026-12-13T13:26:13Z
verified: []
stale_after: 2028-12-12T13:26:13Z
sources:
- id: 2026-12-13-gateway-monitor-false-loss-flapping
  resource: private:/sources/network/firewall/2026-12-13-gateway-monitor-false-loss-flapping.md
relations: []
superseded_by:
---

# Multi-WAN gateway monitor target can report false packet loss

On a router with several internet lines (OPNsense, pfSense), each line is judged "up" or "down" by pinging
one **monitor IP** through it. If that one target drops or rate-limits the pings, a perfectly healthy line
is declared faulty, and the router moves traffic to another line and back, over and over.

## How it works

OPNsense's gateway monitor (`dpinger`) sends an ICMP echo once per second to the gateway's monitor IP and
keeps the loss and latency of the last time window. Two thresholds decide the state (defaults: loss
10 % / 20 %, latency 200 ms / 500 ms): above the low limit the gateway is *loss*, above the high limit
it is *down*. Gateway groups with a trigger level of "Packet Loss and High Latency" use that state to
move policy-routed traffic to the next tier.

```mermaid
flowchart LR
  P[dpinger pings monitor IP] --> L{loss in window}
  L -- above high limit --> D[gateway down]
  D --> F[group moves clients to the next tier]
  F --> R[state change: dpinger restarts, statistics reset]
  R --> P
  L -- below limit --> U[gateway up, clients move back]
  U --> P
```

Because the verdict rests on a **single remote host**, anything that makes that host answer less often looks
exactly like a line problem: ICMP rate limiting or de-prioritisation on the provider path to a public DNS
anycast address, a congested peering route towards that address, and so on. The line itself can be fine.

## When to use it / trade-offs

- Pick a monitor IP that answers ICMP reliably **through that specific line**. A public resolver is
  convenient but is not guaranteed to behave the same on every provider.
- A monitor inside the provider's own network (the first hop beyond the modem or a provider DNS server) is
  often more stable but would not notice a failure further upstream.
- Each gateway needs its **own** monitor IP: OPNsense adds a host route per monitor IP so the probe leaves
  through the right line. Two gateways cannot share one.
- Keep the loss and latency thresholds at default unless you have a reason. Raising them hides real
  problems; they only add tolerance for noisy but working lines.

## Pitfalls

- **False flapping looks like "the line has frequent outages".** The signs are alerts such as
  `none -> loss -> down -> none` every 10–30 seconds with a **constant round-trip time** in System → Gateways
  → Log File (severity *Informational*; the default *Warning* view only shows the monitor restarts). A line
  that really fails shows a latency jump or total loss for a stretch, not a steady 10–25 % with normal RTT.
- **Services bound to a line's public IP break on every failover.** IPTV boxes, some streaming and banking
  services refuse a changed source address. A gateway that flaps therefore breaks them even though internet
  access itself continues. Pin such devices to a single gateway with a firewall rule above the group rule
  (no failover for them), and fix the cause of the flapping first.
- **Check the physical link before blaming it.** On a DSL line the modem's status page shows connection
  time, resyncs, CRC errors and noise margin. A long uptime with zero errors points at the monitor, not the
  copper.
- **Every state change restarts the monitor** and resets its statistics, which can keep a borderline
  gateway oscillating.

How to prove it in two minutes: ping at least two targets (for example the current monitor IP and another
reliable public address) from the **router's address on that line's interface** (Interfaces → Diagnostics →
Ping, *Source address* = that address) for about a minute. If one target loses 20 % and the other loses
nothing, change the monitor IP of that gateway (System → Gateways → Configuration → *Monitor IP*) to the
reliable one, save and apply. In the observed case the old target lost 25 % (63 of 84 replies) and the new
one lost nothing (98 of 98) over the same line, and the flapping stopped immediately.

## Related

- [OPNsense regenerates /etc/hosts](opnsense-regenerates-etc-hosts.md) — another OPNsense behaviour that
  looks like a network outage but is not one.

## Sources

- [Original session notes (private)](../../../../../sources/network/firewall/2026-12-13-gateway-monitor-false-loss-flapping.md)
