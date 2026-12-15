---
title: "How HSTS makes a browser use HTTPS only"
description: "HSTS is a response header that tells a browser to use HTTPS only: it rewrites http:// addresses itself and refuses to continue past certificate errors."
date: 2026-12-15
tags: [how-it-works, security]
status: draft
---

## Why this topic

Answers the question the HTTPS and redirect posts leave open: why the very first http:// request is still risky, and how a browser avoids sending later ones. Claims rest on RFC 6797 (the header, max-age, ignoring the header over HTTP, the rewrite from http to https, hard failure on errors, the first-visit weakness) and MDN (the example value, renewal of max-age, the preload list). Simplified on purpose: one site and one header, no ports other than 80 and 443, and no preload submission process.

<!-- end why -->

HSTS (HTTP Strict Transport Security) is a response header that tells a browser to talk to a site over HTTPS only. The idea to keep: the browser remembers the instruction and rewrites http:// addresses itself, before any request leaves.

## The short version

A site sends the `Strict-Transport-Security` header in an HTTPS response. The browser stores the site name for the time given in `max-age`. Until that time runs out, every http:// address for the site is changed to https:// inside the browser, and a certificate error ends the connection instead of showing a warning you can click past. A copy of the header that arrives over plain HTTP is ignored.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="640" height="240" role="img" aria-labelledby="t-hsts d-hsts" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-hsts">How a browser remembers HSTS and rewrites http addresses</title>
<desc id="d-hsts">On the first visit the browser connects to the site over HTTPS and the site's reply carries the HSTS header, which the browser saves in its HSTS list. Later, when an http address for that site is typed, the browser looks it up in the list and rewrites it to https before sending anything.</desc>
<defs><marker id="hsts-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<text x="20" y="28" fill="#2c2c2c" font-size="13">First visit</text>
<text x="20" y="148" fill="#2c2c2c" font-size="13">Later visit</text>
<rect x="20" y="40" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="73" text-anchor="middle" fill="#160572" font-weight="600">Browser</text>
<rect x="245" y="40" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="73" text-anchor="middle" fill="#160572" font-weight="600">Site over HTTPS</text>
<rect x="245" y="160" width="150" height="56" rx="10" fill="#160572"/>
<text x="320" y="185" text-anchor="middle" fill="#ffffff" font-weight="600">HSTS list</text>
<text x="320" y="204" text-anchor="middle" fill="#ffffff" font-size="12">inside the browser</text>
<rect x="20" y="160" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="193" text-anchor="middle" fill="#160572" font-weight="600">http:// address</text>
<rect x="470" y="160" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="193" text-anchor="middle" fill="#160572" font-weight="600">https:// request</text>
<line x1="172" y1="68" x2="243" y2="68" stroke="#2544a0" stroke-width="2" marker-end="url(#hsts-a)"/>
<line x1="320" y1="98" x2="320" y2="158" stroke="#2544a0" stroke-width="2" marker-end="url(#hsts-a)"/>
<line x1="172" y1="188" x2="243" y2="188" stroke="#2544a0" stroke-width="2" marker-end="url(#hsts-a)"/>
<line x1="397" y1="188" x2="468" y2="188" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#hsts-a)"/>
<text x="207" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">1 visit</text>
<text x="332" y="134" fill="#2c2c2c" font-size="13">2 header saved</text>
<text x="207" y="178" text-anchor="middle" fill="#2c2c2c" font-size="13">3 look up</text>
<text x="432" y="178" text-anchor="middle" fill="#2c2c2c" font-size="13">4 rewrite</text>
</svg>
<figcaption>The header is saved once over HTTPS; after that the browser rewrites http:// addresses on its own.</figcaption>
</figure>

## Step by step

1. On a visit over HTTPS, the site's response carries `Strict-Transport-Security: max-age=<seconds>`.
2. The browser saves the site name for that many seconds, and each new response with the header restarts the countdown.
3. Later you type or click an http:// address for the same site.
4. The browser rewrites it to https:// before sending anything, so port 80 becomes 443.
5. If the certificate fails, the connection ends and there is no way to click through.

| Header value | What the browser does |
|---|---|
| `max-age=31536000` | remembers the site for one year |
| `max-age=31536000; includeSubDomains` | same, and covers the subdomains |
| `max-age=0` | deletes the stored policy |

## Why it matters

Once a site is known, the browser sends no HTTP request for it at all, and an invalid certificate cannot be waved through. The weak spot is the first visit: if it happens over plain HTTP, that request is unprotected, which is what the browser's built-in preload list is for.

## Sources

- [RFC 6797, HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797.html): the header and max-age, ignoring the header over HTTP, rewriting http to https, hard failure on certificate errors, the first-visit weakness
- [MDN, Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security): the example value, renewal of max-age on every response, the preload list
