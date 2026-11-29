---
title: "How DHCP gives your device an address"
description: "A device broadcasts DISCOVER, a server sends OFFER, the device sends REQUEST, and the server confirms with ACK. The address is a lease that gets renewed."
date: 2026-11-29
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers "what happens first when a device joins a network?" and fills the gap before the DNS and packet-path posts. Claims rest on RFC 2131 (the protocol) and RFC 2132 (the option codes). Simplified on purpose: whether OFFER and ACK are broadcast or sent directly depends on flags (RFC 2131 section 4.1), which the post leaves out. The "different address" line under Why it matters is my reading of the lease rules, labelled as such. Publish slot: tomorrow's How it works run.

<!-- end why -->

DHCP is how a device gets an IP address when it joins a network, without anyone typing one in. The idea to keep: the address is a lease, and the device renews it before it runs out.

## The short version

A new device does not know the network yet, so it asks everyone on the local network for help. A DHCP server answers with an address, the device accepts, and the server confirms. The offer also carries the subnet mask, the router, the DNS server and the length of the lease.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" width="640" height="280" role="img" aria-labelledby="t-dhcp d-dhcp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-dhcp">The four DHCP messages and the renewal</title>
<desc id="d-dhcp">A device sends DISCOVER as a broadcast to a DHCP server. The server answers with OFFER. The device sends REQUEST as a broadcast. The server confirms with ACK. Later, a dashed path shows the device renewing the lease with the server.</desc>
<defs><marker id="dhcp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="dhcp-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="20" width="180" height="180" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="110" y="105" text-anchor="middle" fill="#160572" font-weight="600">Device</text>
<text x="110" y="127" text-anchor="middle" fill="#2c2c2c" font-size="13">needs an address</text>
<rect x="440" y="20" width="180" height="180" rx="10" fill="#160572"/>
<text x="530" y="105" text-anchor="middle" fill="#ffffff" font-weight="600">DHCP server</text>
<text x="530" y="127" text-anchor="middle" fill="#ffffff" font-size="13">offers an address</text>
<line x1="202" y1="55" x2="438" y2="55" stroke="#2544a0" stroke-width="2" marker-end="url(#dhcp-a)"/>
<line x1="438" y1="95" x2="202" y2="95" stroke="#2544a0" stroke-width="2" marker-end="url(#dhcp-a)"/>
<line x1="202" y1="135" x2="438" y2="135" stroke="#2544a0" stroke-width="2" marker-end="url(#dhcp-a)"/>
<line x1="438" y1="175" x2="202" y2="175" stroke="#2544a0" stroke-width="2" marker-end="url(#dhcp-a)"/>
<text x="320" y="46" text-anchor="middle" fill="#2c2c2c" font-size="13">1 DISCOVER (broadcast)</text>
<text x="320" y="86" text-anchor="middle" fill="#2c2c2c" font-size="13">2 OFFER</text>
<text x="320" y="126" text-anchor="middle" fill="#2c2c2c" font-size="13">3 REQUEST (broadcast)</text>
<text x="320" y="166" text-anchor="middle" fill="#2c2c2c" font-size="13">4 ACK</text>
<path d="M110 202V250H530V204" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#dhcp-r)"/>
<text x="320" y="242" text-anchor="middle" fill="#2c2c2c" font-size="13">later: renew before the lease ends</text>
</svg>
<figcaption>Numbers show the order of the messages; the dashed path is the renewal.</figcaption>
</figure>

## Step by step

1. The device broadcasts DISCOVER on its local subnet: is there a server?
2. A server answers with OFFER, proposing an address. Several servers can each make an offer.
3. The device picks one offer and broadcasts REQUEST, naming the server it chose.
4. That server sends ACK, and the lease starts.
5. A server should check that an address is unused before offering it. The device should check again after the ACK, and if the address is taken it sends DHCPDECLINE and starts over.
6. The device renews on two timers, both counted from the start of the lease. If the lease ends with no ACK, it stops using the address and begins again at DISCOVER.

| | First timer (T1) | Second timer (T2) |
|---|---|---|
| Default point in the lease | 50% | 87.5% |
| REQUEST goes to | the server that gave the lease | any server, by broadcast |

## Why it matters

Nobody sets addresses by hand, and the checks before the offer and after the ACK make clashes less likely. The cost is that the address is only borrowed: if renewal fails, the device starts over, and in my reading it can end up with a different address.

## Sources

- [RFC 2131, Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131): the four-message exchange, the lease, the renewal timers and their defaults, what happens when a lease expires, and the address checks before and after the offer
- [RFC 2132, DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132): the subnet mask, router, DNS server and lease time options that come with the offer
