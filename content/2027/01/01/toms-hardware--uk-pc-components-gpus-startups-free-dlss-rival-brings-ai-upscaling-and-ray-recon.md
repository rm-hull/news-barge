---
title: Free DLSS rival brings AI upscaling and ray reconstruction to Nvidia, AMD,
  and Intel GPUs — claims up to 30% speed lead over Nvidia, but only at native 4K
source_url: https://www.tomshardware.com/uk/pc-components/gpus/startups-free-dlss-rival-brings-ai-upscaling-and-ray-reconstruction-to-nvidia-amd-and-intel-gpus-claims-up-to-30-percent-speed-lead-over-nvidia-but-only-at-native-4k
source_site: Tom's Hardware
source_slug: toms-hardware
description: Apex Compute adds Super Resolution and Ray Reconstruction to its free
  DLSS alternative for Nvidia, AMD, and Intel GPUs.
image: https://cdn.mos.cms.futurecdn.net/xLSuZ5PiA8Xhput6cfMMUd-1920-80.webp
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T17:20:03Z'
categories:
- Technology & Software
- Hardware
people:
- Ray
- Shane Downing
- Tom
locations: []
organisations:
- AI
- AMD
- ANR Ray Reconstruction
- ANR SDK.Delivering
- Apex Compute
- DLAA
- DLSS
- Get Tom's Hardware
- GitHub
- Google News
- Intel GPUs
- Nvidia
- Preset F
- Preset M
- RX
- Shane Downing
- Tom’s Hardware
---

![A red sports car on a city highway in Cyberpunk 2077, upscaled with Apex Neural Rendering](https://cdn.mos.cms.futurecdn.net/xLSuZ5PiA8Xhput6cfMMUd-1920-80.webp)

Apex Compute, a chip startup, has released AI upscaling and ray reconstruction for its free DLSS alternative, Apex Neural Rendering (ANR). Both features run on Nvidia, AMD, and Intel GPUs, while Nvidia still officially limits DLSS to its own RTX cards. Apex Compute claims its upscaler is up to 30% faster than Nvidia’s DLSS Super Resolution, with better image quality to boot, but that gain only shows up in one mode, when the game already renders at native 4K; no other mode shows more than a 6% lead.

> Today we're launching ANR Super Resolution, ANR Ray Reconstruction, and the ANR SDK.Delivering up to 30% faster performance and higher-quality rendering than NVIDIA DLSS Super Resolution, and up to 10% faster performance than DLSS Ray Reconstruction.Built for DirectX 12 and… pic.twitter.com/6Nd47wxdIVDecember 30, 2026

Super resolution is a feature that renders a game at a low resolution before using AI to rebuild a sharper, full-size image. Ray reconstruction, on the other hand, cleans up the remnant noise of ray tracing and can upscale in the same step. ANR first launched in November with only frame generation — this inserts AI-created frames between rendered ones — but as of Dec. 30, it has added the other two, so it now has counterparts to all three.

![A path-traced street in Cyberpunk 2077 with sunlight across the sidewalk, processed with ANR Ray Reconstruction](https://cdn.mos.cms.futurecdn.net/bnPUSBvGcFo9oszXMxuHKC-1200-80.webp)

The technology works because a game with DLSS already prepares the data an upscaler would need, such as a low-resolution image, depth, and motion; ANR effectively takes DLSS’s place, using the same data. To install ANR, you have to run Apex’s installer for the game’s folder and enable DLSS in the game. For AMD and Intel cards, a bundled version with OptiScaler, a free tool that redirects DLSS calls, is used instead. Apex says that users should only engage it in single-player or offline games, likely because the files might trip anti-cheat.

For the 30% number, Apex only timed the AI pass, and not the whole frame, on an RTX 5090 at 4K. The gain comes from DLAA — an Nvidia mode where the AI smooths edges but does not upscale. In that scenario, ANR took only 2.21 ms per frame, while DLSS required 2.83 ms. With upscaling, the Ultra Performance mode is 6% faster, the Quality and Balanced modes saw a 2% lead, and Performance actually saw a decline of 1%.

In the best case, then, improvement is 0.62 ms per frame, which would, in theory, take a game from 100 FPS with DLSS to roughly 107, not the 130 you might expect. In modes that actually upscale, the upscaler’s improvement is reduced to 0.05 ms per frame at most. On the other hand, ray reconstruction improves with upscaling: ANR only leads by 1% at native 4K, but gets 3–5% in Quality, Balanced, and Performance, and a more significant 10% in Ultra Performance, the last being the lowest-resolution mode. Check the table for a breakdown.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Processing time per 4K frame in ms, RTX 5090 (Apex’s tests) |  |  |  |  |
| Mode | Upscaler: ANR / DLSS | ANR’s lead | Ray reconstruction: ANR / DLSS | ANR’s lead |
| DLAA (native 4K) | 2.21 / 2.83 | 28% | 5.85 / 5.90 | 1% |
| Quality | 1.52 / 1.54 | 2% | 2.86 / 2.97 | 4% |
| Balanced | 1.29 / 1.32 | 2% | 2.32 / 2.39 | 3% |
| Performance | 1.06 / 1.05 | −1% | 1.80 / 1.89 | 5% |
| Ultra Performance | 0.74 / 0.79 | 6% | 1.13 / 1.25 | 10% |

DLSS currently comes in multiple AI models, which Nvidia refers to as presets. Apex tested its upscaler against Preset M in every mode, while ray reconstruction was tested against Preset F instead. Nvidia itself only makes Preset M the default for Performance mode, and there the two approaches are comparable.

For DLAA, where Apex gets its up-to-30% claim, the default is Preset K, an older and lighter model: Nvidia’s guide shows K as lighter in Performance mode, where it takes 0.87 ms versus M’s 1.05 ms, at 4K on an RTX 5090. The problem with the claim is that it’s against a version Nvidia doesn’t use by default for that mode, so a test against the default preset is needed for a proper comparison; see the table for details. The image-quality claim uses the same matchup.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

|  |  |  |  |
| --- | --- | --- | --- |
| DLSS upscaler presets |  |  |  |
| DLSS version | What it is | Nvidia’s default for | Did Apex test it? |
| Preset K | Older, lighter | DLAA, Quality, Balanced | No |
| Preset M | Newer, sharper | Performance | Yes, in all five modes |
| Preset L | Newer, sharper, slowest to run | Ultra Performance | No |

As for what cards it can run on, Apex lists the GeForce GTX 16 and RTX 20 series and newer, Radeon RX 5000 series and newer, Intel Arc, and the Steam Deck. However, the published numbers for the new features are only for the RTX 5090, which most people don’t own. Early reports from users on GitHub are a little rough, with various poor results. An RTX 2060 showed 16–17 ms just for the upscaler, which is pretty bad when a 60 FPS game has 16.7 ms for an entire frame. Check the table for a breakdown.

|  |  |  |  |
| --- | --- | --- | --- |
| Early user reports on ANR’s upscaler from GitHub |  |  |  |
| Card | Setting | What the owner reported | ANR version |
| GeForce RTX 2060 | 1440p, Balanced | 16–17 ms for the upscaler alone | 0.2.1 |
| Radeon RX 6700 XT | 1440p, Quality | 13–15 FPS, then 25 on 0.2.1; 50 with FSR 4.1.2 | Both |
| Radeon RX 5700 XT | 1080p, Quality | Failed on 0.2.0; 7.5 ms on 0.2.1 | Both |
| GeForce GTX 1650 | 1080p | Upscaler didn’t work | Not given |
| Radeon RX 9070 XT | 1440p, Quality | 2.3–2.5 ms, but not using its fastest path | 0.2.1 |

Apex responded quickly to some concerns, putting out version 0.2.1 less than 14 hours after launch, with speedups for RX 5000 and 6000 cards. The RTX 20 series slowdown remains under investigation, as the RTX 2060 results came under the newer version. RX 6000 series owners have access to FSR 4.1 as of October, so this may be less interesting there. Intel also has XeSS for AI upscaling, which works on AMD and Nvidia cards, so ANR is really just another option.

Independent tests from the November frame generation beta are split. *Digital Foundry*places ANR ahead of DLSS in* Marvel’s Spider-Man*(130.5 FPS to 124.9), but DLSS was around 10% faster in* Cyberpunk 2077*and about 4% faster in* Crimson Desert*, as measured on an RTX 5070 Ti. It also reported that ANR is the work of merely one developer at Apex, a company that is building AI chips and a GPU of its own.* Wccftech* tested the same feature, this time on an RTX 4060 laptop, where ANR averaged higher FPS than DLSS in all three games it tested, but motion was more jittery at 3x and 4x, and a mod was needed to run DLSS there — these are frame generation settings where you’re adding two or three frames for every real one, respectively. Check the table for a breakdown of results from both outlets.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Outside tests of ANR’s frame generation, average FPS |  |  |  |  |
| Game | Tested by | ANR | DLSS | Faster |
| Spider-Man (2x) | Digital Foundry, RTX 5070 Ti | 130.5 | 124.9 | ANR, by 4% |
| Cyberpunk 2077 (3x) | Digital Foundry, RTX 5070 Ti | Not given | Not given | DLSS, by about 10% |
| Crimson Desert (4x) | Digital Foundry, RTX 5070 Ti | 195.7 | 203 | DLSS, by 4% |
| Valor Mortis (2x) | Wccftech, RTX 4060 laptop | 170.6 | 153.7 | ANR, by 11% |
| Cyberpunk 2077 (3x) | Wccftech, RTX 4060 laptop | 224.1 | 218.8 | ANR, by 2% |
| The Witcher 3 Remastered (4x) | Wccftech, RTX 4060 laptop | 277.5 | 259.9 | ANR, by 7% |

The new upscaler and ray reconstruction feature have not yet been tested in this manner by a major outlet. Apex does, however, include a free recording tool, and that can run ANR and DLSS on identical game frames, as long as you provide the DLSS file. The DLSS half requires you to have an Nvidia RTX card as well. A developer kit for building ANR directly into games is also out. Apex is already working on its next feature, ANR ReLight, which is an AI relighting feature currently in development.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
