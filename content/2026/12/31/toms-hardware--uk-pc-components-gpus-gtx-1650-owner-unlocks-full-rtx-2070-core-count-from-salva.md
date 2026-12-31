---
title: Budget GTX 1650 unlocked to full RTX 2070 core count via USB tool — salvaged
  TU106 silicon jumps from 896 to 2,304 CUDA cores and delivers a 57X Tensor Core
  boost
source_url: https://www.tomshardware.com/uk/pc-components/gpus/gtx-1650-owner-unlocks-full-rtx-2070-core-count-from-salvaged-tu106-silicon-on-budget-card-software-tool-takes-card-from-896-to-2-304-cuda-cores-and-wakes-up-dormant-tensor-cores
source_site: Tom's Hardware
source_slug: toms-hardware
description: A GeForce GTX 1650 owner has used the free nv-uefi-unlocker tool to enable
  2,304 CUDA cores and dormant Tensor Cores on their card's salvaged Nvidia TU106
  GPU, matching the core count of the RTX 2070 using the same chip.
image: https://cdn.mos.cms.futurecdn.net/LFAr7WHXf2XkXoGHBbZ5a8-1920-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T14:23:50Z'
categories:
- Technology & Software
- Hardware
people:
- Ray
- ZuzeTt
locations: []
organisations:
- CUDA
- D6 Ventus XS OCV1
- DLSS
- Get Tom's Hardware
- GitHub
- Google
- MSI GeForce GTX
- Nvidia
- Reddit
- TU106
- Tensor
- Tom’s Hardware
- ZuzeTt
---

![MSI GeForce GTX 1650 D6 Ventus XS OCV1](https://cdn.mos.cms.futurecdn.net/LFAr7WHXf2XkXoGHBbZ5a8-1920-80.jpg)

A GeForce GTX 1650 owner, GitHub user ZuzeTt, has successfully used the free nv-uefi-unlocker tool to power on every CUDA core inside the Turing graphics card. This user's specific revision of the GeForce GTX 1650 employs the TU106 chip, the same one that powers the GeForce RTX 2070, and so after the unlock, the CUDA core count of the card rose from 896 to 2,304 to increase gaming performance in *Cyberpunk 2077* up to 3.5X with DLSS and 1.4X without. The unlock also woke up the chip's dormant Tensor Cores., resulting in a 57X uplift in Tensor core performance.

The intrepid hardware hacker tested the unlocked GeForce GTX 1650 TU106 in *Cyberpunk 2077* at 1080p (1920x1080). Without DLSS or ray tracing, the graphics card's average frame rates increased by a whopping 39% after the unlock. The gains were even more substantial with DLSS's second-generation transformer model, which taxes the graphics card's Tensor cores. Performance jumped to 3.54X that of the stock graphics card. Ray tracing performance also saw an improvement by 1.8X to 2.7X, but the unlocked GeForce GTX 1650 still only averaged around 32 FPS.

The GeForce GTX 1650 TU106’s peak Tensor Core performance improved from just 0.79 TFLOPS to around 45 TFLOPS in a synthetic test, a 57X increase. AI math using Nvidia’s own math library produced a noticeable increase from 0.41 TFLOPS to 16.33 TFLOPS, a 40X improvement. FP32 compute performance also roughly doubled from 3.24 TFLOPS to between 5.94 and 6.66 TFLOPS.

But those impressive synthetic results do not necessarily translate to real workloads. A 32-bit test with the Nvidia math library only yielded a 32% performance increase. Meanwhile, a ray-traced Blender render finished 14% faster. The owner tested the graphics card in Linux, and it passed a short stress test, running at around 52 degrees Celsius. Longer-term stability remains untested.

## Unlocked GeForce GTX 1650 Benchmarks

| # | Mode | Stock Avg (Min–Max) | Unlocked Avg (Min–Max) | Ratio |
| --- | --- | --- | --- | --- |
| 1 | DLSS off, RT off | 42.76 (35.08–51.39) | 59.28 (48.54–72.13) | **x1.39** |
| 2 | DLSS Balanced + CNN, RT off | 44.72 (37.87–52.26) | 85.51 (67.71–109.10) | **x1.91** |
| 3 | DLSS Balanced + CNN, RT Medium | 18.04 (13.36–24.60) | 32.39 (22.57–43.71) | **x1.80** |
| 4 | DLSS Balanced + Transformer2, RT off | 20.19 (18.43–21.84) | 71.39 (58.61–88.11) | **x3.54** |
| 5 | DLSS Balanced + Transformer2, RT Medium | 11.87 (9.89–14.28) | 32.41 (26.98–41.01) | **x2.73** |

Even though this unlocked card now has the same number of CUDA cores as a GeForce RTX 2070, the rest of the graphics card is still a GeForce GTX 1650. It is still limited by its 4GB of onboard memory, and as ZuzeTt noted, ray tracing constantly filled the graphics card's 4GB of memory. At the end of the day, the unlocked GeForce GTX 1650 TU106 still has less than half the memory bandwidth of a GeForce RTX 2070, as well as a strict 90W power limit compared to the GeForce RTX 2070’s 175W.

The GeForce GTX 1650 launched in 2019 with the TU117 silicon, but Nvidia eventually released later revisions that use larger chips that did not pass muster for use in higher-end products. In 2020, the chipmaker started using the bigger TU116 and TU106 dies in the GeForce GTX 1650, and ZuzeTt’s MSI graphics card comes with that TU106 silicon.

The TU106 die includes 36 Streaming Multiprocessors (SMs), which are enabled completely on the GeForce RTX 2070. The GeForce GTX 1650 TU106 leaves the factory with only 14 of them enabled. It seems that the remaining 22 SMs were not critically defective, as the unlock restored the full TU106 silicon.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

| Metric | Stock (locked) | Unlocked (rc7, gpc+tpc all-off) | Ratio |
| --- | --- | --- | --- |
| CUDA SMs | 14 | 36 | x2.57 |
| MMA m16n8k8 f32 accumulate | 0.79 TFLOPS | 44.75–45.41 TFLOPS | x57 |
| MMA m16n8k8 f16 accumulate | 0.79 TFLOPS | 47.61–48.25 TFLOPS | x60 |
| cuBLAS FP16×FP16→FP32, N=4096 | 0.41 TFLOPS | 16.33 TFLOPS | x40 |
| cuBLAS FP32 SIMT, N=4096 | 1.89 TFLOPS | 2.49 TFLOPS | x1.32 |
| FP32 FFMA control (raw) | 3.24 TFLOPS | 5.94–6.66 TFLOPS | x1.8–2.1 |
| Soak: 30× cuBLAS 8192³ | — | FP16 12.61 / FP32 4.66 TFLOPS, 88–92 W (90 W cap), ~52 °C | no Xid/TDR |

The nv-uefi-unlocker tool operates off a USB drive before the operating system loads. It exploits a flaw in Nvidia’s firmware to turn on the inactive SMs. By design, it only enables SMs that exist and work and avoids defective blocks. A test version of the tool released recently added the feature to wake up an entire cluster on Turing-based graphics cards. In the case of the TU106, the 36 SMs are grouped into three clusters of 12 SMs. On ZuzeTt’s graphics card, one entire cluster was off, in addition to 10 more SMs across the other two clusters.

The good news is nv-uefi-unlocker does not write anything to the graphics card’s vBIOS, so there is no risk of a bad flash. The downside is that the unlock resets with every shutdown, so users have to run the nv-uefi-unlocker at every cold boot, similar to the tool that enables Resizable BAR on Turing.

The results of this unlocking exercise depend on the silicon lottery and the chip version. For instance, a Reddit user's MSI GeForce GTX 1650 D6 Ventus XS OCV1 was reportedly only able to unlock up to 1,536 cores, matching the CUDA core count of a GeForce GTX 1660 Ti.

Meanwhile, another GeForce GTX 1650 TU117 owner unlocked 14% more CUDA cores, bumping the total from 896 to 1,024, the maximum for that silicon. A GeForce GTX 1650 Super owner went from 1,280 to 1,536 CUDA cores, while another user’s attempt proved fruitless because the graphics card’s missing SMs were marked defective.

Users who want to take a shot at a similarly generous unlock need to first identify whether their GeForce GTX 1650 uses the TU106 silicon. Running the GPU-Z utility is the easiest way to find out. The developer claims that waking up an entire cluster should also work on the smaller TU116 silicon, but that has yet to be tested on real hardware.

Regardless, if you are looking to try and squeeze more performance out of your older graphics card during the current AI-driven supply crunch, tools like this could be worth a shot, as long as your expectations are realistic and you are willing to live with the inconvenience of repeating the unlock on every boot.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Zhiye Liu](https://cdn.mos.cms.futurecdn.net/HhmwL5w9ggUtLCPfqGjTi4-140-80.jpg)

Zhiye Liu is a news editor, memory reviewer, and SSD tester at Tom’s Hardware. Although he loves everything that’s hardware, he has a soft spot for CPUs, GPUs, and RAM.
