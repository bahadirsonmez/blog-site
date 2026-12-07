---
title: "How Base64 turns bytes into text"
description: "Base64 turns every three bytes into four text characters from a 64-character alphabet, so binary data can travel as plain text. It is not encryption."
date: 2026-12-07
tags: [how-it-works, data]
status: draft
---

## Why this topic

Answers the question "what are those blocks of letters that sometimes end in `=`?" Claims rest on RFC 4648 (the 24-bit grouping, the alphabet table, padding, the test vectors and the note on confidentiality) and on MDN's Base64 glossary entry (size growth and typical uses). Simplified on purpose: only the standard alphabet is shown (not the URL-safe one), decoding, MIME line breaks and the exact size formula are left out, and the bit groups are worked out for one example, `foo`.

<!-- end why -->

Base64 is a way to write any bytes using only 64 plain text characters. The idea to keep: it changes how data looks so it can pass through text-only channels, and it hides nothing.

## The short version

Base64 reads the input three bytes at a time. Those 24 bits are cut into four groups of 6 bits, and each group picks one character from a fixed alphabet: `A` to `Z`, `a` to `z`, `0` to `9`, then `+` and `/`. The output is plain ASCII text, which is why it shows up in MIME e-mail, in XML and in `data:` URLs.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="640" height="200" role="img" aria-labelledby="t-b64 d-b64" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-b64">How Base64 encodes three bytes</title>
<desc id="d-b64">The three bytes f, o, o make 24 bits. They are split into four 6-bit values: 25, 38, 61 and 47. Each value picks a character from the 64-character alphabet, giving Zm9v. A dashed box notes that a short last group is padded, so f alone becomes Zg==.</desc>
<defs><marker id="b64-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="12" y="20" width="136" height="100" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="80" y="64" text-anchor="middle" fill="#160572" font-weight="600">3 bytes</text>
<text x="80" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">f  o  o</text>
<rect x="172" y="20" width="136" height="100" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="240" y="64" text-anchor="middle" fill="#160572" font-weight="600">4 x 6 bits</text>
<text x="240" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">25 38 61 47</text>
<rect x="332" y="20" width="136" height="100" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="400" y="64" text-anchor="middle" fill="#160572" font-weight="600">Alphabet</text>
<text x="400" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">A-Z a-z 0-9 + /</text>
<rect x="492" y="20" width="136" height="100" rx="10" fill="#160572"/>
<text x="560" y="64" text-anchor="middle" fill="#ffffff" font-weight="600">4 characters</text>
<text x="560" y="90" text-anchor="middle" fill="#ffffff" font-size="13">Zm9v</text>
<line x1="150" y1="70" x2="170" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#b64-a)"/>
<line x1="310" y1="70" x2="330" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#b64-a)"/>
<line x1="470" y1="70" x2="490" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#b64-a)"/>
<text x="160" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<text x="320" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<text x="480" y="58" text-anchor="middle" fill="#2c2c2c" font-size="13">3</text>
<rect x="120" y="148" width="400" height="36" rx="10" fill="#ffffff" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="320" y="171" text-anchor="middle" fill="#2c2c2c" font-size="13">Short last group: f alone gives Zg==</text>
</svg>
<figcaption>Simplified: the bytes of foo become four values, and each value picks one character.</figcaption>
</figure>

## Step by step

1. Take three bytes, 24 bits in all.
2. Cut the 24 bits into four groups of 6 bits.
3. Read each group as a number from 0 to 63.
4. Look the number up in the alphabet and write down its character.
5. If the last group is short, pad with zero bits and add `=` signs to fill the last block of four characters.

| Bytes in group | Characters | Padding | Example |
|---|---|---|---|
| 3 | 4 | none | `foo` becomes `Zm9v` |
| 2 | 3 | `=` | `fo` becomes `Zm8=` |
| 1 | 2 | `==` | `f` becomes `Zg==` |

## Why it matters

Base64 lets binary data, such as an image or an attachment, travel through channels built for text. The price is size, since the output grows by about a third, and it is encoding, not encryption: anyone can decode it, so it hides the data from the eye and from nothing else.

## Sources

- [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648.html): 24-bit groups split into 6-bit values, the 64-character alphabet and `=` padding, the test vectors in section 10, and the note in section 12 that these encodings give no confidentiality
- [Base64 (MDN glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Base64): output is roughly a third larger than the source, and typical uses in MIME e-mail, XML and `data:` URLs
