---
title: Ivanti forced to take down ITSM cloud environments after Microsoft flags attackers
  using ARTEX hacks
source_url: https://www.techradar.com/pro/security/ivanti-forced-to-take-down-itsm-cloud-environments-after-microsoft-flags-attackers-using-artex-hacks
source_site: TechRadar UK
source_slug: techradar-uk
description: The outage enters a seventh day with no return date
image: https://cdn.mos.cms.futurecdn.net/AboNpeASJNf5nBHAARoLnF-1920-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T23:29:47Z'
categories:
- Technology & Software
people:
- Ivanti
locations:
- US
- UTC
- Washington
organisations:
- AOF
- ARTEX
- Cloud Security Alliance
- CrowdStrike
- CyberScoop
- Entra ID
- Expel
- IT Service Management
- ITSM
- Ivanti
- Microsoft
- Nomios
- Register
- TechRadar Pro
- TechTarget
- University of Wisconsin-Milwaukee
---

![A laptop with digitally inserted hack warnings around it](https://cdn.mos.cms.futurecdn.net/AboNpeASJNf5nBHAARoLnF-1920-80.jpg)

* **Ivanti's commercial ITSM cloud was still offline six days after the shutdown, with no return date**
* **The University of Wisconsin-Milwaukee says Ivanti has confirmed its core infrastructure must be rebuilt**
* **Attackers using AI tooling, including ARTEX, reached a database of credentials that customers had shared with Ivanti**

Ivanti's cloud-hosted IT Service Management (ITSM) platform is still offline six days after the company shut it down.

In an outage notice dated December 23 2026, the University of Wisconsin-Milwaukee says Ivanti confirmed that "a rebuild of its core infrastructure is required," even as the company's public pages don't mention a rebuild.

The company suspended every commercial ITSM environment on December 21 2026, after attackers reached a database of customer credentials and its security advisory named ARTEX, an AI-powered penetration testing framework, as at least one of the tools involved.

## No return date as the outage drags on

Ivanti's status page still listed 13 environments in a major outage at 12:23 UTC on December 27, with its advisory still saying, "we do not want to give you a date we cannot stand behind," but promises at least a few days' notice before any tenant returns. No such notice had appeared there as of December 28.

In a December 26 research note, the Cloud Security Alliance said continuity plans rarely cover such a shutdown because "its length is set by the investigation, not by any service-level target." It urged help desks that have lost their ITSM tools to call staff back on a known number before resetting passwords.

Suspicious activity began on December 17 in what CyberScoop identifies as Ivanti's Washington data center region. Almost 19 hours after the shutdown, Microsoft said on X that "the threat actor used an agentic offensive framework (AOF) to automate the activity." It tracks the attackers as Storm-3429 but has not named the framework.

Microsoft's analysis says the stolen secrets opened customers' own tenants with no multi-factor authentication prompt. Expel logged 53 message reads in one investigation, while Nomios said its findings "highlight a risk that extends beyond disruption to Ivanti's cloud services."

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Ivanti says hundreds of customers have reported attempted exploitation, but only one had ticket data compromised. The Register had earlier cited a handful. "Attempted isn't the same as successful," Expel notes, and Ivanti has not said how many attempts worked.

"We took immediate steps to protect customers," a spokesperson told TechTarget. The company does not believe it used a zero-day exploit. A critical ITSM flaw it patched in May 2025 only affected on-premises installations.

By November 2026, researchers had found more than 1,400 hosts with exposed ARTEX consoles, and Microsoft had named Chinese and North Korean groups among its users. Storm-3429 has not been tied to a government. This month brought the compromise of 81 US government servers and further campaigns detailed on December 24. Even so, CrowdStrike says "Security fundamentals are effective against many of the techniques used in agentic attacks."

Ivanti wants to replace every shared credential immediately, starting with email, collaboration, and identity systems. Rotation alone may not be enough, because Microsoft confirmed the attackers added their own secrets to other applications in multiple tenants. Those it could verify expire in December 2028.

That cleanup falls to customers, since the affected applications "cannot be disabled or have their credentials rotated by Ivanti," according to Microsoft. Entra ID's free tier keeps sign-in logs for only seven days, so the main wave from December 19 and 20 has already aged out. Paid tiers start losing the earliest evidence in mid-January.
