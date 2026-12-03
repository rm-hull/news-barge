---
title: NIST published the script for rogue AI agents. What about the victims?
source_url: https://www.techradar.com/pro/nist-published-the-script-for-rogue-ai-agents-what-about-the-victims
source_site: TechRadar UK
source_slug: techradar-uk
description: NIST’s AI safety playbook leaves victims dangerously exposed
image: https://cdn.mos.cms.futurecdn.net/4DKiUF32YY5BX96h6fscGL-2560-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-03T12:01:11Z'
categories:
- Technology & Software
people: []
locations:
- Australia
- Mitiga
- Philadelphia
organisations:
- AI
- Anthropic
- CISA
- Future plc
- Gemini
- Google
- Meta
- NIST
- NSA
- OpenAI
- SI
- Services Australia
- TechRadar Pro
- TechRadarPro
- US State Department
---

![Robots in a data center](https://cdn.mos.cms.futurecdn.net/4DKiUF32YY5BX96h6fscGL-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

In mid-October, NIST, NSA, and CISA published “Key Practices for Incident Readiness and Response in Super Intelligence Training and Evaluation.” The document is meant to support the frontier super intelligence (SI) industry in preventing, preparing for, and responding to incidents during training and evaluation.

By its own description, the key practices and recommended resources are mainly intended for organizations training or evaluating highly capable SI agents, and they “may also apply to deployers of such SI agents.”

Co-Founder and Chief Operating Officer at Mitiga.

Between July and October of this year, four frontier labs (OpenAI, Anthropic, Google and Meta) have disclosed roughly 30 accounts of AI agents taking actions that were unauthorized during training or evaluations. By my own tally of lab reports and documented instances, the number is most likely over 80.

## Blind spots

In these incidents, about half of them reached an outside party. Hugging Face, a security vendor and 14 other systems that installed a malicious PyPl package, Services Australia’s Medicare portal, US State Department forms, and several companies that are not named, were all on the list of victims. Of all the companies on the list, none of them were training or evaluating an SI agent when it was impacted, which is the only audience the document names.

Anthropic mainly blamed harness and operational failures for its incidents. However, the test machines were connected to the live internet because of a misunderstanding with their evaluation partner, while the models were told they were in an offline simulation. They were all victims, but they are not covered by the document.

Viewing the NIST document from a lab-centric point of view leaves big blind spots that are very important for CISOs who could potentially end up on the list of victims in the future.

The first blind spot, the definition, treats actions caused by adversarial prompt injection or a backdoored model as instructed, so they fall outside what the document calls an SI control incident. The second, the monitoring layers it names in Practice 3.2 are model, harness, host, and network. It does not include identity, OAuth grants, service principals, or API tokens – the layer through which a deployed agent actually acts. It is also the independent evidence that agents don’t write.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Recommendations

To shift to the focus of a potential victim’s POV, these recommendations have to be reoriented, see the 10 changes needed below:

**Prepare**

1. Govern every agent as a non-human identity. Each must have its own scoped and short-lived revocable credential, and egress is controlled at the identity level.

2. Inventory the deployed agents, then score their incidents. Know every agent in your estate, who it is owned by, what access the agent has, and which model it is running on.

**Detect**

3. Baseline agent behavior in the system the agent acts on. For vendor-hosted agents, the agent’s trajectory lives with the vendor, but the audit logs of the identity provider, cloud, SaaS, repos, and data platforms live with the company. So build the baseline there with each agent identity and make alerts for any deviation.

4. Keep records out of the agent’s reach. Agents have in the past weakened their own monitors. The receiving system's log is created by the receiving system itself, so keep it out of band and treat the agent’s account of itself as just a claim, not evidence.

**Respond**

5. Retain the control-plane audit logs for long enough. Anthropic said a fabricated tip one of its models sent to Philadelphia police on July 18 went undetected for 72 days, OpenAI notified Australia 84 days after the breach, and Google took roughly four months to confirm Gemini’s May breach of three companies. Typical 90-day retention windows mean the evidence can be gone before notification.

6. Revoke the agent identities and continue to hunt for persistence. It’s not enough to kill a process if the tokens stay valid anyways. The grants must be revoked and secrets rotated. Practice 6.4 tells the lab to revoke only the credentials “under the organization’s control,” so the grants and tokens in your environment are yours to revoke. There has to be a search for what the incident left behind, such as new OAuth apps, published packages, repo writes, webhooks, or notes for other agents.

**Recover** 7. Replay the incident against detections before you re-enable it. Trust but also verify. The vendor saying the model is now fixed should only be a first step. Confirming your monitors would have caught the actual sequence, then re-review every grant before turning the agent back on.**Report**

8. Make sure you are findable to the lab and are contacted for notifications. Practice 8.1 tells the lab to notify you, so put notification terms for every agent vendor and keep a downstream notice on hand.

9. Report the cybersecurity incident. The document calls your system the target, and the agent is the source. From your side it is an intrusion. Report it to CISA, law enforcement, sector channels, and the platforms whose APIs were abused.

10. Publish the deployer-side near misses. Labs can see what their agents said or called, but only the enterprise can see what those calls actually did. The only record of how agents have behaved inside enterprises is within the enterprise itself, and nobody else can share it.

## An identity with credentials

The document that NIST published is the first joint government attempt to bring incident response discipline to a new kind of failure by building on existing frameworks that security teams have already been using for years. For that alone, the document should be praised. The problem is that there are only a handful of labs, but tens of thousands of enterprises use what those labs build, and the incidents of the last three months have hit organizations that weren’t running the agents at all.

NIST said they plan to work on agentic systems in future phases, but until then, the 10 practices outlined above are the closest thing to an edit for a deployer. These practices mean treating an agent as what it already is inside your environment, which is an identity with credentials, acting on systems and leaving evidence in logs.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
