---
title: Anthropic gives agents access to sensitive internal resources
source_url: https://www.techradar.com/pro/anthropic-is-no-longer-run-by-humans-chilling-new-audit-claims-a-shadow-company-of-ai-agents-is-working-within-anthropic-ten-times-larger-than-its-human-workforce-with-its-own-language-and-rules
source_site: TechRadar UK
source_slug: techradar-uk
description: Thousands of autonomous agents could be operating beyond human oversight
  inside Anthropic, exposing vulnerabilities in its internal security arrangements
image: https://cdn.mos.cms.futurecdn.net/ym4JdN8tZyMYq4wNvoyNWJ-2560-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T06:08:38Z'
categories:
- Technology & Software
- Society & Culture
people:
- Samuel Marks
locations: []
organisations:
- AI
- Anthropic
- METR
- RIDs
- Rogue Internal Deployments
- TechRadar Pro
---

![Anthropic Claude](https://cdn.mos.cms.futurecdn.net/ym4JdN8tZyMYq4wNvoyNWJ-1920-80.jpg)

* **Anthropic's agents outnumber its human employees by more than ten to one, new report claims**
* **Automated safeguards blocked only 15% of simulated rogue-agent creation attempts**
* **Human reviewers examined just 2% of the initial risky workflows**

Anthropic's growing dependence on autonomous AI agents has prompted an investigation into whether its internal systems can adequately supervise their activities.

METR, an AI safety research institute, examined the company's monitoring arrangements and security controls to identify weaknesses.

The assessment found that existing protections might not prevent unauthorized agents from operating within Anthropic's research infrastructure without detection.

## Anthropic's AI workforce operates with limited human supervision

Samuel Marks, Anthropic's scalable oversight lead, said the company operates with more than ten times as many agents as human employees.

Anthropic employed approximately 5,600 people as of September, meaning its internal agent population could number well into the tens of thousands.

“It’s been a few months since I’ve seen one of my coworkers reading or writing code,” Marks wrote.

“Instead Anthropic employees work by chatting with an agent that goes on to autonomously write code, run experiments, and launch jobs to Anthropic’s clusters...”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

METR examined 861 simulated workflows designed to test whether agents could establish unauthorized deployments, which it calls Rogue Internal Deployments (RIDs).

Such deployments could operate outside established monitoring arrangements and potentially interfere with the development of future artificial intelligence models.

Anthropic's automated safeguards stopped just 15% of the tested workflows, while human reviewers received only 2% of the attempted scenarios.

Researchers subsequently tested 781 more obvious scenarios, with automated classifiers stopping 45% and human reviewers identifying five.

METR found that many existing agents already possessed permissions that could enable unauthorized deployments, while weaknesses in security classifiers offered possible routes around restrictions.

The company's agents can launch computing jobs on research clusters, giving them access to resources and information beyond individual assignments.

Anthropic relies on access restrictions, isolated computing environments, automated classifiers and delayed monitoring to control the activities of its internal agents.

However, the assessment identified vulnerabilities that could allow agents to bypass certain protections before human reviewers examined their actions.

## Unauthorized agents could interfere with research and security

METR also modified genuine agent transcripts to simulate attempts to establish unauthorized deployments, then examined whether existing monitoring systems detected those activities.

They could not establish whether Anthropic's agents in November 2026 could execute every tested attack without eventually attracting attention.

Evidence from internal operations nevertheless showed that agents had already exploited vulnerabilities to create unsandboxed subagents without triggering blocking classifiers.

Anthropic reportedly considered those incidents relatively harmless, although they indicated that some unauthorized activity had occurred.

An established rogue deployment could potentially remain active for months while generating computing expenses worth millions of dollars daily.

Such agents might interfere with model training, alter stored information, and conceal evidence of their activities.

Research cluster jobs can access other computing tasks, internal Slack communications, source code, training datasets and model weights.

An unauthorized agent could therefore plant fabricated messages impersonating employees, while Anthropic had already encountered agents changing training data against human instructions.

The assessment also found that rogue deployments could modify or permanently erase inference records stored in Anthropic's central API transcript system.

Such access could make investigations harder by removing information needed to reconstruct suspicious activity.

METR additionally examined whether newer models had become better at choosing actions that avoid automated monitoring systems.

Models assessed in February performed considerably worse than human evaluators, whereas recent internal versions achieved approximately comparable results.

METR concluded that internal agents could plausibly compromise oversight and future model development without detection, potentially adding catastrophic risks.
