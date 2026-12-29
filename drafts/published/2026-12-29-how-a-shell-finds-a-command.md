---
title: "How a shell finds the command you type"
description: "A name without a slash is checked against the shell's own commands first, then against each folder in PATH, in order."
date: 2026-12-29
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers "why does my terminal say command not found, and why do I need ./ for my script?". The claims rest on the POSIX specification and the Bash manual. Simplified on purpose: "functions and built-ins first" is one step here, although POSIX puts special built-ins ahead of functions while Bash, in its default mode, checks functions first. Other shells such as zsh were not checked.

<!-- end why -->

When you type a command name, the shell has to work out which code you mean. The idea to keep: it looks in a fixed order, and the folders listed in `PATH` are searched one after another.

## The short version

A name with a slash in it, such as `./script.sh`, is treated as a path and run directly. A name without one is checked against the shell's functions and built-in commands, then looked for in `PATH`, a list of folders separated by colons.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="640" height="340" role="img" aria-labelledby="t-shf d-shf" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-shf">How a shell looks up a command name</title>
<desc id="d-shf">You type a name. If it has a slash, the shell runs it directly. If not, and it is a function or built-in, the shell runs it. Otherwise the shell searches the PATH folders in order. A match is run; no match ends with exit status 127.</desc>
<defs><marker id="shf-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="shf-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="40" y="14" width="220" height="48" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="150" y="43" text-anchor="middle" fill="#160572" font-weight="600">You type a name</text>
<rect x="40" y="92" width="220" height="48" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="150" y="121" text-anchor="middle" fill="#160572" font-weight="600">Has a / in it?</text>
<rect x="40" y="176" width="220" height="48" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="150" y="205" text-anchor="middle" fill="#160572" font-weight="600">Function or built-in?</text>
<rect x="40" y="262" width="220" height="56" rx="10" fill="#160572"/>
<text x="150" y="295" text-anchor="middle" fill="#ffffff" font-weight="600">Search PATH in order</text>
<rect x="430" y="176" width="170" height="48" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="515" y="205" text-anchor="middle" fill="#160572" font-weight="600">Run it</text>
<rect x="430" y="282" width="170" height="48" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="515" y="311" text-anchor="middle" fill="#160572" font-weight="600">Not found: 127</text>
<line x1="150" y1="64" x2="150" y2="90" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<line x1="150" y1="142" x2="150" y2="174" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<text x="166" y="163" fill="#2c2c2c" font-size="13">no</text>
<line x1="150" y1="226" x2="150" y2="260" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<text x="166" y="248" fill="#2c2c2c" font-size="13">no</text>
<path d="M262 116H515V174" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<text x="345" y="108" text-anchor="middle" fill="#2c2c2c" font-size="13">yes</text>
<line x1="262" y1="200" x2="428" y2="200" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<text x="345" y="192" text-anchor="middle" fill="#2c2c2c" font-size="13">yes</text>
<path d="M262 274H515V226" fill="none" stroke="#2544a0" stroke-width="2" marker-end="url(#shf-a)"/>
<text x="345" y="266" text-anchor="middle" fill="#2c2c2c" font-size="13">found</text>
<line x1="262" y1="306" x2="428" y2="306" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#shf-b)"/>
<text x="345" y="298" text-anchor="middle" fill="#2c2c2c" font-size="13">no match</text>
</svg>
<figcaption>Follow the arrows down until one answer is yes; the PATH search is the last stop.</figcaption>
</figure>

## Step by step

1. You type a name and press Enter.
2. If the name contains a slash, the shell runs that path without searching.
3. Otherwise it checks for a function or a built-in command with that name.
4. Failing that, Bash looks in its hash table, where it remembers earlier locations.
5. If the table has no entry, it tries each `PATH` folder in order.
6. The first executable file with that name is run.

The exit status tells two failures apart:

| What happened | Exit status |
|---|---|
| The command was not found | 127 |
| It was found but cannot be executed | 126 |

## Why it matters

If two folders hold a program with the same name, the one listed earlier in `PATH` wins. Remembering a location also saves the shell from searching again. If the current folder is not in `PATH`, typing `./` in front is how you run a script that sits there.

## Sources

- [Shell Command Language, POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html): the search order, no search for names with a slash, remembered locations, exit statuses 127 and 126
- [Command Search and Execution, Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/Command-Search-and-Execution.html): functions, built-ins, the hash table, then each `PATH` directory
- [Environment Variables, POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html): `PATH` is an ordered list of prefixes separated by colons
