---
title: Cloudflare accelerates full shift to post-quantum encryption amid AI-driven
  cracking fears — TLS certificates to be replaced with quantum-safe Merkle Tree Certificates
  in 2027
source_url: https://www.tomshardware.com/uk/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027
source_site: Tom's Hardware
source_slug: toms-hardware
description: Cloudflare moves up second half of shift to post-quantum encryption —
  TLS certificates to be replaced with quantum-safe Merkle Tree Certificates in 2027
image: https://cdn.mos.cms.futurecdn.net/UJBj6bVy5nYCQfsb753fTR-2121-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-04T09:39:08Z'
categories:
- Technology & Software
- Hardware
people:
- Bruno Ferreira
- Cloudflare
locations: []
organisations:
- Anthropic
- Cloudflare
- Google
- MTCs
- Merkle Tree Certificates
- NSA
- PC
- PQC
- TLS
- Tom's Hardware
---

![Computer data atoms](https://cdn.mos.cms.futurecdn.net/UJBj6bVy5nYCQfsb753fTR-1920-80.jpg)

Anthropic's research that was rumored to prove that commonly used RSA encryption was breakable turned out to be much ado about nothing, but it nevertheless illustrated the need for a move to post-quantum cryptography (PQC) — resistant to attacks from future quantum computers. Cloudflare, which handles a large portion of the world's internet traffic, already had PQC on by default for transmitting data. Now, the firm moved up its schedule for the second half of its PQC transition: key exchange with fancy new Merkle Tree Certificates.

As an oversimplification, to arrange a connection that's secure against eavesdropping, your computer exchanges encryption keys with a server and verifies its identity with its digital certificate (the info you can see if you click the padlock icon in your browser). If that goes well, they start actual communication. The identity check is just as important as the encryption itself — you don't want a scammer's website to successfully con your browser into thinking you're talking to your bank.

Cloudflare was already using PQC for the actual data transmitted across its services by default, but exchanging the certificates — and thus verifying a server's identity — was still done in the old-school way for compatibility's sake. The firm says it was planning to switch to PQC certificate exchange around 2029, but it's moving up its plan to 2027 in the face of AI-accelerated cybersecurity developments and the NSA's recommendation.

Merkle Tree Certificates (MTCs) are a new method of certificate and exchange. Right now, using PQC for data transmission with TLS exchange means swapping around ~15 KB of data, adding noticeable latency and bandwidth connections. MTCs make that exchange both safer and smaller, making a full PQC-based connection just as fast as, or faster than, existing protocols.

For what it's worth, Cloudflare says that, thankfully, 73% of human-initiated browser connections were already using PQC for data transmission, but the remaining 27% may easily represent millions of devices. But paradoxically, consumer software tends to adopt new standards far earlier than corporate environments, particularly in change-averse industries like aviation, healthcare, and industrial control. On the other end of the spectrum, banks were already considering PQC, and they're now looking to move faster, too.

As it is, only 18% of origin servers support PQC. It wouldn't be surprising to learn that the figures in many non-consumer-facing industries may be lower still.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Bruno Ferreira](https://cdn.mos.cms.futurecdn.net/ZQiPPaXaAuQ4VrVEYnnR7G-140-80.png)

Bruno Ferreira is a contributing writer for Tom's Hardware. He has decades of experience with PC hardware and assorted sundries, alongside a career as a developer. He's obsessed with detail and has a tendency to ramble on the topics he loves. When not doing that, he's usually playing games, or at live music shows and festivals.
