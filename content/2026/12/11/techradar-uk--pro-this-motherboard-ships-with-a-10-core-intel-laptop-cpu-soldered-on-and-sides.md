---
title: Maxsun's motherboard could save PC builders money on RAM, but with a catch
source_url: https://www.techradar.com/pro/this-motherboard-ships-with-a-10-core-intel-laptop-cpu-soldered-on-and-sidesteps-ddr5-prices-but-is-it-worth-it-if-you-need-a-discrete-graphics-card-just-to-see-the-bios
source_site: TechRadar UK
source_slug: techradar-uk
description: Maxsun's WiFi motherboard packs a 10-core Intel laptop CPU and supports
  cheaper DDR4 — but there's a catch
image: https://cdn.mos.cms.futurecdn.net/JdGFae54V6FyWrVZ47K3DN-1920-80.jpg
published: '2026-12-11T00:00:00Z'
scraped_at: '2026-12-11T23:19:54Z'
categories:
- Technology & Software
people:
- Aaron Klotz
- Maxsun
- Sergey Tarasov
- Tom
- Wayne Williams
locations:
- Arrow Lake
- Japan
- PassMark
- Raptor Lake
- UK
- US
organisations:
- 230H
- AMD
- BIOS
- Cinebench
- Computer Orbit
- D5 WiFi
- EU
- GDM
- GPU
- Intel Graphics
- Legion
- Lenovo
- Maxsun
- Mercury Research
- MySKU
- Nvidia
- PassMark
- RAM
- SKU
- TechRadar Pro
- Zak Storey
- eBay
- i5-13400F
---

![A render of the Maxsun MS-MoDT 230H D4 WiFi motherboard](https://cdn.mos.cms.futurecdn.net/JdGFae54V6FyWrVZ47K3DN-1920-80.jpg)

* **Maxsun's MS-MoDT 230H D4 WiFi pairs a soldered 10-core Intel Core 7 230H with DDR4 and is now on sale in the UK at £239**
* **Intel has disabled the chip's integrated graphics, so the board has no video outputs, likely loses Quick Sync, and needs a discrete GPU**
* **Limited forum testing shows it beating Core 7 240H laptops at 110W, putting it roughly in desktop Core i5-13400F territory**

Maxsun's MS-MoDT 230H D4 WiFi, a compact motherboard with an Intel laptop processor permanently fixed in place, is now turning up at Western retailers.

UK store Computer Orbit lists the board in stock at £239 including VAT, with optional bundles that add 16GB or 32GB of DDR4. The retailer's US storefront lists the same board at $350, while an Israel-based eBay seller offers it for $393.90 plus $31.90 shipping, with import fees on top.

The idea is not new: Mobile on Desktop, or MoDT, boards take a soldered laptop chip and surround it with desktop slots and headers, trading away CPU upgrades for a lower combined price, an approach *TechRadar* examined when Lenovo used it for Legion gaming desktops.

## A laptop chip with a desktop's day job?

Maxsun is no stranger to MoDT configurations, having previously built a compact workstation around Intel's Core Ultra 9 285HX. What makes this board different is what its processor leaves out and how rarely the listings mention it.

The Core 7 230H is a Raptor Lake chip with six performance cores, four efficiency cores, 16 threads, and a peak clock speed of 5.2GHz. Intel's specification page lists a 45W base power, a 115W maximum turbo, support for DDR4-3200 and DDR5, and a first-quarter 2026 launch. *Tom's Hardware*describes it as identical to the Core 7 240H apart from the integrated GPU, which Aaron Klotz notes Intel has disabled "from the factory."* TweakTown* adds that the Core 200H name implies Arrow Lake, when in fact the silicon is older Raptor Lake under a new badge.

The board measures 190 x 180mm and includes two DDR4 slots for up to 64GB, a PCIe 5.0 x16 slot wired at x8, a PCIe 3.0 x4 slot, two M.2 slots, two SATA ports, Wi-Fi 6, gigabit Ethernet, and eight rear USB-A ports. It takes LGA1700 coolers, though one isn't included. Given that Intel's chip also supports DDR5, the DDR4-only layout is a deliberate cost decision by Maxsun.

The Core 7 240H, which mirrors the 230H, includes Intel Graphics with 64 execution units, according to *Digital Citizen*. On the 230H, which the MS-MoDT 230H D4 WiFi offers, that block is switched off, and the board has no HDMI or DisplayPort outputs. Maxsun's own product page lists no display connectors but never warns buyers that a graphics card is mandatory, and Computer Orbit's UK, US and EU listings are equally silent. The clearest statement came from Japan, where* GDM*'s report on the July launch told readers outright that a separate graphics card is needed to use the system.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

That matters beyond buying a GPU just to reach the BIOS. Intel's Quick Sync media engine lives in the graphics block, so hardware video transcoding should go with it, as it does on Intel's F-series desktop chips. That sits awkwardly with coverage pitching these boards at home media servers, a job where Quick Sync usually does the heavy lifting.

Intel hasn't explained why the SKU exists. *Digital Citizen*suggests it lets Intel use silicon that doesn't suit standard laptop builds, which would fit the tight Raptor Lake supply* DigiTimes*described via* TechRadar* in 2025, but that is inference rather than anything Intel has confirmed.

Graphics cards are no bargain either. *TechRadar* reported in February that the Arc B580 and RTX 5060 had each risen by roughly 10% to 11% in three months, and rumors followed that some budget AMD and Nvidia cards could be dropped as video memory costs climbed.

To its credit, Maxsun does sell an alternative with working graphics. Its MS-MoDT 13650HX D5 WiFi wires the Core i7-13650HX's UHD Graphics, a modest 16-execution-unit part per Intel, to HDMI and DisplayPort, and adds 14 cores, DDR5 and 2.5GbE on a larger 245mm-square board. It costs considerably more, though, at $495.90 on eBay plus $49.90 shipping.

## Desktop performance without DDR5 prices

The most detailed testing so far comes from MySKU user emtec92, whose hands-on review of both boards was later summarized by *Notebookcheck*'s Sergey Tarasov. The MySKU reviewer paired the 230H board with a Noctua NH-D14, a used 2x8GB Corsair Vengeance DDR4 kit pushed to 3,200MT/s, a Radeon RX 580, and an NVMe drive running Windows 11. Maxsun's BIOS starts the chip at 85W, well above Intel's 45W base figure.

Raising the limit to 110W improved performance by 6.63%, with the chip peaking at 89°C and not throttling through OCCT and Cinebench stress runs, while a 130W limit sent it straight to 100°C and into throttling, a setting he advises against.

The results are strong for a laptop chip. The 230H scored 3,802 in Cinebench 2026's multithreaded test, 37% ahead of the cheaper 205H board and above the 3,441 that Cinebench's own comparison list gives the desktop Ryzen 7 5800X. It also posted 29,967 in PassMark's CPU Mark, 8,728 in PCMark 10 and 1,196.78 in OCCT's multithreaded AVX test, and the tester says in the comments that his runs used the 110W limit.

*Notebookcheck*'s AIDA64 figures put the board about 11% ahead of the Core 7 240H in Gigabyte's A18 Pro laptop in SHA3 hashing and 9% ahead in zlib compression. Tarasov concluded the boards "do not come with performance compromises."

That PassMark score is the most useful number for anyone weighing a socketed build. PassMark's database currently lists the desktop Core i5-13400F at 24,870 and the laptop-bound Core 7 240H at 23,903, which would put this single 110W run roughly 20% ahead of the i5-13400F's average, by my arithmetic.

One run against a crowd-sourced average is indicative rather than conclusive, but it suggests that with desktop cooling the 230H can outrun the chip it most resembles. The i5-13400F shares its six-plus-four core layout and, tellingly, also lacks integrated graphics. One MySKU commenter went further, describing the 230H as effectively a desktop Core i5-14400, a claim nobody has yet tested head-to-head.

Gaming is the remaining gap. The only game tested was *Civilization VI: Gathering Storm*, where frame rates on the RX 580 barely moved from the author's old Core i7-3770K system, but AI turn times fell by 40.63%, with the 230H 5.7% quicker than the 205H.

There are no results with a modern graphics card, and no wall-power, VRM temperature, or noise figures, though the author says games and everyday apps draw roughly 35 to 50W. His verdict was that, for the money, the pair make a balanced, fast base for a budget PC.

Memory is where this board makes its strongest case. *Tom's Hardware*'s RAM price index, last updated in late October, listed the cheapest 32GB DDR4-3200 kit at $209, compared with $439 for 32GB of DDR5-5600. Computer Orbit's US bundles imply $116 for 16GB and $219 for 32GB of DDR4-3200, broadly in line with that market.

DDR4 is cheaper, not cheap. *TechRadar Pro*'s Wayne Williams noted that 32GB DDR4 kits sat around $70 to $90 for much of 2025 before prices took off, and warned that "RAM is no longer a predictable purchase."* TechRadar*'s Zak Storey found DDR4 prices had nearly tripled by late November, with supply shrinking as the standard is phased out. The real dividends probably go to builders who already own a kit.

The best fit is a UK builder with a DDR4 kit and a graphics card already on hand who wants a compact system without paying DDR5 prices. Everyone else should weigh the compromises: no USB-C port, which is perplexing for a 2026 board; a CPU that can't be swapped, so a failed chip means a new motherboard; a graphics slot running at x8; and no hardware video engine.

The wider market explains why the pitch lands at all. *TechRadar* reported that desktop CPU shipments fell more than 20% year on year in the second quarter of 2026, with Mercury Research blaming higher PC prices and limited GPU supply. In that climate, a sub-£250 board with a 10-core chip and DDR4 support has genuine appeal in the UK. In the US, at current prices, a plain socketed Core i5-13400F still looks like the better deal.
