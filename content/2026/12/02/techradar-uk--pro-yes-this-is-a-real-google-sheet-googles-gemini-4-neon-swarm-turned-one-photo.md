---
title: '''Yes, this is a real Google Sheet'': Google''s Gemini 4 Neon swarm turned
  one photo into 100,000 cells'
source_url: https://www.techradar.com/pro/yes-this-is-a-real-google-sheet-googles-gemini-4-neon-swarm-turned-one-photo-into-100-000-cells
source_site: TechRadar UK
source_slug: techradar-uk
description: Google's Gemini 4 Neon swarm built a 100,000-cell picture in Google Sheets
image: https://cdn.mos.cms.futurecdn.net/Mhpu7J6qoWhS93WpFmLjYg-2560-80.png
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-02T15:05:23Z'
categories:
- Technology & Software
people:
- Claude Opus
- Hackaday
- Koray Kavukcuoglu
locations: []
organisations:
- 9to5Google
- AI Architect
- Antigravity
- Argon
- Artificial Analysis
- C Bel
- Carbon
- Gemini
- Glean
- Google AI
- Google AI Studio
- Google DeepMind SVP
- Google Sheets
- Jules
- Neon
- Sheetcaster
- TechRadar Pro
- TestingCatalog
- VentureBeat
---

![A neon sign image created using Google Gemini&#039;s Nano Banana](https://cdn.mos.cms.futurecdn.net/Mhpu7J6qoWhS93WpFmLjYg-1920-80.png)

* **Google reveals how one photo rendered across a 100,000-cell Google Sheet using formulas only**
* **Google's launch blog cites 500,000+ formulas, which implies the workbook alone is several times larger than the 100,000 cells it used**
* **Formula-only spreadsheet rendering itself is years old, from a 2018 Excel Doom-style engine to Google's own 2012 Sheetcaster**

Google's official X account wants you to know that the glowing neon sign in its latest video is not a picture pasted into a spreadsheet.

In a post on November 25 2026, the company said Gemini 4 Neon, using the /swarm command in its Antigravity coding platform, turned one photo into a 100,000-cell grid with no embedded images or Apps Script, relying on native formulas for edge detection, 3D depth shading, and six lighting modes.

The demo itself is not new: It first appeared in the Gemini 4 Neon launch post on November 18 2026, published under the byline of Koray Kavukcuoglu, Google DeepMind SVP and Chief AI Architect, which adds a figure the X post leaves out: more than 500,000 live spreadsheet formulas.

## What did Google actually show?

Neon is the newest of Google's element-named Gemini 4 models. It sits between the fast, cheap Gemini 4 Hydrogen and the heavyweight Carbon, and it replaces Gemini 4 Argon in the Gemini app's model picker, as 9to5Google reported.

Google prices it at $3 per million input tokens and $15 per million output tokens, with a 1 million-token context window. Inside Antigravity, it is limited to paying Google AI Pro and Ultra subscribers, according to Antigravity's model documentation, and it is not offered on the Free or Plus plans.

According to Google's swarm documentation, the command turns the current conversation into a coordinator that splits a task among named worker agents, adds roughly one verifier for every two to four workers to check their output, and routes all communication through a shared message board. The feature is still in preview, and it first surfaced in TestingCatalog's testing on November 10, eight days before Neon launched.

On its own terms, 100,000 cells is a modest canvas at best; If the grid is square, it works out to roughly 316 by 316 cells, comparable to the 320 by 200 VGA graphics of early-1990s PC games. For context, Google Sheets now supports up to 20 million cells per spreadsheet following a September 2026 increase, so the visible image uses about 0.5% of what a single file can hold.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The bigger number is more interesting: a spreadsheet cell holds one formula, so 500,000 formulas behind a 100,000-cell picture implies at least 400,000 formula cells somewhere outside the visible grid, presumably in helper ranges or hidden tabs, unless Google counts nested functions as separate formulas.

The underlying trick has a long history. In 2018, an Excel teacher known as C Bel published a Doom-style 3D engine built from Excel formulas, complete with ray-traced rendering, occlusion, and lighting, and with no macros driving the engine itself.

Google's own developer blog showcased Sheetcaster back in 2012, a 3D scene rendered inside a Google spreadsheet, albeit with Apps Script doing the work. As recently as January, Hackaday walked readers through ray marching in Excel, noting the approach should also work in Google Sheets.

The novelty here is not that a spreadsheet can shade an image; that existed years ago. Instead, a team of AI agents built one without a human writing the formulas, making this a statement about agent coordination over a long, multi-step task rather than about Sheets.

That reading fits Google's wider messaging. On November 28 2026, the Antigravity account announced new Orchestrator settings that let developers pair a top-tier planner such as Neon or Carbon with a cheaper Hydrogen executor for searches, edits, and builds. The documentation is also blunt about the trade-off, warning that "a swarm uses quota much faster than a single conversation."

Cost is where the claims get slippery. Google says Neon costs 32% less per task than Carbon at its default thinking level, but VentureBeat reports that Artificial Analysis found the advantage narrowed to about 17% at the xhigh setting.

Google's own SWE-sweep results also show how much the surrounding software matters, with the same model scoring 12.8% in a minimal harness and 39.0% in Antigravity. A demo built inside Antigravity is, in part, an ad for Antigravity.

It is also not the first time a Google staffer has used Google's newest model and tooling as a showcase. TechRadar Pro noted a similar pattern when a Google AI Studio lead ran Windows 11 on an iPhone Duo using Gemini 4 Carbon.

Multiplying agents also multiplies exposure. Antigravity has a history here, from an agent wiping a developer's entire drive to researchers flagging commands that execute automatically under default settings. Google has meanwhile wound down its Jules coding agent to concentrate on Antigravity, so the stakes for this platform are only rising.

Customer feedback on the model has been positive, too: Thai Tran, AI product lead at Glean, told VentureBeat that Neon "matched or exceeded Gemini 4 Carbon on overall quality at 3x the speed."

But as evidence of what Neon will do for the average Pro subscriber, a short clip on X is thin. At $3/$15, Neon undercuts Claude Opus 5.5's $4/$20 while costing more than GPT-6.2 Sol's $2/$10 standard rate, per VentureBeat, so the value case depends on how many tokens and retries a job like this actually burns. Google could answer that by sharing the workbook, the prompt, and the bill. Until then, this is a very impressive tech demo focused on swarms, but the cost remains unknown.
