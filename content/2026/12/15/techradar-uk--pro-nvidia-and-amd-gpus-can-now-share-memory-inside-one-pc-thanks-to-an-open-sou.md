---
title: Nvidia and AMD GPUs can now share memory inside one PC thanks to an open source
  hack, but the real gains are narrower than they look
source_url: https://www.techradar.com/pro/nvidia-and-amd-gpus-can-now-share-memory-inside-one-pc-thanks-to-an-open-source-hack-but-the-real-gains-are-narrower-than-they-look
source_site: TechRadar UK
source_slug: techradar-uk
description: A tiny kernel module lets a Radeon write straight into a GeForce's VRAM
image: https://cdn.mos.cms.futurecdn.net/Sy6GkXbkuncWPoCdtGJQaW-1200-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:55:26Z'
categories:
- Technology & Software
people:
- Claude
- Gloo
- Kamil Skowron
locations:
- Vulkan
organisations:
- AMD GPU
- Adata
- Anthropic
- CPU
- CUDA
- GeForce
- HetCCL
- Linux
- LoRA
- MIT
- Moreh
- Multi-GPU
- NVIDIA
- Nvidia
- PCIe
- PyTorch
- RCCL
- RDMA
- ROCm
- Radeon
- SLI
- Samsung
- Seoul National University
- Stardock
- TechRadar Pro
- VRAMShare
- XT
- ZLUDA
- vLLM
---

![Nvidia AMD](https://cdn.mos.cms.futurecdn.net/Sy6GkXbkuncWPoCdtGJQaW-1200-80.jpg)

* **Developer Kamil Skowron's open source VRAMShare lets an Nvidia GPU and an AMD GPU copy data straight into each other's VRAM on Linux**
* **On his RTX 3080 and RX 6800 XT rig, PyTorch DDP training ran 20% faster than with data routed through system RAM**
* **Stock llama.cpp could already split one model across both vendors, so VRAMShare mainly speeds up the exchange between the cards**

For as long as people have run AI models on consumer graphics cards, Nvidia and AMD hardware have lived in separate software worlds.

A GeForce card talks through CUDA and Nvidia's NCCL communication library, a Radeon through ROCm and AMD's RCCL, and when the two share a Linux machine, anything one card sends the other has to take a mandatory detour through system RAM.

Developer Kamil Skowron, whose X bio advertises running LLMs on mining rigs, says he has found a way around that: In a December 10 2026 post on X, he showed an RTX 3080 and a Radeon RX 6800 XT training and running models together, with each card writing directly into the other's video memory.

## Two rival software stacks in one case

The code lives in VRAMShare, an MIT-licensed project that began as a way to pool mismatched Nvidia cards, such as a Tesla V100 alongside an RTX 3090, and more recently added support for Radeon cards.

The figures are promising: PyTorch DDP training is 20% faster, and FSDP2 training is 14% faster than when data is routed through system RAM, and prompt processing in llama. cpp's tensor-parallel mode is 21% faster, and vLLM runs a single model across both vendors.cpp's tensor-parallel mode is 21% faster. It is also far more specific and more fragile than the promise of Nvidia and AMD "working as one" would imply.

The reason is rather simple: added design and coding complexity at a time when chip designers could simply charge more for a larger monolithic chip. As a result, Multi-GPU setups have been out of fashion on the consumer side for years, with Nvidia and AMD walking away from SLI and CrossFire for gaming. Mixing the two brands was rarer still, attempted mainly through experiments such as Stardock's 2016 promise of software to pair GeForce and Radeon cards under DirectX 12.

Skowron's pitch is that a GeForce and a Radeon in one machine leave you with "two separate computers in one box" that cannot share a model or a training job. That might be something of an overstatement; Stock llama.cpp can already split a model across an Nvidia card and an AMD card, driving one through CUDA and the other through Vulkan, with no VRAMShare involved.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

On his rig, a 27-billion-parameter model too large for the RTX 3080 ran at 31 tokens per second across both cards, compared with 9 when the overflow ran on the CPU. The project's Nvidia and AMD guide credits that gain to stock llama.cpp, and concedes that "a model that fits your NVIDIA card runs fastest on that card alone." PyTorch's own Gloo backend can likewise join the two cards through system RAM, and in one of Skowron's training tests, on an older Radeon RX 470, it came within 2% of his library.

What was missing was a direct, card-to-card path, plus support for the standard NCCL backend that most training scripts and vLLM expect, and what VRAMShare adds here. To start, Linux already has a standard mechanism, called dma-buf, that lets devices share memory. AMD's amdgpu driver will hand real VRAM to an importing device only if that device declares it can accept memory from another card.

Nvidia's closed driver makes no such declaration, and according to the project's documentation, it cannot, because the relevant kernel interface is reserved for GPL-licensed drivers. So amdgpu quietly moves the shared buffer to system RAM instead.

VRAMShare attacks this from both ends. On the AMD side, a small GPL kernel module hooks amdgpu at runtime and sets that flag for Nvidia importers; stripped of comments and blank lines, the current source file runs to a little over 100 lines, consistent with Skowron's own description.

On the Nvidia side, it swaps in a rebuilt nvidia-drm module carrying one extra opt-in option. That module is part of the code Nvidia began publishing under a dual GPL and MIT license in 2022, which is what lets VRAMShare leave the core driver and libcuda untouched. CUDA itself still sees no peer access between the cards; One could argue that this is shared memory, not true CUDA peer-to-peer.

On top sits an NCCL-shaped library. A CUDA build of PyTorch on the GeForce and a ROCm build on the Radeon both load it in place of their vendor's library, so their calls meet in the middle. Skowron credits the idea to HetCCL, a research library from Seoul National University, Moreh and Samsung that joins Nvidia and AMD machines over RDMA networking. Interestingly, HetCCL's authors scope their work to machines holding one vendor's GPUs each, noting that "intra-node mixed-vendor GPUs are not typically observed in existing HPC/AI systems."

## A promising approach, but limited testing holds it back

Every figure comes from Skowron's own results log, which is unusually thorough and records failures alongside successes. It also comes from a single machine: an MSI B550 board with a Ryzen 9 3900X, just 8GB of system RAM, and both GPUs hanging off a passive splitter at PCIe 3.0 x4 each. That caps both the direct path and the system RAM baseline at roughly 3.3 to 3.6 GB/s, and nobody has yet measured how the gap behaves on a machine with wider links.

The llama.cpp result needs more context. VRAMShare speeds up llama.cpp's tensor-parallel mode, reading prompts 14% to 22% faster and generating 2% to 4% faster than stock tensor parallel. But llama.cpp's ordinary layer split, which needs no VRAMShare at all, still read prompts fastest on the same rig, at 688 tokens per second against 588 for VRAMShare's tensor parallel on the 27B model, while generation barely moved across all three setups, from 31.3 to 32.5 tokens per second. For vLLM, the memory sharing itself shifted prompt speed by up to 10% and generation by up to 2%.

Skowron says he could find nobody else doing this inside one PC, card to card, and has invited corrections. Beyond HetCCL, the cross-vendor projects he points to, such as gpubridge, connect each vendor's native library through a CPU bridge, and his documentation lists them as tested across separate machines.

The direct "card-to-card" qualifier carries real weight, though, since mixed-vendor training through system RAM in one box was already possible with Gloo. Interestingly, the commit history also credits Anthropic's Claude models as co-authors, and the repository ships instructions for AI coding agents to carry out the installation on a user's behalf.

The appeal is easy to see while graphics card prices remain painful and Adata's chairman predicts the DRAM shortage could last another decade. An older Radeon sitting in a drawer represents 4GB to 16GB of VRAM that would otherwise go to waste, and that is where VRAMShare is most persuasive.

On Skowron's rig, an RX 470 held a model's embedding table so an RTX 3080 could fine-tune a model it could not fit by itself, and an RTX 3060 paired with the RX 6800 XT trained a LoRA 1.76 times faster than the RTX 3060 alone.

He also wants to try cheap cards purely as fast storage, saying in an earlier post that he will test GPUs parked behind a PCIe switch in January. His own compatibility table currently lists cards behind a mining board's PCIe switches as not working, so that experiment will be one to watch.

None of this threatens Nvidia's grip on AI software, and it takes a different route from ZLUDA, which tries to run CUDA code on other vendors' hardware. VRAMShare leaves each company's stack intact and bridges the two, and nobody has independently reproduced its results yet. Still, it shows the wall between Nvidia's and AMD's software is thinner than it looks, at least on Linux, and for anyone with mismatched cards and a free weekend, that is an interesting proposition, or a challenge depending on how one sees it.
