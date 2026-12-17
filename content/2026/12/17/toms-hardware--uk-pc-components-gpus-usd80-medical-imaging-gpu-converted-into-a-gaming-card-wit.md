---
title: $80 medical imaging GPU converted into a gaming card with 8GB of VRAM, runs
  Fortnite at 75 FPS — Windows 11 gaming compatibility added via unofficial Radeon-ID
  driver packager
source_url: https://www.tomshardware.com/uk/pc-components/gpus/usd80-medical-imaging-gpu-converted-into-a-gaming-card-with-8gb-of-vram-runs-fortnite-at-75-fps-runs-games-on-windows-11-thanks-to-unofficial-radeon-id-driver-packager
source_site: Tom's Hardware
source_slug: toms-hardware
description: YouTuber RandomGaminginHD picked up a Barco MXRT-6700, an $80 GPU for
  medical imaging and turned it into a budget gaming graphics card.
image: https://cdn.mos.cms.futurecdn.net/9vWFUBkoDwAeTRZ7Ge7qbT-1920-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T19:42:41Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Barco
locations:
- Ellesmere
- UK
- US
organisations:
- AMD Radeon
- Barco
- GPU-Z
- Get Tom's Hardware
- GlobalFoundries
- Google
- MXRT-6700
- Nvidia
- RDNA 2
- Radeon-ID
- Tom’s Hardware
- YouTuber RandomGaminginHD
---

![Barco MXRT-6700](https://cdn.mos.cms.futurecdn.net/9vWFUBkoDwAeTRZ7Ge7qbT-1920-80.jpg)

Barco is a major company that specializes in medical equipment, including diagnostic graphics cards, so it is not the type of vendor you would find on a list of the best graphics cards. Nonetheless, YouTuber RandomGaminginHD took a second-hand MXRT-6700, an $80 medical imaging graphics card, loaded unofficial AMD Radeon drivers onto a system, and turned it into a gaming graphics card.

The MXRT-6700 drives diagnostic monitors that medical personnel, such as radiologists and pathologists, use to read imaging, including X-rays, CT scans, MRI scans, and others. The "6700" in MXRT-6700 is a coincidence and has nothing to do with AMD's Radeon RX 6700 graphics card. In fact, it is quite the opposite. The MXRT-6700 could not be more different, since it is based on GCN 4, almost half a decade before RDNA 2 debuted with the Radeon RX 6000 series.

Based on the Polaris 10 (codenamed Ellesmere) silicon produced by GlobalFoundries on the 14nm process node, the MXRT-6700 has 1,792 shaders, a 713 MHz base clock, and a 1,086 MHz boost clock. The 8GB of GDDR5 memory runs at 5 Gbps across a 256-bit memory interface, delivering a peak memory bandwidth of 160 GB/s. Therefore, the closest mainstream graphics card to the MXRT-6700 is the Radeon RX 560 XT, which AMD launched exclusively for the Chinese market. But if we were talking about a one-to-one copy, it would be the long-retired Radeon Pro WX 5100.

There are some congruencies with the MXRT-6700, though. Barco's specification sheet lists the Polaris 10-powered graphics card with 1,792 shaders, but the company's driver claims 2,304 shaders. Meanwhile, GPU-Z reports 1,024 shaders under the Radeon-ID driver and identifies it as a Radeon RX 560X. RandomGaminginHD believes the custom BIOS IDs are why the utility thinks Barco's graphics card is a Radeon RX 560X.

![Gaming on an $80 Hospital Graphics Card - YouTube](https://img.youtube.com/vi/8jtEoDaA-JM/maxresdefault.jpg)

As the name suggests, the Radeon RX 560 XT sits between the Radeon RX 560 and the Radeon RX 570 in performance. Theoretically, the MXRT-6700's gaming performance should be in the same ballpark as the Radeon RX 560 XT, but treat it as the upper limit, since the former has about 25% less memory bandwidth and half the power allowance.

While Barco still offers Windows 11 drivers through radiology or pathology packages, there is a major nuance. Every game comes up as a foggy, grey, or blank white screen. The YouTuber attributed this behavior to Barco designing these drivers for accurate 2D medical images and lacking DirectX and Vulkan optimizations, which are key graphics APIs for gaming.

The solution to the problem was easy, though. The MXRT-6700 ran games fine on Radeon-ID, a driver packager formerly known as Amernime, developed by the AMD community. Radeon-ID is essentially a repackaged AMD driver that added support for legacy Radeon graphics cards and other features.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Whether the Radeon-ID driver can leverage all 1,792 shaders inside the MXRT-6700 remains an open mystery. Across the six tested titles at 1080p (1920x1080) on the lowest or near-lowest settings on a system with a Core i5-12400F, the MXRT-6700 excelled in eSports titles. It averaged 75 FPS on *Fortnite*and 66 FPS on* Counter-Strike 2*. In the former, it had the lowest 0.1% lows, at 6.2 FPS.

It was a disaster in graphically heavier games, even with the help of upscaling. The MXRT-6700 struggled to hit 31.8 FPS in *Grand Theft Auto V Enhanced*and averaged under 30 FPS in* Arc Raiders*,* Kingdom Come: Deliverance 2*, and* Battlefield 6*.

With graphics card pricing continuing to rise, some gamers are tempted to experiment with cheap, oddball graphics cards. However, we do not recommend it, and neither does RandomGaminginHD, since you can find better options, such as a used Radeon RX 580 that sells for roughly the same price.

Barco has listed the MXRT-6700 as end-of-life on its website and replaced it with the MXRV-7100; before you think it is related to AMD's FirePro W7100 or Radeon Pro WX 7100, it is not. The MXRV-7100 is actually a mysterious Ada Lovelace-based 50W graphics card with 16GB of GDDR6 memory and 224 GB/s of memory bandwidth. Given the memory layout, MXRV-7100 could be an embedded version of the Nvidia RTX 2000 Ada Generation, so maybe someone can take that for a whirl.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Zhiye Liu](https://cdn.mos.cms.futurecdn.net/HhmwL5w9ggUtLCPfqGjTi4-140-80.jpg)

Zhiye Liu is a news editor, memory reviewer, and SSD tester at Tom’s Hardware. Although he loves everything that’s hardware, he has a soft spot for CPUs, GPUs, and RAM.

* It appears to be single slot, full height. It's sub-75W and has 8 GB. Superior to any RX 560/560X out there (all have 4 GB), obviously inferior to RX 580 8GB if you don't need sub-75W.  
  If it were low profile, it might be worth $80 to somebody. Reply
* The Barco MXRV-7100 (16GB, part #K9306050) typically costs around £1,571 in the UK, with US listings generally ranging from $1,575 to $2,467 (against a listed $2,450 MSRP). I would say not worth the effort to buy one to see how well it games. It is also listed as EoL and on back order on pages that listed a price.Reply
* thisisaname said:The Barco MXRV-7100 (16GB, part #K9306050) typically costs around £1,571 in the UK, with US listings generally ranging from $1,575 to $2,467 (against a listed $2,450 MSRP). I would say not worth the effort to buy one to see how well it games. It is also listed as EoL and on back order on pages that listed a price.That one is based on Nvidia Lovelace, much more modern and has 16 GB VRAM, and is single slot, low profile. Appears to be over $1,000 anywhere.  
  It's apparent this company made a bunch of different overpriced (for the consumer) AMD and Nvidia medical GPUs. Reply
