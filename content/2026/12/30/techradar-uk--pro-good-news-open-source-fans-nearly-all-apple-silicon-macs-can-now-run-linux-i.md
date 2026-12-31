---
title: Good news open source fans — nearly all Apple Silicon Macs can now run Linux
  in some form
source_url: https://www.techradar.com/pro/good-news-open-source-fans-nearly-all-apple-silicon-macs-can-now-run-linux-in-some-form
source_site: TechRadar UK
source_slug: techradar-uk
description: From the first M1 to the new M6, most Apple Silicon Macs can now run
  Linux
image: https://cdn.mos.cms.futurecdn.net/oK9zfDyZZE3gbhvtkLq8eL-2000-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-31T06:06:22Z'
categories:
- Technology & Software
people:
- AI
- David Heinemeier Hansson
- Dj
- Hector Martin
- James Calligeros
- Michael Larabel
- Omarchy
- Ryan Murray
locations:
- AI
- Aurora
organisations:
- AI
- Apple
- Asahi Linux
- Aurora Silicon
- Blender
- M4 Pro
- Mac
- MacBook Neo
- OS
- Omacom Foundation
- Omarchy Linux
- Phoronix
- Portal
- Proton
- SuperTuxKart
- TechRadar Pro
- TechSpot
---

![Apple Mac mini (M4, 2024)](https://cdn.mos.cms.futurecdn.net/oK9zfDyZZE3gbhvtkLq8eL-1920-80.jpg)

* **Aurora Silicon's open beta installs Linux next to macOS on most Macs with M1 to M6 chips and, interestingly, the MacBook Neo**
* **In the first M6 benchmarks, Linux beat macOS in every SuperTuxKart graphics test, but macOS was faster overall**
* **AI agents sped up the work, but Asahi Linux bans AI contributions, and Aurora won't send its fixes back**

Buyers of the first M3 Macs waited about three years for official Linux support, but owners of newer models may be able to skip the line.

Aurora Silicon's public beta, launched on December 22, 2026, installs Linux natively alongside macOS.

The beta lets the OS run on most Macs with M1 to M6 chips, plus the MacBook Neo, while holding its own on performance.

## A work in progress with plenty of blank spots in play

This isn't a one-shot achievement; Asahi Linux has led this effort since its first alpha in March 2022, and its November progress report announced general availability for M3 Macs, but M4 and M5 machines could only reach a text console. Linux 7.5 is adding similarly basic support.

Aurora builds on Asahi's code, and Phoronix founder Michael Larabel had it running on an M6 Mac mini three months after it shipped. Aurora also says Portal 2 runs through Proton and that a MacBook Neo uses just 0.05W in deep sleep, or about a month of standby by TechSpot's math. Apple's macOS 27.3 update fixed a bug that limited high-end M5 Macs to one CPU core in Linux.

Phoronix's first head-to-head benchmarks used the same M6 Mac mini for both systems. Linux won every SuperTuxKart graphics test, while macOS was faster overall and led in Blender and local AI. Larabel called it "an impressive showing" for a first beta.

Aurora's public validation board listed 60% of its checks as untested on December 29, and at the time of writing, 29 of 65 Mac models have no confirmed working features, including every iMac and the Mac Pro.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Asahi covers much of the shortfall by supporting every M1 and M2 Mac and most M3 models. Across both projects, 55 of 65 models come with official Asahi support or at least one working feature on Aurora's board.

Aurora's Beta 4 notes rule out some machines for now, including the M6 iMac, the M4 Pro and M5 Pro Mac minis, and most M3 Max MacBook Pros. Roughly one in seven user-reported installs failed. Developer Ryan Murray wrote that "we can only fully support the Macs our development team has," plus any the community helps test.

Aurora leans heavily on AI coding agents, which helped produce a MacBook Neo graphics driver in roughly six weeks. The Omacom Foundation, the group behind Omarchy Linux, provides hardware, AI tokens, and funding for two maintainers. One developer working on Omarchy even pointed a MacBook at a mirror so an agent could check its own fixes.

## AI-enabled speed comes at a cost

Omarchy creator David Heinemeier Hansson said AI lets the team move at "a pace that would have seemed absurd a year ago." Larabel wrote that "never has there been hardware enablement efforts as quick to develop as now." Dj, who led Aurora's graphics work, warned against letting agents monitor each other because "in my experience, they're too easily convinced of anything."

Asahi bans AI-generated contributions on ethical and legal grounds, while the Linux kernel accepts them if a human takes responsibility. Aurora therefore bars its contributors from sending fixes to Asahi, stating that "this rule exists to protect their work from contamination by ours."

Asahi developer James Calligeros wrote in November that unfinished code had been copied without credit or "lazily rewritten with LLM assistance to obfuscate its origin." The post named no culprit, and Asahi is now moving to the stricter GPL license. Founder Hector Martin had already resigned as its lead in February 2025, citing burnout.

Asahi remains the more mature choice for M1 and M2 Macs. It also runs on M3 models, minus graphics acceleration, and its December report adds hardware-accelerated virtual machines there. Newer machines need Aurora, while M4 and MacBook Neo owners can also consider Gravity Linux.

Aurora requires macOS 27.2 or later, but users should check for known issues with their specific Mac, keep a backup, and save their work before closing the lid. If one only needs a few Linux apps, a virtual machine such as Parallels 27 is a far less risky choice.
