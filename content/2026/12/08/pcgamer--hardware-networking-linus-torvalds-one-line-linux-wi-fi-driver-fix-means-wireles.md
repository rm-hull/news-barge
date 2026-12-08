---
title: WiFi going 'tits up' in Linux? Torvalds might have just fixed that for you
source_url: https://www.pcgamer.com/hardware/networking/linus-torvalds-one-line-linux-wi-fi-driver-fix-means-wireless-no-longer-needs-a-manual-restart-when-the-firmware-goes-tits-up/
source_site: PC Gamer
source_slug: pcgamer
description: If your Linux laptop's Qualcomm Wi-Fi adapter keeps falling over, we
  may have a one-line fix.
image: https://cdn.mos.cms.futurecdn.net/r7kH7a3UqjhfFT7a798xhm-2560-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:14:31Z'
categories:
- Technology & Software
people:
- Killer
- Torvalds
locations: []
organisations:
- Ath10k
- Dell
- HP
- Lenovo
- Linux
- PC Gamer Circuit Breaker
- Phoronix
- QCA6174 Qualcomm
---

![Origami Linux on a Dell XPS 13 laptop](https://cdn.mos.cms.futurecdn.net/r7kH7a3UqjhfFT7a798xhm-1920-80.jpg)

It starts with a one-line fix for one laptop and one bit of wireless adapter hardware, but Linus Torvalds' solitary change to the Ath10k wireless driver could be of a real benefit to a swathe of Linux laptop users suffering from dodgy network connections.

Phoronix first reported on the update Torvalds added to make his own laptop's Wi-Fi connection more reliable. The fix was made for the QCA6174 Qualcomm wireless networking hardware, and has now been merged into the Linux 7.4 kernel so that others can benefit, too.

Essentially, Torvalds has just flipped one line from **.hw\_restart\_disconnect = false** to**.hw\_restart\_disconnect = true** for his particular hardware.

"I've been running this on my old Dell XPS 13 for most of a month now," writes Torvalds, "and for the first time in the years I've had this laptop, the wireless no longer needs a manual restart every once in a while when the firmware goes tits up."

It may not be the most up-to-date hardware, but that Qualcomm network adapter is still used in a whole host of hardware from 2015–2020. It was also rebadged with Killer, Dell, Lenovo, and HP branding, too, so if you have a laptop from that period there is a decent chance that's your Wi-Fi silicon.

And that means this one-line fix could really help a bunch of other frustrated Linux users who have been suffering under unreliable Wi-Fi, potentially for years, like Torvalds. If that sounds like you, then Linux's Mr. Grumpy might have just done you a solid.

![WiFi fix for a Qualcomm wireless adapter](https://cdn.mos.cms.futurecdn.net/mVnRVdcbjLtdsRV8xJe3wa-1200-80.jpg)

But if you have another Qualcomm wireless networking adapter it may or may not be of benefit. To now, Torvalds has only been able to confirm it working on his device with that specific wireless card, but it could well help.

The PC Gamer Circuit Breaker newsletter breaks down the latest PC gaming tech, and finds you the best deals on the best products

"I suspect all the ath10 cases should set this flag (or the test for it in ath10k\_reconfig\_complete() should just be deleted)," writes Torvalds, "but this is the only hardware I can actually test.

"Somebody who knows the driver better should decide if this whole restart should be made unconditional for all ath10 versions or whether the list of entries that set the restart flag should be extended, or whether it really is just a couple of special cases…"

![AMD Ryzen 9 9800X3D processor](https://cdn.mos.cms.futurecdn.net/5ryUJb6snbbQMdpHJu7i8W-140-80.jpg)
