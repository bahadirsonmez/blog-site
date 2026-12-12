---
title: "How percent-encoding keeps a URL safe"
description: "Percent-encoding writes a character as UTF-8 bytes, each one as % plus two hex digits, so any text can travel inside a URL without breaking it."
date: 2026-12-12
tags: [how-it-works, web]
status: draft
---

## Why this topic

Answers the question "why does a space in a link turn into %20?" Claims rest on RFC 3986 section 2 (the %XX form, reserved and unreserved characters, the rule against encoding or decoding twice, and the UTF-8 step, including the À example) and on MDN's percent-encoding glossary entry (the %2F, %3A, %25 and %20 pairs). Simplified on purpose: the `+` for spaces in form data, case normalization, and which reserved characters are allowed in which part of a URL are left out. The `%2520` example follows from the %25 rule and the decode-once rule, not from a sentence in the sources.

<!-- end why -->

A URL can carry only a small set of plain characters, so everything else is written as a percent sign and two hex digits. The idea to keep: the URL carries bytes, and each byte that is not safe as plain text becomes `%XX`.

## The short version

A character that is not ASCII, or that has a special job in a URL, is first turned into UTF-8 bytes. Each byte is then written as `%` and two hexadecimal digits. Letters, digits and `-` `.` `_` `~` stay as they are. A reserved character such as `/`, `?`, `#` or `&` is encoded only when it is data. When it works as a separator, it stays plain.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="640" height="200" role="img" aria-labelledby="t-pct d-pct" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-pct">How a character becomes a percent-encoded sequence</title>
<desc id="d-pct">The character À, code point U+00C0, is converted to the UTF-8 bytes C3 and 80. Each byte is written as a percent sign and two hex digits, giving %C3%80 in the URL. A dashed box notes that a space is one byte, 20, so it becomes %20.</desc>
<defs><marker id="pct-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="20" width="170" height="100" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="105" y="64" text-anchor="middle" fill="#160572" font-weight="600">Character</text>
<text x="105" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">À (U+00C0)</text>
<rect x="235" y="20" width="170" height="100" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="64" text-anchor="middle" fill="#160572" font-weight="600">UTF-8 bytes</text>
<text x="320" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">C3 80</text>
<rect x="450" y="20" width="170" height="100" rx="10" fill="#160572"/>
<text x="535" y="64" text-anchor="middle" fill="#ffffff" font-weight="600">In the URL</text>
<text x="535" y="90" text-anchor="middle" fill="#ffffff" font-size="13">%C3%80</text>
<line x1="192" y1="70" x2="233" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#pct-a)"/>
<line x1="407" y1="70" x2="448" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#pct-a)"/>
<text x="212" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<text x="427" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<rect x="120" y="148" width="400" height="36" rx="10" fill="#ffffff" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="320" y="171" text-anchor="middle" fill="#2c2c2c" font-size="13">A space is one byte: 20 becomes %20</text>
</svg>
<figcaption>Simplified: the character becomes bytes, and each byte becomes a % and two hex digits.</figcaption>
</figure>

## Step by step

1. Take a character that is not safe as plain data, such as a space or `À`.
2. Write it as UTF-8 bytes: a space is one byte, `À` is two.
3. Write each byte as `%` followed by two hex digits.
4. Send the URL, and decode it once on arrival. `%2520` decodes to the text `%20`, and decoding again would turn that into a space and change the data.

| Character | Encoded |
|---|---|
| space | `%20` |
| `/` | `%2F` |
| `:` | `%3A` |
| `%` | `%25` |
| `À` | `%C3%80` |

## Why it matters

If a search text contains an `&`, it has to be encoded, or it would start a new parameter. Encoding lets any text travel in a URL on any system, but the result is hard to read and easy to encode twice.

## Sources

- [RFC 3986: Uniform Resource Identifier (URI), section 2](https://www.rfc-editor.org/rfc/rfc3986.html#section-2): the `%` and two hex digits form, reserved and unreserved characters, the rule against encoding or decoding the same string more than once, and the UTF-8 step with the À example
- [Percent-encoding (MDN glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Percent-encoding): a space as `%20`, and `%` as `%25`, `:` as `%3A` and `/` as `%2F`
