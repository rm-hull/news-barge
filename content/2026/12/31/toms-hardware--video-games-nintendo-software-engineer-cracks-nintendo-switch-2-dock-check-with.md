---
title: Software engineer cracks Nintendo Switch 2 dock check with GPT-6.3 Astra and
  Gemini Neon — 1,907-byte patch turns Baseus USB-C hub into a 4K 60Hz HDR dock
source_url: https://www.tomshardware.com/video-games/nintendo/software-engineer-cracks-nintendo-switch-2-dock-check-with-gpt-6-3-astra-and-gemini-neon-1-907-byte-patch-turns-baseus-usb-c-hub-into-a-4k-60hz-hdr-dock
source_site: Tom's Hardware
source_slug: toms-hardware
description: A software engineer used AI tools to patch a Baseus USB-C hub’s firmware
  so it works as a Nintendo Switch 2 dock with 4K HDR.
image: https://cdn.mos.cms.futurecdn.net/eRHTdCRyVj5SHkWC2Vr5MT-2560-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T14:23:25Z'
categories:
- Technology & Software
- Hardware
people:
- Gabriel de Rezende Gonçalves
- Shane Downing
- Tom
locations:
- Brazil
- Gray Baseus
organisations:
- Baseus USB-C
- GPT-6.3 Astra
- Gemini Neon
- Get Tom's Hardware
- Google News
- Google’s Antigravity
- Nintendo
- Nvidia
- Realtek
- Shane Downing
- Switch
- Tom’s Hardware
---

![Gray Baseus USB-C hub on a black desk, plugged into a Nintendo Switch 2, with power and HDMI cables connected to the hub.](https://cdn.mos.cms.futurecdn.net/eRHTdCRyVj5SHkWC2Vr5MT-1920-80.jpg)

Gabriel de Rezende Gonçalves, a software engineer in Brazil experimenting with reverse engineering, used AI models GPT-6.3 Astra and Gemini Neon to rewrite part of a Baseus USB-C hub’s firmware, allowing it to work as a Nintendo Switch 2 dock. The patched hub runs at 4K 60Hz with HDR and sound, has wired Ethernet, and works with a USB keyboard, all while simultaneously charging. The video chip needed no changes, unlike a previous hub mod, and the device still works as an ordinary hub with a Windows laptop without any reflashing needed.

Out of the box, the Baseus hub can charge the Switch 2, but nothing displays on the TV. This is because, before it sends video, the console communicates with Nintendo’s own messages via USB-C, and a typical hub doesn’t know what to say. The patch “teaches” the hub the correct replies, like a secret password, and it mimics the official dock’s identity.

The changes go into the VL103 chip, which handles power and the connection messages, and the approach is carried over from hobbyist mkopec’s earlier work on a Cable Matters hub, this time at 1,907 bytes of code rather than about 540, with extra power, sleep, and timing fixes included. The original hack code has since been published.

![Nintendo Switch 2 connected through a Baseus USB-C hub to a monitor showing the console&amp;rsquo;s home menu.](https://cdn.mos.cms.futurecdn.net/KF8qUHQRZ2Dqewpb5uZKtf-1200-80.jpg)

Gonçalves told *Tom’s Hardware* by email that he owns no oscilloscope, logic analyzer, or USB-PD analyzer, the last being a tool that records what a dock and console say to each other. Instead, he used AI “extensively”: OpenAI’s Codex with GPT-6.3 Astra, and Google’s Antigravity with Gemini Neon. These helped him read the hub’s firmware, as well as design and write the patches, with the agents investigating the same problems independently and checking each other’s work. He ran the tests on the real hub himself, telling us that several convincing fixes ended up failing.

Simply using an existing trick sounds easy, but this one actually needed seven rounds of flashing. The first two had the hub charging the console but with no picture present. The third got a picture, but unreliably. The cause came down to knowing which side offers power first, as both the Switch 2 and the hub can supply or receive power. Unlike the official dock, the hub was set to start as the receiver, which usually led the console to reject it. Adapting a fix from another developer, theofficialgman, got that part solved. Gonçalves then added a wait of his own to avoid the hub discarding the “TV connected” signal.

|  |  |  |
| --- | --- | --- |
| Two USB-C hubs patched as Switch 2 docks |  |  |
| Header Cell - Column 0 | Cable Matters (November) | Baseus StarJoy 8-in-1 |
| USB-C control chip | VIA Labs VL103 | VIA Labs VL103 |
| Video chip | Realtek RTD2142 | Realtek, model not confirmed |
| Code added | About 540 bytes | 1,907 bytes |
| HDR fix | Separate 108-byte patch | None needed |
| Ethernet on Switch 2 | Not thoroughly tested | Connects |
| VRR | No | No |
| Flashing tools | Linux | Windows |

There are still some limitations. One is that if the console is already asleep when it’s plugged in, waking it gives no picture. This is a problem that could happen in some cases with the original Nintendo Switch, and could be a timing issue here. Putting the console to sleep and waking it once more while it’s still connected is one workaround for this issue. In our DockCase hands-on, we found that the dock also needs the Switch 2 unlocked before it’s plugged in, so one could say it is somewhat finicky. Variable refresh rate (VRR) also has to be turned off on the console, as the hub’s video chip doesn’t support it.

The tools are free and open source but, at the moment, only accept this Baseus model with one exact firmware version and set of chips. It’s common for hubs and docks to use similar components, though, which means independent patches are likely viable, and Gonçalves has published a guide on porting the patch to other hubs built with the VL103. That cuts both ways, as sometimes there may be more than one chip that can provide a function to a given specification, and even one model could swap over time. This can cause issues in some cases, as, for example, the original Switch would only work with certain USB-to-Ethernet controllers.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Flashing the patch requires a Windows PC and comes with the risk of permanently bricking the hub. The steps start with a full backup for that reason, and the tool keeps a copy of the original firmware on the hub, which can at least help with some failures. Future console updates could also conceivably break the mod, but then that might only mean there’s another excuse for more experimentation. Everything was only tested on one hub and one console — which is on version 23.6.0 — but there is an outstanding request for feedback.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.

* Individual discoveries like this will outweigh the "evil AI overlords that do XYZ" because you can do such cool things with AI and open source AI will be bolstered by Nvidia and thus stay close to the frontier and remain available to the common man no matter what the other big model providers do.  
  You may lose some things, but the sword is double-edged and you'll clearly gain options you never imagined at the same time. Exciting. Reply
