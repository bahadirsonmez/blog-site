---
title: "How virtual memory works"
description: "Each app sees its own addresses. The CPU's MMU translates them through a page table to real RAM pages, and a page fault loads the missing ones."
date: 2026-12-09
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers the question "why can every app use its own addresses without clashing in RAM?" Claims rest on Apple's virtual memory documentation (per-process address space, pages, page table and MMU, page faults, no backing store on iOS) and on the Linux kernel's memory concepts guide (virtual to physical translation, TLB, large working sets). Simplified on purpose: multi-level page tables, page sizes, soft and hard faults, shared pages and memory protection are left out, and the TLB gets one clause.

<!-- end why -->

Virtual memory gives every running app its own private set of memory addresses. The idea to keep: an app never touches RAM directly, because the hardware translates each address for it.

## The short version

Each process sees a virtual address space, cut into equal-sized pieces called pages. A page table maps those pages to physical pages in RAM, and the processor's memory management unit (MMU) looks them up on every access. The app never notices the translation, and it never sees where its data really sits.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="640" height="250" role="img" aria-labelledby="t-vm d-vm" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-vm">How a virtual address reaches RAM</title>
<desc id="d-vm">An app uses a virtual address. The MMU looks it up in the page table and reaches a physical page in RAM. If the page is not in RAM, a page fault sends the system to disk on macOS, which loads the page back into RAM.</desc>
<defs><marker id="vm-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="vm-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="30" width="150" height="80" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="65" text-anchor="middle" fill="#160572" font-weight="600">App</text>
<text x="95" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">virtual address</text>
<rect x="245" y="30" width="150" height="80" rx="10" fill="#160572"/>
<text x="320" y="65" text-anchor="middle" fill="#ffffff" font-weight="600">MMU</text>
<text x="320" y="90" text-anchor="middle" fill="#ffffff" font-size="13">+ page table</text>
<rect x="470" y="30" width="150" height="80" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="65" text-anchor="middle" fill="#160572" font-weight="600">RAM</text>
<text x="545" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">physical page</text>
<rect x="245" y="160" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="188" text-anchor="middle" fill="#160572" font-weight="600">Disk</text>
<text x="320" y="209" text-anchor="middle" fill="#2c2c2c" font-size="13">macOS only (swap)</text>
<line x1="172" y1="70" x2="243" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#vm-a)"/>
<line x1="397" y1="70" x2="468" y2="70" stroke="#2544a0" stroke-width="2" marker-end="url(#vm-a)"/>
<path d="M320 112V158" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#vm-r)"/>
<path d="M397 192H545V112" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#vm-r)"/>
<text x="207" y="60" text-anchor="middle" fill="#2c2c2c" font-size="13">1 access</text>
<text x="432" y="60" text-anchor="middle" fill="#2c2c2c" font-size="13">2 access</text>
<text x="330" y="140" fill="#2c2c2c" font-size="13">3 page fault</text>
<text x="471" y="182" text-anchor="middle" fill="#2c2c2c" font-size="13">4 load page</text>
</svg>
<figcaption>Solid arrows are the normal path. Dashed arrows show a page fault on macOS.</figcaption>
</figure>

## Step by step

1. The app reads or writes a virtual address.
2. The MMU finds that page in the page table, and recent lookups are cached in the TLB.
3. If the page is in RAM, the access goes to its physical address.
4. If it is not, a page fault runs: the system finds a free physical page and loads the data.
5. It updates the page table, and the program carries on.

## Why it matters

Each app is isolated and can use simple addresses, but every access pays for a translation, and a large working set can slow down on TLB misses. macOS can move pages out to disk; iOS has no backing store, so under memory pressure it asks apps to release memory and ends the ones that cannot.

## Sources

- [About the Virtual Memory System (Apple)](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/AboutMemory.html) — per-process address space, pages, page table and MMU, page faults, backing store on macOS and none on iOS
- [Concepts overview (Linux kernel documentation)](https://www.kernel.org/doc/html/latest/admin-guide/mm/concepts.html) — virtual to physical translation, the TLB and its cost for large working sets
