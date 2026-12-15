---
title: Why the next competitive advantage in AI won’t come from larger models
source_url: https://www.techradar.com/pro/why-the-next-competitive-advantage-in-ai-wont-come-from-larger-models
source_site: TechRadar UK
source_slug: techradar-uk
description: Why enterprise AI accuracy matters more than model size
image: https://cdn.mos.cms.futurecdn.net/6t9Lsf3QWte55CdyiDs97L-2560-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-15T12:00:19Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Claude Sonnet
locations:
- North East
organisations:
- Anthropic
- BI
- BIRD
- BIRD-Interact
- Future plc
- Google
- IT
- OpenAI
- TechRadar Pro
- TechRadarPro
---

![A robot&#039;s hand typing on a laptop keyboard](https://cdn.mos.cms.futurecdn.net/6t9Lsf3QWte55CdyiDs97L-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

OpenAI, Anthropic and Google are racing to build ever-smarter models, and enterprises are spending billions to keep up. Yet ask the newest frontier model a question about the business, like ‘What revenue did we book in the North East during the last quarter?’, and it will usually get the number wrong.

These hallucinations can be a real problem for enterprises. But the accuracy gap is now measurable. BIRD-Interact is a public benchmark that asks 600 real business questions of 22 messy enterprise databases, and it holds back the documentation that says which columns to use, so a plausible-looking number scores zero.

Of those 600 tasks, 317 have a single right answer. Writing its own SQL against the raw tables, Claude Sonnet 5 got 46% of them right.

That gap is why enterprise AI stops short of the decisions that cost money.

Chief Strategy Officer at AtScale

Once a plausible but wrong number reaches a board deck or a forecast, it costs real money to find and fix, so AI stays out of financial reporting, forecasting and operations, where the number has to be right and has to be the same every time. That’s also the ceiling model vendors hit when they sell into the enterprise.

Every enterprise already has a whole range of semantics. And that’s the problem. Revenue gets defined in the finance close, then again in Power BI, then again in a data transformation pipeline, then finally in a spreadsheet. Often those four definitions disagree, or the ones that do line up were written for last year’s business and nobody has touched them since. And the best definition is often the one locked inside a BI tool an AI agent can’t reach.

A model asked what the company booked last quarter finds four answers, picks one on the strength of a column name, and builds the rest of the report on top of it. When a business term can mean more than one thing, the model picks a definition or invents a threshold without telling anyone. Its output is a guess that reads well, but it’s still a guess.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Fixing the AI accuracy gap

Fixing this accuracy gap is a computation problem, and a semantic layer solves it. A semantic layer holds one definition of each metric and computes it the same way every time any model or agent asks for it. It turns the warehouse’s tables and joins into the terms the business already uses.

Without a layer, an agent reads the raw tables, writes its own SQL and hands back its best guess. With a semantic layer, it asks for a metric by name and the layer computes it from the definition it holds. Every AI tool then reads that same definition.

Give that same model a semantic layer between it and the database, and its score on those same 317 questions goes from 46% to 93%. Same model, same questions, same data. The only thing that changed is that the business logic was defined once, in one place the model could ask.

The weakest model in the test, once it had a semantic layer, beat the strongest model working without one. For anyone choosing a model, that’s the practical finding: context buys more accuracy than size does. These results are preliminary and haven’t been verified by the BIRD team.

## The last seven percent of enterprise AI accuracy

Seven percent of the answers are still wrong, and closing that gap takes different work. Definitions drift as the business changes, so semantics fixed once can break by the next quarter. An answer then traces back to a definition that’s now wrong, contradicts another one, or has gone stale.

Overcoming drift is the job of an accuracy flywheel: measure which answers are wrong, fix the definitions behind them, compute again, and keep each fix as a test that runs next time. It’s shared work between AI tools and the people who know what the numbers mean.

Every turn makes the layer more accurate than the last. 100% is the target, and the firms running the loop are closing on it.

## Accuracy joins uptime and security

When a model or an agent produces an answer on its own, nobody sees the logic or the data behind it. That’s the case for measuring and reporting accuracy the way enterprises already report uptime and security.

BIRD-Interact is one way to measure that, and the result is evidence an IT leader can take into a vendor conversation. Before handing a vendor a business-critical decision, ask how its model queries the data and which definitions it uses, if any.

A semantic layer is how an AI agent gets the same answer a person would, from the same definition, every time. That closes most of the accuracy gap keeping AI out of business-critical decisions.

Everyone will have the same AI models. They won’t have the same answers. The competitive advantage goes to whoever defines their business best and computes it the same way every time.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
