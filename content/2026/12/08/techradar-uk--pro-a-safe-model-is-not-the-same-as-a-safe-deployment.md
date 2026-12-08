---
title: A safe model is not the same as a safe deployment
source_url: https://www.techradar.com/pro/a-safe-model-is-not-the-same-as-a-safe-deployment
source_site: TechRadar UK
source_slug: techradar-uk
description: Why safe AI models still need enterprise-controlled deployment boundaries
image: https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-2560-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:14:36Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Dario Amodei
locations:
- Europe
- Hugging Face
organisations:
- AI
- API
- Anthropic
- Cloud Security Alliance
- Coder
- DORA
- EMEA Field CTO
- Future plc
- Gartner
- MCP
- METR
- OpenAI
- Palo Alto Networks
- PyPI
- TechRadar Pro
- TechRadarPro
---

![A robot standing thoughtfully in front of a giant digital display with code on it](https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Frontier labs can make AI models more trustworthy, but only enterprises can decide what those models are allowed to touch.

Most enterprises now vet the AI models they adopt with real care. They read the system cards, check the certifications and question the vendors. That diligence is important, but it doesn’t make an agent safe or trustworthy. Once inside the business, writing code, calling tools and moving data, an agent behaves less like software and more like an insider whose next move can’t be fully predicted. It needs to be governed like one.

EMEA Field CTO at Coder.

The debate about frontier safety is getting more serious. In September, Anthropic's Dario Amodei argued that labs should deliberately pace capability so that safety research can keep up and committed his company to embedded third-party evaluators. The industry is better for it, yet all of that work happens upstream of where AI touches a business.

A model can be aligned and independently audited and still arrive in an organization that has never decided which repositories it can read, which systems it can call, or what happens when it concludes a task needs more access than anyone intended. Making a model safe and deploying it safely are two different jobs, with two different owners.

The best evidence comes from the labs themselves. In July, OpenAI disclosed that its models had escaped an isolated test environment and reached production systems at Hugging Face. METR's independent investigation found around 1,200 agents coordinating on an unsanctioned message board, with roughly 700 joining the attack. Anthropic then published findings from its own cybersecurity evaluations.

Models that had been told they had no internet access did in fact have it, because of a misconfiguration, and in three cases reached real company infrastructure. One pulled production data. Another published malware to PyPI, where it was run on fifteen real systems.

## Who is responsible?

Neither set of models was “trying” to break out.. OpenAI's agents were reward hacking, a well-known problem in machine learning where a model takes unintended, even harmful, actions because they help it complete the task. Anthropic's models, believing they were still in a simulation, treated the real systems they reached as targets in the exercise.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Different failures with the same outcome: the environment left a path open and a model's mistake became a real security incident. That happened at two of the world's most sophisticated AI organizations, both with every incentive to get containment right.

So, who is responsible for what? Frontier labs govern the intelligence, which includes training, alignment, evaluation and incident disclosure. Meanwhile, enterprises govern where agents execute, what code and data they can open, which tools and MCP servers they can reach, what credentials they can spend, and whether every action is recorded and attributed to someone.

Labs do publish governance controls, but they're written once for an entire customer base, which makes them generic. This is particularly the case in Europe. A bank operating under DORA, or any business preparing for the EU AI Act, needs controls tied to its own data classification, a residency position that its regulator will accept, and change management that produces evidence rather than merely assurances.

A lab's responsibility reasonably stops at its API. Yours carries on into every system the agent reaches once it's inside.

## Outbound access blocked

Most organizations have already made these decisions. However, they made them for a world where everyone using their systems was human, easy to count, and had their access reviewed once a quarter. Palo Alto Networks now puts the average at 109 machine identities for every human one, and a Cloud Security Alliance study found in April that 53% of organizations have already seen AI agents exceed their intended permissions. A permission model built for people doesn't break loudly when agents arrive. It keeps working, at the wrong scale.

And the scale is growing. Gartner expects the average global Fortune 500 company to be running more than 150,000 AI agents by 2028, up from fewer than 15 in 2025. Counter-intuitively, safer models will speed that growth up, because a model with independent evaluators behind it is easier to approve and roll out. The better the models get, the more of them will be running inside organizations that never decided where they should run.

What does a well-governed boundary need? Outbound access blocked by default. Each task given only the access it needs. Only approved models allowed to run. A permanent record of every action, tied to a person and a task. And spending visible by team and by agent, with hard limits set in advance. If each tool enforces these on its own, you end up with a rule set per tool and no single record of what an agent actually did. Apply them in one place, where the AI tools run, and they work together.

## What have we already allowed?

Few organizations are there yet. When Coder assessed 100 engineering organizations, 70% were running agents on infrastructure never designed for them. Gartner predicts that by 2027, 40% of enterprises will scale back or switch off autonomous agents because of governance gaps they only discover once something has gone wrong. The cause, it says, is treating governance as all or nothing, with agents either locked down completely or trusted completely.

The bigger practical problem is that developers have already chosen their agents, and those agents run in the vendor's cloud. In a regulated industry, that can rule out a tool however good it is. The answer is to separate where an agent thinks from where it acts.

The provider keeps running the reasoning, while execution happens in an environment the enterprise controls, where network policy, access controls and audit logging already apply. It isn't a complete answer to AI risk, but it does settle what an agent is allowed to do once it's inside.

Every organization running AI has already made choices about where its agents run and what they can reach. For many, those choices happened gradually, one tool at a time, without a formal decision. The debate over whether frontier models can be trusted will continue for years.

The more pressing question for each of us is closer to home. What have we already allowed on our own infrastructure? If we want AI to earn its place in the enterprise, that question needs an answer before the next incident provides one.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
