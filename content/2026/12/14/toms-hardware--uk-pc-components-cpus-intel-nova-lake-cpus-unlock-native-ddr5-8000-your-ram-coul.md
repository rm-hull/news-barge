---
title: Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710 —
  your RAM could cost more than the CPU
source_url: https://www.tomshardware.com/uk/pc-components/cpus/intel-nova-lake-cpus-unlock-native-ddr5-8000-your-ram-could-cost-more-than-the-cpu
source_site: Tom's Hardware
source_slug: toms-hardware
description: Leaked motherboard diagram suggests next-generation Intel Nova Lake desktop
  processors will natively support DDR5-8000, meaning memory could easily cost more
  than the flagship SKU.
image: https://cdn.mos.cms.futurecdn.net/3U8RCGCgwv4PQ2QjGwZZeD-2560-80.jpg
published: '2026-12-14T00:00:00Z'
scraped_at: '2026-12-15T12:00:17Z'
categories:
- Technology & Software
- Hardware
people:
- Makaveli
- Vicecrow
locations:
- Arrow Lake
- Nova Lake
- Sandy Bridge
organisations:
- 24Gb IC
- AMD
- ARL
- Adlink
- Arrow Lake Refresh
- BFC
- Big Last Level Cache
- CKD
- CUDIMMs
- Get Tom's Hardware
- Google
- IPC
- Intel
- JEDEC
- NVL
- SK Hynix
- Tom’s Hardware
- bLLC
---

![DDR5 memory in a wallet](https://cdn.mos.cms.futurecdn.net/3U8RCGCgwv4PQ2QjGwZZeD-1920-80.jpg)

It looks like Intel's upcoming Core Ultra 400 (codenamed Nova Lake) desktop processors may finally be the chips to fully take advantage of today's best RAM. A newly surfaced block diagram for Adlink's upcoming Q970 mini-ITX motherboard indicates that Intel's next-generation LGA1954 processors will natively support DDR5-8000 memory. That is good news because it raises the performance ceiling for mainstream processors, but the bad news is that anyone hoping to pair Nova Lake with appropriate memory will have to break the piggy bank.

Although we have already seen mentions of DDR5-8000 with Nova Lake, it is always reassuring to see it in official documentation, which in this case is the block diagram for Adlink's industrial AmITX-NVL-WV motherboard, which the vendor has since removed from its website. The diagram shows the Q970 chipset supporting DDR5-8000 CSODIMMs, essentially the laptop-sized version of CUDIMMs.

However, there is one condition. DDR5-8000 applies only to CUDIMMs. For conventional SODIMMs, the official data rate for Nova Lake drops to DDR5-5600. That has always been the case with Intel's latest processors. For instance, the Core Ultra 200S (codename Arrow Lake) and Core Ultra 200 Plus (codenamed Arrow Lake Refresh) series debuted with native DDR5-6400 and DDR5-7200 support through CUDIMMs. When using standard DIMMs, native support has always been DDR5-5600. Apparently, this will continue to be the case for Nova Lake.

If you are unfamiliar with CUDIMMs, these memory modules feature a client clock driver (CKD) chip. Per JEDEC rules, DDR5-6400 DIMMs and SODIMMs must include a CKD. At DDR5-6400 and above, the clock signal picks up electrical noise and jitter as it travels across the motherboard traces from the processor to the memory. The CKD regenerates and cleans up clock signals between the memory modules and the processor, enabling higher memory clock speeds.

DDR5 memory features a 64-bit data path with two 32-bit subchannels. Logically, peak bandwidth scales with the data rate. DDR5-8000 in a dual-channel configuration would theoretically deliver a peak bandwidth of 128 GB/s. Nova Lake increases the maximum dual-channel bandwidth by 25% over Arrow Lake (102.4 GB/s) and 11% over Arrow Lake Refresh (115.2 GB/s).

The motivation to support higher data rates likely comes from the necessity to feed more cores. On the Core Ultra 9 4990X BFC, the rumored 52-core flagship, each core would get around 2.5 GB/s of bandwidth, whereas the recently benchmarked Core Ultra 9 4970K BFC could have around 4.6 GB/s per core. In comparison, the existing Core Ultra 9 285K has at its disposal 4.3 GB/s per core on DDR5-6400.

DDR5-8000 will only pay off in workloads that benefit from memory bandwidth, such as local AI, gaming on integrated graphics, or scientific work. It likely matters less for everyday or gaming systems with discrete graphics, and even less on Intel's BFC-branded SKUs with bLLC (Big Last Level Cache), the chipmaker's answer to AMD's 3D V-Cache.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

The problem with DDR5-8000 is that the premium is very steep. The most affordable DDR5-8000 32GB (2x16GB) memory kit, the C38 model, starts at $709.99. It is an XMP memory kit, though, not CUDIMM, as the latter will probably carry a small premium on top of the already marked-up pricing.

High-end memory will likely cost as much as, or more than, the higher-end Nova Lake chips. Diminishing returns kick in quickly with memory speeds, and while Nova Lake may natively support DDR5-8000, it remains to be seen whether that is the sweet spot.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Zhiye Liu](https://cdn.mos.cms.futurecdn.net/HhmwL5w9ggUtLCPfqGjTi4-140-80.jpg)

Zhiye Liu is a news editor, memory reviewer, and SSD tester at Tom’s Hardware. Although he loves everything that’s hardware, he has a soft spot for CPUs, GPUs, and RAM.

* I suspect that next year we're going to see a lot of DDR5-8000+ hitting the market. I expect that Olympic Ridge will probably match NVL in supporting DDR5-8000 meaning both Intel and AMD will be playing in similar realms for DDR5 speeds finally. This means a larger market for high speed modules no matter what pricing looks like. Several DDR5-8000 modules with looser timings, and some JEDEC, have already been announced but haven't hit the market.  
  With ARL being the only current platform that supports CUDIMMs and most of the enthusiasts buying early there isn't much of a reason for memory module manufacturers to be putting out high speed modules. Nothing above DDR5-8400 has really been available this year despite DDR5-8800 being extremely common last year. To me this indicates module manufacturers may be sitting on their best bins waiting for better demand. Another thing that was pointed out over on the TPU forums is that availability of 24GB modules in general has been bad. The 24Gb IC from SK Hynix has always been the one to clock the highest and the majority of XMP CUDIMMs were such.  
  We've also had the 32Gb IC hit the market, but I imagine that's pretty much solely reserved for enterprise at this point. I am curious if anything has happened to the manufacturing volume of 24Gb IC since it seems like that would be the capacity stuck between a rock and a hard place. Client OEMs largely go for 16Gb as it's the cheapest per module and enterprise wants the highest density. That puts 24Gb squarely in the premium category for client OEMs and in the this is the next best thing for enterprise.  
  With Intel bringing their own X3D competitor to market I imagine high speed memory will be less important on those parts for the likes of gaming and anything else similar. Just the same I*really* hope we see memory scaling tests on all of the next generation parts. Based on AMD's recommendations and what has been optimal for Intel I imagine most people on DDR5 systems right now who would be looking to upgrade are on DDR5-6000 CL30 or DDR5-7200 CL34. At minimum I think testing those two speeds plus whatever is recommended from AMD/Intel should be done on single CCD/Compute Tile along with the with dual and X3D/bLLC.
  Reply
* Vicecrow said:Nah I will keep my $50 32gb ddr4.  
  These cpus need to have 75% better ipc than my 14700 for consider an upgradeyou will be waiting many generation for a 75% IPC increase and you already losing performance with a 14th Gen chip not using DDR5. Reply
* Makaveli said:you will be waiting many generation for a 75% IPC increase and you already losing performance with a 14th Gen chip not using DDR5.If you think of how many people hung onto their Sandy Bridge quad-cores for a decade, it's hard to fault someone for parking on an i7-14700(K) now that the pace of CPU improvement is even slower. It will take a long time before games are severely bottlenecked by it, even with DDR4.  
  Vicecrow said:Nah I will keep my $50 32gb ddr4.  
  These cpus need to have 75% better ipc than my 14700 for consider an upgradeIf you're looking for "pure" IPC uplift, no contribution from clock speeds, then I guess you're skipping the DDR5 era entirely and waiting for deep into the DDR6 era.  
  Although it's possible to "fudge" the IPC numbers. For example, AVX-512 being factored into benchmark suites would help, and Intel's bLLC/BFC should greatly improve any workload where L3 cache was the bottleneck.  
  Intel should reach +75% gaming performance long before +75% "IPC". It could be as high as +30% already with Nova Lake. Reply
