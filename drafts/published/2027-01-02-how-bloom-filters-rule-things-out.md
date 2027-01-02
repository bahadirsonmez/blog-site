---
title: "How a Bloom filter rules things out"
description: "A Bloom filter checks whether something is in a set using a few bits per item. A no is certain, a yes only means maybe."
date: 2027-01-02
tags: [how-it-works, data]
status: draft
---

## Why this topic

How a Bloom filter can say "definitely not" without storing the items. The claims rest on the NIST dictionary entry, the RocksDB wiki and the Redis documentation. Simplified on purpose: the diagram uses only 6 bits, and the table shows the sizing figures Redis gives (other implementations differ a little).

<!-- end why -->

A Bloom filter is a compact structure that answers one question: is this item in my set? The idea to keep: its "no" is certain, but its "yes" only means "maybe".

## The short version

It is an array of bits, all 0 at the start, plus a few hash functions. Each hash function turns an item into a position in the array. The filter never stores the items themselves, only the bits they switch on.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="640" height="310" role="img" aria-labelledby="t-bloom d-bloom" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-bloom">Adding one item to a Bloom filter and asking about another</title>
<desc id="d-bloom">A 6-bit array. Adding cat sets the first, third and fifth bits to 1. Asking about dog reads the third, fourth and fifth bits. The fourth bit is 0, so dog was never added.</desc>
<defs><marker id="bloom-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="bloom-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<text x="280" y="32" text-anchor="middle" fill="#160572" font-weight="600">1. add "cat" (3 hashes)</text>
<line x1="256" y1="44" x2="128" y2="118" stroke="#2544a0" stroke-width="2" marker-end="url(#bloom-a)"/>
<line x1="280" y1="44" x2="280" y2="118" stroke="#2544a0" stroke-width="2" marker-end="url(#bloom-a)"/>
<line x1="304" y1="44" x2="432" y2="118" stroke="#2544a0" stroke-width="2" marker-end="url(#bloom-a)"/>
<rect x="85" y="120" width="70" height="60" rx="8" fill="#160572"/>
<rect x="165" y="120" width="70" height="60" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<rect x="245" y="120" width="70" height="60" rx="8" fill="#160572"/>
<rect x="325" y="120" width="70" height="60" rx="8" fill="#f2ebe6" stroke="#d98199" stroke-width="4"/>
<rect x="405" y="120" width="70" height="60" rx="8" fill="#160572"/>
<rect x="485" y="120" width="70" height="60" rx="8" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="120" y="157" text-anchor="middle" fill="#ffffff" font-weight="600" font-size="20">1</text>
<text x="200" y="157" text-anchor="middle" fill="#160572" font-weight="600" font-size="20">0</text>
<text x="280" y="157" text-anchor="middle" fill="#ffffff" font-weight="600" font-size="20">1</text>
<text x="360" y="157" text-anchor="middle" fill="#160572" font-weight="600" font-size="20">0</text>
<text x="440" y="157" text-anchor="middle" fill="#ffffff" font-weight="600" font-size="20">1</text>
<text x="520" y="157" text-anchor="middle" fill="#160572" font-weight="600" font-size="20">0</text>
<line x1="336" y1="250" x2="288" y2="183" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#bloom-b)"/>
<line x1="360" y1="250" x2="360" y2="184" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#bloom-b)"/>
<line x1="384" y1="250" x2="432" y2="183" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#bloom-b)"/>
<text x="360" y="272" text-anchor="middle" fill="#160572" font-weight="600">2. ask "dog" (3 hashes)</text>
<text x="360" y="296" text-anchor="middle" fill="#2c2c2c" font-size="13">one of its bits is 0: definitely not added</text>
</svg>
<figcaption>Simplified to 6 bits: "cat" switched on three of them, and "dog" lands on one that is still 0.</figcaption>
</figure>

## Step by step

1. To add an item, run it through each hash function.
2. Set the bit at every position you get back to 1.
3. To ask about an item, run the same hashes and read those bits.
4. If any bit is 0, the item was definitely never added.
5. If all are 1, it may be there, or other items may have set those bits.

The price of fewer mistakes is more memory. Redis documents these sizes:

| False positive rate | Hash functions | Bits per item |
|---|---|---|
| 1% | 7 | 9.585 |
| 0.1% | 10 | 14.378 |
| 0.01% | 14 | 19.170 |

If you add more items than you planned for, false positives become more frequent.

## Why it matters

When a filter policy is set, RocksDB puts a Bloom filter in each new SST file, one of its data files on disk, and does not search that file's data blocks if the filter says the key is absent. The upside is a read you never make. The downside is that every "maybe" still has to be checked.

## Sources

- [Bloom filter, NIST Dictionary of Algorithms and Data Structures](https://xlinux.nist.gov/dads/HTML/bloomFilter.html): the definition, a bit array with several hash functions for membership tests
- [RocksDB Bloom Filter, RocksDB wiki](https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter): setting and checking bits, false positives, the filter per SST file and the skipped reads
- [Bloom filter, Redis documentation](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/): items are not stored, absence is certain, the sizing figures and the rising error rate
