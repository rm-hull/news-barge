---
title: Leaked AMD Zen 6 'Olympic Ridge' overclocking features reveal per-chiplet control
  and individual core clock floors — potentially significant features for stability
  and higher overclocking limits
source_url: https://www.tomshardware.com/uk/pc-components/cpus/leaked-amd-zen-6-olympic-ridge-overclocking-features-reveal-per-chiplet-control-and-individual-core-clock-floors-potentially-significant-features-for-stability-and-higher-overclocking-limits
source_site: Tom's Hardware
source_slug: toms-hardware
description: A developer has uncovered various new overclocking features for AMD's
  upcoming Zen 6 desktop CPUs, including per-chiplet control.
image: https://cdn.mos.cms.futurecdn.net/GCJikpRHmWUxXP4cbcfUpZ-2560-80.jpg
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-03T11:57:58Z'
categories:
- Technology & Software
- Hardware
people:
- Jhet Borja
- Yuri Bubliy
locations:
- Arrow Lake
- Raptor Lake
organisations:
- ARL
- BFC
- Bubliy
- CPPC
- Google
- HYDRA AMD
- IPC
- Intel
- LP
- N2P
- N2X
- NPU
- Nova Lake-S
- Ryzen AI
---

![AMD Ryzen Processor](https://cdn.mos.cms.futurecdn.net/GCJikpRHmWUxXP4cbcfUpZ-1920-80.jpg)

HYDRA AMD overclocking tool developer Yuri Bubliy has shared details on AMD Zen 6 overclocking features on his Patreon. The leak claims AMD's next consumer CPUs will ship with features to expand overclocking to control chiplets independently. Bubliy’s investigation into the Zen 6 firmware also reveals per-core boost and power controls, including per-core clock floors.

![A hand holding the Ryzen 7 9850X3D.](https://cdn.mos.cms.futurecdn.net/Xh2MupWrRjJPiLLuopmKRB-1200-80.jpg)

Ryzen 9000 Zen 5 CPUs introduced Curve Shaper with 15 adjustment values; however, the 5x3 grid affects the whole CPU. Bubliy reports that the Zen 6 overclocking controls will expand this fivefold: CCD0 and CCD1 chiplet shape controls, and Classic, Dense, and LP to control shapes for different core types. Bubliy states that the core type grids are for the mixed core type CPUs, such as rumored Zen 6 chips with low-power (LP) cores, similar to Intel’s P and E cores.

Another notable discovery is the power controls. Although you can manually tune cores now, power controls only apply universally to the processor. Package power tracking (PPT) and core power limits can be set separately, meaning you can potentially stay below the PPT limit while extracting the most performance from the strongest cores in tasks that require few cores.

Clock floors are another per-core control feature that reduces the impact of thermal or power constraints. AMD actually has officially published documentation on this Collaborative Processor Performance Control (CPPC) Performance Priority feature, detailing that other cores will sacrifice their clock speeds and stay below their set clock floor, while keeping priority cores above a higher clock floor. Bubliy explains a scenario where a user is gaming while a video encodes in the background: “The cores that run the game’s critical threads get a high floor, and the encoder cores a low one — when the power budget runs out, the encoder slows down first.” Alongside the core controls, the leak also suggests NPU controls for Ryzen AI chips are available, with five power modes from *Low*to* Turbo*.

AMD’s documentation confirms that the “CPPC extension [is] available on some Zen6 products,” but that’s about the extent of what can be verified. Bubliy’s findings have been largely reliable when it comes to firmware, as he analyzes the code directly; however, his leaks shouldn't be taken as fact before AMD’s official announcements.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Jhet Borja](https://cdn.mos.cms.futurecdn.net/niBNJTDN6c99Ri7HD5zNZ8-140-80.png)

Jhet Borja is a serial hobbyist who was taking apart toys from childhood and sketching inventions. He now loves doing DIY projects ranging from designing custom 3D-printed parts, building PCs and keyboards, all the way to woodworking. If he's not getting his hands dirty, he's probably brainstorming his next project.

* endocine said:RIP IntelIf we want to be very uncharitable to Intel (this post), that 4970K BFC leak showed 5.5 GHz max, and there's an emerging consensus that Zen 6 desktop will use N2X and will clock over 6 GHz (inb4 7.0 GHz).  
  So at a minimum AMD could have an ~11% clock speed advantage (6.1/5.5). If they get it to 6.5 GHz, that's 18% which would be an insurmountable wall. Reply
* For all practical purposes AMD/Intel eek out 99% of what a specific CPU can deliver now days unless you get lucky and get a superior CPU that has been underclocked to supply consumer demand. The days of real OC'ing gains are long gone but for those who like to tinker there can still be fun in determining what tweaks help performance a smidge.Reply
* TechieTwo said:For all practical purposes AMD/Intel eek out 99% of what a specific CPU can deliver now days unless you get lucky and get a superior CPU that has been underclocked to supply consumer demand. The days of real OC'ing gains are long gone but for those who like to tinker there can still be fun in determining what tweaks help performance a smidge.I would say its more towards 95-90% is what AMD and Intel currently ekes out of their CPUs. We shall see in Q1 next year if that changes. Reply
* It would be nice if this was a confirmation of LP cores coming to desktop, but I don't think we can assume that since the features cover "Classic, Dense, and LP" cores. All 3 core types are only going to be found together in mobile APUs (which could eventually be used in a desktop APU though).Reply
* usertests said:If we want to be very uncharitable to Intel (this post), that 4970K BFC leak showed 5.5 GHz max, and there's an emerging consensus that Zen 6 desktop will use N2X and will clock over 6 GHz (inb4 7.0 GHz).  
  So at a minimum AMD could have an ~11% clock speed advantage (6.1/5.5). If they get it to 6.5 GHz, that's 18% which would be an insurmountable wall.AMD could have a decent clock advantage over Intel? It's been a little while since that last happened I think. Reply
* alan.campbell99 said:AMD could have a decent clock advantage over Intel? It's been a little while since that last happened I think.AMD debuted the first 5 GHz CPU in 2013 while suffering from low IPC and fake cores, during their Bulldozer era of failure.  
  Here, the situation is due to process nodes and perhaps design. The reporting I'm seeing indicates that Intel intended to use Intel 18A-P for Nova Lake-S (8+16), but switched to N2P.  
  If Intel is definitely using N2P, that's where N2X comes in. That node MAY allow 10% higher clocks. A delay from using N2X instead of N2P doesn't really hurt AMD since DDR5 prices are high and may be coming down gradually.  
  [https://www.extremetech.com/computing/intel-nova-lake-gives-top-chip-28-cores-55ghz-boost-clock-and-bllc-for](https://www.extremetech.com/computing/intel-nova-lake-gives-top-chip-28-cores-55ghz-boost-clock-and-bllc-for)  
  Why is it that we're looking at 5.5 GHz, a regression from Raptor Lake and Arrow Lake? If it's final, maybe because of how they are using bLLC to make a huge die. But maybe this result is wrong and being read into too much. Reply
* usertests said:Why is it that we're looking at 5.5 GHzAs long as it's all-core and not 1/2-core then it is not a regression from ARL as the 285K and 270K Plus are both 5.4GHz all-core.  
  Other ARL all-core:  
  265K 5.2GHz  
  250K 5.1GHz  
  245K 5GHz  
  I'd be concerned if the leaked NVL clocks are low core count boost clocks rather than all-core.  
  usertests said:If it's final, maybe because of how they are using bLLC to make a huge die.The non-bLLC has a 5.4GHz P-core clock which would be a really weird way of artificially binning if bLLC had anything to do with the limited clock speed. I think these are likely just the clocks they reach and bLLC being more limited SKU wise means that they could just be turning everything that can't reach 5.5GHz into one of the other two SKUs. Reply
