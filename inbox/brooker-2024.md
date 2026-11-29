---
created: 2024-05-09T16:37:59-07:00
title: It’s always TCP_NODELAY. Every damn time. by Marc Brooker (2024)
url: https://brooker.co.za/blog/2024/05/09/nagle.html
tags:
  - SourceNotes
---
> [!cite] opening paragraph
> The first thing I check when debugging latency issues in distributed systems is whether [TCP_NODELAY](https://linux.die.net/man/7/tcp) is enabled. And it’s not just me. Every distributed system builder I know has lost hours to latency issues quickly fixed by enabling this simple socket option, suggesting that the default behavior is wrong, and perhaps that the whole concept is outmoded.


- https://datatracker.ietf.org/doc/html/rfc896
- TCP packets have 40 bytes of header data
	- even for tiny packets e.g. 1 byte of real data
- tiny packets might come from interactive remote shells or programs that `write` small messages to the kernel
	- (from blog, not sure what this means)
- [[John Nagle]]'s solution: "tinygram prevention"
	- if prev message not ACKed, don't send new data
	- bundle it instead, I guess
- Delayed ACK = don't send ACK until there is data to send back or timer expires
- these conflicted with each other
- See [[round-trip-time|Round Trip Time]]
- [[TCP_NODELAY]] disables Nagle's algorithm
- Primary Claim
	- > To make a clearer case, let’s turn back to the justification behind Nagle’s algorithm: amortizing the cost of headers and avoiding that 40x overhead on single-byte packets. But does anybody send single byte packets anymore? Most distributed databases and systems don’t. Partially that’s because they simply have more to say, partially its because of additional overhead of protocols like TLS, and partially its because of encoding and serialization overhead. But mostly, they have more to say.
- 