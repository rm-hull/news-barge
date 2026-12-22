---
title: Turns out you can boot your PC and TV with just your Steam Controller with
  this $5 DIY project
source_url: https://www.pcgamer.com/hardware/controllers/redditor-builds-usd5-board-that-wakes-their-pc-and-tv-with-just-the-steam-controller-and-you-can-build-it-too/
source_site: PC Gamer
source_slug: pcgamer
description: Just $5 to steal one of the Steam Machine's sweetest features.
image: https://cdn.mos.cms.futurecdn.net/PPeUgPLyMSJCkf7eAxhwhZ-1920-80.jpg
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-22T16:41:33Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- Fast Startup
- Steam Controller
---

Convenience is the name of the game when it comes to the Steam Machine. It's about as plug-and-play as you can get for a gaming PC. And yet one redditor has emulated one of the machine's smartest little features, the wake-up function, for just $5.

On the Steam Controller subreddit, user lxk98 shows the device in action: a simple board that communicates between the controller and the PC. In their accompanying video, they simply hit the Steam button on the Steam Controller, which wakes up their PC and TV. It's a sweet system that nabs arguably one of the best features of the Steam Machine.

Effectively, to get this working, lxk98 is masquerading their device as a fake Steam Controller puck. Their device connects to the controller like the puck, which then allows the controller to send out a Bluetooth broadcast. A home assistant picks this up, then uses it to turn on both the PC and TV. Afterward, this fake puck stops sending signals to allow the real one to connect.

You might think this adds interference or stops the controller from communicating with the PC as quickly, but by the time lxk98's PC is booted up, the Steam Controller is connected.

If you want to do this yourself, you can buy a cheap nRF52840 board, flash it via lxk98's wake setup GitHub, and hook it up to a Home Assistant with Bluetooth. You can even use a proxy for this. One thing you will need to do first is make sure your PC has Wake-on-LAN enabled. You can enable this within the BIOS; then you can check the network adapter in Windows and turn off Fast Startup too. This allows your PC to wake via Ethernet.

![A Steam Machine and Steam Controller, side-by-side in front of a TV](https://cdn.mos.cms.futurecdn.net/A6XLJq8pVfbW4j96YPVSi7-1200-80.jpg)

So far, there are some limitations, namely range. It also only works with USB power, though a low-power battery mode is planned. They also have not yet tested this function with motherboards that keep USB power while the PC is off, as the real puck may stop the fake puck from connecting.

Still, it's a neat function, and a cheap one to set up, too, assuming you have a little technical know-how. One of the things I've come to appreciate about my consoles is how easy they are to fire up and get playing.

The PC Gamer Circuit Breaker newsletter breaks down the latest PC gaming tech, and finds you the best deals on the best products

The benefit of a PC specifically for your TV is you don't need to bog it down with unnecessary software, like Windows, so being able to boot up the device and the TV and get playing in minutes really is a sweet idea. If I had a Steam Controller, this would be next on my DIY hit list.

![Gamesir G7 Pro Tri-Mode in white](https://cdn.mos.cms.futurecdn.net/oUaRp7ZZEWBSwreBe9h2oR-140-80.png)
