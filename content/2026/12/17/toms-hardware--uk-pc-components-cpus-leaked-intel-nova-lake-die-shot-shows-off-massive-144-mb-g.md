---
title: Leaked Intel Nova Lake ‘die shot’ shows off massive 144 MB game-boosting L3
  cache — BFC cache and tiled CPU layout to challenge AMD’s stacked X3D tech
source_url: https://www.tomshardware.com/uk/pc-components/cpus/leaked-intel-nova-lake-die-shot-shows-off-massive-144-mb-game-boosting-l3-cache-bfc-cache-and-tiled-cpu-layout-to-challenge-amds-stacked-x3d-tech
source_site: Tom's Hardware
source_slug: toms-hardware
description: A newly-leaked render of the Intel Nova Lake desktop CPU appears to confirm
  rumors of a 144 MB "BFC" cache. This dramatic CPU upgrade should help Intel claw
  back the memory latency advantage that AMD gained with its X3D cache, providing
  a boost for gaming and other workloads.
image: https://cdn.mos.cms.futurecdn.net/bU79BiREt6AcKHDzyocbrj-2560-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T19:42:53Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Jaykihn
locations:
- Berlin
- Nova Lake
organisations:
- AMD
- BFC
- Big Last Level Cache
- Google
- Intel
- Nova Lake S
- Nova Lake-S
- SKU
- V-Cache
---

![Intel cores](https://cdn.mos.cms.futurecdn.net/bU79BiREt6AcKHDzyocbrj-1920-80.jpg)

Intel leaker Jaykihn just shared a Nova Lake-S die shot in a post on X. The render, which Jaykihn claims to be official, appears to indicate that Nova Lake will retain a tiled design and, more importantly, that it will take on AMD's X3D cache advantage through the use of a massive 144 MB BFC cache. Jaykihn also suggested that we will "hopefully" see this exact render at CES 2027, a reference to rumors that Nova Lake will debut at Intel's planned Global Flagship Event on January 5th or at a Berlin conference in late February.

Jaykihn set the die shot as his X profile photo on the night of December 16 and slowly released higher-resolution images in the hours afterward, clearly frustrated that enthusiasts, desperate to suss out the die layout, were running his tiny profile picture through AI upscalers. The 144 MB BFC cache is the most interesting part of the shot, as it forgoes AMD's stacked cache design *and*is not enclosed in a dedicated cache tile. Instead, the 144 MB lives* inside* the compute tile, which takes up most of the bottom half of the die. It's the long stripe running through that big segmented rectangle, as seen in the expanded tweet below.

BFC is Intel's nickname or internal name for bLLC (Big Last Level Cache), an enlarged L3 cache design that keeps data near the compute cores to reduce memory latency. The massive 144 MB cache size expected to be utilized in Nova Lake desktop CPUs is intended to keep hot data away from RAM, which is roughly 5 to 10 times slower than L3 (in terms of latency, not bandwidth). Intel seems to believe that BFC will make Nova Lake a strong CPU platform for memory-intensive workloads, such as gaming, where AMD 3D V-Cache currently has an advantage.

The Nova Lake S platform has been particularly leaky. An SKU table that contained seven Nova Lake CPUs popped up in October. Three of the models on that list were tagged with "BFC": the Core Ultra 9 4970K BFC, Core Ultra 9 4900 BFC, and Core Ultra 7 4870K BFC (rumors suggest that BFC won't be extended to Core Ultra 5 in this generation).

|  |  |  |  |
| --- | --- | --- | --- |
| Rumor Intel Nova Lake desktop specifications\* |  |  |  |
| **SKU**|** Cores (P + E + LPE)**|** TDP**|** iGPU** |
| Core Ultra 9 4970K BFC | 24 (8 + 16 + 4) | 125W | 32 EUs |
| Core Ultra 9 4950K | 24 (8 + 16 + 4) | 125W | 32 EUs |
| Core Ultra 9 4900 BFC | 22 (6 + 12 + 4) | 65W | 32 EUs |
| Core Ultra 7 4870K BFC | 24 (8 + 12 + 4) | 125W | 32 EUs |
| Core Ultra 7 4850K | 24 (8 + 12 + 4) | 125W | 32 EUs |
| Core Ultra 5 4650KF | 22 (6 + 12 + 4) | 125W | N / A |
| Core Ultra 5 4650K | 22 (6 + 12 + 4) | 125W | 32 EUs |

A separate document leak in November doubled down on information listed in the SKU leak and filled in some extra details, including support for a maximum 256 GB of DDR5-8000 memory across all CPU models. A leaked multi-core test, which arrived in December, suggested that the upcoming Core Ultra 7 4850K offers a 10% improvement on multi-core performance when compared to the last-gen Core Ultra 7 270K Plus, a figure that sounds unimpressive until you realize that this is a pre-release benchmark. The gulf should widen in the months after Nova Lake's release.

Assuming that leaks are correct, January 2027 should be an exciting time for desktop gamers. As for whether Intel will actually refer to its bLLC technology as "BFC" is anyone's guess. But if the "F" in "BFC" stands for what some people hope it does, Intel may have a pretty solid marketing term on its hands.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.* This kind of huge cache planar design is expensive for a consumer CPU, but not a big deal compared to memory prices.  
  I would like to get my hands on a Core Ultra 9 4900 BFC (disabled to 120 MiB L3 cache). Reply
* I really need a platform upgrade, and this looks promising. My 5800X3D struggles in 1440p and even in some 4k games with a 5090 where utilization hovers around 60-80% while my CPU is pegged at max clocks on all cores with 60-90% usage.Reply
