---
title: "How max-age, no-cache and no-store differ"
description: "max-age lets a cache reuse a response without asking. no-cache still stores it but checks first, and no-store stores nothing."
date: 2026-12-21
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers "what do the main Cache-Control directives actually do, and why is no-cache not the same as no-store?" The earlier cache post left no-cache and no-store out on purpose. Claims rest on RFC 9111 (freshness, section 4.2; no-cache, 5.2.2.4; no-store, 5.2.2.5) and MDN's Cache-Control page. Simplified on purpose: Vary, s-maxage, heuristic freshness, stale-serving extensions and the private and shared cache split are left out.

<!-- end why -->

`Cache-Control` is a response header where the server tells caches how they may reuse a response. The idea to keep: `no-cache` does not mean "do not store", that is what `no-store` says.

## The short version

Before a cache reuses a stored response, it asks whether the response is still fresh. With `max-age=N` it stays fresh until it is N seconds old, counted from when the origin made it, so a response that arrives with `Age: 100` has 100 seconds less. `no-cache` still stores the response, but the cache must check with the origin before every reuse. `no-store` keeps nothing.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="640" height="260" role="img" aria-labelledby="t-cc d-cc" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-cc">What each Cache-Control directive makes a cache do</title>
<desc id="d-cc">Three rows. max-age=N leads to reuse without asking the origin until the response is N seconds old. no-cache leads to storing the response and asking the origin before every reuse. no-store leads to storing nothing, so every request goes to the origin.</desc>
<defs><marker id="cc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="20" width="190" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="115" y="56" text-anchor="middle" fill="#160572" font-weight="600">max-age=N</text>
<rect x="330" y="20" width="290" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="475" y="46" text-anchor="middle" fill="#160572" font-weight="600">Reuse without asking</text>
<text x="475" y="66" text-anchor="middle" fill="#2c2c2c" font-size="13">until it is N seconds old</text>
<line x1="212" y1="50" x2="328" y2="50" stroke="#2544a0" stroke-width="2" marker-end="url(#cc-a)"/>
<rect x="20" y="100" width="190" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="115" y="136" text-anchor="middle" fill="#160572" font-weight="600">no-cache</text>
<rect x="330" y="100" width="290" height="60" rx="10" fill="#160572"/>
<text x="475" y="126" text-anchor="middle" fill="#ffffff" font-weight="600">Store, then validate</text>
<text x="475" y="146" text-anchor="middle" fill="#ffffff" font-size="13">ask the origin before every reuse</text>
<line x1="212" y1="130" x2="328" y2="130" stroke="#2544a0" stroke-width="2" marker-end="url(#cc-a)"/>
<rect x="20" y="180" width="190" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="115" y="216" text-anchor="middle" fill="#160572" font-weight="600">no-store</text>
<rect x="330" y="180" width="290" height="60" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="475" y="206" text-anchor="middle" fill="#160572" font-weight="600">Do not store</text>
<text x="475" y="226" text-anchor="middle" fill="#2c2c2c" font-size="13">every request goes to the origin</text>
<line x1="212" y1="210" x2="328" y2="210" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#cc-a)"/>
</svg>
<figcaption>Simplified: the dark box is the one people most often misread.</figcaption>
</figure>

## Step by step

1. The origin sends a response with a `Cache-Control` header.
2. With `max-age=N`, the cache reuses the stored copy while its age is below N, and the origin is not asked.
3. Once the age passes N, the copy is stale. The cache sends a conditional request: a `304` refreshes the stored copy, a full reply replaces it (see [How an ETag lets a browser skip a download](https://blog.bahadirsonmez.com/posts/how-an-etag-skips-a-download/)).
4. With `no-cache`, that same check happens before every reuse, even when the copy is young.
5. With `no-store`, no part of the request or the response is stored.

| | Stored? | Reused without asking the origin? |
|---|---|---|
| `max-age=N` | yes | yes, until N seconds old |
| `no-cache` | yes | no, validated first |
| `no-store` | no | no, nothing to reuse |

## Why it matters

`max-age` buys speed at the price of showing an older version until the time runs out, and `no-cache` trades some of that speed back for freshness. If a response must not be kept at all, `no-store` is the directive that says so. Caching basics are in [How a cache makes things faster](https://blog.bahadirsonmez.com/posts/how-a-cache-makes-things-faster/).

## Sources

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html): a response is fresh while its freshness lifetime is greater than its current age (section 4.2); `no-cache` allows storing but requires validation before reuse (5.2.2.4); `no-store` means no part of the request or response is stored (5.2.2.5); stale responses are revalidated with a conditional request, and a 304 or a full reply decides what is kept (4.3)
- [Cache-Control header — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control): `max-age` counts seconds from when the response was generated at the origin and the `Age` value is subtracted; `no-cache` versus `no-store`
