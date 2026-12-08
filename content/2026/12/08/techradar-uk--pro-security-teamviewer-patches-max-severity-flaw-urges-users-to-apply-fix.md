---
title: TeamViewer patches max severity flaw, urges users to apply fix
source_url: https://www.techradar.com/pro/security/teamviewer-patches-max-severity-flaw-urges-users-to-apply-fix
source_site: TechRadar UK
source_slug: techradar-uk
description: A 10/10 critical flaw was found in multiple versions of desktop and mobile
  apps, with TeamViewer advising users to stop using the apps until they patch up.
image: https://cdn.mos.cms.futurecdn.net/kqMCbWicYHKhPKqQSjXaWc-1916-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:14:48Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- TeamViewer
locations: []
organisations:
- Android TeamViewerSDK
- Reddit
- TeamViewer Assist AR Smartglasses
- TeamViewer DEX
- TeamViewer Engage
- TeamViewer Frontline
- TeamViewer Full Client
- TeamViewer Host
- TeamViewer Quick Support
- TeamViewer Remote
- TechRadar Pro
- Tensor
---

![TeamViewer Meeting](https://cdn.mos.cms.futurecdn.net/kqMCbWicYHKhPKqQSjXaWc-1916-80.jpg)

* **TeamViewer patched a critical 10/10 vulnerability chain that could allow remote code execution without user interaction or elevated privileges**
* **The flaws affected multiple TeamViewer desktop and mobile clients, prompting emergency security updates across platforms**
* **No exploitation has been observed so far, but customers are strongly urged to update immediately and enable automatic patching**

Popular remote management and monitoring platform TeamViewer just patched a maximum-severity vulnerability that would have allowed malicious actors to execute code remotely. The company claims it hasn’t been abused in the wild and urges customers to apply the provided fixes without delay.

In a security advisory published on December 7, TeamViewer said it fixed a chain of vulnerabilities found in TeamViewer Remote, Tensor, and ONE clients but kept the details hidden “to reduce the risk of exploitation”. The company promised to share the technicalities once the vast majority of clients had been updated.

The bug is now tracked as CVE-2026-125690 and received a security rating of 10/10 (critical). According to the CVSS vector, the vulnerability can be exploited over a network, requires neither elevated privileges, nor any user interaction, and could affect the confidentiality, integrity, and availability of the compromised system.

TeamViewer said it was disclosed through its bug bounty program.

## Server-side protection measures

Multiple desktop and mobile clients were said to be affected, including TeamViewer Full Client, TeamViewer Host, TeamViewer Quick Support, TeamViewer Assist AR Smartglasses, and Android TeamViewerSDK. The full list of affected clients, as well as download information for the patches, can be found on this link. TeamViewer DEX, TeamViewer Frontline, and TeamViewer Engage are not affected by this flaw.

The company provided separate fixed version numbers for Windows, Linux, macOS, Android, and iOS, so make sure to double-check which version you need. Also, interestingly enough, the company patched a couple of legacy clients, as well, including versions 13.2 and 14.7, as well as clients designed for Windows 7 and 8. This would suggest there are still plenty of organizations relying on older installations which could be at serious risk right now.

“At the time of publication, there is no indication that the vulnerability chain has been exploited,” the company said in the security advisory. “To the best of our knowledge, it was not publicly known or disclosed before this bulletin.”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Besides issuing patches, TeamViewer also said to have implemented a server-side protection measure: all devices running a vulnerable version will no longer be able to connect to new devices - only those they had connected to previously. Connections to new devices will only be possible once they have been updated, the company said, suggesting that this is, in fact, a relatively easy bug to leverage. “This measure does not replace the security update,” it added.

## TeamViewer's recommendations

Also, for TeamViewer managed devices, the company recommends configuring an update policy to perform daily updates and help make sure security updates are deployed quickly. Those that cannot apply the fix immediately are advised not to use the product at all until they can. That’s quite the ask, and yet another confirmation of the severity of the vulnerability and its exploitation potential.

“Across the industry, the time between the release of a security update and the first attacks on systems that have not been updated keeps getting shorter,” TeamViewer warned. “Deploying security updates without delay is therefore critical to protecting your organization. We recommend enabling automatic updates so that they reach all your devices as quickly as possible.”

On Reddit, some users were quite dissatisfied with how TeamViewer handled vulnerability disclosure and patching. Some were frustrated by the lack of details, while others said the connectivity limitations prevented them from updating all devices: “but we now can't get on 3000 android machines to update them... well done TeamViewer,” one person said. Another added they have “a lot of” computers running on Windows XP which they weren’t sure how to patch.

So far, there have been no independent reports of this flaw being exploited in the wild but given its severity, it might only be a matter of time.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
