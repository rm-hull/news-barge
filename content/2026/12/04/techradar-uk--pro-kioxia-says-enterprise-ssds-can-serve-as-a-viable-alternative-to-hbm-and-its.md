---
title: Kioxia says enterprise SSDs can serve as a viable alternative to HBM — and
  it's signed up Nvidia for an intense new demo showing off 144 SSDs that expand GPU
  memory past 1 petabyte in a GB200 NVL72 rack
source_url: https://www.techradar.com/pro/kioxia-says-enterprise-ssds-can-serve-as-a-viable-alternative-to-hbm-and-its-signed-up-nvidia-for-an-intense-new-demo-showing-off-144-ssds-that-expand-gpu-memory-past-1-petabyte-in-a-gb200-nvl72-rack
source_site: TechRadar UK
source_slug: techradar-uk
description: Kioxia and Nvidia put 1.1PB of flash behind 72 Blackwell GPUs
image: https://cdn.mos.cms.futurecdn.net/QphU2iRAAXWSDt3nL5UNhg-1920-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T09:39:07Z'
categories:
- Technology & Software
- Science
people:
- Chris Mellor
- Jason Hardy
- Kioxia
- Masafumi Takahashi
- Neville Ichhaporia
- Shunsuke Nakato
locations:
- BaM
- VLSI Korea
organisations:
- AI
- Blocks & Files
- CPU
- GB200
- GP1
- GPUDirect Storage
- HBM
- Kioxia America
- Micron
- Nvidia GPU
- Nvidia Kioxia
- SC25
- SCADA
- SK
- SSD
- SSDs
- SanDisk
- Scaled Accelerated Data Access
- Storage-Next
- TLC NAND
- TechRadar Pro
- TechSpot
---

![Nvidia GPU hardware](https://cdn.mos.cms.futurecdn.net/QphU2iRAAXWSDt3nL5UNhg-1920-80.jpg)

* **Kioxia and Nvidia fill a GB200 NVL72 rack with 144 XD8 SSDs for about 1.1PB of raw, GPU-addressable flash via Nvidia's SCADA software**
* **The flash tier holds about 82 times the rack's 13.4TB of HBM, but offers roughly 1/320th of its 576TB/s bandwidth**
* **The purpose-built GP2 drive claims over 18 million IOPS, but evaluation samples won't arrive until the end of 2027**

Kioxia and Nvidia have shown off a GB200 NVL72 rack that treats its local flash as an extension of GPU memory, putting roughly 1.1PB of raw NAND within direct reach of 72 Blackwell GPUs.

The proof of concept, announced by Kioxia fills the rack with 144 Kioxia XD8 Series 7.68TB E1.S NVMe SSDs and runs Nvidia's SCADA (Scaled Accelerated Data Access) software on top.

With eight drives in each of the rack's 18 compute nodes, every node gets nearly 60TB of flash that the GPUs can read in 512-byte chunks.

## Extending, not entirely replacing HBM for Nvidia

Kioxia says the configuration could hold a database of two trillion 512-byte vectors, and it points to large vector databases and graph neural network (GNN) datasets as the workloads it has in mind.

"The ability to work with massive datasets is more critical than ever," said Neville Ichhaporia, who heads the SSD business unit at Kioxia America, in a joint release.

TechSpot read the result as Kioxia pitching enterprise SSDs as a viable alternative to HBM, one that sidesteps both the cost and the supply limits of on-package memory. Kioxia's framing is arguably narrower and doesn't sidestep the naysayers' arguments.

Kioxia does not claim its drivers perform like HBM, and the release focuses on expanding HBM's effective capacity, stopping well short of saying flash can stand in for it.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Kioxia's own researchers have been blunter still: In a discussion the company republished in March 2026, senior fellow Masafumi Takahashi said, "Without a doubt, HBM is currently the optimal solution for maximizing GPU performance," with the piece casting SSDs as a tier that coexists with HBM.

That matches how TechRadar Pro described Kioxia's GP Series when it launched at GTC 2026: an extra layer in the memory hierarchy rather than a replacement for anything.

The specifications show why. Nvidia rates a GB200 NVL72 at 13.4TB of HBM3E with 576TB/s of bandwidth, so the flash tier offers about 82 times the capacity. Bandwidth runs the other way: Kioxia lists the XD8 at 12,500MB/s of sequential reads on its product page, which means 144 drives top out at around 1.8TB/s, roughly 1/320th of the HBM bandwidth in the same rack.

The rack also already has an intermediate tier: 17TB of LPDDR5X attached to its 36 Grace CPUs at 14TB/s. Kioxia's proposed flash slots in below that as a third layer, far larger and far slower than either. Latency widens the gap further. DRAM answers in nanoseconds, while a read from TLC NAND takes tens of microseconds, and the announcement publishes no latency figures.

## The real story is SCADA

Chris Mellor at Blocks & Files pointed out that a single 61.44TB drive per node would have matched the capacity, but eight drives give eight separate I/O paths. There's no storage array controller in the way either, just local flash that the GPUs address directly.

That direct addressing is the real story. Conventional GPUDirect Storage still relies on the CPU to set up each transfer, while SCADA, which StorageReview describes as the productized form of the BaM research model, lets GPU threads issue their own small storage reads. Nvidia formally launched its Storage-Next initiative around SCADA at FMS 2026 with more than 40 vendors, as TechRadar Pro reported. The novelty in this demo, therefore, is the software, not the silicon.

Nvidia is pitching the result as an AI agent story. Jason Hardy, the company's VP of storage technology, said the work is about "enabling AI agents to access vastly larger knowledge bases," as quoted by *Blocks & Files*.

Kioxia says both companies are still evaluating whether SCADA and Storage-Next are technically feasible at this scale, and how well they perform. That caveat shows by omission here: the release offers no throughput, no latency, no power draw, and no usable capacity- gaps that VLSI Korea has set out in detail.

The drive built for this job is also a year away. The XD8 is a general-purpose hyperscale drive using TLC flash and rated for one drive write per day. Kioxia actually designed its XL-Flash-based GP Series for GPU-initiated access. The GP1 arrived in August at 10 million IOPS, and Kioxia showed an upgraded unit passing 20 million IOPS in October 2026.

Alongside the Nvidia demo, Kioxia announced the GP2 Series, quoting over 18 million 512-byte random read IOPS, an expected 28GB/s over PCIe 6.0, and endurance of up to 50 drive writes per day. Ichhaporia described the drive's performance as "approaching 20 million IOPS," which sits slightly below October's demonstration, and evaluation samples won't reach select customers until the end of 2027.

Kioxia isn't the only one chasing this. Micron says SCADA reached 230 million IOPS from a single server at SC25 using its PCIe Gen6 9650 drives, according to its own blog. SanDisk and SK hynix are standardizing High Bandwidth Flash, which stacks NAND beside the GPU much as HBM stacks DRAM, as TechRadar Pro has covered.

The supply argument for flash cuts both ways. NAND is far cheaper per bit than stacked DRAM, but it isn't abundant either. Kioxia's Shunsuke Nakato said in January 2026, "To be honest, this year's production volume is already sold out," in remarks TechRadar covered. Kioxia's broader memory strategy is also to supplement DRAM rather than eliminate it, as TechRadar Pro noted when the company outlined its plans.

The demo establishes that the software path works at rack scale, using drives that fit in slots the GB200 already has. For vector search and GNNs, where the size of the dataset matters more than how quickly any single read returns, a slower but 82-times-larger tier could be genuinely useful. Calling it an alternative to HBM, however, is premature until Kioxia and Nvidia publish its latency, bandwidth, and usable capacity costs.
