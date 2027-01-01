---
title: AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship
  RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192
source_url: https://www.tomshardware.com/uk/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192
source_site: Tom's Hardware
source_slug: toms-hardware
description: AMD’s Adrenalin 26.12.1 driver reportedly allows 12 shader engines on
  RDNA 5, enough for a theoretical 192 compute units on next-generation GPUs.
image: https://cdn.mos.cms.futurecdn.net/qRpN28d55xmqtKEL8PXaES-1920-80.jpg
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T23:30:24Z'
categories:
- Technology & Software
- Hardware
people:
- Jabberwocky79
- Tomasz Gawroński
locations:
- Radeon VII
organisations:
- AI
- AMD Radeon RX
- AT0
- Cellestial
- Computex
- GFX13
- GPU
- Gawroński
- Get Tom's Hardware
- Google
- Intel
- Nvidia
- RDNA 5
- SKU
- SoC
- Sony
- Tom’s Hardware
- XT
---

![AMD Radeon RX 9070 XT](https://cdn.mos.cms.futurecdn.net/qRpN28d55xmqtKEL8PXaES-1920-80.jpg)

Hardware detective Tomasz Gawroński discovered in the kernel driver of AMD’s Adrenalin 26.12.1 package that RDNA 5 could have up to 12 shader engines, 2X the limit for RDNA 4, the architecture behind the current Radeon RX 9000 series. Under the current layout, 12 shader engines work out to 192 compute units, which would represent a 3X increase over the Radeon RX 9070 XT.

AMD uses the GFX12 label for RDNA 4, so the driver’s mentions of GFX13 should align with RDNA 5. Design-wise, each RDNA 4 shader engine comes with two shader arrays, with each housing up to eight compute units. That makes it 16 compute units per shader engine. The Radeon RX 9070 XT, which is the flagship RDNA 4 SKU, has four shader engines, equivalent to 64 compute units. Applying the same math to 12 shader engines equals 192 compute units.

As Gawroński highlighted, the 12 shader engines are the maximum limit that the sleuth pulled from the kernel driver, but that does not confirm that AMD is building an RDNA 5 graphics card that big. Also important to take into consideration is that the 16 compute units per engine apply the current RDNA 4 formula to RDNA 5. AMD has not confirmed whether RDNA 5 retains the same layout as its predecessor.

> Another very interesting find in AMD Adrenalin 26.12.1: GFX12 (RDNA4) driver limit: 6 Shader Engines GFX13 (RDNA5) driver limit: 12 Shader Engines RX 9070 XT: 4 SE × 2 SA × 8 CU = 64 CU AT0: 12 SE x 2 SA x 8 CU = 192 CU This would theoretically give RDNA 5 up to 192 CUs. This is a driver maximum limit, not a confirmed SKU. #RDNA5 Disassembled amdkmdag.sys | AMD Adrenalin 26.12.1 000560AE3: 83 F9 0C 0F 87 F2 00 00 00 41 3B D4 0F 87 D1 00 000560C33: 83 F9 06 0F 87 F2 00 00 00 41 3B D4 0F 87 D1 00December 31, 2026

The cap for RDNA 4 in the same Windows driver is six shader engines, allowing up to 96 compute units. However, AMD never took advantage of the design. The Radeon RX 9070 XT, which leverages the Navi 48 silicon, stops at four. A 96-compute-unit SKU would be something like a Radeon RX 9080 XT, but it does not exist. AT0 is the leaked name for the largest RDNA 5 chip, but Gawroński found no sign of it in the driver. The mentions that did turn up are AT2, reportedly a smaller RDNA 5 chip, and ATLite3, which Gawroński speculates could be the SoC for Sony’s future PlayStation 6 console.

Gawroński’s follow-up post found AMD’s Linux code listing up to eight shader engines. With RDNA 4’s layout, that makes 128 compute units, not 192. RDNA 4’s Linux code also had room for eight shader engines, but the graphics cards came with four at most. The RDNA 5 figure may just be code carrying over from the previous generation.

Releasing an RDNA 5 graphics card with 192 compute units could get AMD back into the high-end graphics card discussion. With the newer manufacturing process and faster memory rumored for RDNA 5, a 192-compute-unit GPU sounds feasible. On paper, it could put RDNA 5 into GeForce RTX 5090 territory, since Nvidia’s flagship is around 86% faster than the Radeon RX 9070 XT at 4K in our testing, but that is just an estimate.

AMD posted a set of GFX13 patches for Linux in November, following earlier Linux driver work, and it appears that the Windows driver already has some of the same groundwork. The chipmaker is paving the way for RDNA 5, but we still do not have a firm date for when it will come out. Graphics card manufacturers at last year’s Computex estimated a second-half launch in 2027, but others said it could slip to early 2028.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Zhiye Liu](https://cdn.mos.cms.futurecdn.net/HhmwL5w9ggUtLCPfqGjTi4-140-80.jpg)

Zhiye Liu is a news editor, memory reviewer, and SSD tester at Tom’s Hardware. Although he loves everything that’s hardware, he has a soft spot for CPUs, GPUs, and RAM.

* usertests said:It's always possible that it gets released as an AI workstation card, not consumer GPU.Could be, but CDNA is their compute-oriented architecture. So, the mere fact of using RDNA5 suggests it'll at least have graphics capabilities.  
  If they do build a flagship-tier model, I'd expect a play along the lines of RTX 5090 / RTX Pro 6000, where it's both a high-end gaming and pro-level AI inferencing card. The main reason Intel skipped over the consumer market with big Battlemage and Cellestial is probably just because Intel had no presence in the mid and high-end gaming market to begin with.  
  If that's how it plays out and demand for the workstation-tier solution is too high, perhaps they'll delay the consumer version, similar to Radeon VII. Reply
* bit\_user said:If they do build a flagship-tier model, I'd expect a play along the lines of RTX 5090 / RTX Pro 6000, where it's both a high-end gaming and pro-level AI inferencing card.That's what I mean when I say "AI workstation card".  
  The actual name of the GPU is: "RTX PRO 6000 Blackwell Workstation Edition" (96 GB). Which can be used for gaming, like a 5090, not lacking graphics functionality.  
  As it stands, I think we're expecting up to 192 CUs for this pro/enterprise card, cut down to something like 128-154 CUs for gaming variants. Perhaps with 36 GB on 384-bit (12x3GB) for gaming flagship, 128 GB on 512-bit (32x4GB) for AI workstation flagship. But they can choose not to release any or all of it, of course.  
  Leaked doc already shows 4GB GDDR7 modules and 128 GB for this, btw. Reply
* Jabberwocky79 said:Here's me getting all excited for a GPU I won't be able to afford anyhow 😂I hope to see the AT4 chiplet, shared with a Medusa APU variant, resulting in at least one nice GPU for the low-end. Reply
