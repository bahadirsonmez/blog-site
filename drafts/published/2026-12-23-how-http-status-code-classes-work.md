---
title: "How HTTP status code classes work"
description: "The first digit of an HTTP status code sorts it into a class. A client that meets an unknown code still knows how to react."
date: 2026-12-23
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers how a client can react to a status code it has never seen. Claims rest on RFC 9110 section 15 (class by first digit, the x00 rule, class names and example codes) and the MDN status reference (class ranges, Service Unavailable with Retry-After). Simplified on purpose: the 1xx interim replies and most individual codes are left out.

<!-- end why -->

An HTTP status code is the three-digit number in a server's response. The idea to keep: the first digit gives the class, and the class tells a client what kind of reply it got.

## The short version

The first digit sorts every code into a class: success, redirection, client error or server error. The 1xx class holds interim replies and is left out here. The last two digits pick the specific meaning inside the class, but they play no part in the sorting. That is why a client can act on a code it has never seen: the spec tells it to treat an unknown code as the x00 code of its class.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 276" width="640" height="276" role="img" aria-labelledby="t-hsc d-hsc" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-hsc">How the first digit of a status code picks the class</title>
<desc id="d-hsc">A status code box has four arrows, one to each class: 2xx success, 3xx redirection, 4xx client error and 5xx server error. A dashed arrow from an unknown code points up into the status code box and is labeled read as x00.</desc>
<defs><marker id="hsc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="hsc-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="16" y="94" width="176" height="84" rx="10" fill="#160572"/>
<text x="104" y="130" text-anchor="middle" fill="#ffffff" font-weight="600">Status code</text>
<text x="104" y="154" text-anchor="middle" fill="#ffffff" font-size="13">first digit decides</text>
<rect x="16" y="222" width="176" height="44" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="104" y="249" text-anchor="middle" fill="#160572" font-weight="600">Unknown code</text>
<rect x="400" y="12" width="224" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="512" y="34" text-anchor="middle" fill="#160572" font-weight="600">2xx Success</text>
<text x="512" y="54" text-anchor="middle" fill="#2c2c2c" font-size="13">the request worked</text>
<rect x="400" y="76" width="224" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="512" y="98" text-anchor="middle" fill="#160572" font-weight="600">3xx Redirection</text>
<text x="512" y="118" text-anchor="middle" fill="#2c2c2c" font-size="13">more action is needed</text>
<rect x="400" y="140" width="224" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="512" y="162" text-anchor="middle" fill="#160572" font-weight="600">4xx Client error</text>
<text x="512" y="182" text-anchor="middle" fill="#2c2c2c" font-size="13">the request is the problem</text>
<rect x="400" y="204" width="224" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="512" y="226" text-anchor="middle" fill="#160572" font-weight="600">5xx Server error</text>
<text x="512" y="246" text-anchor="middle" fill="#2c2c2c" font-size="13">the server failed</text>
<line x1="194" y1="124" x2="398" y2="40" stroke="#2544a0" stroke-width="2" marker-end="url(#hsc-a)"/>
<line x1="194" y1="132" x2="398" y2="102" stroke="#2544a0" stroke-width="2" marker-end="url(#hsc-a)"/>
<line x1="194" y1="140" x2="398" y2="166" stroke="#2544a0" stroke-width="2" marker-end="url(#hsc-a)"/>
<line x1="194" y1="148" x2="398" y2="230" stroke="#2544a0" stroke-width="2" marker-end="url(#hsc-a)"/>
<line x1="104" y1="220" x2="104" y2="180" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#hsc-b)"/>
<text x="114" y="204" fill="#2c2c2c" font-size="13">read as x00</text>
</svg>
<figcaption>Simplified: the first digit picks the class, and a code the client does not know falls back to the x00 code of its class.</figcaption>
</figure>

## Step by step

1. The server sends a three-digit code with every response.
2. The client reads the first digit to find the class.
3. If it knows the exact code, it acts on that meaning.
4. If the code is new to it, it treats it as the x00 code of that class, so an unknown 2xx code counts as plain success.

| Class | Range | Meaning | Example |
|---|---|---|---|
| Success | 200-299 | the request worked | 200 OK |
| Redirection | 300-399 | further action is needed | 301 Moved Permanently |
| Client error | 400-499 | the request is invalid or cannot be met | 404 Not Found |
| Server error | 500-599 | the server could not meet a valid request | 503 Service Unavailable |

## Why it matters

New codes can be added without breaking old clients, because the class alone is enough to react sensibly; the cost is that a class is coarse, so you still need the exact code to learn why a request failed. MDN says a Service Unavailable reply is for a temporary state and should carry a Retry-After header. For the redirect class in action, see [How HTTP redirects work](/posts/how-http-redirects-work/).

## Sources

- [RFC 9110: HTTP Semantics, section 15](https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes): three-digit codes, class by the first digit, unknown codes treated as x00, class names and example codes (15.2 to 15.6)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status): class ranges, and the Service Unavailable and Retry-After guidance
