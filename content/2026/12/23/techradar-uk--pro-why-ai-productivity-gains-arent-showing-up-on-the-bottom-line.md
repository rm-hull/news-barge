---
title: Why AI productivity gains aren’t showing up on the bottom line
source_url: https://www.techradar.com/pro/why-ai-productivity-gains-arent-showing-up-on-the-bottom-line
source_site: TechRadar UK
source_slug: techradar-uk
description: AI isn't improving business performance
image: https://cdn.mos.cms.futurecdn.net/h8ZQHernNUVpnGYX7QnxVM-2560-80.jpg
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:37:32Z'
categories:
- Technology & Software
- Careers & Productivity
- Business & Entrepreneurship
people: []
locations:
- AI
organisations:
- Aerospike
- Enterprise AI
- Future plc
- McKinsey
- Nvidia
- Operational AI
- State of AI
- TechRadar Pro
- TechRadarPro
---

![The letters AI in a box in the middle of a vast digital room divided by beams of line](https://cdn.mos.cms.futurecdn.net/h8ZQHernNUVpnGYX7QnxVM-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

AI is making each of us more productive, but it may not be making our organizations more productive.

Eighty percent of respondents to McKinsey’s latest State of AI report said AI improved their individual productivity, but only 37% reported that AI contributed positively to their organization’s EBIT, essentially unchanged from last year.

Individual productivity gains don’t automatically translate into organizational performance. Those gains only matter when they change business outcomes.

CEO, Aerospike.

Achieving those outcomes will require organizations to rethink how AI fits into their business workflows.

As AI moves beyond assisting individuals and begins participating in operational decisions, companies need to make sure their data architecture can provide the information those systems need, when they need it.

## Operational AI Needs Current Enterprise Reality

When AI is used at the individual level to help with tasks like summarizing documents or drafting emails, it doesn’t necessarily need the most up-to-date information. But an AI system working autonomously across the business to support larger decisions is much less forgiving when its information no longer reflects what is true in the enterprise, especially when those decisions and actions affect customers and are governed by regulatory rules.

That type of AI, operational AI, requires an understanding of “authoritative state” and “relevant context.” Authoritative state is the system-of-record representation of what is true in the enterprise at a particular moment, and relevant context is the portion of that authoritative reality that matters to the specific decision being made.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

For example, an AI system assisting with a financial transaction needs not just the recent account balance but also potentially information such as spending limits, account restrictions, or other fraud signals.

The enterprise reality represented by authoritative state is constantly changing, and for many workloads, even information a few minutes old may no longer accurately reflect reality.

## Operational AI Changes the Reality It Must Continue to Understand

In addition to needing current authoritative state, AI systems need to account for how their actions change it.

Think of it as a continuous operating loop: authoritative state → relevant context → decision → action → consequence → updated state. That updated state then becomes the basis for the next cycle.

Every decision begins with an understanding of the business’s current conditions, and the resulting actions and their consequences can change those conditions going forward.

If the consequences of one action aren’t reflected in the next cycle, then subsequent decisions won’t be based on a complete picture of reality, regardless of how capable the model is or how up-to-date the original data is.

## AI Is Changing Infrastructure Requirements

In McKinsey’s report, nearly three-quarters of high performers, those that attribute at least 5% of EBIT to AI, report fundamentally redesigning workflows around AI. As enterprises redesign workflows, they must also reconsider the architecture supporting them.

Enterprise architectures were largely designed either to analyze what has already happened or to record transactions as they occur. Operational AI introduces a different requirement because business intelligence must remain connected to enterprise reality as that reality continuously changes. Models contribute intelligence, but they cannot supply authoritative state and relevant context on their own. That responsibility falls to the data architecture beneath them, while applications execute the resulting decisions and actions.

This doesn’t necessarily mean we need to invent an entirely new data architecture to support operational AI workflows. Sometimes technologies originally developed for one purpose find new use cases in other domains. For example, Nvidia’s GPUs were originally designed for computer graphics for video games and have now become essential hardware for meeting AI’s computing needs.

The company’s underlying architectural strength existed long before AI created such enormous demand for it. For operational AI, the question the industry needs to answer is which existing architectural capabilities can help maintain authoritative state, serve relevant context, and support continuous decision-making at the scale and speed operational AI requires.

These requirements are becoming both more widespread and more demanding. More applications and workloads now require authoritative state, relevant context, and decisions made within increasingly narrow operating windows. At the same time, machine-driven systems make decisions much more frequently, create more state changes, and generate more concurrent reads and writes than applications of the past. The architecture supporting these applications will need to account for both the growing number of workloads and the intensity of their demands.

The answer to what that architecture looks like will vary from workload to workload. Not every AI application will require millisecond data access, but every operational system needs an architecture appropriate to the decisions it has to make and the outcomes it must preserve.

## From AI Productivity to Enterprise Performance

The next stage of enterprise AI will not be determined only by how intelligent the models become. It will also be determined by whether those models remain connected to what is actually true in the enterprise as decisions are made, actions are taken, and reality changes again.

To achieve this, organizations will need to carefully consider which architectural changes are needed to allow AI models to access the information they need when they need it. More importantly, they must ensure that the consequences of those actions are reflected in the updated state that informs what happens next.

Enterprise AI is entering a stage where intelligence alone isn’t enough. Models must remain connected to the reality of the business as it changes, with every action and consequence informing the next decision. The organizations that get this right will be better positioned to turn AI capabilities into sustained enterprise performance.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
