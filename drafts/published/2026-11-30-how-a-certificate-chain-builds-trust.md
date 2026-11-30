---
title: "How a certificate chain builds trust"
description: "A browser trusts a website because its certificate links, signature by signature, to a root certificate that shipped with the browser."
date: 2026-11-30
tags: [how-it-works, security]
status: draft
---

## Why this topic

Answers "why does my browser trust a site it has never seen?", the natural follow-up to the HTTPS and public-key posts. Claims rest on MDN's certificate authority entry and RFC 5280 section 6.1. Simplified on purpose: name constraints, CRL and OCSP details, and Certificate Transparency are left out, and the figcaption says so.

<!-- end why -->

A certificate chain is the path of signatures that connects a website's certificate to a root certificate your browser already has. The idea to keep: the browser trusts the site because a trusted root vouches for it, one signature at a time.

## The short version

A certificate authority (CA) signs certificates, and each one binds a public key to a name. The signer is either a root or an intermediate CA, and an intermediate's own certificate is signed by the CA above it. Browsers ship with a list of roots, so they walk the chain from the site upward and stop at a root on that list.

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="640" height="240" role="img" aria-labelledby="t-chain d-chain" font-family="Inter, system-ui, sans-serif" font-size="15">
<title id="t-chain">How a certificate chain links a website to a trusted root</title>
<desc id="d-chain">Three boxes in a row: Website, Intermediate CA and Root CA. Arrow 1 goes from the Website to the Intermediate CA: the website certificate is signed by the intermediate. Arrow 2 goes from the Intermediate CA to the Root CA: the intermediate certificate is signed by the root. A dashed arrow 3 goes from the Root CA down to a box called Root list: the root is found in the list that ships with the browser.</desc>
<defs><marker id="chain-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2544a0"/></marker></defs>
<rect x="20" y="60" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="95" y="88" text-anchor="middle" fill="#160572" font-weight="600">Website</text>
<text x="95" y="108" text-anchor="middle" fill="#2c2c2c" font-size="13">leaf certificate</text>
<rect x="245" y="60" width="150" height="64" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="320" y="88" text-anchor="middle" fill="#160572" font-weight="600">Intermediate CA</text>
<text x="320" y="108" text-anchor="middle" fill="#2c2c2c" font-size="13">signs website certs</text>
<rect x="470" y="60" width="150" height="64" rx="10" fill="#160572"/>
<text x="545" y="88" text-anchor="middle" fill="#ffffff" font-weight="600">Root CA</text>
<text x="545" y="108" text-anchor="middle" fill="#ffffff" font-size="13">trust anchor</text>
<rect x="470" y="168" width="150" height="56" rx="10" fill="#f2ebe6" stroke="#160572" stroke-width="2"/>
<text x="545" y="193" text-anchor="middle" fill="#160572" font-weight="600">Root list</text>
<text x="545" y="212" text-anchor="middle" fill="#2c2c2c" font-size="13">ships with the browser</text>
<line x1="172" y1="92" x2="243" y2="92" stroke="#2544a0" stroke-width="2" marker-end="url(#chain-a)"/>
<line x1="397" y1="92" x2="468" y2="92" stroke="#2544a0" stroke-width="2" marker-end="url(#chain-a)"/>
<line x1="545" y1="126" x2="545" y2="166" stroke="#d98199" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#chain-a)"/>
<text x="207" y="48" text-anchor="middle" fill="#2c2c2c" font-size="13">1 signed by</text>
<text x="432" y="48" text-anchor="middle" fill="#2c2c2c" font-size="13">2 signed by</text>
<text x="535" y="152" text-anchor="end" fill="#2c2c2c" font-size="13">3 listed in</text>
<text x="95" y="148" text-anchor="middle" fill="#2c2c2c" font-size="13">the browser starts here</text>
</svg>
<figcaption>Simplified: name constraints, revocation lookups and Certificate Transparency are left out.</figcaption>
</figure>

## Step by step

1. The browser starts with the website's certificate and finds who signed it.
2. It checks that signature with the signer's public key, and also that the dates are valid, the certificate is not revoked and the issuer name matches.
3. It moves up one level. An intermediate certificate must be marked as a CA (`basicConstraints` with `cA` set to TRUE), and the same checks run again.
4. It stops at a root on its preinstalled list. If the chain never reaches one, the site is not trusted.

| Certificate | Vouched for by | Trusted because |
|---|---|---|
| Website | an intermediate CA | the signature checks out up the chain |
| Intermediate CA | the CA above it | it is marked as a CA and its signature checks out |
| Root | the browser's root list | it is the trust anchor the chain must end at |

## Why it matters

A browser needs only a list of roots to trust any number of sites. The catch is that the whole system relies on every CA verifying identities properly before it signs.

## Sources

- [Certificate authority — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Certificate_authority) — what a CA signs, preinstalled root list, chaining through intermediates, reliance on each CA's identity checks
- [RFC 5280: Internet X.509 Public Key Infrastructure, section 6.1](https://www.rfc-editor.org/rfc/rfc5280) — path conditions, per-certificate checks, CA marking of intermediate certificates
