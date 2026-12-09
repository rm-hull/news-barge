---
title: China's MiniMax open-sources its SSD-backed AI engine — but there's a catch
source_url: https://www.techradar.com/pro/ssd-backed-kv-matched-all-hbm-chinas-minimax-open-sources-the-flash-engine-behind-its-2-74-trillion-parameter-m4-but-the-speed-match-comes-with-an-hbm-caveat-in-tow
source_site: TechRadar UK
source_slug: techradar-uk
description: MiniMax open-sourced the SSD engine behind its 2.74T-parameter M4, and
  the viral HBM-level speed claim checks out — but there's a catch
image: https://cdn.mos.cms.futurecdn.net/qEYc2gRYcGJqvrizgBWCnZ-1920-80.png
published: '2026-12-09T00:00:00Z'
scraped_at: '2026-12-09T20:43:56Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Ryan Lee
- Sietse Schelpe
locations: []
organisations:
- CMX
- Corbenic AI
- Dynamo
- ECHO
- GPU
- HBM
- HiCache
- HiSparse
- Huawei
- KV
- LMCache
- Liquid
- M4 GitHub
- MFlashKV
- MIT
- MSA2
- MiniMax
- NPU
- Nvidia
- Phison
- README
- RoCEv2
- SGLang
- SSD
- Samsung Semiconductor
- Tech Times
- TechRadar Pro
- TensorMesh
- Unified Cache Manager
- University of Chicago
- WEKA
---

![HBM Memory](https://cdn.mos.cms.futurecdn.net/qEYc2gRYcGJqvrizgBWCnZ-1920-80.png)

* **MiniMax open-sourced MFlashKV, a GPU-driven NVMe engine for KV caches, under an MIT license on December 6, 2026**
* **Its viral 14.2ms "matched all-HBM" result was measured at 768 sessions, where the KV cache still fit in HBM**
* **The repo holds only the transport layer, and any SSD endurance data is still missing**

Trading platform Liquid told its X followers on December 7 that Chinese AI firm MiniMax had released an open-source engine to store KV (key-value) caches directly on NVMe SSDs "while delivering HBM-level inference speeds."

Liquid, a multi-asset trading platform that launched in August 2025, did not link to MiniMax's code or paper, though its audience had reason to care: MiniMax's Hong Kong-listed shares surged as much as 42% before closing 17% higher the day after its M4 model launched on December 3.

MiniMax's MFlashKV is, in a nutshell, an I/O engine that lets GPU or NPU kernels read and write 4KiB blocks on NVMe SSDs without the host CPU handling each request.

## Why does it matter and what limitations are in play?

The MFlashKV engine needs a Hopper-generation Nvidia GPU or newer with a RoCEv2 network card and GPUDirect RDMA, or Huawei's Ascend 950 driving dedicated UDMA queues.

A kernel module on the storage host takes exclusive control of the chosen NVMe controller, cutting Linux off from that drive's filesystems, and the README warns that writes land on raw blocks and can leave a filesystem unmountable. This is data center plumbing, not something to point at a gaming PC's boot drive.

What the repository leaves out matters just as much, if not more. It contains the transport layer only in a barebones configuration, with no cache planner, no lookahead indexer, and no serving integration, all of which matter here as they complete the cycle that allows SSD-backed caching to be a viable alternative to HBM.

Also missing are the trained M4 weights the paper's results depend on; they are not downloadable, and the M4 GitHub page still says only that MiniMax will release them soon.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

MiniMax's Ryan Lee claimed that in a 768-session M4 replay, "SSD-backed KV matched all-HBM at 14.2 ms median per output token." The paper supports that, but it also explains what 768 sessions represent: the load at which the KV cache still fits in HBM.

In MiniMax's own paper, MFlashKV "reaches HBM-level throughput while the KV still fits in HBM," posting 38,500 tokens per second against 38,800 for an all-HBM setup. The viral number, in other words, shows that offloading costs little when nothing needs to be offloaded. It only pulls blocks as they are needed into memory.

The more consequential result comes after that. At 1,152 sessions, each decode rank's histories outgrew its HBM pool, and the all-HBM baseline collapsed to 2,100 tokens per second because evicted histories had to be recomputed. SGLang's DRAM-backed HiCache held 38,600 tokens per second.

MFlashKV reached 47,600 at a median of 17.1ms per output token, about 20% slower than at 768 sessions, and kept climbing to 53,800 tokens per second at 1,920 sessions. Against Janus, the speculative SSD prefetching system the paper treats as state of the art, MiniMax claims 1.5 to 1.8 times the throughput at roughly half the time per output token.

Every one of those figures comes from MiniMax's own testbed: 32 NVMe SSDs spread across four nodes, replaying 429 recorded DeepSWE coding-agent sessions (51,225 requests) in a closed loop, with speculative decoding acceptance simulated at a fixed 0.8 probability. The paper does not name the GPU used in the tests.

MiniMax, for its part, says MFlashKV already runs in production on a large-scale cluster, but no independent replication of the serving results has surfaced, and Tech Times has also noted at M4's launch that no outside speed test existed, making a comparison hard to do here.

## Is DRAM, rather than HBM, the real yardstick?

MFlashKV can hide SSD latency — about 65 microseconds for a remote 4KiB read on MiniMax's network — because the model tells it what to fetch early. Each M4 attention layer's indexer is trained to choose its KV blocks from the hidden state two layers earlier, which opens a window to pull misses from flash while the intervening layers compute.

That window is not free. The paper reports that simply moving selection two layers earlier without retraining cut RULER-32K multi-key retrieval accuracy on M4 from 81.8% to 70.2%, and continued training was needed to win it back. Bolting MFlashKV onto an existing model would require retraining that model's block selection, making this a co-design rather than a drop-in cache approach.

The memory layout is co-designed too. M4 stores KV in FP8 blocks of 16 tokens that map exactly onto one 4KiB SSD page, so each miss costs a single page read. Nvidia has been pushing drive makers toward efficient 512-byte reads, because most controllers do as much work for a tiny request as for a full 4KB one. MiniMax went the other way, reshaping the model's memory to fit the page the drive already prefers.

Coverage has fixated on HBM, but the paper's sharper economic target is host DRAM. Systems such as HiSparse and ECHO keep complete KV histories in server memory, and MiniMax argues that no longer scales, putting DRAM at roughly 22 times the cost of SSD capacity and noting that paused agent sessions can accumulate tens of terabytes of state on nodes with at most 4TB of DRAM in play. MFlashKV drops DRAM as a KV tier altogether, which reads differently amid a memory shortage that has sent DRAM prices soaring.

Lee's cost card put HBM at $220 per GB, DRAM at $10 to $34, and SSD at $1.25, without saying how those estimates were derived. The 176-fold HBM-to-SSD gap traveled fast, with one headline claiming MiniMax had cut the cost of AI memory 176 times. It has not: HBM still holds the weights, the compressed index, and hot KV blocks, so a per-GB price ratio is not a system saving.

For MiniMax, HBM remains the binding problem. Its M4 launch post says, "HBM capacity limits have been a primary constraint on fully utilizing compute" and cites tight domestic HBM supply.

Replies under Liquid's post went straight to SSD prices and SSD lifespan, and MiniMax's announcement card arguably invited both by picturing an M.2 drive, the gumstick format found in most modern PCs.

The paper is silent on the latter, and with good reason once you examine why. It describes decode KV blocks being written back to the SSD pool, but never mentions endurance, write volume, or drive wear. Others have measured it. A July StorageReview test of KV offload to flash, run on MiniMax's earlier M2.7 model, concluded that "Endurance, not capacity or speed, is the defining constraint of the flash tier," with its RAID 10 array writing about 3.2 drive writes per day against a 3 DWPD rating.

An October paper from researchers at the University of Chicago, KV caching startup TensorMesh, and SSD maker Samsung Semiconductor warned that under agentic workloads, even a 30TB enterprise SSD "can exhaust its rated TBW in less than one year." Both used different models and caching designs, and MSA2's fourfold smaller per-token cache should lighten MiniMax's write load, but MiniMax has published no figure to check.

Home users can relax for now, since MFlashKV needs data center hardware and a dedicated drive, and enterprise SSDs are built for sustained rewriting in ways consumer drives are not. Prices are harder to call. NAND spot prices have fallen about 20% since late October, helped by Chinese cloud providers cutting their 2027 enterprise SSD orders. If MFlashKV-style designs catch on among those same providers, that could reverse, though for now that is speculation.

## A crowded field, and no outside numbers yet

Pushing KV cache onto flash is not new. LMCache, Nvidia's Dynamo and BlueField-4-based CMX, WEKA, Phison, and Huawei's Unified Cache Manager already persist it to storage, and Corbenic AI founder Sietse Schelpe summed up their shared logic to TechRadar Pro: "It is SSD or computing it all again on the GPU." MiniMax's all-HBM collapse at 1,152 sessions is that trade-off in a single number.

GPU-driven access to local NVMe drives isn't new either. What MiniMax adds is GPU-initiated reads from remote SSDs with no per-request CPU work at either end, plus a model trained to make those reads predictable. The first part is now open source; the second is not yet downloadable.

MFlashKV is serious engineering aimed at a shortage that is partly geopolitical, and publishing the code and paper invites the scrutiny its numbers need. But the HBM-level line that went viral describes the least interesting point on MiniMax's own chart. The claims worth testing are whether SSDs keep scaling once HBM runs out, and, perhaps more importantly, how quickly they wear out doing it.
