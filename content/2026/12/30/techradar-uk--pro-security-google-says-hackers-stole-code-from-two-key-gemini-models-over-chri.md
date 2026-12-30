---
title: Google says hackers stole code from two key Gemini models over Christmas —
  but it says there is 'no signs of model tampering' and user and customer data remains
  safe
source_url: https://www.techradar.com/pro/security/google-says-hackers-stole-code-from-two-key-gemini-models-over-christmas-but-it-says-there-is-no-signs-of-model-tampering-and-user-and-customer-data-remains-safe
source_site: TechRadar UK
source_slug: techradar-uk
description: A pirated Gemini 4 Hydrogen is now a real possibility
image: https://cdn.mos.cms.futurecdn.net/jkHErKeeCcwM22cip6uTEe-2560-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-30T14:09:03Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Chris Betz
locations: []
organisations:
- Attack
- Gemini AI
- Google Cloud CISO
- Google VP of Security Engineering Heather Adkins
- Hydrogen
- SEC
- Secure AI Framework
- TechRadar Pro
- US Securities and Exchange Commission
---

![Gemini logo.](https://cdn.mos.cms.futurecdn.net/jkHErKeeCcwM22cip6uTEe-1920-80.jpg)

* **Google confirms Christmas cyberattack targeting a cloud testing environment hosting Gemini AI models**
* **Hackers stole code from Gemini 4 Hydrogen and Carbon, exploiting an employee credential vulnerability**
* **Google contained the breach and reported no evidence of customer data exposure or model tampering**

Cybercriminals broke into Google on Christmas and stole code of its two popular Artificial Intelligence models, the company has confirmed.

In a brief statement signed by Google VP of Security Engineering Heather Adkins and Google Cloud CISO, Chris Betz, the company said that the attack took place on December 24 and 25, and that the miscreants broke into a standalone cloud testing environment hosting Gemini models.

There, they exfiltrated copies of code from two versions of widely available AI models - Gemini 4 Hydrogen and Gemini 4 Carbon.

## Attack reported to the SEC

The AI giant did not share many details about the intrusion itself, apart from saying the attackers “exploited a vulnerability involving an employee credential.” This ‘vulnerability’ can be many things, including a weak password, a stolen one, a flaw in the authentication mechanism, excessive permissions or an improperly configured service account, or even a vulnerability in a system that uses employee credentials.

Google said its security teams blocked the attacker’s access and found no evidence of model tampering, insider involvement, or unauthorized access to customer, user, or training data. The company also said there is no indication the attackers accessed any other models, including next-gen offerings it’s currently developing and has not yet released to the public.

“Our products and operations continue to operate normally,” Google said. “We are working with law enforcement to investigate the incident and identify the attacker.”

It reported the incident to the US Securities and Exchange Commission (SEC), too. On December 24 2026, it filed a new 8-K report containing almost identical wording to the notice posted on its blog.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Google said it’s seen a “number” of attempts to access, distill, or exfiltrate code of AI models from both its own premises, and other AI companies. In response, it started using automated detection, anti-distillation sampling, and rapid account enforcement with the layered controls of Google’s Secure AI Framework.

“Countering fast-moving adversaries targeting leading AI companies requires collective defense. We’ll keep doing our part by sharing threat intelligence, coordinating with partners, restricting misuse, strengthening our defenses, and helping to raise the bar across the industry,” Google concluded.

The stolen code has not yet surfaced on the dark web, and no threat actors claimed responsibility for the attack, or demanded Google pay a ransom in exchange for deleting the code.

## What can the code be used for?

The question now becomes - what will the crooks do with the loot? They can, for example, build a competing product based on Google’s underlying architecture, or improve their current offerings based on Google’s proprietary techniques and optimizations. They can also find security vulnerabilities in both Gemini 4 Hydrogen and Gemini 4 Carbon, using them to bypass AI safety restrictions, expose sensitive information, or to surface weaknesses in components connecting the models to external applications.

They can also develop less restricted versions of Gemini which would lack model behavior controls and safety mechanisms. Google’s AI, for example, cannot be talked into making a bomb, or a computer virus, but a pirated version might not have the same guardrails.

Cybercriminals can also use the source code to prepare more effective attacks against Gemini, including better prompt injection attacks, improved jailbreak techniques, new methods of extracting sensitive information, or means of manipulating AI agents that interact with external systems. Finally, they can simply sell it on the dark web for a profit and move on.

Much of this depends on whether they also stole model weights or not, something Google did not address in its report. Model weights are numerical parameters that encode what an AI model learned in training and as such are a critical component of any model.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
