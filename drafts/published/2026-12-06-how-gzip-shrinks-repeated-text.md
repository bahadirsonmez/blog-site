---
title: "How gzip shrinks repeated text"
description: "gzip uses DEFLATE: repeated text becomes a short pointer to earlier bytes, then common symbols get shorter codes. Unpacking returns the exact original."
date: 2026-12-06
tags: [how-it-works, data]
status: draft
---

## Why this topic

Answers "how can a file get smaller and still come back byte for byte?". Claims rest on RFC 1951 (DEFLATE), RFC 1952 (gzip) and MDN's HTTP compression guide. Simplified on purpose: how the Huffman trees are written into a block, the three block types, and how the compressor searches for matches are left out. The diagram shows the order of the stages, not the bit layout.

<!-- end why -->

gzip is a file format that compresses data without losing a single byte. The idea to keep: when text repeats, gzip writes a pointer back to the first copy instead of writing the text again.

## The short version

Inside gzip sits the DEFLATE format, which combines two tricks. The first, LZ77, replaces a repeat with a pair: how many bytes to copy and how far back they start. The second, Huffman coding, gives common symbols short bit codes and rare ones longer codes.

Take `abcdabcd`, an example I made up. The first four bytes are written as they are. The second half becomes one pair: copy 4 bytes, starting 4 bytes back.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="640" height="200" role="img" aria-labelledby="t-gz d-gz" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-gz">The stages of gzip compression</title>
<desc id="d-gz">Five boxes in a row joined by numbered arrows: input bytes, find a repeat, pair or literal, short codes, gzip file. A dashed bracket under the middle three boxes is labelled DEFLATE.</desc>
<defs><marker id="gz-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="10" y="60" width="100" height="70" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="60" y="91" text-anchor="middle" fill="#160572" font-weight="600">Input</text>
<text x="60" y="111" text-anchor="middle" fill="#160572" font-weight="600">bytes</text>
<rect x="140" y="60" width="100" height="70" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="190" y="91" text-anchor="middle" fill="#160572" font-weight="600">Find a</text>
<text x="190" y="111" text-anchor="middle" fill="#160572" font-weight="600">repeat</text>
<rect x="270" y="60" width="100" height="70" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="91" text-anchor="middle" fill="#160572" font-weight="600">Pair or</text>
<text x="320" y="111" text-anchor="middle" fill="#160572" font-weight="600">literal</text>
<rect x="400" y="60" width="100" height="70" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="450" y="91" text-anchor="middle" fill="#160572" font-weight="600">Short</text>
<text x="450" y="111" text-anchor="middle" fill="#160572" font-weight="600">codes</text>
<rect x="530" y="60" width="100" height="70" rx="10" fill="#160572"/>
<text x="580" y="91" text-anchor="middle" fill="#ffffff" font-weight="600">gzip</text>
<text x="580" y="111" text-anchor="middle" fill="#ffffff" font-weight="600">file</text>
<line x1="112" y1="95" x2="138" y2="95" stroke="#2544a0" stroke-width="2" marker-end="url(#gz-a)"/>
<line x1="242" y1="95" x2="268" y2="95" stroke="#2544a0" stroke-width="2" marker-end="url(#gz-a)"/>
<line x1="372" y1="95" x2="398" y2="95" stroke="#2544a0" stroke-width="2" marker-end="url(#gz-a)"/>
<line x1="502" y1="95" x2="528" y2="95" stroke="#2544a0" stroke-width="2" marker-end="url(#gz-a)"/>
<text x="125" y="84" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<text x="255" y="84" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<text x="385" y="84" text-anchor="middle" fill="#2c2c2c" font-size="13">3</text>
<text x="515" y="84" text-anchor="middle" fill="#2c2c2c" font-size="13">4</text>
<path d="M140 152V162H500V152" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="320" y="184" text-anchor="middle" fill="#2c2c2c" font-size="13">DEFLATE</text>
</svg>
<figcaption>Simplified: the input passes through the DEFLATE stages and ends up inside a gzip file.</figcaption>
</figure>

## Step by step

1. The data is split into blocks, and each block is compressed on its own.
2. The compressor looks for a sequence it has already seen earlier in the data.
3. A repeat becomes a length and distance pair. A byte with no match is written as a literal.
4. Huffman coding gives the symbols that appear often the shortest codes. Literals and lengths share one code, and distances use another.
5. gzip wraps the blocks in a header and ends with a CRC-32 of the original data and its size.

| Pair field | Largest value |
|---|---|
| Distance back | 32K bytes |
| Match length | 258 bytes |

## Why it matters

Web servers use this on text: the browser lists what it accepts in `Accept-Encoding`, and the server names its choice in `Content-Encoding`. The upside is that nothing is lost. The downside is that files that are already compressed, like JPEG and video, gain little.

## Sources

- [RFC 1951: DEFLATE Compressed Data Format](https://www.rfc-editor.org/rfc/rfc1951): section 1.1 (lossless format), section 2 (LZ77 and Huffman per block, length and distance pairs, literals, 32K and 258 limits, separate code for distances) and section 3.2.1 (Huffman codes are prefix codes)
- [RFC 1952: GZIP file format](https://www.rfc-editor.org/rfc/rfc1952): section 2.3 (header, DEFLATE blocks, CRC-32 and size at the end)
- [Compression in HTTP, MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Compression): `Accept-Encoding` and `Content-Encoding`, and why already compressed files gain little
