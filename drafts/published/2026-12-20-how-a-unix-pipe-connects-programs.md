---
title: "How a Unix pipe connects two programs"
description: "A pipe is a small buffer between a writing program and a reading program. When it is full the writer waits, and when it is empty the reader waits."
date: 2026-12-20
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers how `ls | grep log` passes output from one program to another. Claims rest on pipe(7) (one-way channel, two file descriptors, blocking, end of file, SIGPIPE, Linux capacity), POSIX pipe() (first-in-first-out) and the POSIX shell specification, section 2.9.2 (pipelines). Simplified on purpose: only anonymous pipes in the default blocking mode, no named pipes (FIFOs), no fork or dup2 details. The Linux buffer size is an example; the man page says not to rely on a particular capacity.

<!-- end why -->

A Unix pipe is a one-way channel between two programs, and it is what the `|` in `ls | grep log` sets up. The idea to keep: a small buffer sits between the program that writes and the program that reads, and that buffer decides who waits.

## The short version

A pipe has a write end and a read end. Bytes go in at one end and come out at the other in the same order they went in (first in, first out). When you type `a | b`, the shell connects the standard output of `a` to the standard input of `b`, so whatever `a` prints is what `b` reads.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="640" height="240" role="img" aria-labelledby="t-pipe d-pipe" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-pipe">How a pipe connects ls to grep</title>
<desc id="d-pipe">The program ls writes into a pipe buffer and grep reads from it. Two dashed paths lead from the buffer to notes saying the writer waits when the buffer is full and the reader waits when it is empty.</desc>
<defs><marker id="pipe-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="pipe-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="40" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="77" text-anchor="middle" fill="#160572" font-weight="600">ls (writer)</text>
<rect x="245" y="40" width="150" height="64" rx="10" fill="#160572"/>
<text x="320" y="77" text-anchor="middle" fill="#ffffff" font-weight="600">pipe buffer</text>
<rect x="470" y="40" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="77" text-anchor="middle" fill="#160572" font-weight="600">grep (reader)</text>
<line x1="172" y1="72" x2="243" y2="72" stroke="#2544a0" stroke-width="2" marker-end="url(#pipe-a)"/>
<line x1="397" y1="72" x2="468" y2="72" stroke="#2544a0" stroke-width="2" marker-end="url(#pipe-a)"/>
<text x="207" y="62" text-anchor="middle" fill="#2c2c2c" font-size="13">1 write</text>
<text x="432" y="62" text-anchor="middle" fill="#2c2c2c" font-size="13">2 read</text>
<line x1="285" y1="106" x2="170" y2="158" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#pipe-b)"/>
<line x1="355" y1="106" x2="470" y2="158" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#pipe-b)"/>
<rect x="20" y="160" width="200" height="44" rx="10" fill="#f2ebe6" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="120" y="188" text-anchor="middle" fill="#160572" font-weight="600">writer waits if full</text>
<rect x="420" y="160" width="200" height="44" rx="10" fill="#f2ebe6" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<text x="520" y="188" text-anchor="middle" fill="#160572" font-weight="600">reader waits if empty</text>
</svg>
<figcaption>Data flows left to right through the buffer, and the buffer makes the faster side wait.</figcaption>
</figure>

## Step by step

1. A program asks the system for a pipe, and `pipe()` hands back two file descriptors: one to write to, one to read from.
2. For `a | b`, the shell connects the standard output of `a` to the standard input of `b` as if by creating a pipe.
3. The bytes `a` writes wait in the buffer until `b` reads them. On Linux the default buffer is about 64 KB, though the man page says programs should not rely on a particular size.

| Pipe state (blocking mode) | What happens |
|---|---|
| Buffer full | The writer waits until the reader takes some data |
| Buffer empty | The reader waits until data arrives |
| Every write end closed | The reader gets 0, which means end of file |
| Read end closed | The writer gets SIGPIPE, or an EPIPE error if the signal is ignored |

## Why it matters

A fast program cannot run ahead of a slow one, because the writer simply waits when the buffer fills, and no temporary file is needed in between. The downside is that a pipe is one-way: data only moves from the writer to the reader.

## Sources

- [pipe(7), Linux manual page](https://man7.org/linux/man-pages/man7/pipe.7.html): one-way channel, two file descriptors, blocking on full and empty, end of file, SIGPIPE and EPIPE, default capacity on Linux
- [POSIX pipe()](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pipe.html): two descriptors, data read first-in-first-out
- [POSIX Shell Command Language, 2.9.2 Pipelines](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html): standard output of each command connected to standard input of the next, as if by creating a pipe
