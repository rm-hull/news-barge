---
title: How far can AI coding agents go independently?
source_url: https://www.techradar.com/pro/how-far-can-ai-coding-agents-go-independently
source_site: TechRadar UK
source_slug: techradar-uk
description: There are good reasons why enterprises want more autonomous AI agents
image: https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-2560-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-03T11:56:58Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- AI
- Gearset
organisations:
- AI
- Future plc
- GitLab
- Salesforce
- TechRadar Pro
- TechRadarPro
---

![A robot standing thoughtfully in front of a giant digital display with code on it](https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

There are good reasons why enterprises want more autonomous AI agents. If an agent can take on more implementation work, that should mean teams can get more done. Engineers can have more time for difficult problems, and organizations can deliver software while they sleep.

Autonomy and speed are desirable outcomes, but aren’t the best measures of how well agents work. An agent capable of completing dozens of tasks independently isn't necessarily more advanced than one reliably handling a smaller number of jobs that create business value. The questions I’m more interested in are what work can be safely delegated to an agent, where it can operate independently, and whether autonomous agents actually make the team better at delivering software.

VP of Product at Gearset.

This matters as AI has been consistently increasing the volume of software that teams can produce for a long time, but this has caused a knock-on spike in time needed for reviews too. Sonar’s 2026 research found that developers report 42% of code is already generated or significantly assisted by AI tools. At the same time, 38% said reviewing AI-generated code requires more effort than reviewing code written by human colleagues.

As the volume of changes increases with AI-assisted development, the bottleneck is no longer at the build stage. Instead, the bottleneck moves downstream where changes start piling up in review. Producing more code is one thing. Having a reliable, automated review process that can handle the amount of changes being created is another. is another.

## More autonomy moves the bottleneck

The tension between autonomy and safety can be seen in how software teams are using AI today. According to Gearset’s 2026 State of Salesforce DevOps research, trust in AI is highest during the build stage, at 82%, but falls to 58% at release. Teams appear increasingly comfortable allowing AI to help create changes, but naturally become more cautious as those changes get closer to real users and business-critical systems.

I don’t think the answer is to slow agents down. If anything, I expect we’ll give them substantially more responsibility over time. But that creates a practical problem.

Imagine a team that normally produces ten changes that need reviewing. If agents suddenly help it produce 40, the team isn’t necessarily four times more productive. It may just have moved the queue. And if the solution to greater AI autonomy is to put a human in front of every decision an agent makes, there’s a fairly obvious limit to how far that model scales.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

So if agents are to become more autonomous, the controls around them have to scale without human headcount scaling at the same rate.

## Agents shouldn’t get a shortcut to production

Agents and humans shouldn’t have separate standards for delivering software. If one of my engineers writes a change, I don’t assume it’s correct simply because they’re experienced. Their work still goes through established controls around releasing software.

So, why should an AI agent be different? A human moving quickly can produce poor code. So can an agent. The answer in either case is a strong delivery process. That means agent-generated changes should enter the same pipeline as human-generated ones and face the same expectations around testing, review, security and approval.

The need for those controls is already becoming apparent. GitLab's 2026 research found that 84% of developers and technology buyers believe the biggest challenge with AI-generated code is governing what happens after it has been created. The identity of whoever - or whatever - created the change shouldn’t determine the standard it has to meet.

## Start with bounded delegation

There are signs that this more bounded approach is also producing better results in practice. According to Salesforce's 2026 research into agentic AI adoption, teams seeing more immediate return on investment from agents set a narrowly defined scope and had pre-established routes for human escalation.

When working on our own agent, I started with the work teams would genuinely benefit from delegating, rather than how autonomous we could make the agent. Then I asked what would need to be true for teams to trust the result.

That means giving the agent enough context to reason about a task, while putting deterministic checks and feedback loops around its work. If something doesn’t meet the required standard, it shouldn’t simply progress because the model thinks it looks right.

This is also why I like thinking about agents as teammates as a useful framework. When somebody joins an engineering team, they don’t get unrestricted access on day one. Their work gets reviewed and they receive feedback until they demonstrate that they can handle particular responsibilities. Agents should earn greater responsibility in much the same way.

## More capacity should mean better engineering

The interesting opportunity is what engineers can do with the capacity they get back.

The best software engineers are valuable because of their problem-solving skills and deep understanding of their organization. They talk to customers and colleagues, understand the business context, exercise judgement and decide whether the thing being built will deliver a solution.

If agents can take on more implementation work, engineers can spend more time doing precisely that. Producing more code isn't necessarily the goal. Better engineering is.

## Greater autonomy has to be earned

The limit to how much of the software delivery process agents can safely take on remains to be seen. Enterprises don’t need to wait for that answer. Start with valuable, well-defined work, give agents the context they need, and put the same rigorous delivery controls around their output that you would expect from an engineering team.

As agents prove they can operate reliably within those boundaries, give them more responsibility. Autonomy is the result of careful governance and consistent quality of outputs , rather than the goal in itself.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
