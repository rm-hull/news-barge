---
title: Attackers use ARTEX to crack Microsoft IIS zero day and access US government
  servers
source_url: https://www.techradar.com/pro/security/attackers-use-artex-to-crack-microsoft-iis-zero-day-and-access-us-government-servers
source_site: TechRadar UK
source_slug: techradar-uk
description: More than 80 targets in half a day - that's the power of agentic attacks
image: https://cdn.mos.cms.futurecdn.net/X5DPDeFcG3TSkqdJMgSU3U-970-80.jpg
published: '2026-12-14T00:00:00Z'
scraped_at: '2026-12-15T08:25:11Z'
categories:
- Technology & Software
people:
- Infrawatch
locations:
- China
- US
organisations:
- ARTEX
- ASP.NET Core
- CISA
- CVE-2026-105519
- FCEB
- Federal Civilian Executive Branch
- Infrawatch
- LLM
- Microsoft IIS
- NemesIIS
- New IIS
- TechRadar Pro
- US Circuit Court
- US Cybersecurity and Infrastructure Security Agency
---

![China](https://cdn.mos.cms.futurecdn.net/X5DPDeFcG3TSkqdJMgSU3U-970-80.jpg)

* **Microsoft patches a second critical IIS vulnerability that was already being exploited**
* **Researchers reported that attackers used the AI-powered ARTEX framework to automate exploitation**
* **The campaign allegedly compromised dozens of US government servers in under a day**

Days after NemesIIS was discovered, security researchers have found yet another critical Microsoft IIS vulnerability that is also being actively exploited in the wild.

At the same time, evidence started piling up about Chinese state-sponsored threat actors using ARTEX, the infamous AI-powered penetration testing tool, in conjunction with these zero-days, to compromise dozens of US government servers in less than a day.

In early December 2026, security researchers found a critical code-injection flaw in classic APS.NET running on the .NET Framework. The bug, tracked as CVE-2026-142748, was given a severity score of 9.8/10 (critical) since it allowed unauthenticated attackers to execute arbitrary code remotely through a specially crafted HTTP request.

It has since been dubbed NemesIIS, and a fix was released. It affects classic ASP.NET running on Windows Server 2012 to 2025, including .NET Framework versions 3.5, 4.6.2, 4.7 to 4.7.2, and 4.8 to 4.8.1. ASP.NET Core was said not to be affected.

## New IIS flaws found

Microsoft is now warning it found and patched yet another critical IIS flaw, and is urging users to apply the patch immediately.

“Microsoft rates this vulnerability Critical, and we are aware of active exploitation,” the company said. “We strongly recommend that customers install the update promptly, starting with Internet-facing IIS servers and systems that host sensitive or business-critical applications.”

The new bug is tracked as CVE-2026-105519. To be exploited, it must use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint. Only then can unauthenticated attackers send network requests to vulnerable IIS applications, bypassing access restrictions and performing different malicious activities.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

“Depending on the application's configuration, successful exploitation could bypass application access restrictions, expose sensitive information, provide access to protected functionality, cause a denial of service, or, in the worst case, allow remote code execution,” Microsoft said.

The US Cybersecurity and Infrastructure Security Agency (CISA) added CVE-2026-105519 to its Known Exploited Vulnerabilities Catalog late last week, and gave Federal Civilian Executive Branch (FCEB) agencies a three-day deadline to patch up.

## Chinese actors

As this is happening, security researchers Infrawatch published a report, saying they observed a Chinese-speaking threat actor use ARTEX to target US government Microsoft IIS servers vulnerable to NemesIIS. As per the researchers, the attackers used ARTEX to automate the exploitation of vulnerable IIS servers, deploy webshells, and search compromised systems for sensitive information such as encryption keys, credentials, and access tokens.

In total, at least 80 internet-facing US government websites were compromised using web-shell installations. That includes seven federal agencies (six in three Cabinet departments, including three with national security responsibilities), three US federal courts (including one US Circuit Court), 10 state agencies, as well as 45 municipal government bodies.

“The actor established web-shell backdoors across 81 US government servers between 9 December and 10 December 2026, a window of under 13 hours,” the researchers said. “On 31 of those servers, it recorded full system-level control.”

Infrawatch says the attack was AI-driven and that it was “highly likely” the attackers used ARTEX to orchestrate the intrusion in parallel. The agent carried out at least 928 individual tasks in those 13 hours, which is more than one task every minute. “Off-the-shelf exploit tooling was customized by a Large Language Model (LLM) working inside the offensive framework,” they concluded.

The researchers did not say if the attackers were state-sponsored or financially motivated, but given the fact they targeted government agencies primarily, it is safe to assume that they are, at the very least, state-adjacent.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
