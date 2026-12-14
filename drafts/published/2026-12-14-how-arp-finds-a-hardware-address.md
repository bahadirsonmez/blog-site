---
title: "How ARP finds a device's hardware address"
description: "ARP lets a host learn the hardware address behind an IP address: it broadcasts a question, the owner answers directly, and the answer is cached."
date: 2026-12-14
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers how a packet reaches the last device on a local network, after the CIDR, NAT and DHCP posts. Claims rest on RFC 826 (the request, the direct reply, the table, learning on demand) and RFC 1122 (waiting packet, stale entries, request rate). Simplified on purpose: IPv4 over Ethernet only, no security side, and the address 192.168.1.20 and the step order are my own illustration of the RFC 826 flow.

<!-- end why -->

ARP (Address Resolution Protocol) is how a host on an Ethernet network finds the hardware address that goes with an IP address. The idea to keep: the host asks everyone once, one device answers, and the host writes the answer down.

## The short version

Ethernet frames are addressed to 48-bit hardware addresses, but IP uses 32-bit addresses, and the two do not match. So a host that wants to reach 192.168.1.20 needs a mapping first. ARP supplies it on demand, and the host keeps what it learns in a table called the ARP cache.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="640" height="230" role="img" aria-labelledby="t-arp d-arp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-arp">How a host learns a hardware address with ARP</title>
<desc id="d-arp">Host A broadcasts a request asking who has an IP address. The request reaches all stations. The station that owns the address replies only to Host A, and Host A saves the IP and hardware address pair in its ARP cache.</desc>
<defs><marker id="arp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="50" width="130" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="85" y="87" text-anchor="middle" fill="#160572" font-weight="600">Host A</text>
<rect x="255" y="50" width="130" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="87" text-anchor="middle" fill="#160572" font-weight="600">All stations</text>
<rect x="490" y="50" width="130" height="64" rx="10" fill="#160572"/>
<text x="555" y="87" text-anchor="middle" fill="#ffffff" font-weight="600">IP owner</text>
<rect x="20" y="160" width="130" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="85" y="184" text-anchor="middle" fill="#160572" font-weight="600">ARP cache</text>
<text x="85" y="203" text-anchor="middle" fill="#2c2c2c" font-size="13">IP to MAC</text>
<line x1="152" y1="82" x2="253" y2="82" stroke="#2544a0" stroke-width="2" marker-end="url(#arp-a)"/>
<line x1="387" y1="82" x2="488" y2="82" stroke="#2544a0" stroke-width="2" marker-end="url(#arp-a)"/>
<path d="M555 50V20H85V48" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#arp-a)"/>
<line x1="85" y1="116" x2="85" y2="158" stroke="#2544a0" stroke-width="2" marker-end="url(#arp-a)"/>
<text x="202" y="72" text-anchor="middle" fill="#2c2c2c" font-size="13">1 who has it?</text>
<text x="320" y="134" text-anchor="middle" fill="#2c2c2c" font-size="13">broadcast</text>
<text x="320" y="38" text-anchor="middle" fill="#2c2c2c" font-size="13">2 reply, to Host A only</text>
<text x="95" y="143" fill="#2c2c2c" font-size="13">3 save the pair</text>
</svg>
<figcaption>Host A broadcasts the question, only the owner of the address answers, and A caches the result.</figcaption>
</figure>

## Step by step

1. Host A has a packet for 192.168.1.20 and no cache entry for it, so the packet waits. RFC 1122 requires keeping at least the newest waiting packet.
2. A broadcasts a request to every station on the network, carrying the address it wants to resolve.
3. The device that owns that address replies.
4. The reply goes straight to A, not to everyone, and carries the owner's hardware address.
5. A stores the pair in its cache and sends the waiting packet. A host also records the sender's pair from packets it receives, and a newer hardware address replaces the old one for the same IP address.

| | Request | Reply |
|---|---|---|
| Sent to | every station (broadcast) | the host that asked |
| Sent by | the host with no entry | the owner of the address |
| Carries | the address to resolve | the owner's hardware address |

## Why it matters

Mappings are learned on demand and nothing is broadcast periodically, so a host with a cache entry sends no question at all. The cost is that cached entries can go stale: RFC 1122 requires a way to flush old ones and recommends at most one request per second for the same address.

## Sources

- [RFC 826, An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826.txt): the address mismatch, the broadcast request, the direct reply, the translation table, learning on demand
- [RFC 1122, Requirements for Internet Hosts: Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.txt): section 2.3.2, keeping the waiting packet, flushing stale entries, the request rate limit
