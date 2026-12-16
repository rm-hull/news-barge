---
title: RX 5000 and RX 6000 cards unable to receive vBIOS update for these vulnerabilities
source_url: https://www.pcgamer.com/hardware/graphics-cards/generations-of-amd-radeon-gpus-have-a-potentially-nasty-vbios-vulnerability-but-only-a-handful-of-cards-will-actually-get-a-fix-for-it/
source_site: PC Gamer
source_slug: pcgamer
description: RX 7000-series cards can get a firmware update to fix, though.
image: https://cdn.mos.cms.futurecdn.net/38YqKkKHAmFZjatvidM5rD-1920-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:56:18Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- AIB
- AMD
- ComputerBase
- Federal Office for Information Security
- GPU
- German Office
- PC Gamer Circuit Breaker
- RX
---

![AMD RX 6000-series graphics card family with GPU](https://cdn.mos.cms.futurecdn.net/38YqKkKHAmFZjatvidM5rD-1920-80.jpg)

GPU vulnerabilities are nothing new, but we usually hope they'll have a fix available, if not now then at some point. But as ComputerBase reports, recent security bulletins from AMD highlight some vulnerabilities present in Radeon RX GPUs that resolutely *won't* be getting a fix—at least, not if you're using an RX 5000-series or RX 6000-series GPU.

The two recently updated lists—AMD-SB-6023 and AMD-SB-6017—detail graphics card BIOS (vBIOS) vulnerabilities, for which mitigation requires a separate tool. The vBIOS is what kicks into effect on your GPU before regular operating system gubbins and software loads on your PC.

The vulnerabilities themselves aren't new, but have only recently been added to AMD's lists. As such, they are only now gaining attention, most notably from the German Federal Office for Information Security, which highlights them as threats.

Despite that German Office saying "yes" to there being mitigation, AMD's pages note that there are no fixes planned for RX 5000 and RX 6000 GPUs. RX 7000-series users should either use AMD's firmware updater, or install any updates offered by the particular AIB manufacturer for their card.

The reasons AMD provides for RX 5000 and 6000 GPUs not receiving a fix are: (1) "post manufacturing firmware update capability not available" and (2) "Insufficient SRAM available for data table copy."

The most severe vulnerability, CVE-2023-20502, AMD says, "could allow a privileged attacker to perform out-of-bounds memory reads or writes, potentially resulting in loss of confidentiality or integrity."

AMD has also updated its list of 'graphics vulnerabilities', but these are ones that can be fixed with software drivers rather than requiring a separate GPU firmware update (so easier to fix), and the only relevant vulnerabilities that I could find with "no planned fix" don't seem as severe.

The PC Gamer Circuit Breaker newsletter breaks down the latest PC gaming tech, and finds you the best deals on the best products

![Asus RX 9070 Prime graphics card](https://cdn.mos.cms.futurecdn.net/cDuR8WTcwKZUDqDb7coa2a-140-80.jpg)
