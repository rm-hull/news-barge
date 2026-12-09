---
title: Run iOS on Windows without Apple hardware? One dev cracked the code
source_url: https://www.techradar.com/pro/open-source-project-lets-you-run-ios-on-windows-without-any-apple-hardware
source_site: TechRadar UK
source_slug: techradar-uk
description: vphone-windows is an open-source project that lets you run iOS in Windows
  – it's limited, but future iterations already promise to solve some niggles.
image: https://cdn.mos.cms.futurecdn.net/hq8dB5952PqZEJMSkKHFp-2000-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-09T03:42:36Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- AMD
- App Store
- Apple ID
- Apple TV
- Arm64
- Intel
- TechRadar Pro
- Vulkan
---

![iOS 27 installation](https://cdn.mos.cms.futurecdn.net/hq8dB5952PqZEJMSkKHFp-1920-80.jpg)

* **Run iOS on Windows with this open-source project, 16GB of memory and other compatible hardware**
* **"It is not fast and has had only a few hours of testing" – but four more versions are already in the works**
* **Some Apple restrictions still can't be bypassed, like Apple ID sign-in, App Store and iMessage**

A new open-source project, vphone-windows, now enabled users to run a full version of iOS 27 on their Windows PCs, which could be good news for cybersecurity researchers.

The software works by emulating an iPhone on conventional 64-bit processors used by Intel and AMD across most PCs, putting Apple's end-to-end protection largely to... an end?

The project runs genuine Apple software and builds on existing vphone-linux work, but its developer admits there's more to sort out with this being an early version 0.x concept.

## Windows users can now run iOS thanks to this open-source project

Its success comes from a series of systems designed to translate Apple-specific instructions into Windows-compatible ones, like QEMU for Apple's Arm64 processor and Vulkan to make sense of Metal graphics.

After downloading around 13.5GB of software from Apple and using Windows Subsystem for Linux just for setup, users can then go on to access the iOS Home Screen, apps like Settings and Safari, and widgets.

The system reportedly launches apps in 3.5 to 5 seconds and supports up to 70fps during scrolling, but the testing was conducted using some pretty hefty hardware, like an Intel i9 processor, Nvidia RTX 4080 Super graphics and 32GB of memory.

Now in version 0.5.5, the developer describes the project as early proof of feasibility:

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

"It boots and is usable on one machine. There is an installer for the emulator, but you still make the phone image yourself. It is not fast and has had only a few hours of testing."

Still, it's been through at least 11 other versions, and the developer has already set out expectations for the next four versions, focusing on running speed, faster phone creation, refining faults and adding iPad mini support. Apple TV support is also in the works.

It's worth pointing out that a virtual phone doesn't pass Apple's device checks, so some features like Apple ID sign-in, App Store and iMessage aren't likely to come.

But with the concept seemingly developing pretty quickly, it makes Apple's platforms more accessible to more security researchers, and also presents the potential for greater interoperability with support to run certain Apple software on non-Apple hardware.
