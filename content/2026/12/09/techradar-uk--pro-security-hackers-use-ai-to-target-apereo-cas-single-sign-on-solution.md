---
title: Hackers use AI to target Apereo CAS single sign-on solution
source_url: https://www.techradar.com/pro/security/hackers-use-ai-to-target-apereo-cas-single-sign-on-solution
source_site: TechRadar UK
source_slug: techradar-uk
description: The attack was likely done by Turkish IAB threat actors
image: https://cdn.mos.cms.futurecdn.net/JpXukHGqkZ8gapEzDQNqRW-1920-80.jpg
published: '2026-12-09T00:00:00Z'
scraped_at: '2026-12-10T09:30:32Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Apereo
locations: []
organisations:
- AI
- Admins
- Apereo CAS
- Apereo Central Authentication Service
- CrowdStrike Counter Adversary Operations
- IAB
- Initial Access Broker
- JSHell
- Python
- TechRadar Pro
---

![Concept art representing cybersecurity principles](https://cdn.mos.cms.futurecdn.net/JpXukHGqkZ8gapEzDQNqRW-1920-80.jpg)

* **CrowdStrike observed attackers targeting Apereo CAS single sign-on servers, likely exploiting an unauthenticated vulnerability to gain initial access**
* **The intrusions involved credential theft and attempted lateral movement, behavior consistent with initial-access brokers preparing networks for future attacks**
* **Researchers say AI-assisted tooling helped attackers rapidly adapt to victim environments, highlighting the growing role of AI in enterprise intrusions**

Cybercriminals were recently seen using AI to target an open-source single-sign on (SSO) solution used by large organizations. In at least three instances they were likely able to break in, stealing login credentials and trying to move laterally throughout the victim’s IT environment.

This is according to cybersecurity researchers CrowdStrike, who said they observed the attacks between October 4 and October 9, 2026. In the attacks, the threat actors took aim at two insurance firms and one logistics company which were using Apereo Central Authentication Service (CAS), a free and open-source Java SSO platform “widely deployed across enterprise environments”.

Victim companies, which were not named, did not confirm exactly how the attackers broke in, but CrowdStrike suspects they used an unauthenticated Spring Expression Language (SpEL) injection vulnerability in Apero CAS. An unauthenticated vulnerability is not the same as a zero-day, though - it is possible Apereo knew of the bug but did not manage to patch it in time.

An unauthenticated vulnerability also means it was not yet assigned a CVE, which makes it harder for vulnerability scanners and patch management programs to detect and prioritize it. We don’t know the nature of the vulnerability at this time, but here is how CrowdStrike describes it:

## Turkish artifacts

“All threat actor-issued commands spawned as children of the Java Apereo CAS process, clearly indicating the threat actor exploited a vulnerable CAS instance as an initial entry point. In one case, the threat actor re-exploited the same CAS instance using a SpEL injection in the CAS theme-resolution mechanism — an unauthenticated remote code execution (RCE) vulnerability whose characteristics closely match the CAS vulnerability disclosure on September 8, 2026.”

The researchers could not determine who the threat actors were, and no groups or individuals claimed responsibility just yet. The company did say the attackers left a few language artifacts suggesting a Turkish-speaking operator. However, if that were the case, the attackers then most likely have a day job - all incidents took place on Monday, Friday and Sunday outside of standard Turkish business hours. “CrowdStrike Counter Adversary Operations does not currently attribute this activity to a named adversary,” the researchers said.

Identity aside, they believe this was most likely the work of an Initial Access Broker (IAB). These are specialized threat actors whose job is simply to break into an organization, not steal data or drop backdoors and trojans. Once they establish a foothold in their target organization, they sell that access to the highest bidder who then deploys whatever nasties they please.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Initial access brokers

“Targeting SSO solutions creates clear downstream potential for both state-nexus and financially motivated threat actors,” CrowdStrike warns. “Follow-on activity in these cases included credential harvesting and attempted lateral movement, consistent with initial access broker operations that pre-position access for later ransomware attacks.”

CrowdStrike said all attacks were AI-powered and warned about threat actors becoming faster and more sophisticated. In these attacks, threat actors used an LLM-assisted agent to generate and run commands, adapting its approach to each target’s environment in real time. It wasn’t completely autonomous, they said, since they saw evidence of human intervention at key stages.

But each successive intrusion was more refined than the previous one, they said, and the attackers became faster, more precise, and capable of handling increasingly complex tasks. In the third attack, for example, the agent helped reverse-engineer a proprietary encryption class in under six minutes using tools already available on the compromised server.

If your organization is running Apereo CAS, CrowdStrike advises updating it to 7.3.8.3 or later, and restrict outbound access from CAS instances, maintaining egress allowlists. Admins would also do good to monitor for anomalous child processes spawned by the Java CAS process, and to consider deploying CAS instances in minimal containers with only the runtime dependencies required for operation. Interpreters such as JSHell and Python, where not operationally required, should be disabled or restricted.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
