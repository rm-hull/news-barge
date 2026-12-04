---
title: If you use Photoshop Elements, the latest Windows update may bork your PC –
  here's how to fix it
source_url: https://www.pcgamer.com/software/windows/microsoft-confirms-some-pcs-arent-starting-after-the-latest-windows-update-and-gives-a-whole-string-of-commands-to-get-them-working/
source_site: PC Gamer
source_slug: pcgamer
description: Microsoft says it is working on a resolution for this problem that will
  be coming in the near future.
image: https://cdn.mos.cms.futurecdn.net/zyVbUadgdCMF66LuN3cMge-1920-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:47:45Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- Microsoft
- PC Gamer
---

![Microsoft Windows 11](https://cdn.mos.cms.futurecdn.net/zyVbUadgdCMF66LuN3cMge-1920-80.jpg)

If you are unlucky enough to have downloaded the late October Windows update (KB5127936) and also have Adobe Photoshop Elements 9, or "older versions of Roxio, Corel, or Sonic disc-burning software", there's a chance your PC is now refusing to turn on. Turns out it's not just you.

Microsoft has confirmed that version 3.1.16 of the PxHlpa64.sys driver, which is installed with any of the above programs, is running into a problem, meaning "affected devices might restart repeatedly, stop responding at the Windows logo, or open Automatic Repair or the Windows recovery screen."

If you don't yet have the latest Windows version and want to prevent this issue, you can find the driver by going to **C:\Windows\System32\drivers**, then** right-clicking on PxHlpa64**, selecting** Properties**, then hitting** Details**. Update any of the software above to update the driver, then restart your device, and you should be good to go.

![MS new BSOD](https://cdn.mos.cms.futurecdn.net/4joJctuEdHoA4pc5Q3BGPZ-640-80.jpg)

## The boot problem workaround

If, however, you have run into the problem already, Microsoft has detailed the workaround:

1. Open the **Windows Recovery Environment** by trying to boot up the pc and turning it down a few times until**Automatic Repair** pops up, then clicking**Advanced options.** 2. From here, open**Command Prompt** and type in the following command to find the drive your driver is on.
3. *for %d in (C D E F G H I J K L M N O P Q R S T U V W Y Z) do @if exist %d:\Windows\System32\drivers\PxHlpa64.sys echo ren %d:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old*4. After it finds the drive,**note the drive letter** (IE D:), then pop that letter into the following command and hit enter. This will bypass the driver and won't attempt to load it during startup.
5. *ren D[or whatever drive the driver is on]:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old*

This will allow you to boot the device, where you can then just update the driver.

Microsoft says it is "working on a resolution for this issue, which is planned to be released in the coming days. More information will be provided when it becomes available."

![Razer Blade 16 gaming laptop](https://cdn.mos.cms.futurecdn.net/YwnnY4PZ7TcCYKRYDho7VW-140-80.jpg)

Keep up to date with the most important stories and the best deals, as picked by the PC Gamer team.
