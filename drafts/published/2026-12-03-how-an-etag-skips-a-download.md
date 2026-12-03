---
title: "How an ETag lets a browser skip a download"
description: "An ETag labels one version of a file. The browser sends the label back, and an unchanged file comes back as a short reply instead of a full download."
date: 2026-12-03
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers the question "how does a browser check that a stored file is still current without downloading it again?" The existing cache post covers whether a copy exists; this one covers whether the copy is still right. Claims rest on MDN's ETag, Conditional requests and 304 pages. Simplified on purpose: weak and strong validators, `If-Modified-Since` and `Range` requests are left out.

<!-- end why -->

An ETag is a label that a server attaches to one version of a file. The idea to keep: the browser can ask "is my copy still this version?" and get a short yes instead of the whole file.

## The short version

The server sends an `ETag` header with a file, and the browser stores the file together with that label. Later, when the stored copy is stale, the browser sends the label back and asks whether it still matches. If the file has not changed, the server answers with a short "not modified" message and no file.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="640" height="170" role="img" aria-labelledby="t-etag d-etag" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-etag">How an ETag avoids a download</title>
<desc id="d-etag">The browser sends the stored ETag to the server in an If-None-Match header. If the file is unchanged the server replies 304 Not Modified with no body. If it changed, the server replies with the new file and a new ETag.</desc>
<defs><marker id="etag-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="25" width="180" height="110" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="110" y="75" text-anchor="middle" fill="#160572" font-weight="600">Browser</text>
<text x="110" y="100" text-anchor="middle" fill="#2c2c2c" font-size="13">stored copy + ETag</text>
<rect x="440" y="25" width="180" height="110" rx="10" fill="#160572"/>
<text x="530" y="85" text-anchor="middle" fill="#ffffff" font-weight="600">Server</text>
<line x1="202" y1="52" x2="438" y2="52" stroke="#2544a0" stroke-width="2" marker-end="url(#etag-a)"/>
<text x="320" y="44" text-anchor="middle" fill="#2c2c2c" font-size="13">1 ask: If-None-Match</text>
<line x1="438" y1="84" x2="202" y2="84" stroke="#2544a0" stroke-width="2" marker-end="url(#etag-a)"/>
<text x="320" y="76" text-anchor="middle" fill="#2c2c2c" font-size="13">2a same: 304, no body</text>
<line x1="438" y1="116" x2="202" y2="116" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#etag-a)"/>
<text x="320" y="108" text-anchor="middle" fill="#2c2c2c" font-size="13">2b changed: new file + ETag</text>
</svg>
<figcaption>Simplified: the solid reply means "keep your copy", the dashed one only happens when the file changed.</figcaption>
</figure>

## Step by step

1. The server sends a file with an `ETag` header, and the browser stores both.
2. When the stored copy is stale, the browser asks again and adds `If-None-Match` with the stored ETag.
3. The server compares that label with the ETag of the file it has now.
4. A match gets `304 Not Modified`: no body, and the browser uses its stored copy.
5. A mismatch gets a normal `200` reply with the new file and a new ETag.

| | ETag matches | ETag differs |
|---|---|---|
| File sent | no | yes |
| Browser uses | stored copy | new file |

## Why it matters

The browser skips the download of a file that did not change, which saves bandwidth and loading time. The cost is that it still makes one round trip to ask. The server picks the label however it likes, for example a hash of the content or a revision number, and must issue a new one when the file changes. Caching basics are in [How a cache makes things faster](https://blog.bahadirsonmez.com/posts/how-a-cache-makes-things-faster/).

## Sources

- [ETag header — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag): an ETag identifies one version of a resource, caches use it to avoid re-downloading, and the server issues a new one when the resource changes; typical values are a content hash, a hash of the last-modified time or a revision number
- [HTTP conditional requests — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Conditional_requests): a stale copy is revalidated by sending `If-None-Match` with the stored ETag, a match returns 304 and the browser keeps its copy, otherwise the normal 200 reply arrives
- [304 Not Modified — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/304): the 304 reply has no body and carries headers such as `ETag` and `Cache-Control`
