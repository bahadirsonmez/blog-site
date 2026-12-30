---
title: "How cron decides when to run a job"
description: "Every minute, cron compares the current time with five fields on each line. One rule about the two day fields is easy to miss."
date: 2026-12-30
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers "what do the five fields in a crontab line mean, and why did my job run on the wrong day?". The claims rest on the POSIX crontab specification and the cronie manual page for Linux. Simplified on purpose: shortcuts such as `@reboot`, the extra user column in system crontabs, step values, time zones and clock changes are left out. Mailing of unredirected output is described as POSIX specifies it.

<!-- end why -->

The cron program runs commands for you on a schedule. The idea to keep: once a minute, it checks whether the current time matches the fields at the start of each saved line.

## The short version

A crontab line has five time fields followed by a command. An asterisk in a field means every value, commas make a list, and a hyphen makes a range.

| Field, in order | Allowed values (POSIX) |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-6, where 0 is Sunday |

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="640" height="270" role="img" aria-labelledby="t-cron d-cron" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-cron">How cron checks a crontab line</title>
<desc id="d-cron">A crontab line is checked once a minute. If the current time matches its fields, the command is run with sh. If not, cron checks again the next minute.</desc>
<defs><marker id="cron-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="cron-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="70" width="170" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="105" y="97" text-anchor="middle" fill="#160572" font-weight="600">Crontab line</text>
<text x="105" y="119" text-anchor="middle" fill="#2c2c2c" font-family="Menlo, monospace" font-size="14">0 9 13 * 5</text>
<rect x="235" y="70" width="170" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="107" text-anchor="middle" fill="#160572" font-weight="600">A new minute</text>
<rect x="450" y="70" width="170" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="535" y="107" text-anchor="middle" fill="#160572" font-weight="600">Time matches?</text>
<rect x="450" y="190" width="170" height="60" rx="10" fill="#160572"/>
<text x="535" y="225" text-anchor="middle" fill="#ffffff" font-weight="600">Run it with sh</text>
<line x1="192" y1="102" x2="233" y2="102" stroke="#2544a0" stroke-width="2" marker-end="url(#cron-a)"/>
<text x="212" y="92" text-anchor="middle" fill="#2c2c2c" font-size="13">1</text>
<line x1="407" y1="102" x2="448" y2="102" stroke="#2544a0" stroke-width="2" marker-end="url(#cron-a)"/>
<text x="427" y="92" text-anchor="middle" fill="#2c2c2c" font-size="13">2</text>
<line x1="535" y1="136" x2="535" y2="188" stroke="#2544a0" stroke-width="2" marker-end="url(#cron-a)"/>
<text x="549" y="167" fill="#2c2c2c" font-size="13">3 yes</text>
<path d="M535 68V36H320V68" fill="none" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#cron-b)"/>
<text x="427" y="26" text-anchor="middle" fill="#2c2c2c" font-size="13">no: try the next minute</text>
</svg>
<figcaption>The dashed arrow is the usual path: most minutes, a line like this one does not match.</figcaption>
</figure>

## Step by step

1. You save a line with five time fields and a command.
2. Every minute, cron examines the saved lines.
3. It compares each line's fields with the current time.
4. On a match it runs the command with `sh`; in cronie, a `SHELL` setting can pick another shell.
5. Output you did not redirect is mailed to you.

The two day fields have their own rule. When both are restricted, a day that matches either one counts. So `0 9 13 * 5` runs at 09:00 on the 13th of each month and also on every Friday. Friday the 13th is only one of those days.

## Why it matters

One line is enough to repeat a job, but the command starts with a small default environment, so it may behave differently than it does in your terminal.

## Sources

- [crontab, POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/crontab.html): the five fields and their ranges, asterisks, lists and ranges, the day rule, the default environment, running with `sh`, mailed output
- [crontab(5), Linux manual page (cronie)](https://man7.org/linux/man-pages/man5/crontab.5.html): the check every minute, the day rule when neither day field contains an asterisk, the `SHELL` setting
