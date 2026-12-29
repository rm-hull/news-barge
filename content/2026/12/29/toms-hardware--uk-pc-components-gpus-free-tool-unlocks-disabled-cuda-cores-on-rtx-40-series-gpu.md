---
title: Free tool unlocks disabled CUDA cores on RTX 40-series GPUs without a VBIOS
  flash — RTX 4080 hits RTX 4080 Super core count while RTX 4050 laptop gains 20%
  more cores
source_url: https://www.tomshardware.com/uk/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores
source_site: Tom's Hardware
source_slug: toms-hardware
description: Modders are enabling disabled CUDA cores on Nvidia GeForce RTX 40-series
  GPUs with the free nv-uefi-unlocker tool.
image: https://cdn.mos.cms.futurecdn.net/PvpWCpZWGcvPXtMXsvqqR9-2560-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T17:11:00Z'
categories:
- Technology & Software
- Hardware
people:
- Kate
- Reddit
- Shane Downing
- Tom
locations: []
organisations:
- CUDA
- GPU
- Get Tom's Hardware
- GitHub
- Google News
- Modders
- Nvidia
- RTX
- Reddit
- Shane Downing
- Tom’s Hardware
---

![Nvidia GeForce RTX 4080 Founders Edition graphics card standing upright on a black background.](https://cdn.mos.cms.futurecdn.net/PvpWCpZWGcvPXtMXsvqqR9-1920-80.jpg)

Modders are switching back on disabled CUDA cores on RTX 40-series cards with help from the free, open-source nv-uefi-unlocker, with no VBIOS flash needed. One RTX 4080 went from 9,728 to 9,984 cores in a documented test, while a second got all 10,240, the same count as an RTX 4080 Super. An RTX 4050 laptop GPU saw the largest relative gain, going from 2,560 to 3,072 cores, or 20% more, while scoring 13% higher in one graphics benchmark.

Nvidia often sells multiple cards using the same chip, segmenting the stack by switching certain parts on or off, either because a part is flawed or to hit a lower product’s spec. The RTX 4080 and RTX 4080 Super, for example, use the same AD103 chip: the latter has all 80 core blocks enabled by default, while the former only has 76. Each of these blocks, known as a streaming multiprocessor, or SM, contains 128 CUDA cores, which are the GPU’s main processing units used to render games.

For RTX 40-series cards, blocks are disabled in one of two ways. The first is a permanent fuse, which modders generally have no way to bypass without specialized hardware. A modder named Kate managed to beat fuses on an Nvidia CMP 170HX mining card last month to turn 8GB of VRAM into 80GB, but that is a one-way mod needing a custom circuit board. Another modder unlocked an Nvidia A30X server card to double the core count, using the same technique, voltage glitching, with the help of a Raspberry Pi Pico taped to the card.

The other way is a setting that can be temporarily overridden, the approach used in the nv-uefi-unlocker tool. This tool previously enabled the lifting of some half-speed limits for AI math on select Nvidia cards.

At first, the unlock was only documented, with an early attempt failing in Windows, but within one day, owners on both GitHub and Reddit reported extra cores on five models: the RTX 4050 laptop GPU, RTX 4070, RTX 4070 Ti Super, RTX 4080, and RTX 4090. The owner of one lucky RTX 4080, grayexoc, who got it to unlock all of the cores, exclaimed on Reddit, “I did it, too! FREE 512 CUDA!!” That was only by readout so far, but a separate RTX 4090 owner, voidsolana, ran a 10-minute self-written calculation check on all 130 of the card’s active blocks, returning no errors.

The number of cores that can be unlocked on any individual card will vary, as the blocks can be turned off in different ways. See the table for the counts on record so far.

|  |  |  |  |
| --- | --- | --- | --- |
| CUDA cores before and after, as reported by owners |  |  |  |
| GPU | Stock cores | Unlocked cores | Gain |
| RTX 4050 laptop | 2,560 | 3,072 | 20% |
| RTX 4070 | 5,888 | 6,144 | 4.3% |
| RTX 4070 Ti Super | 8,448 | 8,704 | 3% |
| RTX 4080 | 9,728 | 9,984 or 10,240 | 2.6% or 5.3% |
| RTX 4090 | 16,384 | 16,640 or 16,896 | 1.6% or 3.1% |

The best-documented RTX 4080 test, by GitHub user backaround, locked the clocks to compare 76 blocks against 78. In the test, compute speed rose 2.6%, which is what the extra cores should provide. The card then passed 100 rounds of acceleration from idle to full boost over 18 minutes, with zero errors. Our own RTX 4080 Super review shows the faster model, with 80 blocks, scoring 3.5% faster than the standard RTX 4080 at 4K, with 5.3% more cores and slightly faster memory.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

The RTX 4050 laptop GPU’s owner ran a graphics benchmark instead, with the score in Unigine Superposition going from 4,800 to 5,447. With an overclock on top of the unlock, the card reached a score of 6,277. Smaller chips like this will likely have more to gain, as each block is a larger share of the total. An RTX 4060 laptop GPU has the same core count as the unlocked chip but a wider memory bus, so performance won’t be comparable.

![GPU-Z window showing an RTX 4050 laptop GPU with 3,072 shaders](https://cdn.mos.cms.futurecdn.net/vydtVpdLXjmCrXki9MRPyS-513-80.png)

Attempting the unlock is a little janky and requires using an experimental build of the tool, but it can be done through software with some effort. The first step is to boot from a prepared USB stick, which loads Windows, where a command runs to restart the graphics driver and enable the cores. A security check on the card rejects the override if it’s already on, so the tool carefully drops the override for around 22 milliseconds on the tested RTX 4080 while the driver is loading, ultimately turning it back on.

Nothing is written permanently, and a full power-off reverts the card to stock, but that does mean it has to be done every boot, although this can be automated. As one caution, cores that are not marked defective can still be weak, which means they might not be able to pass stability tests. An unlocked card might be able to boot but could crash under load or at certain core clocks, as was the case with one overclocked RTX 4070 Ti Super. Posters speculate that damage is unlikely, but users should be aware of this possibility.

The project includes a diagnostic tool, ssdiag, which can read the card, without modification, to show which blocks might be reactivated and which are marked defective. Some cards may have nothing to gain, as one RTX 4090 owner discovered, as every disabled block was marked defective. The developer, physicsdolphin, replied: “You really did lose the silicon lottery on this one.”

RTX 50-series cards currently have no known way in, and attempts on RTX 30-series cards remain experimental. RTX 20-series cards already have their own route, and one RTX 2070 Super went from 2,560 to 2,944 cores for an 11% uplift in one compute test. However, more testing is needed on unlocked cards to see if everything remains stable in long gaming sessions, with features like ray tracing enabled, and other states such as sleep and wake.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
