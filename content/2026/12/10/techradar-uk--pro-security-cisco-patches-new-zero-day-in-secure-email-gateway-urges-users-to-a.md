---
title: Cisco patches zero-day in Secure Email Gateway, urges users to apply fix
source_url: https://www.techradar.com/pro/security/cisco-patches-new-zero-day-in-secure-email-gateway-urges-users-to-apply-the-fix
source_site: TechRadar UK
source_slug: techradar-uk
description: Cisco patches another Secure Email Gateway zero-day — customers urged
  to update immediately and review their network logs
image: https://cdn.mos.cms.futurecdn.net/HNekN3koBpwwwTby8U44ik-970-80.jpg
published: '2026-12-10T00:00:00Z'
scraped_at: '2026-12-11T05:51:57Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations: []
organisations:
- BleepingComputer
- CISA
- Cisco AsyncOS Software
- Cisco PSIRT
- Cisco Secure Email Cloud
- Cisco Secure Email Gateway
- FCEB
- Federal Civilian Executive Branch
- KEV
- SEG
- Shadowserver Foundation
- TechRadar Pro
- US Cybersecurity and Infrastructure Security Agency
---

![Cisco logo](https://cdn.mos.cms.futurecdn.net/HNekN3koBpwwwTby8U44ik-970-80.jpg)

* **Cisco warned that a zero-day flaw in Secure Email Gateway is being actively exploited**
* **The vulnerability affects certain AsyncOS Anti-Spam deployments and is triggered through specially crafted email messages**
* **Customers are urged to patch immediately, review logs for signs of compromise, and rotate credentials on potentially affected systems**

American tech giant Cisco is urging customers to update their Secure Email Gateway instances and secure themselves against a remote code execution (RCE) vulnerability that is being actively exploited in the wild.

“In December 2026, the Cisco PSIRT became aware of active exploitation of this vulnerability,” the company said in its security advisory, adding that the bug was found “during internal security scanning.”

## Medium severity, maximum impact

Cisco Secure Email Gateway (SEG) is an enterprise email security appliance built to protect organizations from malicious and unwanted email. It is available as a physical appliance or a virtual/cloud deployment, with both running an operating system called AsyncOS. Part of this OS is an engine called Anti-Spam, which does, well, what its name suggests.

However, it also contains a zero-day flaw that, when combined with other vulnerabilities, could allow attackers to execute commands with root-level privileges.

Stemming from insufficient protections in the email header parsing logic, the bug can be exploited by sending a specially crafted email that contains arbitrary code in SMTP headers. It affects SEG deployments running Anti-Spam engine versions before 3.13.3-118, and it is now tracked as CVE-2026-131530.

Interestingly, despite active exploitation and the potential for remote code execution, Cisco assigned the vulnerability a medium-severity score. This is, according to the company, because the bug can do very little on its own and needs to be chained with other weaknesses: "The overall impact is the result of a chain of weaknesses that are individually evaluated at most as Medium and that, if combined, could result in an attacker elevating privileges to root."

Vulnerability exploitation is apparently ongoing. However, we don't know who is running the campaigns or against whom. Cisco is urging users to double-check their firewall and network logs for signs of suspicious activity, because threat actors often remove evidence of exploitation after obtaining root access.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Not the first AsyncOS RCE zero-day

Cisco added that cloud instances have already been patched and said it had contacted Cisco Secure Email Cloud customers who may have been targeted.

"Cisco strongly recommends that customers who have been contacted restore a device to a secure configuration by renewing credentials and any cryptographic materials that are installed on the appliance, when possible," it warned. "In addition, Cisco strongly recommends restricting access to the appliance and implementing robust access control mechanisms."

Citing data from internet security watchdog the Shadowserver Foundation, *BleepingComputer* claims there are more than 270 Cisco Secure Email Gateway instances currently exposed online. However, that doesn’t mean all of them are vulnerable — many might be running a patched version of the Anti-Spam engine. Some might also serve as honeypots and be deliberately left outdated and accessible.

The US Cybersecurity and Infrastructure Security Agency (CISA) added the vulnerability to its Known Exploited Vulnerabilities (KEV) catalog earlier this week, giving Federal Civilian Executive Branch (FCEB) agencies a three-day deadline to apply the patch or discontinue use of the affected devices.

According to *BleepingComputer*, this is the latest in a series of AsyncOS flaws that have been exploited as zero-days in recent years. In its writeup, the publication says CVE-2025-20393 was patched in January this year after being exploited since November 2025. It also mentioned CVE-2026-76461, a bug affecting email parsing of Cisco AsyncOS Software, which was patched in September after being abused in attacks for an undisclosed period of time.

Finally, CVE-2026-76519 was another zero-day that was patched in October 2026. “Over the last five years, CISA flagged 106 Cisco vulnerabilities as actively exploited, seven of which have been abused by ransomware gangs,” the publication concluded.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
