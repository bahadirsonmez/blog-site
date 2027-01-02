# How it works: topic list

Seed topics for the daily "How it works" series. The routine picks the first unchecked item and ticks it when it drafts it. Add, reorder or delete freely. When the list runs out the routine invents new simple computing topics that are not covered yet.

- [x] How DNS turns a name into an address
- [x] What happens when you type a URL and press Enter
- [x] How HTTPS keeps a connection private (the TLS handshake, simplified)
- [x] How a hash table finds things fast
- [x] How Git stores your commits
- [x] How a CPU runs one instruction (fetch, decode, execute)
- [x] How RAM and disk differ
- [x] How an SSD stores data
- [x] How a cache makes things faster
- [x] How TCP makes sure data arrives
- [x] How a packet finds its way across the internet
- [x] How passwords are stored (hashing and salt)
- [x] How public-key encryption works
- [x] How a JWT works
- [x] How "Sign in with ..." works (OAuth, simplified)
- [x] How a database index works
- [x] What a REST request and response look like
- [x] How WebSockets differ from polling
- [x] How a CDN serves files from a server near you
- [x] How a load balancer spreads requests
- [x] How ARC frees memory in Swift
- [x] How the stack and the heap differ
- [x] How a compiler turns code into machine code
- [x] How a process differs from a thread
- [x] How a deadlock happens
- [x] How a file system finds your file
- [x] How UTF-8 stores text
- [x] Why 0.1 + 0.2 is not 0.3
- [x] How computers store negative numbers (two's complement)
- [x] How JPEG makes images small
- [x] How a cookie keeps you logged in
- [x] How CORS works
- [x] How rate limiting works (the token bucket)
- [x] How a message queue decouples two services
- [x] How a hash chain makes tampering visible
- [x] How semantic versioning works
- [x] How CI builds and tests every push
- [x] How copy-on-write works for Swift arrays
- [x] How SwiftUI knows what to redraw
- [x] How an iOS app goes from launch to background
- [x] How DHCP gives your device an address
- [x] How a certificate chain of trust works
- [x] How NAT lets many devices share one public address
- [x] How TOTP codes are made from a shared secret and the clock
- [x] How an ETag lets a browser skip a download
- [x] How HTTP/2 sends many requests over one connection
- [x] How an HTTP redirect works (3xx and the Location header)
- [x] How gzip shrinks repeated text (DEFLATE: LZ77 and Huffman)
- [x] How Base64 turns bytes into text
- [x] How SMTP delivers an e-mail (MX lookup and a short command dialogue)
- [x] How virtual memory gives each app its own addresses (page table, MMU, page faults)
- [x] How a database transaction stays all-or-nothing (SQLite rollback journal, simplified)
- [x] How an HTTP range request resumes a download (Range, 206, If-Range)
- [x] How percent-encoding keeps a URL safe
- [x] How CIDR prefixes split an address into network and host bits (longest-prefix match)
- [x] How ARP finds a device's hardware address on a local network
- [x] How HSTS makes a browser use HTTPS only (Strict-Transport-Security, max-age, first-visit weakness)
- [x] How traceroute finds the routers on a path (TTL and ICMP Time Exceeded, simplified)
- [x] How NTP keeps a computer's clock in sync (four timestamps, offset and delay, stratum, simplified)
- [x] How IPv6 shortens an address (RFC 4291 text form, RFC 5952 canonical form, simplified)
- [x] How UDP sends data without a connection (RFC 768 header and no guarantees, RFC 8085, simplified)
- [x] How a Unix pipe connects two programs (pipe(2), blocking, EOF; simplified)
- [x] How max-age, no-cache and no-store differ (Cache-Control, RFC 9111 freshness; simplified)
- [x] How DNS record types differ (A, AAAA, CNAME, MX, TXT; RFC 1034, RFC 1035, RFC 3596; simplified)
- [x] How HTTP status code classes work (1xx-5xx, unknown codes treated as x00; RFC 9110 section 15, simplified)
- [x] How a hard link differs from a symbolic link (link(2), unlink(2), symlink(7); simplified, Linux)
- [x] How an SSH key logs you in (publickey authentication, signature over the session identifier; RFC 4252, simplified)
- [x] How Unix file permissions work (owner, group, others; r, w, x and octal modes; path_resolution(7), chmod(1); simplified, Linux)
- [x] How Ctrl+C stops a program (Unix signals: SIGINT, SIGTERM, SIGKILL; signal(7); simplified, Linux)
- [x] How robots.txt tells crawlers what to skip (user-agent groups, longest match; RFC 9309, simplified)
- [x] How a shell finds the command you type (PATH search, built-ins, exit status 127 and 126; POSIX, Bash, simplified)
- [x] How cron decides when to run a job (five time fields, day-of-month OR day-of-week; POSIX crontab, cronie, simplified)
- [x] How environment variables reach a program (export, copy on fork, execve envp; simplified, Linux)
- [x] How UUIDs stay unique without a central server (RFC 9562, version 4 and version 7; simplified)
- [x] How a Bloom filter rules things out (bit array, several hashes, false positives only; NIST DADS, RocksDB wiki, Redis docs; simplified)

## Log

| Date | Slug | Status (drafted/published/skipped) |
|---|---|---|
| 2026-10-15 | how-dns-works | published |
| 2026-10-17 | how-a-url-becomes-a-page | published |
| 2026-10-17 | how-https-stays-private | published |
| 2026-10-18 | how-hash-tables-find-things-fast | published |
| 2026-10-20 | how-git-stores-commits | published |
| 2026-10-21 | how-tcp-makes-sure-data-arrives | published |
| 2026-10-22 | how-a-packet-finds-its-way | published |
| 2026-10-30 | how-passwords-are-stored | published |
| 2026-10-27 | how-a-cpu-runs-an-instruction | published |
| 2026-10-28 | how-ram-and-disk-differ | published |
| 2026-10-26 | how-a-cache-makes-things-faster | published |
| 2026-10-29 | how-an-ssd-stores-data | published |
| 2026-10-31 | how-public-key-encryption-works | published |
| 2026-11-02 | how-a-jwt-works | published |
| 2026-11-01 | how-sign-in-with-works | published |
| 2026-11-03 | how-a-database-index-works | published |
| 2026-11-04 | how-a-rest-request-looks | published |
| 2026-11-05 | how-websockets-differ-from-polling | published |
| 2026-11-06 | how-a-cdn-serves-files | published |
| 2026-11-07 | how-a-load-balancer-spreads-requests | published |
| 2026-11-08 | how-arc-frees-memory | published |
| 2026-11-09 | how-stack-and-heap-differ | published |
| 2026-11-10 | how-a-compiler-makes-machine-code | published |
| 2026-11-11 | how-process-and-thread-differ | published |
| 2026-11-12 | how-a-deadlock-happens | published |
| 2026-11-13 | how-a-file-system-finds-files | published |
| 2026-11-14 | how-utf-8-stores-text | published |
| 2026-11-15 | how-floating-point-stores-0-1 | published |
| 2026-11-16 | how-computers-store-negative-numbers | published |
| 2026-11-17 | how-jpeg-makes-images-small | published |
| 2026-11-18 | how-cookies-keep-you-logged-in | published |
| 2026-11-19 | how-cors-works | published |
| 2026-11-20 | how-rate-limiting-works | published |
| 2026-11-21 | how-a-message-queue-decouples-services | published |
| 2026-11-22 | how-a-hash-chain-shows-tampering | published |
| 2026-11-23 | how-semantic-versioning-works | published |
| 2026-11-25 | how-ci-tests-every-push | published |
| 2026-11-26 | how-swift-arrays-copy-on-write | published |
| 2026-11-27 | how-swiftui-knows-what-to-redraw | published |
| 2026-11-28 | how-ios-app-lifecycle-works | published |
| 2026-11-29 | how-dhcp-gives-an-address | published |
| 2026-11-30 | how-a-certificate-chain-builds-trust | published |
| 2026-12-01 | how-nat-shares-one-address | published |
| 2026-12-02 | how-totp-codes-work | published |
| 2026-12-03 | how-an-etag-skips-a-download | published |
| 2026-12-04 | how-http2-sends-many-requests | published |
| 2026-12-05 | how-http-redirects-work | published |
| 2026-12-06 | how-gzip-shrinks-repeated-text | published |
| 2026-12-07 | how-base64-turns-bytes-into-text | published |
| 2026-12-08 | how-smtp-delivers-email | published |
| 2026-12-09 | how-virtual-memory-works | published |
| 2026-12-10 | how-a-transaction-stays-atomic | published |
| 2026-12-11 | how-range-requests-resume-downloads | published |
| 2026-12-12 | how-percent-encoding-keeps-urls-safe | published |
| 2026-12-13 | how-cidr-prefixes-split-addresses | published |
| 2026-12-14 | how-arp-finds-a-hardware-address | published |
| 2026-12-15 | how-hsts-forces-https | published |
| 2026-12-16 | how-traceroute-finds-routers | published |
| 2026-12-17 | how-ntp-syncs-a-clock | published |
| 2026-12-18 | how-ipv6-shortens-an-address | published |
| 2026-12-19 | how-udp-sends-datagrams | published |
| 2026-12-20 | how-a-unix-pipe-connects-programs | published |
| 2026-12-21 | how-cache-control-directives-differ | published |
| 2026-12-22 | how-dns-record-types-differ | published |
| 2026-12-23 | how-http-status-code-classes-work | published |
| 2026-12-24 | how-hard-and-symbolic-links-differ | published |
| 2026-12-25 | how-ssh-keys-log-you-in | published |
| 2026-12-26 | how-file-permissions-work | published |
| 2026-12-27 | how-ctrl-c-stops-a-program | published |
| 2026-12-28 | how-robots-txt-works | published |
| 2026-12-29 | how-a-shell-finds-a-command | published |
| 2026-12-30 | how-cron-runs-a-job | published |
| 2026-12-31 | how-environment-variables-reach-a-program | published |
| 2027-01-01 | how-uuids-stay-unique | published |
| 2027-01-02 | how-bloom-filters-rule-things-out | published |
