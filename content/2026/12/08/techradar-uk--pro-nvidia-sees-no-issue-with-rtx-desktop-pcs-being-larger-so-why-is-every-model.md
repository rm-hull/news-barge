---
title: Nvidia sees no issue with RTX Desktop PCs being larger, so why is every model
  on sale the same 150mm box instead of embracing the Steam Machine's design?
source_url: https://www.techradar.com/pro/nvidia-sees-no-issue-with-rtx-desktop-pcs-being-larger-so-why-is-every-model-on-sale-the-same-150mm-box-instead-of-embracing-the-steam-machines-design
source_site: TechRadar UK
source_slug: techradar-uk
description: A Steam Machine-sized RTX Spark wouldn't be much faster, but it could
  be far quieter for always-on AI agents
image: https://cdn.mos.cms.futurecdn.net/2RNuyPCtsgTuS4PFczhxKM-1900-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-09T03:42:38Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Darren Allan
- Feynman
- Jensen Huang
- Vera Rubin
locations:
- Cinebench
- EdgeMesa
- StorageReview
organisations:
- Acer
- Asus
- CPU
- DGX Spark
- Dell
- EdgeMesa N AI
- GB10
- GPU
- GR1X
- Gamescom
- HP
- MSI
- Mac Studio
- Microsoft Surface RTX Spark Dev Box
- Nvidia
- OEMs
- PC Gamer
- RTX Spark
- Stable Diffusion XL
- StorageReview
- TDP
- TechPowerUp
- TechRadar Pro
- Tom's Hardware
- USB-A
- Valve
- Windows Central
---

![Nvidia RTX Spark PC showing inside with the N1X CPU](https://cdn.mos.cms.futurecdn.net/2RNuyPCtsgTuS4PFczhxKM-1900-80.jpg)

* **Nvidia tells TechPowerUp that OEMs may build RTX Spark desktops larger than today's NUC-sized mini PCs**
* **Every model on sale from Asus, Dell, and MSI reuses the 150mm-square DGX Spark template, running the GB10-derived N1X at 140W**
* **Reviews show 140W buys roughly 5% to 25% over 80W laptops, with single-user AI inference barely moving, so a bigger box mainly means quieter, more serviceable cooling**

Nvidia has confirmed that PC makers are free to build RTX Spark desktops larger than the palm-sized mini PCs currently on sale, a small clarification with real implications for machines the company wants people to leave running around the clock.

The answer came in response to a question from TechPowerUp, which asked whether RTX Spark desktops had to stay NUC-sized, roughly the footprint of a DGX Spark or an Apple Mac mini.

According to the site, Nvidia replied that OEMs may build them in larger form factors, and TechPowerUp, in turn, extrapolated that a system could, in theory, grow as large as Valve's Steam Machine, with space for quieter, user-replaceable 80mm or 120mm fans.

## A new chip in a familiar form factor

RTX Spark, which Nvidia unveiled at Computex in June and which TechRadar has argued will improve laptops in some ways and worsen them in others, pairs a 20-core Grace CPU with a Blackwell GPU with 6,144 CUDA cores and up to 128GB of LPDDR5X unified memory. Nvidia rates it at up to 1 petaflop of FP4 AI performance, which GadgetReview rightly notes is a peak figure rather than a measure of real application speed.

Jensen Huang was characteristically grand at launch, declaring in Nvidia's Computex announcement that "The PC is being reinvented." The company is courting gamers too, and TechRadar's Gamescom hands-on came away more impressed than expected.

Laptops went on sale in October, and compact desktops from Asus, Dell, and MSI followed on November 18.

The desktop size is no accident. RTX Spark's N1X is, in essense, literally the GB10 inside Nvidia's DGX Spark. Nvidia's DGX Spark hardware documentation lists that machine at 150 x 150 x 50.5mm, with a 140W SoC TDP and a 240W external power supply.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The first RTX Spark desktops follow that template almost to the millimeter. Asus's ProArt GR1X measures 150 x 150 x 51mm, per StorageReview, the same dimensions ServeTheHome noted at Computex for Asus's existing GB10 box, the Ascent GX10. MSI's EdgeMesa N AI+ measures 152 x 147 x 53mm, and Dell's Creator Edition Desktop is 150mm square and 51mm tall at its peak.

Dell is the telling example. At Computex, it showed an XPS-branded RTX Spark desktop that, as TechRadar's Darren Allan observed, "takes a fair bit of inspiration from the Mac Studio." That machine has since been replaced by the Creator Edition, which Notebookcheck reports is only 1mm taller than a Mac mini and starts at $7,160, with 128GB as the only memory option.

The reason all of these are within spitting distance of Nvidia's reference design is simple: reusing a validated GB10 chassis is the obvious commercial play, since the tooling, thermal work, and certification already exist.

More power doesn't translate to linear performance gains either; Desktop RTX Spark systems can run at 140W continuously, compared with 45 to 80W in laptops, according to TechPowerUp. That is 75% more power than the most generous laptop setting, yet reviews show modest returns.

Windows Central found the ProArt GR1X about 5% ahead of the Surface Laptop Ultra in multi-core CPU work, up to 13.3% ahead in 3DMark, and 21.9% faster in Stable Diffusion XL, concluding that the desktop "delivers the promised uplifts over the lower-watt laptop version."

StorageReview reached a similar verdict, writing that "The cooler is worth 5 to 12 percent in sustained CPU work." Its batched LLM test, eight concurrent requests on a 27-billion-parameter model, ran 18% to 25% faster than on two RTX Spark laptops, but single-request inference landed within 6% across the whole group.

That last result matters most for the bigger-box question. Single-user token generation on a chip like this is bound largely by memory bandwidth, and a larger heatsink can't change that. Nor does TechPowerUp's report suggest a larger chassis would lift the chip past 140W, which is already GB10's rated TDP in DGX Spark. On current evidence, a Steam Machine-sized RTX Spark would run at much the same speed as a 1.15-liter one.

## A viable design offering with different kind of gains in play?

Interestingly, TechPowerUp's Steam Machine yardstick turns out to be more fitting than it first looks. According to Tom's Hardware's review, Valve rates its semi-custom Zen 4 CPU at 30W and its RDNA 3 GPU at 110W. That is arguably comparable to the 140W limit for RTX Spark desktops, so the two machines operate with near-identical power budgets in very different amounts of space.

Valve uses its extra room for comfort; the Steam Machine encloses roughly 3.85 liters, based on published dimensions, more than three times the GR1X's 1.15 liters, and fills it with a single 120mm fan and a 300W internal power supply.

TechRadar's review found it "whisper-quiet" during testing, even as the GR1X squeezes its 140W behind dual compact fans and an external power brick. It copes well, holding an 83.3°C average in StorageReview's 30-minute Cinebench loop and staying under 55dB in Windows Central's stress testing, but MSI's equally small EdgeMesa spiked to 107.3°C in the same StorageReview test.

One could therefore argue that a fair version of TechPowerUp's thought experiment, then, isn't a faster RTX Spark. It's an RTX Spark with Steam Machine manners: a big, slow fan, an internal power supply and room to service both, wrapped around a chip that can handle AI work Valve's box can't.

Extra room would also address complaints reviewers already have. Windows Central faulted the GR1X for putting every port on the rear and leaving out USB-A and an SD reader. MSI's box offers one SSD slot to Asus's two, and Asus and Dell both run from external USB-C adapters rated at 240W and 280W, respectively. None of that is a deal-breaker on a desk, but all of it matters more in a machine meant to run unattended for years.

## Don't expect a supersized Spark just yet

Permission isn't the same as a product. RTX Spark desktops already start at $4,399 for MSI's 64GB model, according to The Next Web, and $4,499 for the Asus, more than four times the price of a base Steam Machine. A bespoke larger chassis means new engineering for what is already a niche, premium machine.

The next wave is where a bigger design would appear, if anywhere. Nvidia lists Acer, Gigabyte and HP models as coming soon, alongside the Microsoft Surface RTX Spark Dev Box, though Nvidia's own blog describes the first three as mini PCs. Further out, Nvidia has shown the platform returning with Vera Rubin and Feynman generations, as PC Gamer reported from the Computex keynote. If a future chip needs more than 140W, that may finally justify a larger box.

For now, Nvidia's answer opens a door nobody has walked through: If an OEM does, you can expect gains measured in decibels and serviceability rather than frames or tokens per second. If bottom lines and compact designs are the order of the day, as they seem to be currently, you might never see a larger design materialize, at least while Nvidia's offering is rated at its current power draw.
