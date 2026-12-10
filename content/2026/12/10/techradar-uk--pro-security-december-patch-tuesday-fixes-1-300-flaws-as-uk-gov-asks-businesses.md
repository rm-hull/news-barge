---
title: December Patch Tuesday fixes 1,300+ flaws as UK Gov asks businesses to take
  'immediate action' on a 'critical vulnerability'
source_url: https://www.techradar.com/pro/security/december-patch-tuesday-fixes-1-300-flaws-as-uk-gov-asks-businesses-to-take-immediate-action-on-a-critical-vulnerability
source_site: TechRadar UK
source_slug: techradar-uk
description: One of the biggest cumulative updates just dropped
image: https://cdn.mos.cms.futurecdn.net/iGi8rqmXBTK3ZPbi4ExzfW-2000-80.jpg
published: '2026-12-10T00:00:00Z'
scraped_at: '2026-12-10T09:32:36Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Chris Goettl
locations:
- UK
organisations:
- Azure API Management
- Entra Connect Sync
- Excel
- Hyper-V
- Hyper‑V
- Ivanti
- Microsoft Entra Connect Sync
- Microsoft Office
- National Cyber Security Centre
- OWA
- Patch
- SQL Server
- Security Product Management
- TechRadar Pro
---

![Fingertip pressing keyboard key with Windows logo on it](https://cdn.mos.cms.futurecdn.net/iGi8rqmXBTK3ZPbi4ExzfW-1920-80.jpg)

* **Microsoft’s latest Patch Tuesday addressed 1,326 vulnerabilities, including 105 rated critical and hundreds of remote-code-execution and privilege-escalation flaws**
* **Security experts highlighted actively exploited Exchange Server issues and publicly disclosed privilege-escalation bugs affecting Entra Connect Sync and Windows Narrator**
* **Organizations are urged to prioritize updates for Exchange Server, Hyper‑V, Windows, and Microsoft Office products due to the breadth and severity of the fixes**

Microsoft has really let its cybersecurity AI run wild across its ecosystem. This Patch Tuesday cumulative update, which dropped only yesterday, fixes a whopping 1,326 CVEs. This is the second-largest cumulative update to ever emerge from the Windows maker, outshined only by the October one, which fixed 1,407.

To think that just a year ago - in December 2025 - Microsoft fixed 57 vulnerabilities, it’s hard to believe how dramatically the numbers have changed. Yet here we are. The most critical impacted Microsoft's .Net Framework and compelled UK's National Cyber Security Centre to urge businesses to patch their systems.

Of the 1,326 CVEs Microsoft resolved on December 8, 105 are rated ‘critical’, and 1,221 ‘important’. Most of the flaws fall into the ‘elevation of privilege’ category - 563, with remote code execution being the second-largest group with 394.

Some analysts reported that a couple of the vulnerabilities were previously flagged as exploited. However, Chris Goettl, Vice President of Security Product Management at Ivanti, says there are actually no new zero-days since the two flaws being labeled as exploited (Exchange CVE-2026-145693 and Azure API Management CVE-2026-139934) were actually disclosed before Patch Tuesday.

The first one is a critical Exchange Server zero-day vulnerability being exploited in cross-site scripting (XSS) attacks targeting Outlook on the web (OWA) users. Earlier this week, Microsoft warned about the bug which allows threat actors to target their victims with specially crafted emails. If the victims open those emails in the browser via webmail (and if certain interaction conditions are met), a script runs inside the victim’s browser, allowing the attackers to read, or send, emails posing as their victim.

## Two zero-days

"Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network," Microsoft said.

However, Goettl also mentions two vulnerabilities that were publicly disclosed before their fixes were released, which “raises the urgency, because exploit code may follow.”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Those two are elevation of privilege bugs in Microsoft Entra Connect Sync and Windows Narrator. The former is tracked as CVE-2026-20961, and allows attackers to gain higher rights on an Entra Connect server. Since these servers hold highly trusted accounts that bridge on-prem Active Directory and Entra ID, the impact “could reach well beyond one machine,” Goettl explained. The bug needs to be fixed through the Entra Connect installer, or its auto-upgrade feature.

The Windows Narrator bug, on the other hand, allows threat actors with a foothold on the target device to elevate their privileges, which is a common step in ransomware and data theft. Windows 11 and Server 2025 were said to be affected, and the patch is included in the standard cumulative update.

Among the 105 vulnerabilities labeled as ‘critical’, 79 are RCE flaws, and 26 privilege escalation flaws. 38 affect Windows Hyper-V accounts, 11 affect Excel for 11, and 6 Visio.

## Expert advice for patching

Splitting the fixes by product families, we see the majority went to Office. Microsoft fixed 115 Excel flaws, 52 Word flaws, and 43 SharePoint bugs. SQL Server had 103 (rated ‘important), Hyper-V 54, Visual Studio 43, and Windows Kernel 34.

There were also a handful of third-party updates, addressing vulnerabilities in Adobe (116 CVEs), Mozilla (162 Firefox bugs, among others), and Chrome (229 bugs, including 21 critical-severity ones).

Advising IT teams about their next steps, Goettl says they should push Windows and Office updates “to cover the bulk” of the 1,326 CVEs: “Start with Hyper-V hosts (38 Critical fixes) and the four Critical Exchange Server fixes, then Excel and Visio,” he says. “The publicly disclosed Windows Narrator flaw (CVE-2026-135312) ships in the standard cumulative update.”

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
