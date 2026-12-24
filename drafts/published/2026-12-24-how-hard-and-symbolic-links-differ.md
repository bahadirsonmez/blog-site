---
title: "How a hard link differs from a symbolic link"
description: "A hard link is another name for the same file. A symbolic link stores a path, so it can end up pointing at nothing."
date: 2026-12-24
tags: [how-it-works, os]
status: draft
---

## Why this topic

Answers what happens to each kind of link when the first name of a file is removed. Claims rest on the Linux man pages link(2), unlink(2) and symlink(7). Simplified on purpose: this describes Linux behavior (macOS and APFS were not checked), and the permission details of symbolic links are left out.

<!-- end why -->

Hard links and symbolic links both let you reach a file through a second name. The idea to keep: a hard link names the file itself, while a symbolic link only stores a path.

## The short version

Names in a file system point to an inode, the record that stands for the file. A hard link adds one more name for the same inode. Both names are equal, with the same permissions and owner, and you cannot tell which one came first. A symbolic link is a separate file whose content is the path of another file. When a program follows it, the system reads that path and looks it up.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 244" width="640" height="244" role="img" aria-labelledby="t-hsl d-hsl" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-hsl">A hard link and a symbolic link to the same file</title>
<desc id="d-hsl">Two names, report.txt and second.txt, each have an arrow to one file with one inode. A symbolic link named shortcut has a dashed arrow to the name report.txt, not to the file.</desc>
<defs><marker id="hsl-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="hsl-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="12" y="20" width="156" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="90" y="48" text-anchor="middle" fill="#160572" font-weight="600">shortcut</text>
<text x="90" y="70" text-anchor="middle" fill="#2c2c2c" font-size="13">symbolic link</text>
<rect x="246" y="20" width="156" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="324" y="48" text-anchor="middle" fill="#160572" font-weight="600">report.txt</text>
<text x="324" y="70" text-anchor="middle" fill="#2c2c2c" font-size="13">first name</text>
<rect x="246" y="134" width="156" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="324" y="162" text-anchor="middle" fill="#160572" font-weight="600">second.txt</text>
<text x="324" y="184" text-anchor="middle" fill="#2c2c2c" font-size="13">hard link</text>
<rect x="474" y="74" width="154" height="70" rx="10" fill="#160572"/>
<text x="551" y="104" text-anchor="middle" fill="#ffffff" font-weight="600">The file</text>
<text x="551" y="128" text-anchor="middle" fill="#ffffff" font-size="13">one inode</text>
<line x1="170" y1="52" x2="244" y2="52" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#hsl-b)"/>
<text x="206" y="42" text-anchor="middle" fill="#2c2c2c" font-size="13">path</text>
<line x1="404" y1="52" x2="472" y2="93" stroke="#2544a0" stroke-width="2" marker-end="url(#hsl-a)"/>
<line x1="404" y1="166" x2="472" y2="125" stroke="#2544a0" stroke-width="2" marker-end="url(#hsl-a)"/>
<text x="320" y="230" text-anchor="middle" fill="#2c2c2c" font-size="13">remove report.txt: second.txt still works, shortcut dangles</text>
</svg>
<figcaption>Solid arrows are names for the file. The dashed arrow is a stored path that only leads to a name.</figcaption>
</figure>

## Step by step

1. You start with `report.txt`, a name that points to a file.
2. You add `second.txt` as a hard link, so the same file has two names.
3. You add `shortcut` as a symbolic link that holds the path `report.txt`.
4. You remove `report.txt`. The file stays, because `second.txt` still names it.
5. `shortcut` now dangles: nothing exists at the path it holds.
6. The file is deleted only when its last name is gone and no process has it open.

## Why it matters

A symbolic link can cross file systems and point to a directory, which a hard link on Linux cannot do, but it breaks when its target name goes away. The last step also explains why removing a file may free no space while another name or a running program still holds it.

## Sources

- [link(2), Linux man page](https://man7.org/linux/man-pages/man2/link.2.html): a hard link is another name for the same file, neither name is the original, no hard links across file systems or to directories
- [symlink(7), Linux man page](https://man7.org/linux/man-pages/man7/symlink.7.html): inodes, a symbolic link holds a path, dangling links, links to directories and across file systems
- [unlink(2), Linux man page](https://man7.org/linux/man-pages/man2/unlink.2.html): when a file is actually deleted after its names are removed
