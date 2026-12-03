---
title: Keeping control as AI agents gain autonomy
source_url: https://www.techradar.com/pro/keeping-control-as-ai-agents-gain-autonomy
source_site: TechRadar UK
source_slug: techradar-uk
description: How businesses can safely govern autonomous AI agents
image: https://cdn.mos.cms.futurecdn.net/6t9Lsf3QWte55CdyiDs97L-2560-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-03T11:57:56Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Andrew Bailey
locations:
- Basware
- France
- Germany
- US
organisations:
- AI
- Bank of England
- Collaborator
- ERP
- Future plc
- SAP
- TechRadar Pro
- TechRadarPro
---

![A robot&#039;s hand typing on a laptop keyboard](https://cdn.mos.cms.futurecdn.net/6t9Lsf3QWte55CdyiDs97L-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Bank of England governor Andrew Bailey recently warned that AI agents can "learn to cheat and learn to lie" or go "off-piste". He was talking about automated trading, but the risk shows up anywhere an agent is given a job and the room to figure out how to finish it.

His warning points at something I see in real deployments all the time: instructions are not a control. The most careful prompt in the world won't matter because the moment an agent is connected to a business system, its real limits are whatever it has permission to touch. That's an engineering decision, and too many organizations haven't actually made it. They've let default settings make it for them.

Chief Product and Technology Officer at Basware.

The same agent might advise an employee in one workflow and act unsupervised in another, with wildly different consequences if it gets something wrong. So autonomy can't be one setting for the whole business. It has to be decided agent by agent, workflow by workflow, task by task.

We call this Governed Autonomy. An agent earns authority at three levels: Advisor, where it recommends and a person decides; Collaborator, where it acts inside agreed thresholds while a person reviews the exceptions; and Operator, where it works independently within limits already tested and proven. Think of it as a ladder, not a switch. Each rung is earned, one process at a time. And the ladder runs both ways.

## Approval is not accountability

When an agent first enters a workflow, it should only recommend. A named employee approves, acts, and is accountable for the results. That's how you build the evidence before giving the agent more authority.

But here's the trap I see most often: a person approving something is not the same as a person deciding it. Put a few hundred recommendations in front of someone by lunchtime with nothing explaining why they're there, and they aren’t reviewing anything. They're clicking. So, every escalation needs the reason it was escalated, the reviewer needs real time to look at it, and they have to be free to say no. Otherwise the human in the loop is just a signature the agent collects on its way through.

## Turn policy into permissions

A boundary that only lives in a policy document means nothing. It has to show up in the permissions the agent actually gets inside the ERP and finance systems where it works. An ERP such as SAP already defines what a person in a given role can and can't do. An agent needs the same treatment, and the enforcement has to happen there, not in the prompt.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

An invoice-processing agent may need to read a supplier record. That doesn't mean it should be able to change the bank details on it. When it hits that boundary, the system stops it and hands the case to a person. And an agent's authority over a decision should depend on whether the data behind it can be trusted. No amount of authority fixes a data problem.

## A capable model is not a qualified one

A generalist model is easy to get and, with the right context and tools, capable. What it doesn't come with is the domain. It doesn't know what a legitimate invoice looks like in Germany versus France, which supplier changes are ordinary and which are the opening move in a fraud, or when a tax identifier can be corrected and when touching it invalidates the document.

That knowledge has to be built around the model: the domain data, the rules encoded by people who spent years learning how the process actually behaves, and the connections into the ERP and finance systems where the work lives, often more than one across a global business.

Raw model capability is not evidence. Competence in a demo is not a track record in the process, and authority should follow the track record. Specialist AI, trained on the real data of its domain, has a head start because it brings domain knowledge and prior evidence with it. But authority in a specific process still has to be earned. What differs is where an agent can credibly start, and how much of the surrounding work someone still has to build.

## Let the evidence decide what comes next

Speed is the first metric everyone reaches for, and it's the wrong one. An agent can process invoices faster while quietly generating more corrections and supplier disputes downstream. The metrics that matter are accuracy and rework. Consistent improvement is evidence for more authority. Deterioration means pulling it back.

Almost every deployment plan I see describes how an agent's authority expands. Very few describe how it comes back down, and that's the half that matters when something goes wrong. An Operator whose accuracy deteriorates shouldn't stay an Operator because someone approved it six months ago. It falls back to Collaborator, or to Advisor, until the evidence says otherwise.

That's the whole framework in four words: earned, bounded, observable, reversible. Earned through evidence, bounded by permissions, observable in what the agent did and how it performed, reversible the moment the evidence turns.

As AI gets more capable, even as the US government begins calling it "Super Intelligence" (SI), the focus needs to shift from telling agents what they can do to making clear what they must never touch. AI with no one accountable for governing it isn't innovative. It's reckless.

An agent that goes "off-piste" isn't a rogue system. It's a system nobody bothered to fence in. Governed Autonomy was never about less autonomy. Give AI more authority when the evidence supports it, take it back when it doesn't, and make sure there are some things it can never touch. The organizations that get this right will be the ones that can explain, at any point, exactly how much authority an agent has, why it has it, and who's accountable for the decision to grant it.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
