---
title: "How UUIDs stay unique"
description: "A UUID is a 128-bit ID a device can create on its own. Random bits, sometimes with a timestamp, make a repeat very unlikely."
date: 2027-01-01
tags: [how-it-works, data]
status: draft
---

## Why this topic

Answers "how can two machines create IDs without talking to each other and still not clash?". The claims rest on RFC 9562 and the Python uuid documentation. Simplified on purpose: only versions 4 and 7; version 7 may also use part of its random space as a counter; "up to 74" is the sum of two field widths, and reading the creation time out of a version 7 ID is an inference from its layout.

<!-- end why -->

A UUID is a 128-bit identifier that a device can create on its own, with no central registry. The idea to keep: uniqueness is a matter of odds, and a repeat is very unlikely.

## The short version

The generator builds the ID from random bits, or from the current time followed by random bits. Two machines that never talk to each other can both do this and expect different results. As text, a UUID is five groups of hexadecimal digits joined by hyphens, in an 8-4-4-4-12 pattern.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" width="640" height="190" role="img" aria-labelledby="t-uuid d-uuid" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-uuid">Layout of a version 7 UUID</title>
<desc id="d-uuid">From left to right: 48 bits of time in milliseconds, the version number 7, 12 random bits, the variant field and 62 random bits. Sorting starts with the time.</desc>
<defs><marker id="uuid-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<text x="320" y="30" text-anchor="middle" fill="#2c2c2c" font-size="13">one version 7 UUID, 128 bits</text>
<rect x="20" y="50" width="220" height="64" rx="8" fill="#160572"/>
<text x="130" y="87" text-anchor="middle" fill="#ffffff" font-weight="600">48-bit time (ms)</text>
<rect x="246" y="50" width="70" height="64" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="281" y="87" text-anchor="middle" fill="#160572" font-weight="600">ver 7</text>
<rect x="322" y="50" width="100" height="64" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="372" y="87" text-anchor="middle" fill="#160572" font-weight="600">12 random</text>
<rect x="428" y="50" width="54" height="64" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="455" y="87" text-anchor="middle" fill="#160572" font-weight="600">var</text>
<rect x="488" y="50" width="132" height="64" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="554" y="87" text-anchor="middle" fill="#160572" font-weight="600">62 random</text>
<line x1="130" y1="150" x2="130" y2="116" stroke="#2544a0" stroke-width="2" marker-end="url(#uuid-a)"/>
<text x="130" y="170" text-anchor="middle" fill="#2c2c2c" font-size="13">sorting starts here</text>
</svg>
<figcaption>Read left to right: the time comes first, so newer IDs generally sort after older ones.</figcaption>
</figure>

## Step by step

1. The generator picks a layout, called a version.
2. Version 4 fills every free bit with random data.
3. Version 7 writes the Unix time in milliseconds first, then random bits.
4. Both set a few fixed bits that say which layout this is.
5. In the text form, the first digit of the third group is the version.

| | Version 4 | Version 7 |
|---|---|---|
| Time inside the ID | none | 48 bits, in milliseconds |
| Random or counter bits | 122 | up to 74 |
| Sorts by creation time | no | yes, roughly |

In Python, `uuid.uuid4()` gives you the first kind. `uuid.uuid7()`, added in Python 3.14, gives you the second.

## Why it matters

As database keys, version 7 is kinder to the index but shows when it was made, while version 4 hides that and lands new rows all over the index. Whichever you pick, use a cryptographically secure random source and think about what a duplicate would cost you.

## Sources

- [RFC 9562: Universally Unique IDentifiers](https://www.rfc-editor.org/rfc/rfc9562.html): the 128-bit size, no central registry, the text format, the version 4 and 7 layouts, index locality and sorting, the random source and collision impact
- [uuid, Python documentation](https://docs.python.org/3/library/uuid.html): `uuid4()` and `uuid7()`, and that `uuid7()` arrived in Python 3.14
