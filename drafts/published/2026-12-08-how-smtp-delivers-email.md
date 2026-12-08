---
title: "How SMTP delivers an e-mail"
description: "A sending server finds the receiving one through DNS MX records, then the two talk in short numbered replies until the message is accepted."
date: 2026-12-08
tags: [how-it-works, networking]
status: draft
---

## Why this topic

Answers the question "how does an e-mail get from one server to another?" Claims rest on RFC 5321 (finding the next server, the command sequence and reply codes, the hand-over of responsibility, queueing and retries) and on RFC 1035 (the MX record and its preference number). Simplified on purpose: STARTTLS, login, SPF/DKIM/DMARC, spam filters, message headers, MIME, the fallback when a domain has no MX record and port numbers are left out, and the dialogue shows one recipient.

<!-- end why -->

SMTP is the protocol mail servers use to pass a message to the next server on its way to a mailbox. The idea to keep: DNS tells the sender where to go, then two servers hold a short conversation in which every command gets a reply.

## The short version

To deliver to `alice@example.org`, the sending server first asks DNS for the MX records of `example.org` (the lookup itself works as in [How DNS turns a name into an address](/posts/how-dns-works/)). Each MX record names a mail server and carries a preference number, and lower numbers are tried first. The sender connects to that server and sends a few commands. The receiver answers each one with a three-digit code before the next command goes out.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="640" height="200" role="img" aria-labelledby="t-smtp d-smtp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-smtp">How a sending server reaches a mail server</title>
<desc id="d-smtp">The sending server asks DNS for MX records, gets a list, tries the entry with the lowest number first, and delivers to that mail server. A dashed path from the mail server back to the sending server shows that after a temporary error the message waits in a queue and is retried.</desc>
<defs><marker id="smtp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="12" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="80" y="64" text-anchor="middle" fill="#160572" font-weight="600">Sending server</text>
<text x="80" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">has the message</text>
<rect x="172" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="240" y="64" text-anchor="middle" fill="#160572" font-weight="600">DNS</text>
<text x="240" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">MX lookup</text>
<rect x="332" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="400" y="64" text-anchor="middle" fill="#160572" font-weight="600">MX list</text>
<text x="400" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">lowest number first</text>
<rect x="492" y="20" width="136" height="96" rx="10" fill="#160572"/>
<text x="560" y="64" text-anchor="middle" fill="#ffffff" font-weight="600">Mail server</text>
<text x="560" y="90" text-anchor="middle" fill="#ffffff" font-size="13">takes the message</text>
<line x1="150" y1="70" x2="170" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#smtp-a)"/>
<line x1="310" y1="70" x2="330" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#smtp-a)"/>
<line x1="470" y1="70" x2="490" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#smtp-a)"/>
<text x="160" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<text x="320" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<text x="480" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">3</text>
<path d="M560 118V158H80V120" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#smtp-a)"/>
<text x="320" y="184" text-anchor="middle" fill="#2c2c2c" font-size="13">temporary error: queue and retry</text>
</svg>
<figcaption>Simplified: DNS gives a list of mail servers, and the sender works through it from the lowest number up.</figcaption>
</figure>

## Step by step

1. The sender looks up the MX records for the part after the `@`.
2. It sorts them by preference, lowest number first, and tries that server.
3. It sends `EHLO`, `MAIL FROM` and `RCPT TO`, waiting for a reply after each.
4. After `DATA` and a `354` reply, it sends the message and ends it with a line that holds only a dot.
5. Once the server replies `250`, it is responsible for delivering the message or reporting the failure.
6. The sender says `QUIT`, the server answers `221` and the connection closes.

| Client sends | Server replies | Meaning |
|---|---|---|
| `EHLO client.example` | `250` | the client introduces itself |
| `MAIL FROM:<bob@example.net>` | `250` | a mail transaction starts |
| `RCPT TO:<alice@example.org>` | `250` | the recipient is accepted |
| `DATA` | `354` | go ahead and send the message |
| the message, then a line with only `.` | `250` | the message is accepted |
| `QUIT` | `221` | the connection closes |

## Why it matters

The sender tries MX servers in order, so one with a higher number works as a backup, and a temporary error only sends the message to a queue. The downside is delay: the RFC expects a sender to keep retrying for at least four to five days before it gives up.

## Sources

- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321.html): finding the next server through MX records (section 5.1), the command and reply sequence (sections 3.2, 3.3 and 3.8), the receiver taking over responsibility after a success reply (section 2.1), queueing and retry times (sections 5.1 and 4.5.4.1)
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html): the MX record, its preference number and the rule that lower values are preferred (section 3.3.9)
