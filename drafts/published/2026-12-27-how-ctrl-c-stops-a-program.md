---
title: "How Ctrl+C stops a program"
description: "Ctrl+C makes the terminal raise SIGINT for the foreground job. A program can catch it and clean up, but it cannot catch SIGKILL."
date: 2026-12-27
tags: [how-it-works, os]
status: draft
---

## Why this topic

This answers what happens when you press Ctrl+C in a terminal, and why `kill -9` behaves differently. The claims rest on the GNU C Library manual, signal(7) and kill(1). It is simplified on purpose and follows Linux: it assumes the default terminal settings, and leaves out blocked signals, SIGQUIT, real-time signals and threads.

<!-- end why -->

Ctrl+C in a terminal sends a signal, a short notification delivered to a process. The idea to keep: it ends most programs by default, but a program is allowed to answer it differently.

## The short version

The terminal turns Ctrl+C into a signal called SIGINT and raises it for every process in the foreground job, which means the command you are running, not one in the background. Each process either keeps the default action, which ends it, or has chosen something else.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 308" width="640" height="308" role="img" aria-labelledby="t-ctc d-ctc" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-ctc">What Ctrl+C does to the foreground job</title>
<desc id="d-ctc">Pressing Ctrl+C makes the terminal raise SIGINT for the foreground job. A process with a handler runs it, for example to clean up. A process with the default action ends. A process can also ignore the signal. A separate dashed path shows that kill -9 sends SIGKILL, which ends the process and cannot be caught.</desc>
<defs><marker id="ctc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="ctc-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="12" y="20" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="97" y="53" text-anchor="middle" fill="#160572" font-weight="600">You press Ctrl+C</text>
<rect x="238" y="20" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="323" y="53" text-anchor="middle" fill="#160572" font-weight="600">Terminal: SIGINT</text>
<rect x="458" y="20" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="543" y="53" text-anchor="middle" fill="#160572" font-weight="600">Foreground job</text>
<rect x="458" y="140" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="543" y="173" text-anchor="middle" fill="#160572" font-weight="600">Handler: clean up</text>
<rect x="238" y="140" width="170" height="56" rx="10" fill="#160572"/>
<text x="323" y="173" text-anchor="middle" fill="#ffffff" font-weight="600">Process ends</text>
<rect x="238" y="240" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="323" y="273" text-anchor="middle" fill="#160572" font-weight="600">kill -9: SIGKILL</text>
<line x1="184" y1="48" x2="236" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#ctc-a)"/>
<line x1="410" y1="48" x2="456" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#ctc-a)"/>
<line x1="568" y1="78" x2="568" y2="138" stroke="#2544a0" stroke-width="2" marker-end="url(#ctc-a)"/>
<text x="598" y="113" text-anchor="middle" fill="#2c2c2c" font-size="13">handler</text>
<path d="M490 76V108H323V138" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#ctc-a)"/>
<text x="405" y="100" text-anchor="middle" fill="#2c2c2c" font-size="13">default</text>
<line x1="323" y1="238" x2="323" y2="198" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#ctc-b)"/>
<text x="336" y="223" fill="#2c2c2c" font-size="13">cannot be caught</text>
</svg>
<figcaption>A program can choose how to answer SIGINT, but it gets no say over SIGKILL.</figcaption>
</figure>

## Step by step

1. You press Ctrl+C while a command is running in the foreground.
2. The terminal raises SIGINT for every process in that job.
3. A process with a handler runs its own code, for example to tidy up.
4. A process that ignores the signal carries on.
5. A process that changed nothing takes the default action and ends.

Two other signals are easy to mix up with SIGINT. All three end a process by default.

| Signal | Common way to send it | Can a program catch it? |
|---|---|---|
| SIGINT | Ctrl+C in a terminal | yes |
| SIGTERM | `kill <pid>` | yes |
| SIGKILL | `kill -9 <pid>` | no |

SIGKILL also cannot be blocked or ignored.

## Why it matters

When a command does not stop on Ctrl+C, it may be catching or ignoring SIGINT. A catchable signal leaves room to clean up but can be refused, while SIGKILL cannot be refused and allows no cleanup, so try plain `kill` first.

## Sources

- [Signal Characters, GNU C Library manual](https://sourceware.org/glibc/manual/latest/html_node/Signal-Characters.html): Ctrl+C is the usual INTR character, which raises SIGINT for all processes in the foreground job
- [signal(7), Linux man page](https://man7.org/linux/man-pages/man7/signal.7.html): default actions, handlers and ignoring, SIGTERM, SIGKILL cannot be caught, blocked or ignored
- [kill(1), Linux man page](https://man7.org/linux/man-pages/man1/kill.1.html): TERM is sent by default, KILL is signal 9 and leaves no chance to clean up
