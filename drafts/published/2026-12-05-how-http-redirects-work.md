---
title: "How an HTTP redirect works"
description: "A redirect is a 3xx reply with a Location header. The browser asks again at the new address, and the status code says if the move is permanent."
date: 2026-12-05
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers the question "what happens when a link or a form sends the browser to another address?" The URL and HTTPS posts only mention redirects in passing. Claims rest on MDN's Redirections and Location pages and on RFC 9110 section 15.4. Simplified on purpose: caching of redirects, the `Refresh` header, meta refresh, the 300, 304 and 305 codes and any limit on how many redirects a client follows are left out, and 303 is shown as GET only (the RFC also allows HEAD).

<!-- end why -->

An HTTP redirect is a server's way of saying that the address you asked for has moved. The idea to keep: the server sends a new address instead of the page, and the browser asks again.

## The short version

The server replies with a status code in the 3xx range and a `Location` header that holds the new URL. The browser follows it at once, so you end up on the new page without doing anything. The code also tells the browser whether the move is permanent and what to do with the request method.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="640" height="200" role="img" aria-labelledby="t-redir d-redir" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-redir">How a redirect works</title>
<desc id="d-redir">The browser asks the server for /old. The server replies 301 with a Location header pointing to /new. The browser then asks for /new, and the server answers 200 OK with the page.</desc>
<defs><marker id="redir-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="20" width="180" height="160" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="110" y="105" text-anchor="middle" fill="#160572" font-weight="600">Browser</text>
<rect x="440" y="20" width="180" height="160" rx="10" fill="#160572"/>
<text x="530" y="105" text-anchor="middle" fill="#ffffff" font-weight="600">Server</text>
<line x1="202" y1="50" x2="438" y2="50" stroke="#2544a0" stroke-width="2" marker-end="url(#redir-a)"/>
<text x="320" y="42" text-anchor="middle" fill="#2c2c2c" font-size="13">1 ask: GET /old</text>
<line x1="438" y1="82" x2="202" y2="82" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#redir-a)"/>
<text x="320" y="74" text-anchor="middle" fill="#2c2c2c" font-size="13">2 301, Location: /new</text>
<line x1="202" y1="118" x2="438" y2="118" stroke="#2544a0" stroke-width="2" marker-end="url(#redir-a)"/>
<text x="320" y="110" text-anchor="middle" fill="#2c2c2c" font-size="13">3 ask: GET /new</text>
<line x1="438" y1="150" x2="202" y2="150" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#redir-a)"/>
<text x="320" y="142" text-anchor="middle" fill="#2c2c2c" font-size="13">4 200 OK, the page</text>
</svg>
<figcaption>Simplified: the dashed arrows are the server's replies, and the second request happens on its own.</figcaption>
</figure>

## Step by step

1. The browser asks for `/old`.
2. The server replies with a 3xx code and `Location: /new`.
3. The browser requests `/new`, without any click from the user.
4. The server answers `200` with the page.
5. The code in step 2 also says whether the move is permanent and what happens to the request method.

| Code | Move is | Request method |
|---|---|---|
| 301 | permanent | may change to GET |
| 302 | temporary | may change to GET |
| 303 | temporary | becomes GET |
| 307 | temporary | kept |
| 308 | permanent | kept |

## Why it matters

Redirects keep old links alive, send visitors from `http://` to `https://`, and let a `303` after a form POST stop a refresh from sending the form twice. The cost is one extra request for every hop, and redirects that point at each other loop, so the page never loads. Use 307 or 308 when the method must survive, because 301 and 302 leave some clients free to switch POST to GET.

## Sources

- [Redirections in HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections): the 3xx code and `Location` header, permanent and temporary codes, typical uses, the 303 case after a POST, why 307 and 308 were added, redirect loops
- [RFC 9110, section 15.4: Redirection 3xx](https://www.rfc-editor.org/rfc/rfc9110.html#name-redirection-3xx): what 301, 302, 303, 307 and 308 mean and how each treats the request method
- [Location header (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Location): `Location` holds the URL to redirect to, 303 always ends in GET, 307 and 308 keep the method
