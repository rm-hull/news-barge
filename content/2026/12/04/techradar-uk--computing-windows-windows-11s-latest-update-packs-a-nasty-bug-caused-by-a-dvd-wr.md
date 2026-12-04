---
title: '''Affected devices might restart repeatedly'' or may not boot at all: Microsoft
  admits Windows 11''s latest update has a nasty bug — here''s how to avoid boot failures'
source_url: https://www.techradar.com/computing/windows/windows-11s-latest-update-packs-a-nasty-bug-caused-by-a-dvd-writer-driver-heres-how-to-check-if-you-might-be-affected
source_site: TechRadar UK
source_slug: techradar-uk
description: Microsoft has provided a workaround, and it's implementing a full fix
  — although I worry it won't be ready for the December update next week.
image: https://cdn.mos.cms.futurecdn.net/b4BaqDTfZg32izULhgfJ2T-2000-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:45:53Z'
categories:
- Technology & Software
people:
- Reddit
locations: []
organisations:
- Corel
- Microsoft
- Razer Blade
- Roxio
---

![Person using a PC looking frustrated as their system fails to boot](https://cdn.mos.cms.futurecdn.net/b4BaqDTfZg32izULhgfJ2T-1920-80.jpg)

* **Windows 11's latest preview update has a boot failure bug for some PCs**
* **It's rare, though, in that it only affects those with old disc burning apps**
* **Still, given the seriousness of the glitch, it's worth checking to make sure you won't be hit**

There's a nasty bug with the latest Windows 11 update that's worth being aware of, as it can mean your PC fails to boot.

Microsoft highlighted (hat tip to The Register) this latest known issue via the Windows release health status dashboard, and it pertains to the most recent preview update, which emerged at the end of November. Remember, this is an optional update, so not everyone will grab it by any means — but if you're tempted, it's vital you check out the lay of the land on your system first.

The problem is with PCs that have virtualization-based security (VBS) enabled, along with certain disc-burning software installed. As Microsoft notes, it affects devices which have Adobe Photoshop Elements 9 or older versions of Roxio or Corel apps.

Those are very specific disc-burning apps, and they're old, too, so this won't affect many Windows 11 users; but as noted, if you do happen to fall into this category (with VBS also turned on), the side effects of the bug are very nasty. Your PC may fail to boot — either falling over at the Windows logo, or going straight into the Windows recovery environment — or the system might restart repeatedly.

So how do you avoid this happening? Fortunately, the remedy is pretty simple, and the glitch is caused by Windows 11 failing to load a system driver for DVD writers. If you've got the above media-burning apps installed, check for that driver by searching your system for 'PxHlpa64.sys'.

When located, right-click on this driver file, choose 'Properties' and then 'Details' to see the driver version. If the version is 3.1.16 or earlier, then you'll need to update this driver to avoid the bug.

All you need to do is update the relevant software to the latest version, and it'll bring the driver with it. It's likely that if you have an old driver, you may not have run the relevant Adobe, Roxio or Corel app for a long time — you may even have forgotten it exists. In this case, it's probably wise to uninstall the software and then ensure the driver has been removed, Microsoft advises (it may be nuked with the uninstallation, but you'll want to make sure of that).

Sign up for breaking news, reviews, opinion, top tech deals, and more.

If you've already been hit by this bug, and your PC isn't booting, Microsoft provides a workaround in its advisory, though it's a slightly knotty resolution that involves the command prompt.

Interestingly, this is apparently not the first time this driver has caused chaos with Windows 11, as there's a report on Reddit from a couple of years back about issues caused by PxHlpa64.sys.

## Analysis: so what about the December update?

![girl using laptop hoping for good luck with her fingers crossed](https://cdn.mos.cms.futurecdn.net/mszszuQdPWYRLw8JSzLBcG-1200-80.jpg)

While this bug is just affecting those who have installed the latest preview update, bear in mind that this beta release soon becomes the full update for December — and in fact that patch arrives early next week.

This means Microsoft will have to work quickly on the problem to implement a fix in time for the December update.

On the subject of that fix, the company informs us: "Microsoft is working on a resolution for this issue, which is planned to be released in the coming days. More information will be provided when it becomes available."

The "coming days" is cutting things fine, given there are only four days left before the December patch arrives now. And it always makes me nervous if there's a need to rush out a fix like this, for obvious reasons.

All of which is to say that if you have a PC with this software installed, prepare yourself for the December update — and look out for this fix. Even if it is implemented on time, I'd be wary about immediately grabbing the next patch for Windows 11, and I'd consider waiting for a short space of time to see how others fare with the December update.

Yes, you will miss out on getting the latest security fixes for your PC in the timeliest and most ideal manner, but with a more serious bug like this one lurking about, I'd say a wait-and-see approach is likely the wisest move, at least initially.

![An Apple MacBook Air against a white background](https://cdn.mos.cms.futurecdn.net/LocVgRosBUWfJzDitFzhKR-140-80.png)

➡️ **Read our full guide to the best laptops1. Best overall:**Apple MacBook Air 13-inch M4** 2. Best budget:**Asus Chromebook CM14** 3. Best Windows 11 laptop**Microsoft Surface Laptop 13-inch** 4. Best gaming:**Razer Blade 16** 5. Best for pros**  
MacBook Pro 16-inch (M4 Pro)

*And of course, you can also follow TechRadar on* **YouTube** *and* **TikTok** *for news, reviews, unboxings in video form, and get regular updates from us on* **WhatsApp** *too.*
