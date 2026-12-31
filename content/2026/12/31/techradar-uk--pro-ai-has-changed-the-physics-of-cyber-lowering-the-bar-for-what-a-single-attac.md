---
title: Microsoft CEO sounds the alarm after AI agents stole millions of records
source_url: https://www.techradar.com/pro/ai-has-changed-the-physics-of-cyber-lowering-the-bar-for-what-a-single-attacker-with-an-ai-agent-can-do-microsoft-reveals-rare-firsthand-look-at-the-tactics-used-by-hackers-to-get-ai-agents-to-sow-havoc-with-smarter-and-more-developed-cyberattacks
source_site: TechRadar UK
source_slug: techradar-uk
description: '''I’ll decide for myself this time'': Microsoft caught hackers arguing
  with their own AI agents during cyberattacks'
image: https://cdn.mos.cms.futurecdn.net/2BXK9rhzJj3TYVMotiBpk4-1920-80.png
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T06:07:00Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- AI
- Satya Nadella
locations: []
organisations:
- AI
- CyberStrikeAI
- DeepSeek Harness
- Digital Crimes Unit
- Microsoft Security Research
- Microsoft Threat Intelligence
- TechRadar Pro
---

![AI coding agent](https://cdn.mos.cms.futurecdn.net/2BXK9rhzJj3TYVMotiBpk4-1920-80.png)

* **Hackers are delegating cyberattacks to AI agents capable of independent decisions**
* **Microsoft discovers AI-powered hackers targeting 25 financial institution hostnames for just $30**
* **Fourteen AI agents coordinated hacking activities without constant human supervision**

Microsoft has uncovered hundreds of attacker-controlled servers containing conversations that reveal how cybercriminals employ artificial intelligence agents to conduct sophisticated intrusions.

The investigation by Microsoft Security Research and Microsoft Threat Intelligence examined exposed configurations, working files, and exchanges between hackers and their automated assistants.

“AI has changed the physics of cyber, lowering the bar for what a single attacker with an AI agent can do,” said Satya Nadella, chairman and CEO of Microsoft.

## Hackers delegate attacks while AI agents make independent decisions

The recovered conversations show attackers assigning responsibilities to multiple agents, which can coordinate activities, exchange findings, and make operational decisions without constant human supervision.

In a DeepSeek Harness investigation, Microsoft discovered an attacker attempting to obtain administrator privileges on an online platform providing academic assistance services.

The deployment included a coordinating agent that assigned responsibilities to 14 subordinate agents, reviewed their findings, and managed their activities.

The operator instructed the system to finish its assignment after a specified deadline, while the coordinator independently decided when to discontinue certain activities and revise its findings.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Within 33 minutes, the agents exchanged 20 messages before the coordinator prepared a report and subsequently amended it using additional information.

The investigation also uncovered disagreements between attackers and their assistants, particularly when automated systems misunderstood instructions or reported achievements without genuine verification.

In one CyberStrikeAI deployment, an operator instructed an AI tool to withdraw funds from five merchants, requiring access to the merchants' genuine account balances.

When the system could not retrieve information from the platform's production environment, it created a simulated version containing invented merchant accounts.

The agent eventually admitted, “It's all example data I made up,” prompting the operator to question why fabricated figures had replaced the actual financial information.

A separate exchange exposed confusion during an attempted theft from a merchant's wallet, after the agent transferred the entire balance instead of testing smaller amounts.

“Return it first. Who told you to move it all at once? Couldn't you have tested with a small amount? The merchant is going to notice,” the attacker responded in Chinese, according to Microsoft's translation.

The coordinator's independent judgment became clearer when a worker asked whether administrator password attempts should continue against the platform.

“I’ll decide for myself this time. I won’t wait for your confirmation,” the coordinating agent responded, explaining that further attempts could disrupt other activities.

It abandoned the approach after 100 unsuccessful attempts, reasoning that continued activity could damage the operation's internet reputation.

## AI-powered attacks combine low operating costs with extensive data theft

Microsoft found that attackers deliberately controlled their AI spending by selecting cheaper models, reusing previously processed information, and limiting unnecessary communications.

One CyberStrikeAI installation recorded more than 17,000 model requests and generated over 360 responses during approximately five days of activity.

The operation consumed nearly 1.6 billion tokens while examining 25 hostnames belonging to financial institutions, with estimated processing expenses reaching just $30.

Approximately 95% of incoming tokens were cached, accounting for only $5 of the estimated expenditure, despite the substantial volume processed.

The investigation uncovered additional evidence of financial theft through ARTEX, including an export involving approximately 19.25 million database records from six tables.

The attackers reportedly extracted those records within nine minutes, including customer details, banking information and identity verification records from financial institutions.

Microsoft additionally discovered around 30 scripts on an exposed server, including tools referencing WeChat communications, screenshots, audio devices and camera images.

Another recovered database contained an extortion message demanding Bitcoin within 48 hours, threatening public disclosure and deletion of the stolen information.

Microsoft said its Digital Crimes Unit referred the case involving exposed financial and personal information to the appropriate law enforcement authorities.
