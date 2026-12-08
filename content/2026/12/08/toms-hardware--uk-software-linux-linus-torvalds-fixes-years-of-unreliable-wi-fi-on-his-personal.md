---
title: Linus Torvalds fixes years of unreliable Wi-Fi on his personal Dell XPS 13
  with one-line patch — Ath10k driver patch now means a restart isn’t necessary every
  time the firmware breaks
source_url: https://www.tomshardware.com/uk/software/linux/linus-torvalds-fixes-years-of-unreliable-wi-fi-on-his-personal-dell-xps-13-with-one-line-patch-ath10k-driver-patch-now-means-a-restart-isnt-necessary-every-time-the-firmware-breaks
source_site: Tom's Hardware
source_slug: toms-hardware
description: Other Dell XPS and Qualcomm 802.11ac Wi-Fi hardware users may benefit
  from the fix now merged for the Linux 7.4 kernel.
image: https://cdn.mos.cms.futurecdn.net/koJXjFZnkURtK5q6yeivL8-1920-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:11:22Z'
categories:
- Technology & Software
- Hardware
- Business & Entrepreneurship
people:
- Mark Tyson
- Torvalds
locations:
- NetworkManager
organisations:
- Ath10k
- GPU
- Google
- Linus Torvalds
- Linux
- Nvidia
- Phoronix
- Tom's Hardware
---

![Wi-Fi card inside an old Dell XPS](https://cdn.mos.cms.futurecdn.net/koJXjFZnkURtK5q6yeivL8-1920-80.jpg)

Linus Torvalds has fixed an annoying Wi-Fi bug that he says has been affecting the connection stability of his Dell XPS 13 laptop for years. Apparently the issue meant that the wireless would need “a manual restart every once in a while when the firmware goes tits up.” A single-line change to the Ath10k wireless driver has resulted in a stable connection “for the last three+ weeks.” Pleased with the change, Torvalds has merged the fix for the Linux 7.4 kernel.

The Wi-Fi bug the Linux figurehead fixed wasn’t easy to diagnose. This is because when the network card firmware crashed, it reset an internal Wi-Fi sequence number, which makes incoming packets look like they are from the past and are thus ignored by the access point. “End result: everything \_looks\_ fine after the firmware restart, but no actual traffic goes through,” underlines Torvalds.

When this happened with the Dell XPS 13, the developer used to restart the Wi-Fi card manually or reboot the whole machine to recover connectivity. However, after he recently set hw\_restart\_disconnect to true, the driver now can reestablish a connection properly on its own. This fix has been tested by Torvalds for nearly a month and “it really does make a very noticeable difference,” he told other developers.

Of course, this fix should be useful beyond the confines of an old XPS 13. Phoronix notes that it will potentially benefit other wireless adapters that rely on the Qualcomm Atheros QCA988x / 802.11ac driver for connectivity. Torvalds admits he doesn’t know the scope of the fix, and reached out for input from “somebody who knows the driver better,” as the XPS 13 is the only machine in his possession that uses such hardware.

Poor Wi-Fi connectivity might be one of the worst tech reliability problems, guaranteed to make many folks testy. Who knows, this new Ath10: set 'hw\_restart\_disconnect' patch might take the edge off Torvalds’ famously cantankerous persona…



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.

* I'm not A Linux guy so please forgive me, but why would one be merging driver code with the Linux kernel 7.4? I thought drivers were drivers and the kernel is the kernel, and they talk to each other but they are separate and distinctReply
* Kind of says it all about laptop Wi-Fi on Linux: years of "it just drops sometimes" and the fix ends up being one line. It only got found because the guy with the broken laptop happened to be Torvalds.  
  I had the same random disconnects on an older XPS, and for me the workaround was turning off Wi-Fi power saving in NetworkManager. Good to see it fixed upstream instead of everyone carrying their own config tweaks. Reply
* dosmastrify said:I'm not A Linux guy so please forgive me, but why would one be merging driver code with the Linux kernel 7.4? I thought drivers were drivers and the kernel is the kernel, and they talk to each other but they are separate and distinctLinux is structured fundamentally different than Windows or MacOS.  
  Drivers are contained in the kernel itself in Linux, this is in part due to Linux's open source nature. Linux can have drivers which are separate - most notably Nvidia's GPU graphics drivers. But even there Nvidia's driver has components which are kernel modules.  
  I'm pretty sure that depending on the device, Windows does have devices which run in kernel mode. But very often drivers in Windows can run in user mode as a DLL.  
  I haven't really thought about this in a long time. Reply
