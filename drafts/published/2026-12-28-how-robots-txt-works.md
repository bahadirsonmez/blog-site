---
title: "How robots.txt tells crawlers what to skip"
description: "robots.txt lists the paths a site asks crawlers to leave alone. The longest matching rule wins, and nothing forces a crawler to obey."
date: 2026-12-28
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers "what does robots.txt actually do, and can it keep a page private?". Claims rest on RFC 9309 and Google Search Central. Simplified on purpose: wildcards (`*` and `$` inside paths), redirects, percent-encoding and caching are left out.

<!-- end why -->

robots.txt is a small text file a website uses to ask crawlers, the programs that fetch pages automatically, to leave some addresses alone. The idea to keep: a well-behaved crawler follows it, but the file cannot force anyone to.

## The short version

A site puts the file at `/robots.txt`, in its root, and a crawler checks it before fetching other addresses. Inside are groups of rules. Each group starts with a `User-agent` line that names a crawler, followed by the paths it may or may not fetch.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 292" width="640" height="292" role="img" aria-labelledby="t-rbt d-rbt" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-rbt">How a crawler reads robots.txt</title>
<desc id="d-rbt">A crawler that wants a URL first requests /robots.txt, then picks the group that applies to it. The longest matching rule wins, which leads to one of two results: fetch the URL if it is allowed, or skip it if it is disallowed.</desc>
<defs><marker id="rbt-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="12" y="20" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="102" y="53" text-anchor="middle" fill="#160572" font-weight="600">Crawler wants a URL</text>
<rect x="230" y="20" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="53" text-anchor="middle" fill="#160572" font-weight="600">GET /robots.txt</text>
<rect x="448" y="20" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="538" y="53" text-anchor="middle" fill="#160572" font-weight="600">Pick its group</text>
<rect x="230" y="120" width="180" height="56" rx="10" fill="#160572"/>
<text x="320" y="153" text-anchor="middle" fill="#ffffff" font-weight="600">Longest match wins</text>
<rect x="100" y="220" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="190" y="253" text-anchor="middle" fill="#160572" font-weight="600">Allow: fetch</text>
<rect x="360" y="220" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="450" y="253" text-anchor="middle" fill="#160572" font-weight="600">Disallow: skip</text>
<line x1="194" y1="48" x2="228" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#rbt-a)"/>
<line x1="412" y1="48" x2="446" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#rbt-a)"/>
<path d="M538 76V148H412" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#rbt-a)"/>
<path d="M320 176V198H190V218" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#rbt-a)"/>
<path d="M320 176V198H450V218" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#rbt-a)"/>
</svg>
<figcaption>The group decides which rules apply, and the longest matching path decides the answer.</figcaption>
</figure>

## Step by step

1. The crawler requests `/robots.txt` from the site.
2. It looks for a group that names it, ignoring upper and lower case.
3. If no group names it, it uses the `*` group, if there is one.
4. Among the rules matching the URL, the longest path wins; on an equivalent match, allow should win.
5. If no rule matches, the URL can be fetched.

```text
User-agent: *
Disallow: /private/
Allow: /private/help
```

Here `/private/help` is fetched because its rule is longer, while `/private/notes` is skipped.

The file itself can also fail to load, and the status code decides what happens next.

| Answer for `/robots.txt` | What the crawler does |
|---|---|
| 4xx, such as 404 | may fetch anything |
| 5xx or unreachable | must treat everything as disallowed |

## Why it matters

The format is simple, but it only asks: anyone can read the paths you list, some crawlers ignore them, and private pages need a password. A blocked URL can even show up in Google when other pages link to it, so use `noindex` or a password to keep a page out.

## Sources

- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html): file location, group matching, longest match, 4xx and 5xx handling, not a form of access authorization
- [Introduction to robots.txt, Google Search Central](https://developers.google.com/search/docs/crawling-indexing/robots/intro): some crawlers may not obey, a blocked URL can still be indexed, use noindex or a password
