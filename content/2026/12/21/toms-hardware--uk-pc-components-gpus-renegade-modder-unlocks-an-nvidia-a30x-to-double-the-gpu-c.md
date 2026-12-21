---
title: Renegade modder unlocks an NVIDIA A30X to double the GPU core count using a
  $5 Raspberry Pi — hacked GA100 jumps from 56 to 112 SMs, out-speccing a stock A100
source_url: https://www.tomshardware.com/uk/pc-components/gpus/renegade-modder-unlocks-an-nvidia-a30x-to-double-the-gpu-core-count-using-a-usd5-raspberry-pi-hacked-ga100-jumps-from-56-to-112-sms-out-speccing-a-stock-a100
source_site: Tom's Hardware
source_slug: toms-hardware
description: Modder Greg Sky bypassed factory fusing to enable 50 extra SMs on the
  Ampere-based card, though its 230W power limit still keeps full performance in check.
image: https://cdn.mos.cms.futurecdn.net/3Gs999FAFKKEXtGKSAsbxR-1920-80.jpg
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:34:25Z'
categories:
- Technology & Software
- Hardware
people:
- Greg Sky
- Zak Killian
locations:
- BlueField
organisations:
- EE
- GPU Lab
- Google
- HotHardware
- NVIDIA
- PC
- PCI Express
- Sky
- The Tech Report
- Tom's Hardware
- Zak
---

![A photo of an NVIDIA A30X card, showing the extensive networking ports on the back.](https://cdn.mos.cms.futurecdn.net/3Gs999FAFKKEXtGKSAsbxR-1920-80.jpg)

If you read that headline and thought, "What the heck is an A30X?" we'll get to that. First, let me lay out the story for you: Greg Sky, the renegade EE behind GPU Lab, has successfully used a Raspberry Pi Pico to modify an NVIDIA A30X converged accelerator, unlocking another 56 Streaming Multiprocessors (SMs) on the integrated GA100 GPU. This brings the total to 112 SMs, more than the actual A100 GPU's 108-SM configuration, and quite close to the full 128 SMs on the die.  
By attaching a Raspberry Pi Pico to specific points on the card, Sky can perform "voltage fault injection." This is the same technique used in many other places, but most notably in this case, it was previously used to unlock factory-disabled HBM2e memory on NVIDIA CMP170HX mining cards—in some cases taking them all the way from 8GB of RAM up to the full 80GB present on the A100 package.

![A photograph of a modified NVIDIA A30X card, with a Raspberry Pi Pico awkwardly taped to the back.](https://cdn.mos.cms.futurecdn.net/uYxa2gfbFLAbFxyNrh9zoX-1200-80.jpg)

So then, what the heck is an A30X? It's a "converged accelerator," meaning that it is an expansion card with multiple different types of processors on it. In this case, you get an "A30" GPU, based on GA100 with (normally) 56 SMs and 24GB of HBM2e memory enabled, as well as a BlueField-2 DPU, or "Data Processing Unit". If you're not familiar with that term, all you really need to know is that it's like a really, really fancy NIC. This chip offers the card dual 100-Gigabit Ethernet ports and eight Arm A72 cores, connected to the GA100 GPU via a PCI Express switch.

![A photograph of an NVIDIA CMP170HX mining card, modified with a Raspberry Pi Pico to unlock extra memory.](https://cdn.mos.cms.futurecdn.net/PS4kDDYBUomAdMwymTXM7f-1200-80.jpg)

The A30X comes with a baseline TDP of 230 watts, which is considerably lower than the 400 watts of a full-fat A100 GPU, and also shared with the BlueField chip. Sky says that, because of this power limit, the unlocked, 112-SM A30 GPU doesn't see perfect performance scaling, but does note that it's "better than stock." It's still fairly far from the 200+ FP16 TFLOPs that a real A100 can produce, though. His posts on the topic are characteristically terse and don't explain the exact mechanism used for the mod.

![A screenshot of a test result showing the modified A30X GPU with 112 SMs unlocked, delivering 157.4 TFLOPS peak performance.](https://cdn.mos.cms.futurecdn.net/vN4v3ArmgCdJETMMYeMXML-1200-80.png)

All of this is possible because of market segmentation. NVIDIA reuses GPUs across product lines because it's simpler and cheaper than building a bespoke GPU design for every product. Every tech company does this, and this is hardly the first mod of this type we've seen; this tradition goes all the way back to the ATI Radeon 9500, which could be unlocked to a 9700 Pro in some cases. Most commonly, GPUs will be used this way because they fail testing for higher-margin products, but the degree of failure isn't always the same. In this case, Sky was able to unlock the vast majority of the GPU, but not every A30X will work as well.

Still, it's impossible not to draw a connection between this kind of hardware hacking and the recent "recomp" craze in the gaming community, which has seen gamers bringing console games new and old to the PC platform through modern reverse-engineering and recompilation tools (including AI). It's not strictly analogous, but fundamentally both are about liberating technology from artificial restrictions, and I'm 100% here for it. Here's hoping Sky publishes his methodology soon so that more modders can take advantage of this hack.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Zak Killian](https://cdn.mos.cms.futurecdn.net/yonJziSpjzVFahKcUonJvi-140-80.jpg)

Zak is a freelance contributor to Tom's Hardware with decades of PC benchmarking experience who has also written for HotHardware and The Tech Report. A modern-day Renaissance man, he may not be an expert on anything, but he knows just a little about nearly everything.
