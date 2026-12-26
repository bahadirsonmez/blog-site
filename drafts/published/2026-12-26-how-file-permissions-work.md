---
title: "How Unix file permissions work"
description: "Every file has read, write and execute bits for its owner, its group and others. The system checks only one of those sets."
date: 2026-12-26
tags: [how-it-works, os]
status: draft
---

## Why this topic

This answers what `chmod 640` means and which permission bits apply to you. The claims rest on path_resolution(7), chmod(1) and chmod(2). It is simplified on purpose and follows Linux: access control lists, individual capabilities, the special bits (set-user-ID, set-group-ID, sticky) and differences on other systems are left out.

<!-- end why -->

Unix file permissions say who may read, write or run a file. The idea to keep: the system picks one of three sets of bits and checks only that one.

## The short version

Every file has a set of permissions for its owner, another for its group and a third for everyone else. Each set has read, write and execute. On a directory, execute means search, which lets you pass through it to reach what is inside.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 312" width="640" height="312" role="img" aria-labelledby="t-ufp d-ufp" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-ufp">How the system picks which permission bits to check</title>
<desc id="d-ufp">A process opens a file. If it is the owner, the owner bits are used. If not, and it is in the file's group, the group bits are used. Otherwise the bits for others are used. Mode 640 gives the owner read and write, the group read, and others nothing.</desc>
<defs><marker id="ufp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="12" y="20" width="170" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="97" y="53" text-anchor="middle" fill="#160572" font-weight="600">Process opens file</text>
<rect x="232" y="20" width="190" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="327" y="53" text-anchor="middle" fill="#160572" font-weight="600">Are you the owner?</text>
<rect x="232" y="116" width="190" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="327" y="149" text-anchor="middle" fill="#160572" font-weight="600">In the file's group?</text>
<rect x="476" y="20" width="152" height="56" rx="10" fill="#160572"/>
<text x="552" y="53" text-anchor="middle" fill="#ffffff" font-weight="600">Use owner bits</text>
<rect x="476" y="116" width="152" height="56" rx="10" fill="#160572"/>
<text x="552" y="149" text-anchor="middle" fill="#ffffff" font-weight="600">Use group bits</text>
<rect x="232" y="212" width="190" height="56" rx="10" fill="#160572"/>
<text x="327" y="245" text-anchor="middle" fill="#ffffff" font-weight="600">Use other bits</text>
<line x1="184" y1="48" x2="230" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#ufp-a)"/>
<line x1="424" y1="48" x2="474" y2="48" stroke="#2544a0" stroke-width="2" marker-end="url(#ufp-a)"/>
<text x="449" y="38" text-anchor="middle" fill="#2c2c2c" font-size="13">yes</text>
<line x1="327" y1="78" x2="327" y2="114" stroke="#2544a0" stroke-width="2" marker-end="url(#ufp-a)"/>
<text x="346" y="100" text-anchor="middle" fill="#2c2c2c" font-size="13">no</text>
<line x1="424" y1="144" x2="474" y2="144" stroke="#2544a0" stroke-width="2" marker-end="url(#ufp-a)"/>
<text x="449" y="134" text-anchor="middle" fill="#2c2c2c" font-size="13">yes</text>
<line x1="327" y1="174" x2="327" y2="210" stroke="#2544a0" stroke-width="2" marker-end="url(#ufp-a)"/>
<text x="346" y="196" text-anchor="middle" fill="#2c2c2c" font-size="13">no</text>
<text x="320" y="298" text-anchor="middle" fill="#2c2c2c" font-size="13">mode 640: owner rw-, group r--, others ---</text>
</svg>
<figcaption>The system uses the first set that matches and ignores the other two.</figcaption>
</figure>

## Step by step

1. A process asks to use a file.
2. If its effective user ID matches the file's owner, the owner bits apply.
3. If not, and the file's group is one of the process's groups, the group bits apply.
4. Otherwise the bits for others apply.
5. The chosen set has to allow the action, or access is denied.

The `chmod` command changes these bits. In a mode such as `640`, the digits stand for owner, group and others, and each digit is a sum from this table.

| Digit | Permissions | Sum of |
|---|---|---|
| 7 | rwx | read 4, write 2, execute 1 |
| 6 | rw- | read 4, write 2 |
| 5 | r-x | read 4, execute 1 |
| 4 | r-- | read 4 |
| 0 | --- | nothing |

So `chmod 640 notes.txt` lets the owner read and write, lets the group read and gives others no access. There is also a letter form, where `u`, `g` and `o` mean those three sets and `a` means all of them. Only the file's owner or a privileged process can change the mode.

This picture is simplified. A privileged process can bypass these checks, although running a file still needs at least one execute bit.

## Why it matters

If you own a file, the group and others bits are not checked for you, even when they would allow more. The model is quick to read, but it only tells three kinds of users apart.

## Sources

- [path_resolution(7), Linux man page](https://man7.org/linux/man-pages/man7/path_resolution.7.html): three groups of permission bits, which one is applied, search on directories, privileged processes
- [chmod(1), Linux man page](https://man7.org/linux/man-pages/man1/chmod.1.html): octal digits and letter form
- [chmod(2), Linux man page](https://man7.org/linux/man-pages/man2/chmod.2.html): who may change a file's mode
