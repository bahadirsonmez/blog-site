---
title: "How DNS record types differ"
description: "One DNS name can hold several records. A, AAAA, CNAME, MX and TXT each answer a different question about it."
date: 2026-12-22
tags: [how-it-works, networking]
status: draft
---

## Why this topic

[How DNS turns a name into an address](/posts/how-dns-works/) covers the lookup but not the record types, and the SMTP post only mentions MX. This one separates A, AAAA, CNAME, MX and TXT. Claims rest on RFC 1034, RFC 1035, RFC 3596 and RFC 5321. Simplified on purpose: no DNSSEC, no TTL, no record class, no CNAME rules at the top of a zone.

<!-- end why -->

A DNS record is one answer a name can give, and its type says which question it answers. The idea to keep: one name can hold many records, and a client asks only for the type it needs.

## The short version

Looking up `app.example.com` is not a single question. A client that wants an address asks for A or AAAA records, and a mail sender asks for MX records. An A record holds one IPv4 address and an AAAA record one IPv6 address; a name with several addresses has several records. A CNAME record is different: it says the name is an alias for another name, and the resolver starts the lookup again at that name.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="640" height="240" role="img" aria-labelledby="t-dnsrt d-dnsrt" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-dnsrt">What each record type gives back for one name</title>
<desc id="d-dnsrt">One name, app.example.com, has three arrows. A and AAAA records lead to an IPv4 or IPv6 address. A CNAME record leads to another name, where the lookup starts again. An MX record leads to a mail host with a preference number.</desc>
<defs><marker id="dnsrt-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="16" y="80" width="180" height="80" rx="10" fill="#160572"/>
<text x="106" y="116" text-anchor="middle" fill="#ffffff" font-weight="600">app.example.com</text>
<text x="106" y="140" text-anchor="middle" fill="#ffffff" font-size="13">one name, many records</text>
<rect x="360" y="16" width="264" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="492" y="43" text-anchor="middle" fill="#160572" font-weight="600">A and AAAA</text>
<text x="492" y="64" text-anchor="middle" fill="#2c2c2c" font-size="13">an IPv4 or an IPv6 address</text>
<rect x="360" y="88" width="264" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="492" y="115" text-anchor="middle" fill="#160572" font-weight="600">CNAME</text>
<text x="492" y="136" text-anchor="middle" fill="#2c2c2c" font-size="13">another name, then look again</text>
<rect x="360" y="160" width="264" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="492" y="187" text-anchor="middle" fill="#160572" font-weight="600">MX</text>
<text x="492" y="208" text-anchor="middle" fill="#2c2c2c" font-size="13">mail host + preference number</text>
<line x1="198" y1="120" x2="358" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#dnsrt-a)"/>
<line x1="198" y1="120" x2="358" y2="120" stroke="#2544a0" stroke-width="2" marker-end="url(#dnsrt-a)"/>
<line x1="198" y1="120" x2="358" y2="192" stroke="#2544a0" stroke-width="2" marker-end="url(#dnsrt-a)"/>
</svg>
<figcaption>Simplified: the type you ask for decides which kind of answer comes back for the same name.</figcaption>
</figure>

## Step by step

1. The client picks the type that fits its question: A or AAAA for an address, MX for mail.
2. If the name is an alias, the answer is a CNAME and the resolver repeats the lookup for the target name.
3. A mail sender sorts the MX records and tries the lowest preference number first.
4. If a name has no MX record, the sender falls back to its address record.
5. TXT records hold plain text, and what the text means depends on the domain where it is found.

| Type | Question it answers | Data |
|---|---|---|
| A | Which IPv4 address? | one 32-bit address |
| AAAA | Which IPv6 address? | one 128-bit address |
| CNAME | Is this name an alias? | the real (canonical) name |
| MX | Where does mail go? | preference number + mail host |
| TXT | Any text for this name? | one or more text strings |

## Why it matters

A CNAME lets many names follow one target, so an address changes in one place. The catch is that a name with a CNAME should hold no other data, so it cannot also carry its own MX record. For how a mail sender uses MX, see [How SMTP delivers an e-mail](/posts/how-smtp-delivers-email/).

## Sources

- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html): the A, CNAME, MX and TXT record types (sections 3.2.2, 3.3.1, 3.3.9, 3.3.14, 3.4.1)
- [RFC 3596: DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596.html): the AAAA record and its 128-bit address (sections 2.1 and 2.2)
- [RFC 1034: Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html): CNAME aliases, restarting the lookup at the target name, and no other data beside a CNAME (sections 3.6.2 and 5.3.3)
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321.html): MX lookup, lowest preference first, and the fallback to an address record (section 5.1)
