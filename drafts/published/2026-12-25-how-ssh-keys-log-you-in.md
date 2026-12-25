---
title: "How an SSH key logs you in"
description: "Your private key signs a message tied to the connection, and the server checks that signature against a public key it already has."
date: 2026-12-25
tags: [how-it-works, security]
status: draft
---

## Why this topic

SSH keys are an everyday developer tool that the series has not explained on its own yet. The claims rest on RFC 4252 (publickey authentication), RFC 4253 (session identifier and host key) and the OpenSSH `ssh` manual page; certificates, FIDO hardware keys, the optional unsigned query and the key exchange steps are left out on purpose.

<!-- end why -->

An SSH key is a pair of files, one private and one public, that lets you log in to a server. Your private key stays on your computer, and the server only checks a signature made with it.

## The short version

The server keeps a copy of your public key. When you connect, your computer signs a message that belongs to this one connection, and the server checks the signature (simplified).

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="640" height="290" role="img" aria-labelledby="ssh-t ssh-d" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="ssh-t">SSH public key login between your computer and a server</title>
<desc id="ssh-d">Your computer and the server set up an encrypted session, your computer sends its public key and a signature made with the private key, and the server answers with success or failure.</desc>
<defs><marker id="ssh-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker><marker id="ssh-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#d98199"/></marker></defs>
<rect x="20" y="20" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="110" y="53" text-anchor="middle" fill="#160572" font-weight="600">Your computer</text>
<rect x="440" y="20" width="180" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="530" y="53" text-anchor="middle" fill="#160572" font-weight="600">Server</text>
<rect x="20" y="104" width="180" height="120" rx="10" fill="#160572"/>
<text x="110" y="158" text-anchor="middle" fill="#ffffff" font-weight="600">Private key</text>
<text x="110" y="182" text-anchor="middle" fill="#ffffff" font-size="13">makes the signature</text>
<rect x="440" y="104" width="180" height="120" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="530" y="158" text-anchor="middle" fill="#160572" font-weight="600">authorized_keys</text>
<text x="530" y="182" text-anchor="middle" fill="#160572" font-size="13">lists public keys</text>
<line x1="202" y1="48" x2="438" y2="48" stroke="#2544a0" stroke-width="2" marker-start="url(#ssh-a1)" marker-end="url(#ssh-a1)"/>
<text x="320" y="38" text-anchor="middle" fill="#2c2c2c" font-size="13">1 encrypted session</text>
<line x1="202" y1="136" x2="438" y2="136" stroke="#2544a0" stroke-width="2" marker-end="url(#ssh-a1)"/>
<text x="320" y="126" text-anchor="middle" fill="#2c2c2c" font-size="13">2 public key + signature</text>
<line x1="438" y1="196" x2="202" y2="196" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#ssh-a2)"/>
<text x="320" y="186" text-anchor="middle" fill="#2c2c2c" font-size="13">3 success or failure</text>
<text x="320" y="266" text-anchor="middle" fill="#2c2c2c" font-size="13">The private key itself is never sent.</text>
</svg>
<figcaption>Read the arrows in order: a session first, then the signed request, then the server's answer.</figcaption>
</figure>

## Step by step

1. `ssh-keygen` creates the key pair; the public file ends in `.pub`.
2. The public key goes into `~/.ssh/authorized_keys` on the server.
3. On connect, both sides set up encryption and a session identifier.
4. The server proves itself with its host key, which `ssh` tracks in `known_hosts`.
5. Your computer signs the session identifier and the login request with your private key, then sends the public key and signature.
6. The server checks that this key is accepted for your user and that the signature is correct. It may still ask for more.

## Why it matters

The good side is that the server never receives your private key. The bad side is that whoever holds the key file can use it, so protect it with a passphrase, which encrypts the file. `ssh-agent` makes such a key convenient to use.

## Sources

- [RFC 4252, section 7](https://www.rfc-editor.org/rfc/rfc4252): publickey authentication, what gets signed and what the server checks
- [RFC 4253, sections 7.2 and 8](https://www.rfc-editor.org/rfc/rfc4253): the session identifier and the server's host key signature
- [OpenSSH ssh manual page](https://man.openbsd.org/ssh.1): key pairs, `authorized_keys`, `known_hosts`, passphrases and `ssh-agent`
