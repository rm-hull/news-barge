---
title: Electronics whiz stranded by proprietary Sony SSD, so they built their own
  — open-source replacement drive design shared on GitHub, Sony Vaio P-Series UMPC
  lives again
source_url: https://www.tomshardware.com/uk/pc-components/ssds/electronics-whiz-stranded-by-proprietary-sony-ssd-built-their-own-open-source-replacement-drive-design-shared-on-github-sony-vaio-p-series-umpc-lives-again
source_site: Tom's Hardware
source_slug: toms-hardware
description: Electronics wizard Dosdude1 gave a retrolicious Sony Vaio P-Series UMPC
  a new lease of life after its SSD failed and has shared the custom replacement drive
  design on GitHub.
image: https://cdn.mos.cms.futurecdn.net/64kxSL6F59MrqLZY6HXtK3-1920-80.jpg
published: '2026-12-13T00:00:00Z'
scraped_at: '2026-12-13T21:22:19Z'
categories:
- Technology & Software
- Hardware
people:
- DosDude1
- Dosdude1
- Mark Tyson
locations:
- GitHub
organisations:
- DosDude1
- Dosdude1
- Google
- KiCad
- PCB
- PCBWay
- SSD
- SanDisk
- Sony
- Tom's Hardware
---

![A broken Sony Vaio P-Series UMPC lives again](https://cdn.mos.cms.futurecdn.net/64kxSL6F59MrqLZY6HXtK3-1920-80.jpg)

Electronics wizard Dosdude1 has given a retrolicious Sony Vaio P-Series UMPC a new lease of life after its SSD failed. A proprietary storage module design is used in later models, like the VPCP11S1R sample shown off in the video. There are no new-old-stock replacement SSDs available; even used replacements are rare, and resorting to preloved devices which might be on the verge of the same issue(s) isn't the best choice. Rather than 'simply' repair the removable SSD with new NAND modules or controller chips, Dosdude1 decided to "build a completely custom new SSD." Luckily, we can enjoy the community benefits from this labor of love, as the source files for the custom redesigned vaio-ide-ssd are now available on GitHub.

With the faulty SSD removed, it doesn't look like anything special, and is even SanDisk branded. However, Sony's made it rather different from any industry standard by nature of its shape and size. DosDude1 had already previously designed a range of IDE SSD boards, so all he had to do was modify the closest design to the faulty Sony drive to get the desired (more compact) result. As a bonus, a completely custom new SSD opens up customization opportunities.

![I Couldn’t Buy This SSD, so I Built One - YouTube](https://img.youtube.com/vi/3Y8-3f8afsM/maxresdefault.jpg)

DosDude1 fired up KiCad to create the foundational custom PCB for his new UMPC SSD, ensuring the design and layout fit with the Vaio. The resulting files were sent along to PCBWay for fabrication.

Once the PCBs were returned, the intrepid retro hardware fixer quickly checked all the physical dimensions against the original. Dosdude1 got a lot of the tiny electronic components pre-installed by PCBWay, but left the NANDs and controller(s) or connector. This leaves open configuration options such as making various SSD capacities. Also, for example, the connector model used by this design "is no longer in production," said the retro UMPC fan.

![A broken Sony Vaio P-Series UMPC lives again](https://cdn.mos.cms.futurecdn.net/3PfDrWMQZE9s59iWxziUJ3-1200-80.jpg)

Its alive!

![A broken Sony Vaio P-Series UMPC lives again](https://cdn.mos.cms.futurecdn.net/iQrqy74ZFk5RQTcyFZSBD3-1200-80.jpg)

New vs old.

![A broken Sony Vaio P-Series UMPC lives again](https://cdn.mos.cms.futurecdn.net/3PfDrWMQZE9s59iWxziUJ3-1920-80.jpg)
![A broken Sony Vaio P-Series UMPC lives again](https://cdn.mos.cms.futurecdn.net/iQrqy74ZFk5RQTcyFZSBD3-1694-80.jpg)

The computing-themed creator finalized the first freshly populated test SSD design with the Silicon Motion SM2236 MPTool to configure the new double-capacity drive. However, it was noticed at the last minute that he had unintentionally routed the connector backward (compared to Sony), so the SSD had to be flipped and Kapton tape used to insulate it against the metal casing when fitted. Thankfully, with all the time and effort put in, the custom replacement drive worked as expected.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
