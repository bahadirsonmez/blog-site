---
title: "How traceroute finds the routers on a path"
description: "traceroute sends packets with a tiny time to live so each router on the path drops one and reports back, which reveals the route hop by hop."
date: 2026-12-16
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers how a tool can list routers your computer never contacts, after the earlier posts on how a packet finds its way, NAT and ARP. Claims rest on RFC 791 (the TTL field), RFC 792 (Time Exceeded and Port Unreachable) and the traceroute man page (the defaults). Simplified on purpose: default UDP mode only, and TTL is described as one step per router although RFC 791 defines it in seconds. The router names in the diagram are my own illustration.

<!-- end why -->

traceroute lists the routers between your computer and a server, although your computer never contacts them. It works by sending packets that are meant to die early, so the routers that drop them reveal themselves.

## The short version

Every IP packet carries a Time to Live (TTL) field. A router lowers it as it forwards the packet, and a packet that reaches zero is dropped instead of forwarded. The router that drops it may send the sender an ICMP (Internet Control Message Protocol) Time Exceeded message, which includes the start of the dropped packet so the sender can match it to the probe. traceroute starts at TTL 1 and adds one each round, so each round exposes the next router.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="640" height="230" role="img" aria-labelledby="t-trc d-trc" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-trc">How traceroute finds each router on a path</title>
<desc id="d-trc">Your computer sends probes toward a server through Router 1 and Router 2. A probe with TTL 1 expires at Router 1, and a probe with TTL 2 expires at Router 2. Each of those routers sends a Time Exceeded reply back. A probe with TTL 3 reaches the server, which replies with Port Unreachable.</desc>
<defs><marker id="trc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="trc-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="45" width="120" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="80" y="80" text-anchor="middle" fill="#160572" font-weight="600">Your computer</text>
<rect x="180" y="45" width="120" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="240" y="80" text-anchor="middle" fill="#160572" font-weight="600">Router 1</text>
<rect x="340" y="45" width="120" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="400" y="80" text-anchor="middle" fill="#160572" font-weight="600">Router 2</text>
<rect x="500" y="45" width="120" height="60" rx="10" fill="#160572"/>
<text x="560" y="80" text-anchor="middle" fill="#ffffff" font-weight="600">Server</text>
<line x1="142" y1="75" x2="178" y2="75" stroke="#2544a0" stroke-width="2" marker-end="url(#trc-a)"/>
<line x1="302" y1="75" x2="338" y2="75" stroke="#2544a0" stroke-width="2" marker-end="url(#trc-a)"/>
<line x1="462" y1="75" x2="498" y2="75" stroke="#2544a0" stroke-width="2" marker-end="url(#trc-a)"/>
<text x="240" y="34" text-anchor="middle" fill="#2c2c2c" font-size="13">TTL 1 expires</text>
<text x="400" y="34" text-anchor="middle" fill="#2c2c2c" font-size="13">TTL 2 expires</text>
<text x="560" y="34" text-anchor="middle" fill="#2c2c2c" font-size="13">TTL 3 arrives</text>
<path d="M240 107V150H110V107" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#trc-b)"/>
<path d="M400 107V180H80V107" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#trc-b)"/>
<path d="M560 107V210H50V107" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#trc-b)"/>
<text x="175" y="143" text-anchor="middle" fill="#2c2c2c" font-size="13">Time Exceeded</text>
<text x="250" y="173" text-anchor="middle" fill="#2c2c2c" font-size="13">Time Exceeded</text>
<text x="300" y="203" text-anchor="middle" fill="#2c2c2c" font-size="13">Port Unreachable</text>
</svg>
<figcaption>Each probe lives one hop longer than the last, and whoever ends it replies to your computer.</figcaption>
</figure>

## Step by step

1. traceroute sends a probe with TTL 1. The first router lowers it to zero, drops it and replies with Time Exceeded.
2. The reply carries that router's address, and traceroute prints it with the round-trip time.
3. It repeats with TTL 2, then 3, so each round reveals the next router.
4. By default it sends 3 probes per hop, up to 30 hops, as UDP datagrams to ports starting at 33434.
5. The server finally receives a probe, has no use for that port and replies with Port Unreachable. That tells traceroute the path is complete.

| | Time Exceeded | Port Unreachable |
|---|---|---|
| ICMP type, code | 11, 0 | 3, 3 |
| Sent by | the router where TTL hit zero | the destination host |
| Tells traceroute | a router on the path | the path is complete |

## Why it matters

You see every hop and the delay to it, which helps when a connection is slow. The catch is that a router only may send Time Exceeded, so some hops show up as `*` and stay unknown.

## Sources

- [RFC 791, Internet Protocol](https://www.rfc-editor.org/rfc/rfc791): the TTL field, its decrement at each module and dropping a datagram at zero
- [RFC 792, Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792): Time Exceeded (type 11, code 0), Port Unreachable (type 3, code 3), the returned header and first 64 bits
- [traceroute(8) man page](https://man7.org/linux/man-pages/man8/traceroute.8.html): TTL start at 1, 3 probes per hop, 30 hops, UDP ports from 33434, the `*` on timeout
