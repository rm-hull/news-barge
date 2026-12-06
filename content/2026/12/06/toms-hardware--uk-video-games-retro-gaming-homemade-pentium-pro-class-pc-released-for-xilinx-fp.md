---
title: Homemade Pentium Pro-class PC released for Xilinx FPGA users — z86_pc platform
  demonstrated running Windows 95, NT 4, and Quake
source_url: https://www.tomshardware.com/uk/video-games/retro-gaming/homemade-pentium-pro-class-pc-released-for-xilinx-fpga-users-z86-pc-platform-demonstrated-running-windows-95-nt-4-and-quake
source_site: Tom's Hardware
source_slug: toms-hardware
description: An entire late-90s Pentium Pro-class PC has been built for users of Xilinx
  UltraScale+ FPGA boards.
image: https://cdn.mos.cms.futurecdn.net/Eqxw6ZBg7BiNwJe2nryS4U-1920-80.jpg
published: '2026-12-06T00:00:00Z'
scraped_at: '2026-12-06T20:24:15Z'
categories:
- Technology & Software
- Hardware
people:
- Mark Tyson
locations: []
organisations:
- Doom Demo3
- FPGA
- Google
- IPC
- RAM
- Tom's Hardware
- Tseng Labs
- Xilinx UltraScale
- ZCU104
---

![z86_pc project](https://cdn.mos.cms.futurecdn.net/Eqxw6ZBg7BiNwJe2nryS4U-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/TLXiX9HLvb9cMwKhSSLXYg-200-100.png)

An entire late-90s Pentium Pro-class PC platform has been built for users of Xilinx UltraScale+ FPGA boards. If you have a board like the $250 Kria KV260, or the (much more expensive) ZCU104, you can now realize your retro computing hardware dreams on these SBCs thanks to developer nand2mario. z86\_pc is free and open source released under the Apache license, and is built around the same developer’s z86 - superscalar out-of-order 32-bit x86 CPU project.

> Introducing z86 and z86\_pc🚀 - an open-source out-of-order Pentium Pro-class CPU and PC on FPGA. Full i686 + 80-bit x87 + open microcode, booting MS-DOS, Win 95/98/NT 4.0, and Linux on Xilinx ZCU104 and $250 Kria KV260. [https://t.co/Y1RJnBT8Dw](https://t.co/Y1RJnBT8Dw) [https://t.co/WtUPukc7wD](https://t.co/WtUPukc7wD) [https://t.co/I2yrcKIKICDecember](https://t.co/I2yrcKIKICDecember) 1, 2026

nand2mario’s Tweet shows legendary 3D PC title Quake running on a ZCU104 board. Gallery images also show the board running the classic Windows 95, Windows NT 4.0, and Linux 6.18. DOS system info tool SpeedSys reveals some of the underlying hardware that the z86\_pc ‘sees’ including the Intel Pentium Pro 150, Tseng Labs ET4000 VESA graphics, and 16MB of RAM. nand2mario’s project also furnishes the FPGA board retro computing enthusiast with Sound Blaster 16 / OPL3 audio, IDE HDD, PS/2 keyboard & mouse and an integrated hardware debugger.

![z86_pc project](https://cdn.mos.cms.futurecdn.net/5YKno8KdyXqgdJvgrXAgxT-1200-80.jpg)
![z86_pc project](https://cdn.mos.cms.futurecdn.net/KMrpgpE2xYx4QysNPjxLrT-960-80.jpg)
![z86_pc project](https://cdn.mos.cms.futurecdn.net/2rnPkrQkXo78TgFUmYQTuT-960-80.jpg)
![z86_pc project](https://cdn.mos.cms.futurecdn.net/5YKno8KdyXqgdJvgrXAgxT-1800-80.jpg)
![z86_pc project](https://cdn.mos.cms.futurecdn.net/KMrpgpE2xYx4QysNPjxLrT-960-80.jpg)
![z86_pc project](https://cdn.mos.cms.futurecdn.net/2rnPkrQkXo78TgFUmYQTuT-960-80.jpg)

Since the z86\_pc 0.1 release earlier this week, nand2mario has already updated to version 0.2. This comes with both IPC and input peripheral responsiveness improvements. For example Quake demo 1 now runs at 37.8 FPS, up from 35.2 FPS, says the dev. Users can also expect Doom Demo3 to run at 90 FPS or more.

In a blog post nand2mario goes deep into the open source z86 CPU implementation. They contrast this project with earlier ones made primarily for retro gaming on FPGAs, as z86 and z86\_pc is claimed to be the first “open-source superscalar out-of-order x86 CPU core.”

Those of you with FPGA boards and a love of retro might be more interested in setting up z86\_pc. For guidance on that there’s some info on the GitHub linked in the intro. You’ll basically need to get the code from GitHub, synthesize the design using Xilinx Vivado, and program the FPGA with it.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
