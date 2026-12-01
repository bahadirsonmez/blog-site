---
title: "How NAT lets many devices share one address"
description: "NAT lets many home devices share one public IP address: the router swaps the source address and port, remembers the pairing, and swaps it back on the reply."
date: 2026-12-01
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers the question left open by the DHCP post: the router hands every device a private address, so how does the internet reply to the right one? Claims rest on RFC 3022 (traditional NAT, NAPT) and RFC 1918 (private address blocks). Simplified on purpose: only TCP and UDP and the traditional home-router form; port forwarding, carrier-grade NAT, IPv6 and protocols that carry addresses in their payload are left out. The addresses and ports in the post are examples.

<!-- end why -->

NAT (network address translation) lets many devices at home reach the internet through one public address. The idea to keep: the router rewrites each outgoing packet and remembers the swap, so it can undo it on the reply.

## The short version

Devices at home use private addresses such as 192.168.1.20 (the blocks are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16), and those mean nothing on the public internet. The router talks to the internet with its own public address instead. The form shown here, NAPT, also swaps the port, which is what keeps the devices apart.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="640" height="220" role="img" aria-labelledby="t-nat d-nat" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-nat">A router translating addresses for a phone</title>
<desc id="d-nat">A phone with a private address sends a packet to a router, which sends it to a server on the internet using its own public address. The reply comes back from the server to the router, which swaps the address back and passes it to the phone.</desc>
<defs><marker id="nat-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="nat-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<text x="320" y="32" text-anchor="middle" fill="#2c2c2c" font-size="13">binding: 192.168.1.20:50000 = public address:40001</text>
<rect x="20" y="50" width="150" height="80" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="87" text-anchor="middle" fill="#160572" font-weight="600">Phone</text>
<text x="95" y="109" text-anchor="middle" fill="#2c2c2c" font-size="13">192.168.1.20</text>
<rect x="245" y="50" width="150" height="80" rx="10" fill="#160572"/>
<text x="320" y="87" text-anchor="middle" fill="#ffffff" font-weight="600">Router (NAT)</text>
<text x="320" y="109" text-anchor="middle" fill="#ffffff" font-size="13">public address</text>
<rect x="470" y="50" width="150" height="80" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="87" text-anchor="middle" fill="#160572" font-weight="600">Server</text>
<text x="545" y="109" text-anchor="middle" fill="#2c2c2c" font-size="13">on the internet</text>
<line x1="172" y1="90" x2="243" y2="90" stroke="#2544a0" stroke-width="2" marker-end="url(#nat-a)"/>
<line x1="397" y1="90" x2="468" y2="90" stroke="#2544a0" stroke-width="2" marker-end="url(#nat-a)"/>
<text x="207" y="80" text-anchor="middle" fill="#2c2c2c" font-size="13">1 out</text>
<text x="432" y="80" text-anchor="middle" fill="#2c2c2c" font-size="13">2 out</text>
<path d="M545 132V176H345V134" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#nat-r)"/>
<path d="M295 132V176H95V134" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#nat-r)"/>
<text x="445" y="200" text-anchor="middle" fill="#2c2c2c" font-size="13">3 reply</text>
<text x="195" y="200" text-anchor="middle" fill="#2c2c2c" font-size="13">4 reply, swapped back</text>
</svg>
<figcaption>Numbers show the order; the dashed path is the reply, and the router's binding tells it where to go.</figcaption>
</figure>

## Step by step

1. The phone sends a packet to a server, from its private address and port 50000.
2. The router replaces the source with its own public address and an unused port, here 40001, and stores that pairing as a binding.
3. The server replies to the public address and port 40001.
4. The router finds the binding, puts the phone's address and port back, and passes the reply on.
5. The router only creates a binding when a device inside starts a session. A session started from outside has no binding to use, unless you set up a static mapping.

| Packet | Source | Destination |
|---|---|---|
| Out, leaving the phone | 192.168.1.20:50000 | server |
| Out, after the router | public address:40001 | server |
| Reply, from the server | server | public address:40001 |
| Reply, after the router | server | 192.168.1.20:50000 |

## Why it matters

Many devices share one public address, and a session started from outside has no binding by default. The cost is that reaching something at home from outside, such as a home server, needs a static mapping set up in advance.

## Sources

- [RFC 3022, Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022): NAPT mapping of private address and port to a public address and port, bindings created by outgoing sessions, translation of replies, static mappings for outside access
- [RFC 1918, Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918): the three private address blocks and that they have no meaning on the public internet
