---
title: Intel Core Ultra 9 4950K shows off its large NPU in Geekbench AI leak — 28-core
  Nova Lake CPU surfaces in benchmark rankings ahead of release
source_url: https://www.tomshardware.com/uk/pc-components/cpus/intel-core-ultra-9-4950k-shows-off-its-large-npu-in-geekbench-ai-leak-28-core-nova-lake-cpu-surfaces-in-benchmark-rankings-ahead-of-release
source_site: Tom's Hardware
source_slug: toms-hardware
description: Intel's upcoming Core Ultra 9 4950K from the Nova Lake family has popped
  up on Geekbench, showing an NPU that's multiple times faster than Arrow Lake.
image: https://cdn.mos.cms.futurecdn.net/sQkjcrWci3QikXR5qNxa4d-1920-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:14:39Z'
categories:
- Technology & Software
- Hardware
people: []
locations:
- Nova Lake
organisations:
- AMX
- Geekbench AI
- Get Tom's Hardware
- Google
- Intel
- NPU
- Tom’s Hardware
---

![13th Gen Raptor Lake CPU](https://cdn.mos.cms.futurecdn.net/sQkjcrWci3QikXR5qNxa4d-1920-80.jpg)

Intel's 28-core Core Ultra 9 4950K has surfaced in the Geekbench browser for the first time. The chip, which is expected to top out the main Nova Lake lineup when it launches next year, was tested on an MSI Pro Z990-S motherboard with 16GB of memory. Unfortunately, we don't have a great view into overall performance, as the benchmark result focused on the NPU via Geekbench AI. However, the result shows a multiplicative increase in low-precision AI performance compared to Intel's previous desktop chips.

There are three scores from Geekbench AI: single-precision, half-precision, and quantized scores, or FP32, FP16, and FP8 performance. FP16 and FP8 are where local inference lives, by and large, with larger models pushing down to even lower precisions in some cases. Compared to the top-performing NPU result for the Core Ultra 9 285K, the Core Ultra 9 4950K is 21.6% ahead in FP32 workloads. However, for both FP16 and FP8, the 4950K came out with a score around four times higher than the 285K.

As usual, you should treat these numbers with skepticism. We're not only dealing with pre-release benchmarks with no view into the full configuration or what, specifically, was being tested; we also don't have like-for-like comparisons. Even comparing to the highest Core Ultra 9 285K result isn't entirely fair. It just provides useful context.

|  |  |  |
| --- | --- | --- |
| Row 0 - Cell 0 | Core Ultra 9 4950K (NPU) | Core Ultra 9 285K (NPU) |
| Single percision | 12,006\*| 9,870\*\* |
| Half percision | 38,300\*| 10,542\*\* |
| Quantized | 67,918\*| 16,451\*\* |

\**Pre-release Geekbench AI results, \*\***highest 285K result in browser*

Although the numbers themselves are iffy, the overall shift in performance is believable. Nova Lake CPUs are rumored to come with an NPU that tops out at 77 TOPS of, presumably, INT8 compute. Meanwhile, the Core Ultra 9 285K has an NPU with just 13 TOPS. The much larger NPU that's rumored for Nova Lake would naturally come out with much higher scores.

Another factor at play here, however, is Intel's AI extensions for the x86 ISA. Intel hasn't said if Nova Lake will include the new AMX extensions that are arriving with next-gen Xeon CPUs, which accelerate the exact types of workloads Geekbench AI is concerned with. Those extensions combined with a larger NPU might explain this multiplicative increase in performance.

Intel has confirmed Nova Lake as Core Ultra Series 4, saying the chips are "arriving soon." The company previously confirmed that the chips will use the latest Intel 18A-P node, and that it'll share more at CES. In addition, motherboard and cooler brands have been given the green light for Team Blue, with various Z990 motherboards and LGA 1954 coolers popping up.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Jake Roach](https://cdn.mos.cms.futurecdn.net/h6PRM8bTimCTnNfoAYfjAi-140-80.jpg)

Jake Roach is the Senior CPU Analyst at Tom’s Hardware, writing reviews, news, and features about the latest consumer and workstation processors.
