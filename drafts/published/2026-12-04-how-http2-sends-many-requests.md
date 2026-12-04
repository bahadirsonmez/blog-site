---
title: "How HTTP/2 sends many requests over one connection"
description: "HTTP/2 cuts each request and response into small frames and tags them with a stream number, so many exchanges can share one TCP connection."
date: 2026-12-04
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers the question "how can one connection carry many requests at the same time?" Claims rest on RFC 9113 (sections 2, 4.1, 5 and 5.1.1) and MDN's HTTP/2 glossary page. Simplified on purpose: TLS and ALPN, flow control, prioritization, server push, HPACK header compression, the limit on concurrent streams and the reserved stream 0 are left out.

<!-- end why -->

HTTP/2 is a version of HTTP that lets one TCP connection carry many requests and responses at once. The idea to keep: every message is cut into small frames, and each frame says which stream it belongs to.

## The short version

One request and its response make up one stream. The sender splits each message into frames and writes the stream number into every frame header. Frames from different streams can be mixed on the connection, and the receiver sorts them back by that number. A stalled response does not stop the others.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="640" height="220" role="img" aria-labelledby="t-h2 d-h2" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-h2">Frames from three streams share one connection</title>
<desc id="d-h2">A browser and a server are joined by one TCP connection. Four small frames travel on it in the order stream 1, stream 3, stream 1, stream 5, so frames from different streams are mixed.</desc>
<defs><marker id="h2-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="50" width="140" height="120" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="90" y="105" text-anchor="middle" fill="#160572" font-weight="600">Browser</text>
<text x="90" y="128" text-anchor="middle" fill="#2c2c2c" font-size="13">3 requests</text>
<rect x="480" y="50" width="140" height="120" rx="10" fill="#160572"/>
<text x="550" y="115" text-anchor="middle" fill="#ffffff" font-weight="600">Server</text>
<text x="320" y="48" text-anchor="middle" fill="#2c2c2c" font-size="13">One TCP connection</text>
<line x1="162" y1="110" x2="200" y2="110" stroke="#2544a0" stroke-width="2" marker-end="url(#h2-a)"/>
<rect x="204" y="90" width="52" height="40" rx="6" fill="#160572"/>
<text x="230" y="115" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="600">S1</text>
<rect x="264" y="90" width="52" height="40" rx="6" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="290" y="115" text-anchor="middle" fill="#160572" font-size="14" font-weight="600">S3</text>
<rect x="324" y="90" width="52" height="40" rx="6" fill="#160572"/>
<text x="350" y="115" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="600">S1</text>
<rect x="384" y="90" width="52" height="40" rx="6" fill="#f2ebe6" stroke="#d98199" stroke-width="2"/>
<text x="410" y="115" text-anchor="middle" fill="#160572" font-size="14" font-weight="600">S5</text>
<line x1="438" y1="110" x2="476" y2="110" stroke="#2544a0" stroke-width="2" marker-end="url(#h2-a)"/>
<text x="320" y="160" text-anchor="middle" fill="#2c2c2c" font-size="13">each frame names its stream</text>
<text x="320" y="182" text-anchor="middle" fill="#2c2c2c" font-size="13">S1, S3 and S5 are streams</text>
</svg>
<figcaption>Simplified: three requests share one connection, and frames of different streams are mixed.</figcaption>
</figure>

## Step by step

1. The browser opens one TCP connection to the server.
2. For each request it picks a new stream number. Streams that the browser starts get odd numbers: 1, 3, 5.
3. A HEADERS frame opens the stream, and DATA frames carry any body.
4. Every frame starts with the same header, which includes the stream number.
5. The sender may interleave frames from several streams. The receiver groups them by number.
6. The server answers on the same stream numbers.

| Frame header field | Size |
|---|---|
| Length | 24 bits |
| Type | 8 bits |
| Flags | 8 bits |
| Stream identifier | 31 bits (plus 1 reserved bit) |
| Whole header | 9 bytes |

## Why it matters

Many requests share one connection, and a slow response does not hold up the others at the HTTP level. The catch is that they all ride on one TCP connection, so a lost TCP packet can still hold up every stream on it.

## Sources

- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html): section 2 (each request/response exchange has its own stream, streams are largely independent), section 4.1 (the frame header fields), section 5 (frames of different streams are interleaved), section 5.1.1 (client streams are odd-numbered) and section 1 (TCP head-of-line blocking is not solved)
- [HTTP/2 — MDN glossary](https://developer.mozilla.org/en-US/docs/Glossary/HTTP_2): HTTP/2 uses multiplexing to reduce latency and head-of-line blocking, and keeps the HTTP semantics unchanged
