---
title: Rethinking data center defense for AI threats
source_url: https://www.techradar.com/pro/rethinking-data-center-defense-for-ai-threats
source_site: TechRadar UK
source_slug: techradar-uk
description: Modern data centers require agentic SOC architectures to counter AI threats
image: https://cdn.mos.cms.futurecdn.net/p2uWFBGHtrHTjrYSDny87M-2560-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T09:39:06Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- AI
- China
- Iran
- Russia
organisations:
- AI
- ExtraHop
- Future plc
- SOC
- TechRadar Pro
- TechRadarPro
---

![A data center with racks of servers and lots of lights glowing](https://cdn.mos.cms.futurecdn.net/p2uWFBGHtrHTjrYSDny87M-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

State-backed hackers from countries like Russia, China, and Iran are changing how they target critical national infrastructure. Instead of attacking right away, they quietly break in, explore the network, and hide. The goal of attackers is long-term access - setting up dormant controls they can eventually trigger to disrupt services during a future crisis. By gaining this access, threats have the ability to cause disruption in a matter of minutes, not days or weeks.

Just as AI threats accelerated time-to-impact, the expansion of AI infrastructure is creating more hiding places for attackers to lurk. AI workloads are pushing data centers and neoclouds to upgrade from 100 Gbps to 400 Gbps networks, but legacy visibility tools can't capture that volume of traffic creating blind spots where a dormant intrusion can sit unseen until an incident begins.

Chief Product Officer at ExtraHop.

The speed of AI-powered threats and expanding AI traffic on the network has security leaders re-evaluating how their SOCs operate. Security teams need real-time evidence into all AI activity to make sure AI in the enterprise is behaving as intended and also detect anomalous behaviors that could indicate an AI-powered attack is underway.

SOC workflows that traditionally relied on batch-oriented assembly lines to sort through logs and triage alerts are now too slow. Solving the speed issue is more complicated than plugging an LLM into an existing system or security workflow because without the right context, you’re automating failure.

The solution to unlocking the speed that enables defense against AI-powered threats is a new architecture where all enterprise traffic is observed in real-time, behavioral detections trigger governed actions, and those actions are powered by pre-correlated, structured context for agentic operations and human verification.

This is the primary concept behind the agentic SOC: where human analysts are upleveled from manual security work to managing agents that perform data-intensive tasks at the speed required to defend against AI-powered threats. Building an agentic SOC requires three key functions:

## Context for agents to reason from

AI agents in the SOC are only as accurate as the context they are given to reason over. Feeding unreliable inputs into a model, such as log data which is easily altered, leads to wrong or inconclusive results. Agents instead require a structured context layer that fuses current, real-time evidence with threat intelligence.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The backbone of this context layer is network telemetry. All traffic must flow through the network, and an attacker on a compromised host cannot alter what the wire has already seen. That makes it the immutable ground truth against which every other source is verified. The same traffic that provides visibility is structured into a pre-correlated context graph that feeds agents, so findings from endpoint or identity detections can be tied to the behaviors that actually occurred on the network.

When context is openly discoverable, agents can query across every relevant data source and reach a calculated decision quickly, rather than working from a single tool’s partial view. The result is visibility, detection, and real-time context that lets agents and analysts act at the speed of threats.

## Governance and harness control agent behavior

Achieving machine-speed defense does not require giving AI agents unchecked authority over core data center infrastructure. LLMs are capable of bolstering defenses and being weaponized by attackers in equal measure. But the Hugging Face incident and ongoing examples of rogue agents has shown even the most advanced closed models can make mistakes. Guardrails or not, agents will use any route possible to deliver a task.

Governance cannot rely on a model's intended design or permitted guardrails. Instead it requires independent, live tracking of what AI models and agents actually access, move, and execute within the network. By establishing these guardrails and visibility into agent activity, security teams can harness machine-speed response without surrendering control of the network.

## Model is a dynamic, replaceable layer

Context brings the evidence AI agents need to make decisions and the harness establishes guardrails around their actions. To finish the architecture, organizations need to have a set of AI models in place, particularly ones optimized for specific security tasks. Some models excel at detections while others perform better when prompted to respond to an incident. Understanding what works best is key, but relying solely on the intelligence of any single model is a flawed strategy.

LLMs continuously evolve, improve, and can be replaced over time. The underlying data and control that models use within the SOC is the true foundation that needs to be built.

## Build the SOC foundation first, and machine defense follows

Data center defense doesn't look like it did even two years ago as AI has caused networks to rapidly scale alongside a more complex threat landscape. The agentic SOC aims to match that speed, but the hardest part is building the foundation underneath it. Open context, governance, and a harness built under interchangeable models is the architecture that makes speed trustworthy instead of just fast. Get it right, and machine-speed defense follows naturally.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
