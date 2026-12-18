---
title: "How IPv6 shortens an address"
description: "An IPv6 address is 128 bits written as eight hex groups. Dropping leading zeros and using :: once shortens it without changing the address."
date: 2026-12-18
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers the question of why IPv6 addresses contain a double colon and how to read one. Claims rest on RFC 4291 (sections 2.2, 2.5.2, 2.5.3) and RFC 5952 (section 4). Simplified on purpose: the form that ends in an IPv4 address, prefixes and address types are left out. The sentence on why `::` can appear only once is my own reasoning, not RFC wording, and so is the read-back step (eight groups minus the groups written).

<!-- end why -->

An IPv6 address is a 128-bit number, usually written as eight groups of hexadecimal digits. The idea to keep: two writing rules make it shorter, and the short form is exactly the same address.

## The short version

The 128 bits are cut into eight groups of 16 bits. Each group is written in hexadecimal and the groups are separated by colons. You may drop the leading zeros of any group, as long as one digit stays. You may also replace a run of all-zero groups with `::`, but only once per address. This is the simplified view: the form that ends in an IPv4 address is left out.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="640" height="290" role="img" aria-labelledby="t-ipv6 d-ipv6" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-ipv6">An IPv6 address shortened in two steps</title>
<desc id="d-ipv6">The address 2001:0db8:0000:0000:0001:0000:0000:0001 is written in full, then its leading zeros are dropped to give 2001:db8:0:0:1:0:0:1, then the first run of two zero groups becomes a double colon to give 2001:db8::1:0:0:1.</desc>
<defs><marker id="ipv6-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="16" width="200" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="120" y="48" text-anchor="middle" fill="#160572" font-weight="600">Full form</text>
<text x="245" y="47" fill="#2c2c2c" font-family="ui-monospace, Menlo, monospace" font-size="14">2001:0db8:0000:0000:0001:0000:0000:0001</text>
<rect x="20" y="100" width="200" height="52" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="120" y="132" text-anchor="middle" fill="#160572" font-weight="600">Drop leading zeros</text>
<text x="245" y="131" fill="#2c2c2c" font-family="ui-monospace, Menlo, monospace" font-size="14">2001:db8:0:0:1:0:0:1</text>
<rect x="20" y="184" width="200" height="52" rx="10" fill="#160572"/>
<text x="120" y="216" text-anchor="middle" fill="#ffffff" font-weight="600">Zero run becomes ::</text>
<text x="245" y="215" fill="#2c2c2c" font-family="ui-monospace, Menlo, monospace" font-size="14">2001:db8::1:0:0:1</text>
<line x1="120" y1="70" x2="120" y2="98" stroke="#2544a0" stroke-width="2" marker-end="url(#ipv6-a)"/>
<line x1="120" y1="154" x2="120" y2="182" stroke="#2544a0" stroke-width="2" marker-end="url(#ipv6-a)"/>
<text x="132" y="88" fill="#2c2c2c" font-size="13">1</text>
<text x="132" y="172" fill="#2c2c2c" font-size="13">2</text>
<text x="320" y="270" text-anchor="middle" fill="#2c2c2c" font-size="13">8 groups x 16 bits = 128 bits, all three lines are the same address</text>
</svg>
<figcaption>The same address written three ways, from the full form down to the shortest.</figcaption>
</figure>

## Step by step

1. Write the 128 bits as eight groups of 16 bits, each in hexadecimal.
2. Drop the leading zeros of every group, keeping at least one digit, so 0000 becomes 0.
3. Find the longest run of all-zero groups and write it as `::`. If two runs tie, shorten the first.
4. Use `::` only once. With two, nobody could tell how many zero groups each one stands for.
5. To read a short form, count the groups that are written and add zero groups at the `::` until there are eight.

| Full form | Short form | Why |
|---|---|---|
| 2001:db8:0:0:1:0:0:1 | 2001:db8::1:0:0:1 | two equal runs, the first goes |
| 2001:0:0:1:0:0:0:1 | 2001:0:0:1::1 | the longer run goes |
| 2001:db8:0:1:1:1:1:1 | unchanged | a single zero group never gets `::` |

## Why it matters

Two special addresses use this notation: `::` is the unspecified address (all zeros) and `::1` is the loopback address. The upside is that addresses are easier to read and type; the downside is that one address has several valid spellings, so programs should accept all of them but write the standard form: lowercase, longest run shortened.

## Sources

- [RFC 4291, IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291.html): eight 16-bit hex groups, dropping leading zeros, `::` once per address, the unspecified and loopback addresses (sections 2.2, 2.5.2, 2.5.3)
- [RFC 5952, A Recommendation for IPv6 Address Text Representation](https://www.rfc-editor.org/rfc/rfc5952.html): the standard form, longest run, first run on a tie, no `::` for a single group, lowercase (section 4)
