---
title: Open-source Nouveau Linux driver reaches 60% of Nvidia's binary performance
  — year-on-year 10% speed bump is welcome news for open-source gamers.
source_url: https://www.tomshardware.com/uk/software/linux/open-source-nouveau-linux-driver-reaches-60-percent-of-nvidias-binary-performance-year-on-year-10-percent-speed-bump-is-welcome-news-for-open-source-gamers
source_site: Tom's Hardware
source_slug: toms-hardware
description: Nouveau Linux graphics driver bumps performance to 60% of Nvidia's 620.73
  binaries — year-on-year 10% speed bump is welcome news for open-source gamers.
image: https://cdn.mos.cms.futurecdn.net/PvpWCpZWGcvPXtMXsvqqR9-2560-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T21:23:00Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Bruno Ferreira
- Michael Larabel
locations: []
organisations:
- Arkham Knight
- Get Tom's Hardware
- Google
- Hitman
- Linux
- Mesa NVK
- Nouveau
- Nvidia
- PC
- Phoronix
- RTX
- Red Hat
- Tom's Hardware
- Vulkan
---

![Nvidia GeForce RTX 4080 Founders Edition graphics card standing upright on a black background.](https://cdn.mos.cms.futurecdn.net/PvpWCpZWGcvPXtMXsvqqR9-1920-80.jpg)

Linux fans with an Nvidia graphics card have always had a tricky choice: use the open-source Nouveau driver with limited performance, or bite the bullet and use the fast proprietary driver that often comes with installation headaches. That choice is steadily tilting towards the open-source effort, as Phoronix recently illustrated with its end-of-year round of benchmarking. Nouveau now offers 60% of the performance of the Nvidia 620.73 binaries.

The new iteration of Nouveau DRM is 10% faster year-on-year compared to 2025, or 18% in a strict no-mods comparison, with stock-provided kernels and Mesa software (percentages derived from Phoronix's geomean results).

The speed bump was enough to make *Cyberpunk 2077* now eminently playable at 4K with Nouveau, hitting 66 FPS, 57 FPS, and 40 FPS on Low, Medium, and High detail settings, respectively, on an RTX 5080. We'll be using that card's figures for comparison at 4K resolution, since it's the common hardware across the two yearly tests.

The 2025 and 2026 rigs do differ CPU-wise, with the AMD Ryzen 9 9950X3D giving way to the Intel Core Ultra 270K Plus chip. Having said that, we figure the effect of that swap on GPU-heavy tests is marginal, so we'll offer some roughly comparable data points. Recent iterations of the Nvidia driver are also faster than their predecessors, shifting the goalposts a little.

The GravityMark synthetic test, which uses the Vulkan renderer, saw a 25% year-on-year bump from 116 to 145 FPS. On the gaming side, *Batman: Arkham Knight*saw a surprising 60% uplift from last year from 93 to 148 FPS in High detail, meaning this particular title now runs at 69% of the speed of Nvidia binaries.* Hitman 3* also got 25% faster, and now runs at 87 FPS, though that still only represents 54% of the full speed — not that we're complaining. Finally, the OpenGL-based yquake2 is now 20% faster, going from 367.1 to 439.7 FPS.

While Nouveau now offers broad support for many graphically clever titles, as evidenced by the *Cyberpunk 2077* figures, Phoronix's Michael Larabel remarks that the Mesa NVK driver — the client-side counterpart to Nouveau DRM — still doesn't have ray-tracing support for Vulkan, precluding some specific tests.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

At some point in the future, Nouveau is expected to be superseded by the fancy new Nova GPU driver, written in Rust, and interact directly with the GSP firmware (GPU System Processor) ensconced in RTX 20-series cards and onwards. This effort is supported by Red Hat and Nvidia engineers, and is expected to be easier to maintain and eventually faster than Nouveau, at such a time that it's feature-complete enough for public consumption. For now, though, Nouveau is where it's at, so here's to a good 2027 and more speed boosts.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Bruno Ferreira](https://cdn.mos.cms.futurecdn.net/ZQiPPaXaAuQ4VrVEYnnR7G-140-80.png)

Bruno Ferreira is a contributing writer for Tom's Hardware. He has decades of experience with PC hardware and assorted sundries, alongside a career as a developer. He's obsessed with detail and has a tendency to ramble on the topics he loves. When not doing that, he's usually playing games, or at live music shows and festivals.
