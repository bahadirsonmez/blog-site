---
title: "How a database transaction stays all-or-nothing"
description: "SQLite saves the original pages in a journal before changing the database. Deleting that journal is the moment a transaction commits, so a power cut never leaves half."
date: 2026-12-10
tags: [how-it-works, data]
status: draft
---

## Why this topic

Answers the question of how a transaction can survive a power cut. Claims rest on SQLite's "Atomic Commit In SQLite" page and its transaction documentation. Simplified on purpose: it covers only the rollback-journal mode and leaves out lock levels, checksums, WAL mode and commits that span several database files.

<!-- end why -->

A transaction groups several changes so that either all of them happen or none do, even if the power fails halfway. The idea to keep: SQLite saves the old pages first, and deleting that backup is the moment the transaction counts as done.

## The short version

Take a transfer: account A loses 10 and account B gains 10, as two updates between one `BEGIN` and `COMMIT`. If only the first update reached the disk, the money would vanish. In rollback-journal mode (not WAL), SQLite prevents that by copying the original pages into a separate journal file before it touches the database file.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="640" height="240" role="img" aria-labelledby="t-txn d-txn" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-txn">How a rollback journal keeps a commit all-or-nothing</title>
<desc id="d-txn">Four steps in a row: copy the original pages to the journal, flush the journal to disk, write the database and flush it, then delete the journal, which is the commit. Below, a dashed path: after a power cut before the journal is deleted, a journal that is still there means the original pages are copied back.</desc>
<defs><marker id="txn-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="txn-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="12" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="80" y="62" text-anchor="middle" fill="#160572" font-weight="600">Copy originals</text>
<text x="80" y="88" text-anchor="middle" fill="#2c2c2c" font-size="13">to the journal</text>
<rect x="172" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="240" y="62" text-anchor="middle" fill="#160572" font-weight="600">Flush journal</text>
<text x="240" y="88" text-anchor="middle" fill="#2c2c2c" font-size="13">to disk</text>
<rect x="332" y="20" width="136" height="96" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="400" y="62" text-anchor="middle" fill="#160572" font-weight="600">Write database</text>
<text x="400" y="88" text-anchor="middle" fill="#2c2c2c" font-size="13">then flush it</text>
<rect x="492" y="20" width="136" height="96" rx="10" fill="#160572"/>
<text x="560" y="62" text-anchor="middle" fill="#ffffff" font-weight="600">Delete journal</text>
<text x="560" y="88" text-anchor="middle" fill="#ffffff" font-size="13">this is the commit</text>
<line x1="150" y1="68" x2="170" y2="68" stroke="#2544a0" stroke-width="2" marker-end="url(#txn-a)"/>
<line x1="310" y1="68" x2="330" y2="68" stroke="#2544a0" stroke-width="2" marker-end="url(#txn-a)"/>
<line x1="470" y1="68" x2="490" y2="68" stroke="#2544a0" stroke-width="2" marker-end="url(#txn-a)"/>
<text x="160" y="56" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<text x="320" y="56" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<text x="480" y="56" text-anchor="middle" fill="#2c2c2c" font-size="13">3</text>
<rect x="12" y="150" width="200" height="70" rx="10" fill="#ffffff" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="112" y="180" text-anchor="middle" fill="#160572" font-weight="600">Power cut</text>
<text x="112" y="203" text-anchor="middle" fill="#2c2c2c" font-size="13">before the journal is gone</text>
<rect x="292" y="150" width="336" height="70" rx="10" fill="#ffffff" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="460" y="180" text-anchor="middle" fill="#160572" font-weight="600">Journal still there?</text>
<text x="460" y="203" text-anchor="middle" fill="#2c2c2c" font-size="13">Copy the original pages back</text>
<line x1="214" y1="185" x2="290" y2="185" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#txn-r)"/>
</svg>
<figcaption>Simplified: the solid path is a normal commit, the dashed path is what happens after a crash.</figcaption>
</figure>

## Step by step

1. SQLite writes the original content of the pages it is about to change into a journal file.
2. It flushes the journal to disk, so the backup is safe before the database is touched.
3. It writes the changes into the database file and flushes that too.
4. It deletes the journal. That instant is the commit.
5. After a crash, a valid journal that is still there means the original pages are copied back, and the transaction looks like it never started.

## Why it matters

A half-finished update can never be what you find on disk after a power cut, which is the upside. The cost is time, because each commit waits for flushes to reach the disk, and the guarantee assumes that deleting a file is atomic and that a flush really writes to disk.

## Sources

- [Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html): the rollback-journal steps, the journal's deletion as the commit point, recovery from a hot journal, and the assumptions about file deletion and flushing
- [Transaction (SQLite)](https://www.sqlite.org/lang_transaction.html): `BEGIN`, `COMMIT` and `ROLLBACK`, and that an open transaction is rolled back when the database closes
