---
title: "How CIDR prefixes split an address"
description: "A CIDR prefix such as /16 says how many leading bits of an IPv4 address name the network. The rest name the host, and routers pick the longest matching prefix."
date: 2026-12-13
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers what the number after the slash in 172.16.0.0/16 means. Claims rest on RFC 4632 (prefix notation, old classes, aggregation, longest-prefix match) and RFC 1918 (private blocks). Simplified on purpose: the 10.1.2.3 routing example and the host counts are my own arithmetic from those rules, and the two routes are made up for illustration.

<!-- end why -->

CIDR (Classless Inter-Domain Routing) is the notation behind addresses like 172.16.0.0/16. The idea to keep: the number after the slash says how many bits, counted from the left, name the network, and the remaining bits name the device.

## The short version

An IPv4 address has 32 bits. A prefix such as /16 marks the first 16 as the network part and the last 16 as the host part. Before CIDR, networks came in three fixed sizes (Class A, B and C). Now any length from /0 to /32 works, and the old sizes are just /8, /16 and /24.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="640" height="270" role="img" aria-labelledby="t-cidr d-cidr" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-cidr">A /16 prefix split into network bits and host bits, and a router choosing the longer prefix</title>
<desc id="d-cidr">The address 172.16.0.0/16 is drawn as a bar: the first 16 bits are the network part and the last 16 bits are the host part. Below, a packet for 10.1.2.3 matches two routes, 10.0.0.0/8 and 10.1.0.0/16, and the longer prefix, /16, wins.</desc>
<defs><marker id="cidr-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<text x="320" y="30" text-anchor="middle" fill="#2c2c2c" font-size="14">172.16.0.0/16 = 32 bits</text>
<rect x="20" y="42" width="300" height="56" rx="10" fill="#160572"/>
<text x="170" y="76" text-anchor="middle" fill="#ffffff" font-weight="600">Network: first 16 bits</text>
<rect x="320" y="42" width="300" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="470" y="76" text-anchor="middle" fill="#160572" font-weight="600">Host: last 16 bits</text>
<rect x="20" y="162" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="196" text-anchor="middle" fill="#160572" font-weight="600">To 10.1.2.3</text>
<rect x="290" y="130" width="170" height="50" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="375" y="161" text-anchor="middle" fill="#160572" font-weight="600">10.0.0.0/8</text>
<rect x="290" y="200" width="170" height="50" rx="10" fill="#160572"/>
<text x="375" y="231" text-anchor="middle" fill="#ffffff" font-weight="600">10.1.0.0/16</text>
<line x1="172" y1="182" x2="288" y2="158" stroke="#2544a0" stroke-width="2" marker-end="url(#cidr-a)"/>
<line x1="172" y1="198" x2="288" y2="222" stroke="#2544a0" stroke-width="2" marker-end="url(#cidr-a)"/>
<text x="472" y="160" fill="#2c2c2c" font-size="13">matches, shorter</text>
<text x="472" y="230" fill="#2c2c2c" font-size="13">matches, longer: wins</text>
</svg>
<figcaption>Top: one prefix splits the address into network and host bits. Bottom: a packet matching two routes goes by the longer prefix.</figcaption>
</figure>

## Step by step

1. Read the number after the slash as the count of network bits, so /24 leaves 32 - 24 = 8 host bits.
2. Addresses that share those network bits belong to the same network.
3. The host bits number the devices inside it: 2 to the power of the host bits, as in the table.
4. A provider can announce many customer prefixes as one shorter prefix, which keeps routing tables small.
5. When several routes match a packet, the router uses the longest prefix. 10.1.2.3 fits both routes in the diagram, and /16 wins.

| Prefix | Host bits | Addresses | Old class |
|---|---|---|---|
| /8 | 24 | 16,777,216 | Class A |
| /16 | 16 | 65,536 | Class B |
| /24 | 8 | 256 | Class C |

## Why it matters

The private blocks are written this way (10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16), and the longest-match rule is why a specific route beats a general one. The cost: aggregation only works when addresses come in provider blocks, so a site that switches provider without renumbering weakens it.

## Sources

- [RFC 4632, Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632.html): prefix notation and the 0 to 32 length, the old Class A, B and C sizes, aggregation of provider blocks, the longest-prefix match rule
- [RFC 1918, Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918.html): the three private blocks
