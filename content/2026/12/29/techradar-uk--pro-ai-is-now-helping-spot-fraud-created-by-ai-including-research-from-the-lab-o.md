---
title: AI is now helping spot fraud created by AI — including research from the lab
  of a Nobel Prize winner
source_url: https://www.techradar.com/pro/ai-is-now-helping-spot-fraud-created-by-ai-including-research-from-the-lab-of-a-nobel-prize-winner
source_site: TechRadar UK
source_slug: techradar-uk
description: One-person startup flags 500 published studies
image: https://cdn.mos.cms.futurecdn.net/8PUxwC4hX4bc3YwLSGjQcY-1920-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T06:58:52Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- AI
- Alexander Tsankov
- Andreas Maier
- Blacklight
- Claude
- Dan Elton
- David Baker
- Derik Kauffman
- Jed Hubbs
- NumPy
- Sholto David
- Stuart Buck
locations:
- Baker
- UK
- Zurich
organisations:
- AI
- Accenture
- Anthropic
- Blacklight Science
- GPTZero
- Harvard Medical School
- KPMG
- Metascience Observatory
- STAT
- Springer Nature
- TechRadar Pro
- TechSpot
- The Scientist
---

![AI Research](https://cdn.mos.cms.futurecdn.net/8PUxwC4hX4bc3YwLSGjQcY-1920-80.jpg)

* **Blacklight Science scanned over a million papers and flagged 500 with apparently computer-generated data**
* **It includes a 2026*Nature*paper from Nobel laureate David Baker's lab, which has apologized and remeasured**
* **Baker's team then ran its own AI review of 200+ papers and found potential concerns in three more**

A Nobel Prize-winning chemist has unleashed AI agents on his lab's back catalog after a one-person startup found computer-generated numbers where real measurements should have been.

David Baker, who shared the 2024 Nobel Prize in Chemistry, said that an AI-based review of 200+ papers had raised potential concerns about four. "As senior author, I take full responsibility for these inaccuracies," he wrote, even as one was already among 500 studies Blacklight Science flagged.

For context, no one has shown that a chatbot invented the numbers, and Blacklight isn't accusing anyone of misconduct; founder Derik Kauffman said, "It's difficult to determine intent."

## Caught by the number 42?

Random number tools start from a "seed," and the same seed always gives the same sequence. Many coders use 42, and Kauffman searched a million papers for those telltale strings. "In theory, someone could have done this years ago," he said, TechSpot reported.

Most of the work was conventional code, with Anthropic's Claude weeding out false positives. Dan Elton of the Metascience Observatory ran a similar search on a single RTX 5090. His list now stands at 417 papers, only 45 of them reviewed by a human. *Nature* put the combined mid-December total at 740 studies, less than 0.01% of those searched.

In Baker's *Nature* paper on protein cages, 441 of 450 particle sizes matched NumPy running on seed 42. He apologized, and his lab remeasured the particles by hand. How the values got in is unexplained, and he hasn't said whether any conclusions are affected.

Blacklight says the proportion of papers with this kind of data doubled in a year, and that AI tools are the likely reason. Our count of its table found 360 of the 500 papers were published in 2025 or 2026, but 57 date from 2022 or earlier, before chatbots were in wide use.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Elton speculated to *Science* that an eager-to-please model might be inventing data. That is unproven, though AI models have been caught deceiving users, and GPTZero found only five of 45 citations in a KPMG report were accurate. It also listed 31 suspect sources in documents linked to Accenture, which denied AI was to blame.

Blacklight has added notes to eight papers so far. Most cite placeholders, simulations, or plotting quirks, and none blames a chatbot. At least one paper on Elton's list is being retracted, though.

## The findings face questions too

Two of those notes correct Blacklight's own mistakes. Alexander Tsankov, whose paper was listed over what he says was an illustrative graph, called it "irresponsible clickbait science." Harvard Medical School's Jed Hubbs told *The Scientist*: "I don't like to think of it as they're finding fraud." AI researcher Andreas Maier's own search, also not peer-reviewed, found nothing beyond chance in 179 of 476 papers.

STAT reports that critics of mainstream science have seized on the findings. Integrity specialist Sholto David thinks the work was careful, but is "a little bit nervous about ringing the bell of the A.I. apocalypse."

Springer Nature says it is developing data-checking tools, and Elton told *C&EN*that such screening is "actually not that hard to implement." But anyone who skips the fixed seed is practically untraceable. "I do wonder if we'll get into a kind of arms race," Stuart Buck of the Good Science Project told* Science*.

Businesses are already in one: 71% of UK firms increased their use of AI for fraud detection in the past year, while Zurich found generative AI behind fabricated evidence in around one in five fake claims. For science, the next test is Baker's promised report, which may show whether AI was the culprit, or only the one that caught it repeatedly.
