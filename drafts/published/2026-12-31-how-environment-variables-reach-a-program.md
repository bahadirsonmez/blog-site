---
title: "How environment variables reach a program"
description: "A program gets its environment when it starts, as a list of name=value strings passed on by the process that launched it."
date: 2026-12-31
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers "why is the variable my script set gone when the script ends?". The claims rest on the Linux man pages for execve and environ and on the Bash manual. Simplified on purpose: Linux and Bash only, an external command run as its own process; clone, `set -k`, built-ins, shell functions and sourced scripts are left out.

<!-- end why -->

An environment variable is a named value that a program can read, and the program receives it at startup. The idea to keep: a command you run works on a copy, so its changes do not reach your shell.

## The short version

The environment is a list of `name=value` strings. Your shell puts the variables marked for export into that list and hands it to each command it starts. A variable you have not exported stays inside the shell.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="640" height="230" role="img" aria-labelledby="t-env d-env" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-env">How exported variables travel from a shell to a program</title>
<desc id="d-env">The shell forks a child process that gets a copy of the environment. The child calls execve, which starts the new program with that environment. Variables that are not exported stay in the shell, and changes made by the program do not return to the shell.</desc>
<defs><marker id="env-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="20" width="170" height="104" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="105" y="50" text-anchor="middle" fill="#160572" font-weight="600">Your shell</text>
<text x="105" y="80" text-anchor="middle" fill="#2c2c2c" font-size="13">exported: passed on</text>
<text x="105" y="104" text-anchor="middle" fill="#2c2c2c" font-size="13">others: stay here</text>
<rect x="262" y="40" width="130" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="327" y="68" text-anchor="middle" fill="#160572" font-weight="600">Child process</text>
<text x="327" y="90" text-anchor="middle" fill="#2c2c2c" font-size="13">has a copy</text>
<rect x="470" y="40" width="150" height="64" rx="10" fill="#160572"/>
<text x="545" y="68" text-anchor="middle" fill="#ffffff" font-weight="600">New program</text>
<text x="545" y="90" text-anchor="middle" fill="#ffffff" font-size="13">gets the list</text>
<line x1="192" y1="72" x2="260" y2="72" stroke="#2544a0" stroke-width="2" marker-end="url(#env-a)"/>
<text x="226" y="62" text-anchor="middle" fill="#2c2c2c" font-size="13">1 fork</text>
<line x1="394" y1="72" x2="468" y2="72" stroke="#2544a0" stroke-width="2" marker-end="url(#env-a)"/>
<text x="431" y="62" text-anchor="middle" fill="#2c2c2c" font-size="13">2 execve</text>
<path d="M545 106V180H214" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5"/>
<path d="M194 172L210 188M210 172L194 188" fill="none" stroke="#d98199" stroke-width="3"/>
<text x="377" y="208" text-anchor="middle" fill="#2c2c2c" font-size="13">changes do not come back</text>
</svg>
<figcaption>Read left to right; the dashed line shows that nothing returns to the shell.</figcaption>
</figure>

## Step by step

1. You mark a variable with `export NAME=value`.
2. You run a command, and the shell creates a child process with `fork`.
3. The child starts with a copy of the environment.
4. It calls `execve`, passing the program's path, its arguments and the environment.
5. The new program replaces the old code and memory, while the process ID stays the same.

## Why it matters

This explains why a variable set by a script you run is missing from your shell afterwards. To try a setting once, write `NAME=value command`, which applies to that command only. To keep it for later commands from the same shell, use `export`.

## Sources

- [execve(2), Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html): the environment is passed as `name=value` strings, the new program replaces the old one, the process ID stays the same
- [environ(7), Linux manual page](https://man7.org/linux/man-pages/man7/environ.7.html): a child made with `fork` inherits a copy, `export`, and `NAME=value command`
- [Command Execution Environment, Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/Command-Execution-Environment.html): exported variables are passed to commands, which cannot change the shell's environment
