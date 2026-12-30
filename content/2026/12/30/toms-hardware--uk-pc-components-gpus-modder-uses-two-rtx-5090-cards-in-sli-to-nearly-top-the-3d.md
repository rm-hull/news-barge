---
title: Modder uses two RTX 5090 cards in 'SLI' to nearly top the 3DMark Fire Strike
  Extreme leaderboards — modded setup leverages a pair of GPUs for a world first
source_url: https://www.tomshardware.com/uk/pc-components/gpus/modder-uses-two-rtx-5090-cards-in-sli-to-nearly-top-the-3dmark-fire-strike-extreme-leaderboards-modded-setup-leverages-a-pair-of-gpus-for-a-world-first
source_site: Tom's Hardware
source_slug: toms-hardware
description: Modder uses two RTX 5090 cards in "SLI" to nearly top the 3D Mark Fire
  Strike Extreme leaderboards — modded setup leverages a pair of GPUs for a world
  first
image: https://cdn.mos.cms.futurecdn.net/QbyMF95bfKaGuqCh73ZDsg-1920-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-30T21:18:08Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Antoine
- Bruno Ferreira
- GravityMark
- Madness
- 'True'
locations: []
organisations:
- 3DMark Fire Strike
- AMD
- Gamers
- Get Tom's Hardware
- Google
- Hall of Fame
- Madness
- Nvidia
- OC
- PC
- SLI
- Tom's Hardware
- Vulkan
---

![Asus ROG Astral GeForce RTX 5090 Dhahab OC Edition](https://cdn.mos.cms.futurecdn.net/QbyMF95bfKaGuqCh73ZDsg-1920-80.jpg)

Gamers active around 2010 might remember all the hubbub about building machines with two GPUs, in setups called SLI or CrossFireX, depending on whether they used Nvidia or AMD graphics cards. Although SLI went away in the RTX 3000 era, multi-GPU rendering pops up on occasion. Hardware enthusiast Madness just posted a tweet saying he employed two RTX 5090s and an SLI mod to "cheese" the 3DMark Time Spy Extreme leaderboards.

Madness' scores for that benchmark are 40160 and 38925, respectively, putting his setup in places #3 and #5 of the leaderboard as of this writing. The boards are littered with modded setups, and the current highest score is a configuration with two Blackwell RTX Pro 6000 cards.

> NVIDIA SLI Has been Unlocked and can be Enabled on RTX50 series GPUs! Thanks to this Unlock I was able to cheese the 3DMARK Timespy Extreme standings and score #3 in the Hall of Fame with Two RTX5090 and 14900k Huge props to the incredible guys in the OC community for making this a reality! You're awesome Link to the score: 3dm/169325865December 29, 2026

His efforts sit just behind those of Frenchman Dr. Antoine, who managed to somehow boost his cards' GPU clock to an absurd 7600 MHz, a significant step up from Madness' 6200 MHz. The RTX 5090 results are all from today, too, indicating that whichever mod was used, it's very recent, and Madness didn't reveal it.

The bigger question here, though, is what *type* of mod that was. The last card to support SLI was the RTX 3090 — the only card in the entire 3000-series to do so, too. Consumer RTX cards no longer have an SLI/NVLink bridge to directly exchange data between GPUs.

Therefore, any SLI enablement will almost certainly be done via software, leveraging the same mechanisms as standard multi-GPU setups that use the PCIe bus for data exchange — and with the corresponding performance drawbacks. For reference, a high score for just the one RTX 5090 is around 37,000, illustrating how doubling the cards doesn't necessarily double performance.

While modern software can use multiple GPUs via DirectX 12 or Vulkan's standard namesake features, it needs to be specifically programmed to do so and handle all sorts of edge cases like mismatched cards. That's the case with GravityMark, whose leaderboard was already littered with dual RTX 5090 setups.

Time Spy Extreme, however, can only use good ol' SLI or CrossFireX, features provided directly by the graphics drivers that present a pair of cards as if it were just the one. The likeliest path to success, then, is a driver mod.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Some sleuthing dug up an RTX 5090 SLI soft-mod called AFR Unlock, but according to its README file, it specifically targets the 3DMark Fire Strike benchmark, in DirectX 11 mode, and Nvidia driver version 572.83. It's possible that there's another "SLI" soft-mod out there, maybe based on this one.

The "AFR" in the name probably means Alternate Frame Rendering, a multi-GPU rendering method where one card renders even frames, and the other renders odd ones. This brute-force method is prone to timing issues and precludes VRAM pooling, but it does work.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Bruno Ferreira](https://cdn.mos.cms.futurecdn.net/ZQiPPaXaAuQ4VrVEYnnR7G-140-80.png)

Bruno Ferreira is a contributing writer for Tom's Hardware. He has decades of experience with PC hardware and assorted sundries, alongside a career as a developer. He's obsessed with detail and has a tendency to ramble on the topics he loves. When not doing that, he's usually playing games, or at live music shows and festivals.

* COMPLETE IDIOCY. for real, i've been building since i was 13 back in '97. i've done crazy mods like the pencil mod on older athlons/durons to unlock multi's, but This is just DUMB pointless. to cheese the 3dmark board, it's basically just cheating in all honesty. Your not accomplishing anything. it's not real scores. they are pointless in actual gaming. so your not achieving anything, So whoever did this. should just quite and buy a console because your not really a hardware guy, just a "mad scientist"Reply
* metalmilitia84 said:COMPLETE IDIOCY. for real, i've been building since i was 13 back in '97. i've done crazy mods like the pencil mod on older athlons/durons to unlock multi's, but This is just DUMB pointless. to cheese the 3dmark board, it's basically just cheating in all honesty. Your not accomplishing anything. it's not real scores. they are pointless in actual gaming. so your not achieving anything, So whoever did this. should just quite and buy a console because your not really a hardware guy, just a "mad scientist"  
  True. But sometimes "just because I can" or "for science!" are also valid reasons. Reply
