---
title: Researchers stand 48 DRAM dies on edge, aim to put 336GB of memory directly
  atop a GPU — rivals HBM4E without TSVs, targets 84GB and 3.1 TB/s per stack at less
  than half the energy
source_url: https://www.tomshardware.com/uk/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy
source_site: Tom's Hardware
source_slug: toms-hardware
description: Japanese researchers propose HBM-like memory cubes that offer 84GB capacity
  and 3.1 TB/s bandwidth.
image: https://cdn.mos.cms.futurecdn.net/aDEAmVi3pcFRmSawYv6EWD-1920-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T17:11:53Z'
categories:
- Technology & Software
- Hardware
- Science
people:
- Anton Shilov
- Atsutake Kosuge
- Tom
locations:
- Tokyo
organisations:
- 72nd IEEE International Electron Devices Meeting
- Department of Electrical Engineering and Information Systems
- GPU
- Get Tom's Hardware
- Google News
- HBM
- HBM4
- HBM4E
- IEDM
- IntMOSAIC
- Kosuge
- LPDDR
- Tom’s Hardware
- University of Tokyo
---

![University of Tokyo ](https://cdn.mos.cms.futurecdn.net/aDEAmVi3pcFRmSawYv6EWD-1920-80.jpg)

Researchers from the University of Tokyo are working on memory that could match the bandwidth of HBM4E at a considerably lower cost and power consumption. Researchers from the University of Tokyo have demonstrated a new method to stack 48 DRAM dies vertically without through-silicon vias (TSVs) that enables them to place 84GB of DRAM with a bandwidth of 3.1 TB/s directly atop a GPU. The ultimate goal of the research is to match the bandwidth of HBM4 at less than half the energy per transferred bit and potentially at a considerably lower cost.

Traditional high-bandwidth memory (HBM) provides unbeatable performance, but at a high cost with certain trade-offs imposed by a very wide interface. To overcome limitations imposed by the wide interface, the industry is adopting customized versions of HBM, including cHBM4E and cHBM5. But while cHBM4E and cHBM5 are different from standard HBM4E and HBM5, their fundamental architectures are similar, and the costs tend to be high. Here's how this new type of memory could change the calculus.

## Make DRAMs stand

"Our idea is to stand the memory chips up on their edges, like books on a bookshelf, and move the difficult wiring away from the memory chips and onto a relatively simple circuit board, or interposer," said Associate Professor Atsutake Kosuge from the Department of Electrical Engineering and Information Systems. "This means the memory chips themselves do not need to be specially modified. We built a working stack of 48 chips, and our analysis shows that such a stack could hold 84 gigabytes of data, move data as quickly as the latest HBM, and use less than half the energy of comparable devices."

![University of Tokyo](https://cdn.mos.cms.futurecdn.net/vcPTFvxFm2r8JPPFGdiwnG-1200-80.jpg)

The technology is called Interposer-based Massive Orthogonal Stacking Assembly of ICs (IntMOSAIC) and essentially places DRAM dies perpendicular to the underlying GPU or logic base die. Each memory die is attached to a thin organic interposer using conventional metal bumps formed on its contact pad. The interposer integrates a row of vias to expose electrical contacts on its edge. Once the dies are stacked together, the whole assembly is turned on its side and soldered to the underlying substrate, which eliminates the need for TSVs, special wiring on the edges of DRAM dies, and hybrid bonding. Essentially, DRAM dies and their interposer form a miniature DRAM module that then connects to the base die, or even an accelerator itself.

## 48-die prototype with dummy dies

The researchers built a 48-die prototype with a bump pitch of 130 µm using dummy silicon dies and verified electrical continuity across all tested paths. Eye diagrams obtained from measurements that also included traces on a silicon interposer demonstrated good signal integrity at data transfer rates of up to 6.4 Gb/s per connection. Meanwhile, electromagnetic simulations revealed an insertion loss of just 0.1 dB at 8 GHz for the interconnect, including vias and solder joints, which suggests that the technology could support data transfer rates of up to 16 Gb/s per pin.

![University of Tokyo](https://cdn.mos.cms.futurecdn.net/g5Le4Wf7pJ8iGGTi97NcnG-1200-80.jpg)

Based on these results, the team led by Kosuge estimates that 48 DRAM dies measuring 3.6 × 10.8 mm could form an 84GB memory assembly with a bandwidth of 3.1 TB/s. Four assemblies could collectively offer 336GB of memory with an aggregate bandwidth of 12.4 TB/s. Furthermore, the proposed memory subsystem would consume 1.10 pJ per bit transferred, down from an estimated 2.42 pJ per bit for HBM4E.

![University of Tokyo](https://cdn.mos.cms.futurecdn.net/FbXnHn37bYDBN3DrzzcPmG-1067-80.jpg)

There are two reasons for such a substantial improvement in energy efficiency. First up, each memory die has its own connection to the GPU, which reduces parasitic capacitance associated with buses shared by multiple DRAM dies in conventional HBM stacks. Secondly, placement of memory directly atop the processor considerably shortens the distance signals must travel across a silicon interposer.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Perhaps an even more interesting aspect of IntMOSAIC is heat dissipation. Thermal simulations of a GPU equipped with four 48-die memory assemblies revealed a peak temperature of 85°C, compared to 87.4°C for a configuration with conventional 16-Hi HBM4E stacks.

## Promising results, but reliability and viability must be proven

Since neither TSVs nor their respective keep-out zones occupy valuable silicon real estate, IntMOSAIC could retain the bit density of commodity LPDDR memory, something that HBM cannot do, which is why it is so silicon-hungry. In fact, the researchers believe that commercially available LPDDR dies could potentially be used as is, which could reduce DRAM wafer consumption for AI accelerators and free up some fab capacity for conventional memory.

For now, the team, which presented its work at the 72nd IEEE International Electron Devices Meeting (IEDM) on December 15, has yet to demonstrate IntMOSAIC with functional DRAM dies and prove its reliability and economic viability, which will take time.



*Follow* * Tom's Hardware on Google News**, or* * add us as a preferred source**, to get our latest news, analysis, & reviews in your feeds.*

![Anton Shilov](https://cdn.mos.cms.futurecdn.net/uMZ5kNphxA2Ut6whdLaSQV-140-80.png)

Anton Shilov is a contributing writer at Tom’s Hardware. Over the past couple of decades, he has covered everything from CPUs and GPUs to supercomputers and from modern process technologies and latest fab tools to high-tech industry trends.
