---
title: New open-source Linux Nvidia GPU driver unlocks hidden performance and features
  — 26% VRAM bandwidth boost on Tesla V100 cards, unlocks SR-IOV, vGPU, and peer-to-peer
  PCIe, driver written in Rust
source_url: https://www.tomshardware.com/uk/pc-components/gpus/new-open-source-linux-nvidia-gpu-driver-unlocks-hidden-performance-and-features-26-percent-vram-bandwidth-boost-on-tesla-v100-cards-unlocks-sr-iov-vgpu-and-peer-to-peer-pcie-driver-written-in-rust
source_site: Tom's Hardware
source_slug: toms-hardware
description: New open-source Linux Nvidia driver unlocks hidden performance and features,
  including a 26% VRAM bandwidth boost on Tesla V100 cards, inter-card comms, and
  full telemetry
image: https://cdn.mos.cms.futurecdn.net/tNgh3rQY7TUdYQ5NUrYEHk-1024-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-04T09:38:58Z'
categories:
- Technology & Software
- Hardware
people:
- Bruno Ferreira
locations:
- Nvdriver
- Rust
organisations:
- Get Tom's Hardware
- Google
- Maxwell
- Mesa
- Nvdriver
- Nvidia
- OpenGL
- PC
- Quadro
- Titan X
- Tom's Hardware
---

![asdf](https://cdn.mos.cms.futurecdn.net/tNgh3rQY7TUdYQ5NUrYEHk-1024-80.jpg)

It's the age of software reverse-engineering and AI-assisted reimplementations, and now the time has come for the Nvidia Linux driver. A new challenger appeared, in the form of the Nvdriver project, only a handful of days old. The project is meant to replace the *kernel* portion of Nvidia's driver software with an open-source alternative that offers a bevy of performance improvements and hardware/software feature unlocks.

As with a lot of software today, the driver is written in Rust. Though it's AI-assisted, it's a clean-room implementation, meaning it's original work, and not a decompilation or adaptation of Nvidia software, as that would assuredly summon a swarm of lawyers.

Among its many unlocking abilities, Nvdriver can boost the VRAM on Tesla V100 cards to 1107 MHz (or 26.2% above stock) and enables BAR peer-to-peer and RDMA for inter-GPU communication across PCIe. It allows using consumer-grade and old hardware, targeting all current Nvidia cards as well as older cards as far back as Maxwell — those are the GTX 750/Ti, 900-series, Titan X, and Quadro and Tesla M-series.

Before you rush to download this for your gaming box, note that the kernel module is only one of three parts for what you need for a complete driver package. Nvdriver provides better system-level communication and features; anything regarding actual 2D/3D, including but not limited to Mesa, OpenGL, or Vulkan, is part of the userspace library.

In other words, you'll still need to download Nvidia's software to extract its firmware binaries and userspace driver, and Nvdriver will slot in the middle between them. Since the driver is so new, display ability hasn't been checked on actual cards, so feel free to hit up the project page if you want to help with this endeavor.

Nvdriver claims to unlock the fancier capabilities on consumer-grade GeForce cards, too, if the original hardware supports them. While the authors' focus seems to be running AI workloads, some features like enabling full SR-IOV and vGPU on affordable cards (without license restrictions) could come in handy for homelabs. You can hardware-passthrough a GeForce card to several VMs at once by parceling out its resources, instead of just plain one-to-one passthrough.

There are additional bonuses, too, like the ability to expose live card telemetry over the standard Hwmon interface, instead of relying on Nvidia's proprietary libraries. Tinkerers and engineers also get the ability to use their cards on some exotic systems that Nvidia doesn't target. Plus, should a bug in the kernel driver occur, they can debug it properly rather than poking at Nvidia's black box.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Bruno Ferreira](https://cdn.mos.cms.futurecdn.net/ZQiPPaXaAuQ4VrVEYnnR7G-140-80.png)

Bruno Ferreira is a contributing writer for Tom's Hardware. He has decades of experience with PC hardware and assorted sundries, alongside a career as a developer. He's obsessed with detail and has a tendency to ramble on the topics he loves. When not doing that, he's usually playing games, or at live music shows and festivals.
