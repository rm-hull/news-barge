---
title: China's supercomputer champion looks to break US AI hegemony with first 288GB
  GPU
source_url: https://www.techradar.com/pro/chinas-supercomputer-champion-looks-to-break-us-ai-hegemony-with-first-288gb-gpu
source_site: TechRadar UK
source_slug: techradar-uk
description: Hygon's DCU-4G matches Nvidia's B300 on memory but trails on compute
image: https://cdn.mos.cms.futurecdn.net/58d8nkMFNPbFM9XCXY2ttd-1920-80.png
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-25T01:16:25Z'
categories:
- Technology & Software
- Sports
people:
- David Wang
- Leon Liao
- Li Bin
- Ying Zhiwei
locations:
- Beijing
- Hygon
- US
- Washington
organisations:
- CANN
- CUDA
- DeepSeek
- Huawei
- Hygon Information Technology
- Li Jun
- Nvidia
- Sugon
- Supercomputing News
- TechRadar Pro
- US Commerce Department
---

![Hygon Chip](https://cdn.mos.cms.futurecdn.net/58d8nkMFNPbFM9XCXY2ttd-1920-80.png)

* **Hygon's DCU-4G carries 288GB of memory, double that of its predecessor, and levels with most of Nvidia's configured quotes for the B300**
* **The company is pitching it for AI models of up to 10 trillion parameters, based on simulations rather than a finished training run**
* **Only engineering samples have gone out so far, and Huawei has a 288GB rival scheduled for early 2027**

Hygon Information Technology has unveiled an AI accelerator it says can help Chinese labs train models with up to 10 trillion parameters, at a time when Nvidia's best hardware is off-limits.

The DCU-4G is the first Hygon chip with 288GB of memory, twice what its predecessor offered.

"Using domestic chips to train domestic models is already a fact," vice president Ying Zhiwei told reporters at the launch in Beijing, but the chip itself has gone out only as engineering samples to customers Hygon has not named.

## A supercomputing name without the supercomputing math?

The champion here is really two companies. Supercomputer builder Sugon is Hygon's largest shareholder, and Li Jun chairs both, though a merger announced in 2025 was previously abandoned.

That makes one decision stand out: Hygon cut the double-precision units that scientific simulation relies on and concentrated on low-precision AI performance instead. It is not alone in this approach, either, with Nvidia's B300 making a similar trade.

Hygon can fairly claim a tie with the B300 on capacity. By its own numbers, though, the chip delivers 42% to 64% of the B300's AI compute while drawing 3,000W, more than double the Nvidia part's 1,400W ceiling. However, no independent benchmarks have been published yet.

The milestone is not exclusive, either. Nvidia's newer Rubin GPUs also carry 288GB, and Huawei's Ascend 960DT is expected to match it in the first quarter of 2027. Huawei is chasing 10-trillion-parameter models too. "We're evolving our Ascend chip series on a one-generation-a-year cycle," said rotating chairman David Wang.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Hygon's answer to Nvidia's CUDA platform is DTK, a toolkit meant to carry PyTorch and CUDA workloads across with minimal rewriting. "We can't build narrow-gauge railways, strike out on our own or start over," Li said on stage.

Analyst Leon Liao cautions that familiar tools do not remove the hard parts of a migration, such as performance tuning and cluster stability, as rivals are working on the same problem, with Huawei open-sourcing its CANN toolkit and DeepSeek releasing Ascend versions of its own libraries.

## A 10 trillion parameter headline as Washington helps make the sale

Li said simulations suggest about 16,000 flagship chips are enough to train a model that size. Based on the data center modules he described, a rough estimate would be that it draws a little over 100MW.

Sugon has also designed a cluster of 101,376 chips, targeted for 2027. Filling it may be difficult: of its current Dawning 8000 system, senior vice president Li Bin said in July that "we have not yet found any large model that can run on 100,000 cards," Supercomputing News reported.

Ironically, but somewhat unsurprisingly for those following events, US policy may be Hygon's best salesperson. A US Commerce Department rule issued in November 2026 targets remote access to advanced chips through data centers in third countries, and Nvidia has reportedly pushed cloud providers to cut their reliance on Chinese customers. Nvidia has also halted shipments of at least four less powerful chips to Chinese clients, sources say.

DeepSeek says it trained its latest V4.1-Flash model on Huawei chips alongside Nvidia GPUs, without saying which Nvidia parts it used. That supports Ying's claim, but the domestic chip came from Huawei, not Hygon.

Breaking US dominance remains an ambition for Chinese players that continue to make inroads but haven't found a winner yet. For buyers who cannot legally get a B300, equal memory and roughly half the compute could be good enough. Hygon now has to build the chip in quantity and show that its software holds up on customers' own code.
