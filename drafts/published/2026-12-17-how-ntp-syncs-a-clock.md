---
title: "How NTP keeps a computer's clock in sync"
description: "NTP uses four timestamps from a single request and reply to work out how far a clock is off and how long the trip took."
date: 2026-12-17
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers how a computer learns the right time over a network, continuing the ARP and traceroute posts. Claims rest on RFC 5905 (the four timestamps, the two formulas, stratum values, the server answering at once, tolerance of lost packets) and Apple's Mac help page (automatic time from a network time server). Simplified on purpose: client/server mode only, no filtering or clock discipline, no security. The example values are my own made-up units run through the RFC formulas. The sentence about averaging the two directions is my reading, not RFC wording, and the post says so.

<!-- end why -->

NTP, the Network Time Protocol, is how a computer sets its clock from a time server on the network. The idea to keep: one request and one reply carry four timestamps, and a little arithmetic on them gives the clock error.

## The short version

The client reads its own clock when it sends the request. The server reads its clock when the request arrives and again when it replies, and the client reads its clock when the reply lands. Those four readings tell the client how long the trip took and how far its clock is from the server's.

Servers are layered by stratum. Stratum 1 is a primary server tied to a reference clock traceable to UTC, each layer below adds one up to 15, and 16 means not synchronized.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="640" height="270" role="img" aria-labelledby="t-ntp d-ntp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-ntp">How an NTP client works out its clock error</title>
<desc id="d-ntp">The client sends a request stamped T1 to the NTP server. The server, which is synced to a reference clock, replies with T2 and T3. The client notes T4 and computes the offset and the delay.</desc>
<defs><marker id="ntp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="ntp-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="470" y="8" width="150" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="31" text-anchor="middle" fill="#160572" font-weight="600">Reference clock</text>
<text x="545" y="49" text-anchor="middle" fill="#2c2c2c" font-size="13">UTC</text>
<rect x="20" y="100" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="137" text-anchor="middle" fill="#160572" font-weight="600">Client</text>
<rect x="470" y="100" width="150" height="64" rx="10" fill="#160572"/>
<text x="545" y="137" text-anchor="middle" fill="#ffffff" font-weight="600">NTP server</text>
<rect x="20" y="205" width="150" height="50" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="236" text-anchor="middle" fill="#160572" font-weight="600">Offset, delay</text>
<line x1="545" y1="62" x2="545" y2="98" stroke="#2544a0" stroke-width="2" marker-end="url(#ntp-a)"/>
<line x1="172" y1="120" x2="468" y2="120" stroke="#2544a0" stroke-width="2" marker-end="url(#ntp-a)"/>
<line x1="468" y1="148" x2="172" y2="148" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#ntp-r)"/>
<line x1="95" y1="166" x2="95" y2="203" stroke="#2544a0" stroke-width="2" marker-end="url(#ntp-a)"/>
<text x="535" y="85" text-anchor="end" fill="#2c2c2c" font-size="13">synced to</text>
<text x="320" y="112" text-anchor="middle" fill="#2c2c2c" font-size="13">1 request (T1)</text>
<text x="320" y="170" text-anchor="middle" fill="#2c2c2c" font-size="13">2 reply (T2, T3)</text>
<text x="107" y="190" fill="#2c2c2c" font-size="13">3 note T4, compute</text>
</svg>
<figcaption>One request and one reply give the client T1 to T4, enough to compute the offset and the delay.</figcaption>
</figure>

## Step by step

1. The client sends a request carrying T1, the time on its own clock.
2. The server records T2 when the request arrives and T3 when it replies. In client/server mode it answers right away.
3. The client records T4 when the reply arrives.
4. Delay is the whole round trip minus the time the server held the packet.
5. Offset is the average of the gap seen on the way out and the gap seen on the way back.

| Example in made-up units | Recorded by | Value |
|---|---|---|
| T1, request sent | client | 100 |
| T2, request received | server | 160 |
| T3, reply sent | server | 162 |
| T4, reply received | client | 122 |
| Delay = (T4-T1)-(T3-T2) | client | 20 |
| Offset = ((T2-T1)+(T3-T4))/2 | client | 50 |

## Why it matters

A Mac's "Set time and date automatically" setting takes the time from a network time server, and NTP is the widely used protocol for that job. It survives lost or duplicated packets, but accuracy falls as stratum and round-trip delay grow. Simplified, my reading and not the RFC's wording: averaging the two directions works best when the trip out and back take about equally long.

## Sources

- [RFC 5905, Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905.html): sections 2, 3, 5, 7.3 and 8, the reference clock, stratum values, the immediate server reply, the four timestamps, the offset and delay formulas, tolerance of lost packets
- [Set the date and time automatically on Mac, Apple Support](https://support.apple.com/guide/mac-help/set-the-date-and-time-automatically-mchlp2996/mac): the Mac setting that takes the time from a network time server
