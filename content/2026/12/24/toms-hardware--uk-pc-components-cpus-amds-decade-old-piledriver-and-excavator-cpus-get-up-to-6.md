---
title: AMD’s decade+ old Piledriver and Excavator CPUs get up to 6.5X performance
  boosts after AI uncovers code compiler optimizations — pending AI-assisted GCC patches
  fix four missed optimizations
source_url: https://www.tomshardware.com/uk/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations
source_site: Tom's Hardware
source_slug: toms-hardware
description: Developer shares AI-assisted patches for the GCC compiler that can provide
  an impressive processing performance boost for AMD’s decade+ old Bulldozer family
  CPUs.
image: https://cdn.mos.cms.futurecdn.net/F4CVwAAfSEVdnNoEJ9uqZK-1920-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-24T18:42:05Z'
categories:
- Technology & Software
- Hardware
people:
- Laurent Wandrebeck
- Mark Tyson
locations: []
organisations:
- AI
- AMD
- Bulldozer
- GCC
- Google
- Intel
- Phoronix
- Red Team
- Tom's Hardware
- Wandrebeck
- eBay
---

![An AMD FX-8350 for sale on eBay](https://cdn.mos.cms.futurecdn.net/F4CVwAAfSEVdnNoEJ9uqZK-1920-80.jpg)

An open source developer has revealed patches for the GCC compiler that can provide a very healthy processing performance boost for those still using AMD’s decade+ old Bulldozer family CPUs. Laurent Wandrebeck posted his findings on the GCC mailing list, and his tests showed Bulldozer family CPUs with up to 6.5X performance uplifts compared to unpatched compiler results. An AI assistant helped unearth these optimizations.

Wandrebeck’s series of pending GCC patches fixes “four missed or harmful optimizations when tuning for AMD family 15h.” The four patches, CPU family version tuning, changes, and results are tabulated below in full from the source material:

|  |  |  |  |
| --- | --- | --- | --- |
| Wandrebeck’s series of pending GCC patches, applied changes, and results |  |  |  |
| Patch | Tuning | Change | Result |
| 1/4 | bdver4 | No gather vectorization | 1.47× (-O2), 1.93×-2.00× (-O3), 38-case suite |
| 2/4 | bdver | Vector FP reassociation width 2 | TSVC reductions up to 2.2×, Durbin 20-33% |
| 3/4 | bdver2 | Split aligned 256-bit stores | Store loops 3.1×-5.4×, YMM spills 2.7×-3.2× |
| 4/4 | bdver2 | Masked-store loops rejected by the vector cost model | TSVC vif 6.5×, geometric mean −10% (-fno-trapping-math) |

For reference, Bulldozer (2011) is bdver1, Piledriver (2012) is bdver2, Steamroller (2014) is bdver3, and Excavator (2015) is bdver4. Thus, Wandrebeck’s GCC patches mostly provide their performance boosts for Piledriver and Excavator chips. The open-source dev was looking specifically for optimizations for these old AMD chips as they still provide the processing power in his home lab.

We don’t know what AI assistant Wandrebeck used for these optimizations. However, it is another example of how well these assistants can sift through oodles of code and pick out abnormalities, iron out wrinkles, and even provide remarkable optimizations – as in this case. So, if you still cling to an AMD Bulldozer family PC, especially a Piledriver or Excavator system, it may get fresh legs in modern apps in the coming months.

AMD’s Bulldozer family CPUs debuted in the early 2010s and existed in the difficult period for Red Team processors between the Phenom II and Ryzen eras. Actually, some would say they were at the heart of AMD’s difficulties. The processor family debuted a controversial module-based architecture and strong multithreaded performance, but unfortunately single-threaded performance was disappointing compared to rival Intel chips of the era. Also, AMD’s solution was quite power hungry.

Phoronix might do its own range of before/after tests with these GCC patches. Such an exercise should provide a bigger picture beyond these targeted microbenchmarks, to see how far-ranging the GCC optimizations are in practice. If you are interested, you should keep an eye out to see if the fixes get applied to GCC 17.1 in Spring 2027.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
