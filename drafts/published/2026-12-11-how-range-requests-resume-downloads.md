---
title: "How an HTTP range request resumes a download"
description: "A range request asks a server for only the missing part of a file, so an interrupted download continues where it stopped instead of starting over."
date: 2026-12-11
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers "how does a download continue after a break without starting from zero?" It follows the ETag post, because `If-Range` reuses the same label. Claims rest on MDN's Range requests page and RFC 9110 sections 13.1.5 (`If-Range`) and 14.2 (`Range`). Simplified on purpose: only one byte range (no `multipart/byteranges`), strong ETags only, no date validators. The sizes 1024 and 146515 are example numbers in the style of MDN's example, chosen so they add up.

<!-- end why -->

An HTTP range request asks a server for only part of a file. The idea to keep: after a broken download, the client asks for the missing bytes instead of starting over.

## The short version

A server that can send parts says so with `Accept-Ranges: bytes`. The client then sends a `Range` header and gets only that part back in a `206 Partial Content` reply. If it also sends the stored ETag in `If-Range`, the server hands out the part only when the file has not changed, and the whole new file otherwise.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="640" height="170" role="img" aria-labelledby="t-rng d-rng" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-rng">How a range request resumes a download</title>
<desc id="d-rng">The client sends a Range header and an If-Range header with the stored ETag. If the file is unchanged the server replies 206 with only the rest of the file. If it changed, the server replies 200 with the whole new file.</desc>
<defs><marker id="rng-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="25" width="180" height="110" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="110" y="75" text-anchor="middle" fill="#160572" font-weight="600">Client</text>
<text x="110" y="100" text-anchor="middle" fill="#2c2c2c" font-size="13">first 1024 bytes + ETag</text>
<rect x="440" y="25" width="180" height="110" rx="10" fill="#160572"/>
<text x="530" y="85" text-anchor="middle" fill="#ffffff" font-weight="600">Server</text>
<line x1="202" y1="52" x2="438" y2="52" stroke="#2544a0" stroke-width="2" marker-end="url(#rng-a)"/>
<text x="320" y="44" text-anchor="middle" fill="#2c2c2c" font-size="13">1 ask: Range + If-Range</text>
<line x1="438" y1="84" x2="202" y2="84" stroke="#2544a0" stroke-width="2" marker-end="url(#rng-a)"/>
<text x="320" y="76" text-anchor="middle" fill="#2c2c2c" font-size="13">2a same: 206 + the rest</text>
<line x1="438" y1="116" x2="202" y2="116" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#rng-a)"/>
<text x="320" y="108" text-anchor="middle" fill="#2c2c2c" font-size="13">2b changed: 200 + whole file</text>
</svg>
<figcaption>Simplified: the dashed reply only happens when the file changed since the first attempt.</figcaption>
</figure>

## Step by step

1. The server answers a normal download with `Accept-Ranges: bytes`. Without that header, assume it cannot send parts.
2. The connection breaks after 1024 bytes. The client keeps those bytes and the file's `ETag`.
3. It asks again with `Range: bytes=1024-` and `If-Range` set to that ETag.
4. If the file is unchanged, the reply is `206 Partial Content` with `Content-Range: bytes 1024-146514/146515`: the part sent, then the full size.
5. If the file changed, the check fails and the server sends `200` with the whole new file, so old and new bytes are never joined.

| Reply | Meaning |
|---|---|
| `206 Partial Content` | Here is the range you asked for |
| `200 OK` | Here is the whole file (range ignored or `If-Range` failed) |
| `416 Range Not Satisfiable` | The range does not fit the file |

## Why it matters

A client can resume a large transfer instead of paying for it twice. The catch is that a server may ignore `Range`, so the client has to handle a full `200` reply too. The label in `If-Range` is the one from [How an ETag lets a browser skip a download](https://blog.bahadirsonmez.com/posts/how-an-etag-skips-a-download/).

## Sources

- [HTTP range requests — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests): `Accept-Ranges`, the `Range` syntax, `206` with `Content-Range`, `416`, and `If-Range` for resuming with a `200` fallback
- [RFC 9110, Range](https://www.rfc-editor.org/rfc/rfc9110.html#name-range): a server may ignore the `Range` header, and servers should support byte ranges for recovery from partly failed transfers
- [RFC 9110, If-Range](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-range): the range is served only if the validator matches, otherwise the whole new representation is sent
