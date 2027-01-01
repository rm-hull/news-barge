---
title: Open-source driver supports using Nvidia and AMD GPUs with Apple M4 — Windfall
  Metal driver demoed pairing MacBook Air M4 with RTX PRO 6000 eGPU, rivaling M5 Ultra
  Mac Studio performance in some workloads
source_url: https://www.tomshardware.com/uk/pc-components/gpu-drivers/open-source-driver-supports-using-nvidia-and-amd-gpus-with-apple-m4-windfall-metal-driver-demoed-pairing-macbook-air-m4-with-rtx-pro-6000-egpu-rivaling-m5-ultra-mac-studio-performance-in-some-workloads
source_site: Tom's Hardware
source_slug: toms-hardware
description: A sleek Apple MacBook Air M4 has been accelerated to compete with heavyweights
  like the M5 Ultra Mac Studio using a USB4 eGPU and Jeff Geerling’s Windfall driver.
image: https://cdn.mos.cms.futurecdn.net/78nQRPN38CpGwXFEezfsrB-2560-80.jpg
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T17:21:31Z'
categories:
- Technology & Software
- Hardware
people:
- Jeff Geerling
- Mark Tyson
- QuarterSwede
locations:
- Windfall
organisations:
- AMD
- Apple
- Arm
- GPU
- Geerling
- Get Tom's Hardware
- Google
- LLM
- LM Studio
- Llama
- M4 Max Mac Studio
- M5 Ultra Mac Studio
- MacBook Air
- Mac’s System Integrity Protection
- Nvidia
- Pectin
- Polaris
- Project Malum
- RAM
- Raspberry Pis
- SIP
- Tom's Hardware
- USB4
- Windfall
---

![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/78nQRPN38CpGwXFEezfsrB-1920-80.jpg)

A sleek and affordable Apple MacBook Air M4 has been accelerated to compete with heavyweights like the M5 Ultra Mac Studio and M4 Max Mac Studio. All that was needed was a USB4/Thunderbolt eGPU (and supporting hardware) and Jeff Geerling’s Windfall, which is a modern Metal AMD/Nvidia driver for macOS on Arm. In tests shown off by Geerling, his slim and light MacBook Air M4’s LLM performance was accelerated from 47 to 221 tok/s, and a Blender render time was cut from 60 to 7 seconds using the eGPU rig with a beefy Nvidia RTX PRO 6000 slotted in.

Windfall is an interesting solution that could eventually give aspiring Mac creatives a lot more flexibility with their hardware path. Geerling suggests that up-and-coming professional content creators might not be able to afford something like an M5 Ultra Mac Studio or M4 Max Mac Studio with oodles of RAM at the beginning of their careers. But with a usable eGPU driver, they don’t need to cope with a massive outlay up front. Like the video host, they could get a more modest consumer-level Mac, and lean on a GPU of their own choice to “accelerate compute like crazy.”

We’ve already let the cat out of the bag regarding performance in the intro. But to recap a little more thoroughly, Geerling used Llama 3.2 3B in LM Studio for an indicative before-and-after LLM processing benchmark. Using a prompt requesting a 10,000-word essay on horological history using the regular MacBook Air M4 resulted in text generation at 47 tok/s. Next, using the same prompt and the eGPU plus Windfall driver, Geerling recorded a breathtaking 221 tok/s, plus some coil whine…

The Blender test comparisons rendered the same scene twice on either hardware configuration. The second result recorded (in seconds taken, lower is better) was used to avoid initialization lag, etc. This time, the baseline MacBook Air M4 performance was 60 seconds, but the eGPU-accelerated machine only took 7 seconds for the scene render.

There are lots more benchmark tests, configurations, and results on the Windfall driver homepage. It was actually good to see that vkQuake on the Air packing the eGPU ran at 636 FPS, which was the top score of all and a full 100 FPS better than the M5 Ultra Mac Studio.

![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/ewVtcyjdLomxtsYCTavMVB-1200-80.jpg)
![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/Zos58pQM47GXoduZaCHGVB-1118-80.jpg)
![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/T3vKo2XqWrhChNBom6YQVB-1200-80.jpg)
![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/ewVtcyjdLomxtsYCTavMVB-1271-80.jpg)
![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/Zos58pQM47GXoduZaCHGVB-1118-80.jpg)
![Jeff Geerling&#039;s Windfall eGPU driver](https://cdn.mos.cms.futurecdn.net/T3vKo2XqWrhChNBom6YQVB-1380-80.jpg)

Let’s talk hardware now. As per the headline, Geerling has a MacBook Air M4 with USB4 (Thunderbolt 4) ports. Other essentials are an interface like the ADT-Link UT3G USB4 to PCIe adapter (there are other options), plus a PC graphics card, and a PSU capable of supporting your chosen GPU. For those who fancy AMD GPUs, Polaris to RDNA 4 cards are claimed to be compatible. Nvidia cards that have been personally tested by Geerling include the RTX 3060, 3080 Ti, A2000, A4000, and the RTX Pro 6000 shown in the video.

Unfortunately for modern Mac users, eGPUs are currently officially off the menu. But with the above hardware all plugged in and powered up, now it is time for the Windfall driver to step (still unofficially) up. Geerling notes there’s “a big caveat” at the current time, as Windfall needs the Mac’s System Integrity Protection (SIP) to be off during driver install. Instructions for toggling that setting are provided on the driver page. The tech tinkerer extraordinaire reckons that this kernel driver could be signed by Apple for anyone to use any GPU at some point in the future, “but that’s not the case right now.” So, basically, these security shenanigans mean Windfall is for developers and tinkerers only, for now. Use at your own risk, or on a machine/account that you have no valuable info tied to.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Recent developments mean modern macOS can run on Raspberry Pis using Pectin and Project Malum. Thus you can also test Windfall-driver-supported eGPUs on these SBCs, and you can see such configurations in the Windfall benchmarking tables. Here you can also look at eGPU configurations where a more accessibly priced graphics card has been used to boost the Mac, with examples like the RTX 3060 or RX 9070 XT.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.

* QuarterSwede said:Love the see it. Apple Silicon is very capable already. This just makes it even more so after the fact if you buy a lower end CPU.[https://en.wikipedia.org/wiki/Mac\_Mini#Apple\_silicon\_small\_form\_factor\_(2024%E2%80%93present](https://en.wikipedia.org/wiki/Mac\_Mini#Apple\_silicon\_small\_form\_factor\_(2024%E2%80%93present))  
  Base model M4/M6 Mac Minis come with Thunderbolt 4 (40 Gbps), while M4/M5 Pro Mac Minis come with Thunderbolt 5 (120 Gbps).  
  I assume there's an eGPU dock that can take advantage of more than 40 Gbps. So maybe picking up the M4 Pro is the right move. Used/refurb units are hanging around $1100-1200 on ebay.  
  Every MacBook Air I checked has 40 Gbps. Reply
