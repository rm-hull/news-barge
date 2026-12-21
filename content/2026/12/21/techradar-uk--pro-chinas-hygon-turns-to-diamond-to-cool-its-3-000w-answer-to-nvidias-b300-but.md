---
title: China's Hygon turns to diamond to cool its 3,000W answer to Nvidia's B300 —
  but its own numbers show how wide the gap still is
source_url: https://www.techradar.com/pro/chinas-hygon-turns-to-diamond-to-cool-its-3-000w-answer-to-nvidias-b300-but-its-own-numbers-show-how-wide-the-gap-still-is
source_site: TechRadar UK
source_slug: techradar-uk
description: China's new AI chip draws nearly three times the power and uses diamond
  to spread the heat generated
image: https://cdn.mos.cms.futurecdn.net/vF48qY67eRwpbseexRPm59-1920-80.png
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:33:39Z'
categories:
- Technology & Software
people:
- Howard Lutnick
- Hygon
- Li Jun
- Nvidia Blackwell
- Ying Zhiwei
locations:
- Beijing
- China
- US
- Washington
organisations:
- AI
- Akash Systems
- B300
- Blackwell Ultra
- Cailian Press
- DCU-4G
- DeepSeek
- Diamond
- GPU
- H200
- HBM
- Huawei
- Hygon
- National Business Daily
- Nvidia
- PyTorch
- Reuters
- Sina Finance
- South China Morning Post
- Sugon
- Supercomputing News
- TechRadar Pro
- Tom's Hardware
- TrendForce
---

![Nvidia Blackwell GB300 NVL72 rack](https://cdn.mos.cms.futurecdn.net/vF48qY67eRwpbseexRPm59-1920-80.png)

* **Hygon's DCU-4G is a 3,000W Chinese AI accelerator with 288GB of HBM3E and faster chip-to-chip links than Nvidia's B300**
* **Hygon's own slides put it at 42% to 64% of the B300 in AI performance, with the biggest gap in FP4**
* **The chip is only sampling, and scarce HBM memory could limit how many Hygon can build**

A Chinese chipmaker has unveiled an AI accelerator rated at 3,000W, so much power for a single chip that its designers built a layer of diamond into the package to spread the heat.

Hygon launched the DCU-4G, also called Shensuan-4, in Beijing on December 15, 2026, with a post on X that drew more than 50,000 views, and claimed it beats Nvidia's B300 in several key areas.

All in all, Hygon's figures describe a chip that delivers 42% to 64% of the B300's AI compute while drawing nearly three times the power.

## What Hygon has actually announced

The flagship version combines four compute chiplets, four I/O chiplets, and eight HBM3E memory stacks, Sina Finance reports. That totals 290 billion transistors and 288GB of memory running at 7.2TB/s. The previous generation was rated at 800W.

It is not a product anyone can order yet, however; In a stock exchange filing the night before the launch, Hygon said the chip was still in customer validation, had produced no sales revenue at scale, and could be adopted more slowly than hoped, according to National Business Daily. Engineering samples have reportedly gone to some key customers and partners, none of them named.

The filing itself contains no performance figures. Every performance figure for the chip below comes from launch slides and press accounts of the event, and no independent benchmarks have been published. Hygon has also not disclosed a price, a process node, or who makes the memory the chip will ultimately ship with.

Hygon's launch slide compares the DCU-4G with the B300 as configured in Nvidia's GB300 NVL72 rack, Supercomputing News found after checking it against Nvidia's documents. The table below uses Nvidia's published numbers for that version.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

| Per chip | Hygon DCU-4G | Nvidia B300 (GB300 NVL72) | DCU-4G vs. B300 |
| --- | --- | --- | --- |
| Memory | 288GB HBM3E | 279GB HBM3E | 3% more |
| Memory bandwidth | 7.2TB/s | 8TB/s | 90% |
| FP4 compute (dense) | 6.3 PFLOPS | 15 PFLOPS | 42% |
| FP8 compute (dense) | 3.15 PFLOPS | 5 PFLOPS | 63% |
| FP16 compute (dense) | 1.6 PFLOPS | 2.5 PFLOPS | 64% |
| FP32 compute (vector) | 98 TFLOPS | 80 TFLOPS | 123% |
| Chip-to-chip bandwidth | 3.2TB/s | 1.8TB/s | 178% |
| Maximum power | 3,000W | 1,400W | 214% |

The memory win is slimmer than it sounds. Nvidia's Blackwell Ultra datasheet lists 279GB, but its technical blog gives the B300 a maximum of 288GB, making it a tie.

The compute gap, meanwhile, is widest in FP4. That is the low-precision format Hygon has just added support for, and the one Nvidia leans on for AI inference.

Interconnect is the DCU-4G's strongest claim, with one caveat. Nvidia's 1.8TB/s counts traffic in both directions, and Hygon's slide does not say whether its 3.2TB/s does the same.

The B300 is also no longer Nvidia's best. Its Rubin GPUs pair 288GB of faster HBM4 with 19.2TB/s of memory bandwidth, even after Nvidia quietly lowered some of its targets. One of those cuts took its chip-to-chip figure from 3.6TB/s to 3TB/s on the NVL72 product page, which leaves Hygon level with, or slightly ahead of, the current generation on that single line.

## Why a chip needs diamond

Diamond is an excellent heat conductor, and Hygon is not the first to put it to work. Akash Systems was already selling diamond-cooled GPU servers in 2025. In the DCU-4G, a diamond layer passes heat to a diamond-copper heat sink, and a liquid-cooled plate carries it away.

Hygon chairman Li Jun did not present 3,000W as an achievement. He told the audience that an entire cabinet once drew about that much, and that the company had little choice because "we are still constrained by semiconductor process technology."

He put Chinese chipmaking two generations or more behind the international leading edge. Without access to the most advanced manufacturing, Hygon has made up ground with more silicon and more power: the DCU-4G has about 40% more transistors than the B300.

The cost shows up in performance per watt: The B300 delivers roughly five to six times as much FP4 compute per watt, depending on the Nvidia configuration. Tom's Hardware put Nvidia's lead at a more optimistic 6.49x.

Progress over Hygon's own last generation is modest by the same measure. On December 19 2026, a company executive told an industry forum that the DCU-4G delivers 4.5 times the AI compute of its predecessor. Rated power rose 3.75 times over the same step, from 800W to 3,000W, which works out to about 20% more work per watt.

Hygon still has to build the DCU-4G in volume, and memory looks like the tightest constraint. Each flagship chip needs eight HBM3E stacks. Chinese-made HBM may not reach meaningful volume until after 2028, and the country's AI chipmakers are short by about a million units, TrendForce analysts told Cailian Press.

Hygon vice president Ying Zhiwei gave the tight HBM supply as one reason the company is also planning a cheaper version with LPDDR memory, due in 2027.

Software is the other half of the pitch. Hygon's toolkit is meant to let developers move PyTorch and Nvidia CUDA code across with few changes, the South China Morning Post reported, as it aims for AI models with 10 trillion parameters. Li has cited simulations suggesting that training one would take about 16,000 chips, which would entail as much as 48MW of data center power for the accelerators alone.

## Nvidia's routes into China are narrowing

Chinese buyers are not choosing between this chip and a B300 at US prices. Washington bars exports of the B300 to China, where sellers have advertised eight-GPU servers for about $3 million, compared with roughly $550,000 in the US.

The legal alternatives are drying up too. Nvidia confirmed in November that it had stopped exporting the H200 to China. On the day Hygon took the stage, Reuters reported that it had also paused shipments of several less powerful chips it is still allowed to sell there. Nvidia has also reportedly told overseas cloud providers to reduce their reliance on Chinese customers.

More restrictions may follow. On December 17 2026, US Commerce Secretary Howard Lutnick told senators that a rule due within weeks would require chipmakers to add location-verification software and shut down chips that reach China. The text has not been published, so it is not clear how the rule would treat hardware already in the country.

That makes domestic rivals the more useful comparison. Huawei's Ascend 950DT, which is now available to rent outside China, offers 96GB of memory and 486 TFLOPS of FP16 compute per chip. On paper, one DCU-4G has three times the memory and more than three times the FP16 performance.

Huawei has the lead where it counts, though, because its chip is already in use. DeepSeek said on December 14 that it trained its V4.1-Flash-1214 model on a mix of Nvidia hardware and the Ascend 950DT.

Hygon and Sugon remain closely tied, although they called off the merger they announced in 2025 that December. Li chairs both companies, and both are on the US Entity List. Sugon has already designed a cluster of more than 100,000 DCU-4Gs.

Hygon has shown that it can match the B300's memory and outpace its links. Its customers now have to decide whether that is worth the electricity bill, and Hygon has to find enough memory to supply them to be a meaningful challenger on anything but paper.
