---
title: "How UDP sends data without a connection"
description: "UDP hands one small datagram to the network with no handshake and no resend, which keeps it light and leaves reliability to the application."
date: 2026-12-19
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers what UDP does and does not do, as the counterpart to the earlier post on how TCP makes sure data arrives. Claims rest on RFC 768 (header fields, no delivery guarantee), RFC 8085 (connectionless, best effort, typical uses, no congestion control) and RFC 9293 (the TCP comparison). Simplified on purpose: IPv4 and IPv6 differences, fragmentation and UDP-Lite are left out, and only the 8-byte header and field meanings from RFC 768 are used. The port numbers in the diagram are my own illustration.

<!-- end why -->

UDP (User Datagram Protocol) sends a small message from one application to another without first setting up a connection. The idea to keep: it hands your data to the network once and does not check what happens next.

## The short version

Each UDP datagram stands alone. Its header has four fields: a source port, a destination port, a length and a checksum. The ports pick which application on each machine gets the data. UDP does not promise delivery, does not protect against duplicates and does not keep order, so an application that needs those must add them itself.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="640" height="230" role="img" aria-labelledby="t-udp d-udp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-udp">How UDP sends one datagram between two applications</title>
<desc id="d-udp">App A on port 5000 sends one datagram to App B on port 9000. There is no handshake before it. A dashed path from the datagram leads to a box saying a lost datagram is not resent.</desc>
<defs><marker id="udp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="udp-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="50" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="87" text-anchor="middle" fill="#160572" font-weight="600">App A, port 5000</text>
<rect x="245" y="50" width="150" height="64" rx="10" fill="#160572"/>
<text x="320" y="87" text-anchor="middle" fill="#ffffff" font-weight="600">One datagram</text>
<rect x="470" y="50" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="87" text-anchor="middle" fill="#160572" font-weight="600">App B, port 9000</text>
<line x1="172" y1="82" x2="243" y2="82" stroke="#2544a0" stroke-width="2" marker-end="url(#udp-a)"/>
<line x1="397" y1="82" x2="468" y2="82" stroke="#2544a0" stroke-width="2" marker-end="url(#udp-a)"/>
<text x="207" y="72" text-anchor="middle" fill="#2c2c2c" font-size="13">1 send</text>
<text x="432" y="72" text-anchor="middle" fill="#2c2c2c" font-size="13">2 arrive</text>
<line x1="320" y1="116" x2="320" y2="168" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#udp-b)"/>
<text x="332" y="148" text-anchor="start" fill="#2c2c2c" font-size="13">if it is lost</text>
<rect x="245" y="170" width="150" height="44" rx="10" fill="#f2ebe6" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="320" y="198" text-anchor="middle" fill="#160572" font-weight="600">Not resent</text>
</svg>
<figcaption>One datagram goes out with no handshake first, and a lost one is simply gone.</figcaption>
</figure>

## Step by step

1. The application gives UDP some data and a destination port.
2. UDP adds the header. The source port may be zero when no reply is expected.
3. IP carries the datagram to the other machine. There is no handshake before it.
4. The receiver uses the destination port to hand the data to the right application. The checksum also covers the addresses, so a misdelivered packet can be caught.
5. If a packet is lost, UDP does not resend it. The application decides what to do.

| | UDP | TCP |
|---|---|---|
| Header size | 8 bytes | 20 bytes without options |
| Setup | none | three-way handshake |
| Lost data | not resent | resent |
| Order | not guaranteed | kept (ordered byte stream) |

## Why it matters

Request-response protocols such as DNS and media streaming are typical uses, and there is no setup to wait for. The downside is that loss and order become the application's job, and UDP has no congestion control, so the application has to limit its own sending rate.

## Sources

- [RFC 768, User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768): the four header fields, optional source port, checksum coverage, no guarantee of delivery or duplicate protection
- [RFC 8085, UDP Usage Guidelines](https://www.rfc-editor.org/rfc/rfc8085): no connection setup, best-effort delivery, no retransmission, no congestion control, typical uses
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293): the TCP side of the table (connection setup, reliable ordered stream, 20-byte header without options)
