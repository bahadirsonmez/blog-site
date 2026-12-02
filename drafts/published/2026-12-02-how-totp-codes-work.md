---
title: "How TOTP codes work"
description: "Your authenticator app and the server turn a shared secret and the clock into the same six digits, so a login only sends the code."
date: 2026-12-02
tags: [how-it-works, security]
status: draft
---

## Why this topic

Answers how an authenticator app and a server arrive at the same six digits without talking to each other. The claims rest on RFC 6238 (the time step, one step of tolerance, single use, unique keys) and RFC 4226 (HMAC-SHA-1, dynamic truncation, at least six digits). Simplified on purpose: the SHA-256 and SHA-512 variants, the 8-byte counter format and resynchronisation are left out.

<!-- end why -->

A TOTP code is the six-digit number an authenticator app shows and replaces every 30 seconds. Your phone and the server both compute it from a shared secret and the clock, so a login sends only the code.

## The short version

At setup, the server and your app get the same secret key, K. After that, both turn the current time into a counter T that goes up by one every 30 seconds, mix it with K using HMAC-SHA-1, and cut the result down to six digits. The server compares the code you type with the one it computed itself.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="640" height="270" role="img" aria-labelledby="t-totp d-totp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-totp">How a phone and a server compute the same TOTP code</title>
<desc id="d-totp">The server and the phone share a secret K once at setup. Each side computes HMAC-SHA-1 of K and the time counter T. The phone's code is typed in, the server compares it with its own code, and they match.</desc>
<defs><marker id="totp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="235" y="12" width="170" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="34" text-anchor="middle" fill="#160572" font-weight="600">Shared secret K</text>
<text x="320" y="53" text-anchor="middle" fill="#2c2c2c" font-size="13">shared once, at setup</text>
<rect x="20" y="110" width="170" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="105" y="136" text-anchor="middle" fill="#160572" font-weight="600">Phone</text>
<text x="105" y="157" text-anchor="middle" fill="#2c2c2c" font-size="13">HMAC-SHA-1(K, T)</text>
<rect x="450" y="110" width="170" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="535" y="136" text-anchor="middle" fill="#160572" font-weight="600">Server</text>
<text x="535" y="157" text-anchor="middle" fill="#2c2c2c" font-size="13">HMAC-SHA-1(K, T)</text>
<rect x="235" y="205" width="170" height="56" rx="10" fill="#160572"/>
<text x="320" y="238" text-anchor="middle" fill="#ffffff" font-weight="600">Codes match?</text>
<line x1="265" y1="66" x2="150" y2="108" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#totp-a)"/>
<line x1="375" y1="66" x2="490" y2="108" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#totp-a)"/>
<path d="M105 176V233H233" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#totp-a)"/>
<path d="M535 176V233H407" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#totp-a)"/>
<text x="170" y="92" text-anchor="middle" fill="#2c2c2c" font-size="13">1 setup</text>
<text x="470" y="92" text-anchor="middle" fill="#2c2c2c" font-size="13">1 setup</text>
<text x="170" y="225" text-anchor="middle" fill="#2c2c2c" font-size="13">2 phone's code</text>
<text x="470" y="225" text-anchor="middle" fill="#2c2c2c" font-size="13">3 its own code</text>
<text x="20" y="262" fill="#2c2c2c" font-size="13">T = floor(time / 30)</text>
</svg>
<figcaption>Simplified: both sides compute the code on their own, and only the phone's code travels to the server.</figcaption>
</figure>

## Step by step

1. The server creates a unique random K for your account, and your app stores a copy.
2. Both sides compute T as the Unix time divided by 30, rounded down. T is 1 at second 59 and 2 at second 60.
3. Each side computes HMAC-SHA-1 of K and T, which gives 20 bytes.
4. The last four bits of the last byte pick an offset. Four bytes from there, with the top bit cleared, become a number, and the remainder after dividing by 1,000,000 is the code.
5. You type the code. The server compares it with its own, allows at most one time step of slack for network delay, and rejects a code it has already accepted.

## Why it matters

A stolen code expires quickly and works only once, which is the upside. The catch is K: whoever holds it can compute every future code, so each account needs its own secret.

## Sources

- [RFC 6238, TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238): T from the Unix time and a 30-second step, one step of tolerance, single use, a unique key per client
- [RFC 4226, HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226): HMAC-SHA-1 of the key and counter, dynamic truncation, six digits at minimum, the user sends only the code
