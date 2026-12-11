---
title: Developer builds open-source emulator that supports 386, 486, and Pentium-era
  PCs with automatic game configuration — Geardox brings Libretro simplicity and real
  developer utility to classic PC gaming emulation on MS-DOS, Windows 3.1, and Windows
  95
source_url: https://www.tomshardware.com/uk/video-games/retro-gaming/developer-builds-open-source-emulator-that-supports-386-486-and-pentium-era-pcs-with-automatic-game-configuration-geardox-brings-libretro-simplicity-and-real-developer-utility-to-classic-pc-gaming-emulation-on-ms-dos-windows-3-1-and-windows-95
source_site: Tom's Hardware
source_slug: toms-hardware
description: The new PC emulator combines automatic game configuration with a comprehensive
  suite of optionally AI-assisted development tools.
image: https://cdn.mos.cms.futurecdn.net/BgYsXYj3iBQYHjHP4nKwY9-1920-80.png
published: '2026-12-11T00:00:00Z'
scraped_at: '2026-12-11T23:19:42Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Gearboy
- Geardox
- Nacho Sánchez "DrHelius" Ginés
- Tom
- Zak Killian
locations:
- FM Towns
- Libretro
organisations:
- 86Box
- AI
- AMIGA
- DOSBox-X
- Fujitsu
- Gearboy
- Geardox
- Geartowns
- Get Tom's Hardware
- Google News
- HotHardware
- IBM
- Libretro
- Microsoft Copilot
- PC
- RetroArch
- The Tech Report
- Tom's Hardware
- Zak
---

![A screenshot of an extremely dense MS-DOS debugging and development environment within the Geardox PC emulator.](https://cdn.mos.cms.futurecdn.net/BgYsXYj3iBQYHjHP4nKwY9-1920-80.png)

In the DOS era, PC gaming was a complicated proposition. While console players could simply insert a cartridge and start playing, PC gamers had to contend with RAM requirements, sound configuration, and general DOS command-line arcana, and all of that carries forward to emulating the platform, too. A new open-source project called Geardox aims to streamline that experience, combining traditional IBM PC emulation with automatic game configuration, Libretro integration, and a surprisingly sophisticated development environment.

Created by emulator developer Nacho Sánchez "DrHelius" Ginés, Geardox emulates 386, 486, and Pentium-era PCs, supporting MS-DOS, Windows 3.1, and Windows 95, including DirectX games and the original 3dfx Voodoo Graphics accelerator. What makes this project particularly interesting is its built-in game database. Rather than requiring users to configure a virtual PC for every game, Geardox can recognize hundreds of DOS games based on their files and automatically select appropriate hardware and software configurations. Games that aren't recognized can use custom configurations saved in the project's .gdox descriptor format.

This approach makes Geardox a natural fit for the Libretro ecosystem. The project already provides a downloadable Windows x64 Libretro core, allowing RetroArch users to treat their DOS game collections much like libraries of console titles. Save states, rewind, run-ahead, screenshots, video recording, and modern controller support round out the gaming experience. Libretro already has an MS-DOS core that works well, but configuration can be a hassle; Geardox sidesteps that completely.

![A screenshot of Solitaire running on Windows 95 in the FM Towns emulator GearTowns.](https://cdn.mos.cms.futurecdn.net/hb57XFQ53uxSjsV2SqhWrh-640-80.png)

Geardox occupies an interesting position opposite established projects like DOSBox-X and 86Box. DOSBox-X offers extensive configuration flexibility and broad compatibility, while 86Box emphasizes accurate emulation of specific period PC platforms, including their motherboards, chipsets, processors, and expansion cards. Geardox instead focuses on a curated selection of ISA, VLB, and PCI-based systems, with automatic configuration intended to make the underlying hardware largely transparent.

But Geardox isn't just about playing old games; it includes an extensive debugger with a just-in-time disassembler, execution and memory breakpoints, a memory editor, tracing and profiling tools, and detailed hardware inspection. Developers can examine CPU registers, paging structures, VGA and Voodoo hardware, sound devices, DMA, storage, interrupts, and considerably more. The project also provides GDB and Visual Studio Code integration, along with headless testing capabilities that allow developers to build programs on their host systems and execute them inside the emulator.

![A list of emulator features that retro PC emulator Geardox advertises already at its very early 0.0.7 state.](https://cdn.mos.cms.futurecdn.net/vxoGYAECpCoiGesDnantGT-1124-80.png)

Perhaps its most unusual feature is an embedded Model Context Protocol (MCP) server. This allows compatible AI assistants and development agents to interact directly with the emulator, accessing its debugging and hardware-inspection facilities. Agents can inspect memory and disassembly, set breakpoints, control execution, examine hardware, and interact with save states and rewind functionality. Geardox even includes dedicated agent skills for DOS development, debugging, and ROM hacking.

Geardox isn't the first PC emulator to offer MCP integration, but its embedded implementation and extensive access to debugging facilities make it a fascinating development environment for AI-assisted software investigation, reverse engineering, and legacy application development.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Although the project credits Microsoft Copilot for development assistance, this isn't simply another vibe-coded app. Ginés is a longtime emulator developer whose previous projects include Gearboy, Gearsystem, Geargrafx, Gearcoleco, Gearlynx, and Geartowns. Geardox builds on his work from Geartowns, an emulator for Fujitsu's Japan-only FM Towns platform, which also uses IBM PC-compatible hardware. His experience with these projects gives Geardox a rather interesting pedigree. Gearboy, his oldest major emulator project, dates back to 2012.

Geardox is still an early-stage project, currently at version 0.0.7, and doesn't attempt to reproduce the breadth of hardware supported by more mature emulators like DOSBox-X and 86Box. Even still, its combination of automatic game recognition, Libretro integration, hardware inspection, and AI-assisted development tools makes it a fascinating addition to the PC emulation landscape.



*Follow*

*Tom's Hardware on Google News*

*, or*

*add us as a preferred source*

*, to get our latest news, analysis, & reviews in your feeds.*

![Zak Killian](https://cdn.mos.cms.futurecdn.net/yonJziSpjzVFahKcUonJvi-140-80.jpg)

Zak is a freelance contributor to Tom's Hardware with decades of PC benchmarking experience who has also written for HotHardware and The Tech Report. A modern-day Renaissance man, he may not be an expert on anything, but he knows just a little about nearly everything.

* call101010 said:No one wants DOS era games anyways. at that time all the games were better on other platforms . AMIGA was better , and its emulator is perfect . and NEOGEO , SNSES , TG16 were better as well .How dare you insult PCMASTERRACE?!? Reply
* call101010 said:No one wants DOS era games anyways. at that time all the games were better on other platforms . AMIGA was better , and its emulator is perfect . and NEOGEO , SNSES , TG16 were better as well .It's not always about which is the best. Sometimes it's just about the warm fuzzies. Reply
