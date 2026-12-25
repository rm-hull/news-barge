---
title: Brand-new Android handhelds ship with up to 60% storage wear, pointing to reused
  flash in new devices — FlashScope flags Samsung UFS chips from 2021 and 2022
source_url: https://www.tomshardware.com/uk/video-games/handheld-gaming/brand-new-android-handhelds-report-up-to-60-percent-flash-wear-pointing-to-used-flash-in-new-devices-flashscope-flags-samsung-ufs-chips-from-2021-and-2022-in-anbernic-and-mangmi-devices
source_site: Tom's Hardware
source_slug: toms-hardware
description: It's not completely clear that this is a problem, so far, but it's also
  not certain that it isn't.
image: https://cdn.mos.cms.futurecdn.net/axaDcaXvvCqeP54Tabc7TF-1728-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-25T01:16:40Z'
categories:
- Technology & Software
- Hardware
people:
- Anbernic
- Mangmi
- Toms
- Zak Killian
locations: []
organisations:
- ASUS
- Anbernic
- FlashScope
- Google
- HotHardware
- Mangmi
- PC
- RG DDS
- RG476H
- Reddit
- Steam Deck
- The Tech Report
- Tom's Hardware
- UFS
- Zak
---

![A photograph of a greasy Anbernic RG DDS showing that its USB storage has 40-50% of its lifetime used.](https://cdn.mos.cms.futurecdn.net/axaDcaXvvCqeP54Tabc7TF-1728-80.jpg)

Users in the retro gaming handheld community have discovered some rather suspicious storage health readings in their new devices, raising questions about whether Anbernic and Mangmi may be reusing old NAND flash in their products. Posting on /r/SBCGaming, folks have collected reports from a handful of devices, and the data looks very much as if these vendors are selling new devices with not-exactly-new storage.

To be clear, we're talking about Android-based emulation handhelds here, not x86 gaming PCs like the ASUS ROG Ally or Steam Deck. If you weren't aware, there's a whole ecosystem of devices below those (in terms of price point), most of which are based on older smartphone hardware and run Android. They're not meant to play the latest PC games the way a ROG XBOX Ally X20 can; they're meant for emulation of older game systems.

> Discussion
>
> from r/SBCGaming

The discovery of the dubious memory originated with an owner of Anbernic's RG DDS, who used the FlashScope utility to examine the device's UFS storage health. The tool reported that its 256GB Samsung UFS chip, which was manufactured in November 2022, had already consumed 40–50% of its estimated lifetime. Another user subsequently reported 50–60% wear on an Anbernic RG476H, where its Samsung UFS 2.2 storage was manufactured in April 2021. There's at least one report of a non-Anbernic device with this curious quirk, too; Mangmi's similar Air Y Pro has at least one instance of a FlashScope reading between 30% and 50%, depending on the configuration.

To be clear, these aren't estimates of how much storage capacity has been used. UFS storage devices, like conventional SSDs with SMART data, expose health descriptors that estimate consumed NAND lifetime based on program/erase cycles, with results reported in 10% increments. That means these chips have apparently accumulated substantial write activity before reaching their current owners. A UFS chip with 40-50% of its life remaining isn't in danger of imminent failure, and in fact it may never matter. It's peculiar to say the least, though.

![A photograph of a Retroid Pocket Nova showing the FlashScope application reporting 0-10% flash wear.](https://cdn.mos.cms.futurecdn.net/o64nY5vVWr2ZbeucmxeoFQ-1200-80.jpg)

Indeed, the pattern gives the appearance of recovered or previously used flash memory being mixed into production. It isn't yet clear whether Anbernic and Mangmi are knowingly sourcing recovered components or whether those chips are entering the supply chain through suppliers misrepresenting their condition. Also, not every device has produced the same results. Some RG DDS and RG476H owners have reported the expected 0–10% wear on a new device, as have users testing devices from AYN and Retroid. That suggests that the issue isn't necessarily universal, but the substantial variation between units is concerning in its own right.

For their part, neither Anbernic nor Mangmi has publicly addressed the findings yet, but it hasn't even been a full 24 hours since the original Reddit post. Still, this isn't a great look after Anbernic announced that it was downgrading the specs of some of its handhelds earlier this year. If you have or are considering one of these devices, the original Reddit discussion and the subsequent community testing are both worth following for further updates as more owners examine their hardware.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Zak Killian](https://cdn.mos.cms.futurecdn.net/yonJziSpjzVFahKcUonJvi-140-80.jpg)

Zak is a freelance contributor to Tom's Hardware with decades of PC benchmarking experience who has also written for HotHardware and The Tech Report. A modern-day Renaissance man, he may not be an expert on anything, but he knows just a little about nearly everything.

* Hard hitting news from the geniuses at toms hardware. Chinese junk turns out to be Chinese junk. And then they ask if its a problem the junk passed off and sold as new is used and actually junk. Toms hardware was better when it had writers that were enthusiasts and not influencers. Hint: its trash and state it as such. Selling something as new that isn't, is shady.Reply
