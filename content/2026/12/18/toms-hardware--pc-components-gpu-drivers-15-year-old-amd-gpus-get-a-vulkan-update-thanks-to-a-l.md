---
title: 15-year-old AMD GPUs get a Vulkan update thanks to a lone Valve developer —
  select Radeon HD 7000 and RX 200 GPUs make better use of limited VRAM and get a
  cache-sync bug fix
source_url: https://www.tomshardware.com/pc-components/gpu-drivers/15-year-old-amd-gpus-get-a-vulkan-update-thanks-to-a-lone-valve-developer-select-radeon-hd-7000-and-rx-200-gpus-make-better-use-of-limited-vram-and-get-a-cache-sync-bug-fix
source_site: Tom's Hardware
source_slug: toms-hardware
description: A Valve developer working on AMD drivers has released an update allowing
  old, low-VRAM GPUs to make better use of their limited resources.
image: https://cdn.mos.cms.futurecdn.net/JAxh3M34PTunu2qFFY8jP7-2034-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-19T11:57:30Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Jhet Borja
- Timur Kristóf
locations:
- Cape Verde
organisations:
- AMDGPU
- GCN
- Google
- Linux Open-Source Graphics Driver Group
- ME
- Mesa RADV
- PFP
- Proton
- ReBAR
- Sparse Resources
- TechPowerup
- Timur Kristóf
- Valve
- Vulkan
---

![AMD Radeon HD 7970 on ASRock motherboard](https://cdn.mos.cms.futurecdn.net/JAxh3M34PTunu2qFFY8jP7-1920-80.jpg)

Valve developer Timur Kristóf has once again updated the AMD GCN 1.0 GPUs, which are now 15 years old. The update improves Vulkan support for select Radeon HD 7000 and RX 200 GPUs under the first-generation architecture. The work updates the open-source Mesa RADV drivers and enables Sparse Resources by default on supported GPUs, as well as finally fixes a longstanding cache-synchronization issue causing certain GCN 1.0 GPUs to hang in games.

Sparse Resources makes more efficient use of VRAM; games are much bigger these days, and the measly 1-3 GB of VRAM available on the consumer gaming GCN 1.0 GPUs is certainly not enough to load all of the textures to VRAM in advance. Sparse Resources helps with this by loading the necessary resources into memory and swapping them out as needed.

Kristóf also found hanging issues on the GCN 1.0 compute queues, particularly with games on Proton that use the DXVK translation layer on Cape Verde chips, with *Tomb Raider 2013* specifically mentioned. He found that executing SURACE\_SYNC using Prefetch Parser (PFP) instead of the Micro Engine (ME) fixes the cache-synchronization issues on RADV with the GCN 1.0 GPUs, allowing compute queues to be enabled again. Kristóf states on GitLab that SURFACE\_SYNC on ME has been known to be problematic, but he says the hanging issues are inexplicable.

This isn’t Timur Kristóf’s first rodeo; the same month last year, he was responsible for a 30% performance boost for the GCN 1.0 and 1.1 GPUs by migrating them to the more advanced AMDGPU Linux kernel driver. Unlike the obsolete Radeon kernel driver, AMDGPU supports RADV natively, an important driver that opens up the use of DirectX-to-Vulkan translation layers such as DXVK and VKD3D-Proton. These translation layers are what make Windows games that aren’t natively on Linux playable.

Kristóf and Valve’s Linux Open-Source Graphics Driver Group are doing this to support the growing SteamOS Linux distro used in the Steam Deck and Steam Machine. However, the update doesn’t only benefit SteamOS and its devices; it’s available to all Linux users who can make use of the drivers, making it a big win for the open-source community.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Jhet Borja](https://cdn.mos.cms.futurecdn.net/niBNJTDN6c99Ri7HD5zNZ8-140-80.png)

Jhet Borja is a serial hobbyist who was taking apart toys from childhood and sketching inventions. He now loves doing DIY projects ranging from designing custom 3D-printed parts, building PCs and keyboards, all the way to woodworking. If he's not getting his hands dirty, he's probably brainstorming his next project.

* Its good to see that some people love their craft. Also goes to show that there is life in old tech if people can be bothered to optimise it Its all to easy to simply brute force performance with higher clocks, more ram etc.. rather than clever tweaks.Reply
* Flayed said:There is a missing F in SURACE\_SYNC in the 3rd paragraph. Surprised people still game on such old cards.Actually, GCN 1.0 and 1.1 cards came out a lot longer than pointed by the article : 4 GB R7 370 cards do make use of the patch, it was also used for entry level laptop graphics as late as 2015, going by TechPowerup's database : the Radeon R7 M260X is marked as having been out in december 2015.  
  Official Windows driver support ended in 2020, with the latest update (security one in Legacy package) being in 2022.  
  On Linux, these cards just gained Vulkan 1.3 support (with enough extensions to ensure that they can still run DXVK), have working shaders-based RT emulation (tested, working, slow as heck but still) and with enough VRAM, can run UE5 games in potato mode but playable. Only ReBAR is a concern, except if you can find a VBIOS for the older cards that do implement support for it.  
  Considering how expensive GPUs are, making sure such old hardware is still usable is actually quite relevant. Reply
