---
title: Huawei is now renting out its most advanced GPU clusters across the world —
  and Nvidia CEO Jensen Huang has compared its Ascend 950 accelerator to the H200
source_url: https://www.techradar.com/pro/huawei-is-now-renting-out-its-most-advanced-gpu-clusters-across-the-world-and-nvidia-ceo-jensen-huang-has-compared-its-ascend-950-accelerator-to-the-h200
source_site: TechRadar UK
source_slug: techradar-uk
description: Huawei Cloud is now renting Ascend 950 clusters outside China
image: https://cdn.mos.cms.futurecdn.net/KvTmNZLDx8DrG4eYeJohda-970-80.jpg
published: '2026-12-09T00:00:00Z'
scraped_at: '2026-12-09T03:42:49Z'
categories:
- Technology & Software
- Personal Finance & Investing
- Business & Entrepreneurship
people:
- Jensen Huang
- Kress
- Xu Zhijun
- Zhou Yuefeng
locations:
- Beijing
- China
- US
- Washington
organisations:
- 96GB
- Akin Gump
- Bloomberg
- CN
- Epoch AI
- H200
- Hopper
- Huawei Ascend
- Huawei Cloud
- HuaweiCentral
- Lingqu Ascend
- MWC
- Nvidia
- Register
- Shanghai Securities News
- Sohu
- SuperPoD
- TechRadar Pro
- US Commerce Department
---

![Huawei Ascend 910](https://cdn.mos.cms.futurecdn.net/KvTmNZLDx8DrG4eYeJohda-970-80.jpg)

* **Huawei Cloud's Lingqu Ascend 950 cluster service went commercial outside China on November 30, on a schedule announced in September 2026**
* **Rentable supernodes top out at 1,024 Ascend 950DT NPUs rather than the 8,192 often cited, with no regions or prices published**
* **Chairman Xu Zhijun said overseas supply will be very small, with Chinese customers first until supply catches up around 2029**

Huawei Cloud has started offering its Lingqu Ascend 950 AI clusters to customers outside China, letting overseas buyers rent the company's newest accelerators instead of buying and running the racks themselves.

The Register reported the move on December 2 2026, citing comments from Huawei rotating chairman Xu Zhijun in the state-owned Shanghai Securities News.

Huawei Cloud said in September the service would open to overseas customers on November 30, and it has, but the fine print says local Chinese customers will remain the top priority until supplies ease.

## What is actually for rent and in what quantities?

Huawei Cloud chief executive Zhou Yuefeng set the schedule at Huawei Connect 2026 (CN) on September 18: commercial service in China from September 30, and overseas from November 30 2026.

A partner notice (CN) published on launch day describes the service as commercially available worldwide, with supernode networking at the thousand-card scale, and pitches it as a way to reduce reliance on a single overseas source of compute while skipping naming regions or prices for now.

The clearest picture of what customers can rent comes from Huawei Cloud's own specification page, last updated November 18. It lists exactly two supernode sizes: 64 NPUs spread across eight nodes, and 1,024 NPUs across 128 nodes.

Both use the Ascend 950DT, which Huawei had said in June 2026 would arrive on Huawei Cloud later this year, rated at 486 TFLOPS of FP16 compute with 96GB of memory and 4TB/s of bandwidth per chip.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

That is a long way from the 8,192-accelerator superpods cited in most coverage, which come from the Atlas 950 SuperPoD roadmap Huawei unveiled at Huawei Connect 2025, alongside plans for superclusters of up to a million NPUs, and showed to a global audience at MWC 2026.

Huawei's current Atlas 950 SuperPoD product page lists 64-NPU and 1,024-NPU configurations, matching what the cloud offers. Memory has shrunk too: Huawei's 2025 keynote promised 144GB of in-house HBM for the 950DT, so the 96GB now listed is a third less.

Huawei also claims the clusters can sustain training runs for 40 days without interruption, recover from faults within 10 minutes, and deliver 20% more token throughput than the previous generation, though none of these claims have been independently verified yet.

Huawei's rotating chairman Xu was candid about how little of this capacity is going abroad. In the Shanghai Securities News piece, which Sohu has syndicated, he said Ascend supply is still far from meeting demand in China, so Huawei has no plan for a full-scale overseas expansion.

A few countries badly need the hardware, and Huawei has tested and supplied them, but only in what *The Register* calls "very small quantities." Chinese customers come first, with overseas capacity reserved for a handful of buyers who cannot get chips elsewhere or insist on a second option.

Xu expects global supply and demand to balance around 2029, with China possibly later. He also repeated his claim that, on the data Huawei can gather, Ascend's share of China's market has overtaken Nvidia's, while conceding Nvidia's share there is hard to measure. That bar is lower than it sounds: Huang said in 2025 that Nvidia's China share had dropped to zero.

The H200 comparison traces back to a Bloomberg interview in May 2025, in which Nvidia's CEO Jensen Huang had said Huawei's technology, "based on our best understanding at the moment, is probably comparable to an H200."

On paper, the comparison holds up better for memory than for compute. Using Nvidia's published H200 specifications (which quote tensor throughput with sparsity, so dense figures are half), the 950DT on Huawei Cloud offers just under half the H200's FP16 throughput and about half its FP8, around 83% of its memory bandwidth, and roughly two-thirds of its memory capacity.

That pattern matters because the H200 is essentially an H100 with more memory bandwidth, so a chip that gets close on bandwidth can look competitive on memory-bound inference while trailing badly on raw compute.

Research group Epoch AI puts the Ascend 950 at roughly half an H100's performance. A circulating Huawei document, reported by HuaweiCentral, claims the 950DT reached 86% of the H200's inference performance, but it has not been verified. TechRadar's own spec-sheet comparison frames the split similarly, with Huawei leaning on low-precision formats and Nvidia on ecosystem maturity.

Xu himself has been more measured than the headlines, telling reporters Ascend belongs on every customer's shortlist even though it still trails its competitors.

## Nvidia can't get in, Huawei is barely getting out

The launch lands at an awkward moment for Nvidia in China. After Washington approved H200 sales, Beijing initially told customs officers to block the chips, and although some shipments followed, Kress, then interim CEO, told analysts on November 17: "We are no longer shipping licensed Hopper data center products to China." Those products had brought in $2.4 billion in the quarter to October 25 2026.

Overseas customers face a complication of their own. In May 2025, the US Commerce Department warned that using Huawei Ascend chips anywhere in the world risks violating US export controls. The guidance names the 910B, 910C and 910D, but law firm Akin Gump notes the list is non-exhaustive. How that applies to renting capacity on Huawei's cluster, rather than buying the chips, is unclear, and Huawei has not named the countries it is serving.

That leaves the overseas launch looking less like an offensive and more like a shop window: a 1,024-chip ceiling, no published regions, no prices and no independent benchmarks.

Huawei's real pitch remains scale, wiring together far more chips than Nvidia needs to reach comparable cluster-level performance. Whether foreign customers take Huawei up on it will depend less on how the Ascend 950 compares with a 2024 Nvidia chip and more on how many Huawei can actually spare.
