---
title: NemesIIS attacks hit Trend Micro — security firm admits Japanese operation
  was affected in widespread attack
source_url: https://www.techradar.com/pro/security/nemesiis-attacks-hit-trend-micro-security-firm-admits-japanese-operation-was-affected-in-widespread-attack
source_site: TechRadar UK
source_slug: techradar-uk
description: Numerous servers were attacked
image: https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-2560-80.jpg
published: '2026-12-16T00:00:00Z'
scraped_at: '2026-12-16T17:05:52Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Adam Kues
locations:
- Japan
- US
organisations:
- ARTEX
- Huntress
- Infrawatch
- Microsoft IIS
- Microsoft’s
- NemesIIS
- Searchlight Cyber
- TechRadar Pro
- Trend Micro
- internet Information Services
---

![Cybersecurity ensures data protection on internet. Data encryption, firewall, encrypted network, VPN, secure access and authentication defend against malware, hacking, cyber crime and digital threat](https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-1920-80.jpg)

* **Trend Micro discloses attackers exploited the critical NemesIIS vulnerability**
* **Exposed information included names, company details, email addresses, usernames, and Partner Portal passwords**
* **The company urged customers to reset their passwords and remain vigilant**

Trend Micro has confirmed that cybercriminals broke into its servers using the NemesIIS vulnerability and exfiltrated sensitive customer information, including login credentials for its Partner Portal.

In a security advisory published on its Japanese website, the company said it was struck on December 8 2026, shortly before attacks began “on a global scale.”

It said that when news of the vulnerability first broke out, it inspected its inventory and found 50,000 assets that could potentially be targeted.

## Passwords exposed

Trend Micro says it moved “immediately” to secure them, but as it was implementing protective measures, it found that attackers were already probing its assets. Some attacks were identified at an early stage, which allowed the defenders to contain them on time. However, threat actors managed to break into one of the affected IIS servers and steal some of the data found there, the company said.

Trend Micro did not say how many customers were affected. It claims to protect more than 500,000 enterprise customers, across more than 175 countries, as well as millions of individual consumers worldwide. It says it guards more than 100 million enterprise assets belonging to its customers.

The data was taken from Trend Micro’s Partner Portal and includes first and last names, company names, email addresses, usernames and Partner Portal login passwords. The company said it already reset all passwords affected by the incident and claims it saw no login attempts using the stolen credentials.

Still, it urged its customers to change their passwords where possible, and be wary of incoming emails, especially those claiming to be from Trend Micro, or demanding urgent action such as logging in or downloading a file. It also added that the incident did not impact its products, services, or contractual agreements.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

In a statement given to*BleepingComputer*, the company said the compromised device was a resource server for Japan and that the breach was discovered during patching efforts.

"Through this process, we found that a specific resource server for Japan was impacted. In line with our responsibilities, Trend Micro addressed the issue on the affected server and directly notified the affected parties," a Trend Micro spokesperson told *BleepingComputer*. "Trend Micro is actively ensuring that its SaaS products and services have been properly mitigated and protected."

On December 2, security researcher at Searchlight Cyber, Adam Kues, discovered a critical remote code execution (RCE) vulnerability affecting ASP.NET applications running on Microsoft’s .NET Framework, usually hosted on internet Information Services (IIS) web servers. The bug, now tracked as CVE-2026-142748, was given a severity score of 9.8/10 (critical) and was dubbed NemesIIS.

## What is NemesIIS?

By sending a custom-built HTTP request to the target device, threat actors could execute malicious code remotely, without needing any user interaction. Since then, threat actors have been actively exploiting NemesIIS to steal sensitive information, obtain credentials, deploy malware or ransomware, and compromise other systems across the target infrastructure.

The vulnerability has been the main talk of the town for the last couple of weeks. On December 10 2026, security researchers Huntress said the number of affected servers exceeded 2,200, up from less than 500 just a day before, suggesting that threat actors were increasingly looking to exploit the flaw while it’s available.

At the same time, security researchers Infrawatch warned about Chinese-speaking threat actors using ARTEX, a popular AI-powered pentesting tool, to target US government Microsoft IIS servers vulnerable to NemesIIS. As per the researchers, the attackers used ARTEX to automate the exploitation of vulnerable IIS servers, deploy webshells, and search compromised systems for sensitive information such as encryption keys, credentials, and access tokens.

To defend against the flaw, businesses should deploy Microsoft’s security systems without delay, restart affected servers, rotate potentially exposed ASP.NET machine keys, invalidate existing sessions, and investigate systems for signs of compromise.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
