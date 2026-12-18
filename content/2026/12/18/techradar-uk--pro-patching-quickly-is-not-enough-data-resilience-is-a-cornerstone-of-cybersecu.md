---
title: 'Patching quickly is not enough: data resilience is a cornerstone of cybersecurity'
source_url: https://www.techradar.com/pro/patching-quickly-is-not-enough-data-resilience-is-a-cornerstone-of-cybersecurity
source_site: TechRadar UK
source_slug: techradar-uk
description: Cyber resilience requires patching, protected data and tested recovery.
image: https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-2560-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-18T17:42:40Z'
categories:
- Technology & Software
people: []
locations:
- IT
- Ireland
- UK
organisations:
- Future plc
- GitLab
- NetApp
- PHP
- Prepare for Recovery Prevention
- TechRadar Pro
- TechRadarPro
---

![Cybersecurity ensures data protection on internet. Data encryption, firewall, encrypted network, VPN, secure access and authentication defend against malware, hacking, cyber crime and digital threat](https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Imagine spending years building a wine collection and fitting the cellar with an impressive lock, only to find that a burst pipe has ruined the bottles just before a dinner party. The lock wasn’t a bad idea; it just wasn’t the whole plan. A few favorite bottles kept safely elsewhere could mean the difference between a minor drama and serving tap water with the cheese. Cybersecurity demands the same mindset.

Recent vulnerabilities affecting PHP and GitLab underscore the importance of disciplined software maintenance, yet no organization can guarantee that every system will be patched immediately. Data protection and rapid, reliable recovery must therefore complement prevention to strengthen cyber resilience.

UK & Ireland Technical Director, NetApp.

Although the PHP2Shell vulnerability and GitLab remote code execution flaw affected different technologies, both illustrate how quickly a vulnerability can put more than an individual application at risk.

Organizations need to know whether they are affected, assess the potential impact and apply the appropriate fix. But they also need a plan for the period before remediation is complete.

## One Vulnerability Can Disrupt the Business

Between the disclosure of a vulnerability and the deployment of a patch, IT teams must navigate operational constraints, application dependencies, and compatibility requirements. Some updates require testing or cannot be applied without risking disruption, leaving a window of exposure.

The consequences can extend well beyond the affected software. During that window, a vulnerability may provide access to servers, code repositories, or development environments, putting critical data and services at risk.

Organizations need to consider not only which software is vulnerable, but also what is left accessible if the software is compromised, and what that could mean for the wider business. For example, a compromised business application could expose customer information or disrupt an operational workload.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The level of exposure will vary from one environment to another, making it important to understand the connections and dependencies across the IT estate. Without that wider view, teams may overlook affected assets or underestimate the potential business impact.

Maintaining visibility into deployed versions, assets, and dependencies, together with regular update cycles, enables organizations to assess risks and respond faster.

Software lifecycle management should be treated as a foundational element of cyber resilience, not just routine IT maintenance. Keeping an accurate picture of software versions, tracking dependencies, assessing vulnerabilities and maintaining disciplined update cycles help organizations identify exposure and act more quickly when a critical flaw emerges.

Technical debt, ageing software, incomplete asset inventories and complex dependencies can all slow remediation, so these issues should be addressed before an incident forces them into focus.

Where immediate patching is not feasible, teams should prioritize systems according to business criticality, exposure, and data sensitivity. Temporary safeguards such as restricting access, isolating affected services, or increasing network monitoring can help manage risk while remediation continues.

Access levels should be reviewed regularly and removed as appropriate once the fix is safely applied. These steps do not replace patch management, but they do help manage exposure while teams work towards a safe and complete fix.

## Prepare for Recovery

Prevention alone cannot eliminate the possibility of a compromise. Organizations must also plan how to restore operations if their first lines of defense are bypassed. Backups that are protected from unauthorized modification or deletion, isolated from production environments, and tested regularly can limit the impact of an attack.

Having a copy is not enough. Organizations must be able to identify clean, trustworthy data, restore it within a timeframe aligned with business needs, and verify that systems can restart without reintroducing the threat.

Effective recovery also requires clear priorities. Not all data and services are equally critical. Organizations should decide which operations to restore first, how much data loss is acceptable, and who is authorized to initiate recovery.

Regular exercises help teams validate that protected copies are available, that restoration can be completed within business requirements, and that systems can be brought back online safely. They also give organizations an opportunity to refine recovery priorities before they are under pressure to make decisions during an incident.

These recovery plans depend on data infrastructure that can preserve trusted data and support its restoration. Immutable snapshots can help preserve copies. Logically isolated backups and cyber vault architectures can help separate protected data from the environments most likely to be affected by an attack. Access controls can reduce the risk of unauthorized changes, while recovery orchestration can support a more controlled restoration process.

Technology alone does not create resilience: capabilities must be configured and governed, protected copies must be available, and teams need to know how to use them.

## Prevention and Cyber Resilience Go Hand in Hand

Prevention remains essential. Organizations must reduce the attack surface, keep software current, and address vulnerabilities quickly. But a comprehensive cybersecurity strategy must also account for the possibility that a system will be compromised before a patch is deployed. The defining question is whether the organization can preserve trustworthy data and resume operations quickly.

The PHP and GitLab alerts extend beyond the technologies involved. They reinforce that cybersecurity depends on both software discipline and the ability to recover from disruption. Patching vulnerabilities reduces exposure; protecting trustworthy data and preparing for recovery reduce the impact.

As software environments become more interconnected, a weakness in one component can have consequences for the systems and services that depend on it.

Organizations that combine visibility and disciplined software maintenance with protected data and tested recovery plans will be better prepared to maintain business continuity when the next serious vulnerability appears.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
