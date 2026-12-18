---
title: PHP security fears emerge again — patch these five critical flaws or face serious
  consequences, experts warn
source_url: https://www.techradar.com/pro/security/php-security-fears-emerge-again-patch-these-five-critical-flaws-or-face-serious-consequences-experts-warn
source_site: TechRadar UK
source_slug: techradar-uk
description: Four weeks after PHP2Shell, new critical flaws are found
image: https://cdn.mos.cms.futurecdn.net/37uyEphcLreEFNUVCQzurn-2560-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-18T17:40:33Z'
categories:
- Technology & Software
- Self-Improvement
people: []
locations: []
organisations:
- AI
- Artificial Intelligence
- Drupal
- PHP Foundation
- PHP2Shell
- TechRadar Pro
- US Cybersecurity and Infrastructure Security Agency
- WordPress
---

![World Password Day 2025](https://cdn.mos.cms.futurecdn.net/37uyEphcLreEFNUVCQzurn-1920-80.jpg)

* **PHP releases security updates addressing five critical vulnerabilities**
* **The flaws could allow remote code execution, memory corruption, and server crashes**
* **Administrators should patch affected systems immediately, although no active exploitation has been reported**

Although the drama surrounding the PHP2Shell vulnerability hasn’t even died down yet, the PHP Foundation is now urging administrators to apply the newly released upgrades without delay.

While the latest upgrades are not out-of-band but rather part of a regular four-week cadence, they are still addressing a couple of critical-severity flaws that should not be ignored.

“The PHP development team announces the immediate availability of PHP 8.2.37, PHP 8.3.38, PHP 8.4.29, PHP 8.5.14, and PHP 8.6.1,” the security advisory reads. “These are security releases.”

## The foundation that carries the internet

In total, the patch fixes five vulnerabilities, all with a rating of 9.2/10 (critical):

- CVE-2026-129496: A timezone cache use-after-free bug that can lead to remote code execution.

- CVE-2026-129182: A use-after-free vulnerability in which a fatal error during request shutdown can lead to memory corruption, worker crashes, or even remote code execution.

- CVE-2026-150630: A PHP Apache module memory corruption that can enable arbitrary code execution

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

- CVE-2026-129481: A session shutdown use-after-free flaw that may crash the worker or corrupt memory.

- CVE-2026-150691: A JIT memory bug in which terminating a process mid-compilation can cause crashes or potential remote code execution.

Since not every vulnerability affects all of the branches, PHP issued multiple versions, so make sure to pick the appropriate one for your systems.

PHP is one of the most widely used programming languages; found in most websites and web applications you visit every day. It runs on the server, processing user requests, managing sessions, communicating with databases, and generating the content you see in your browser and app.

It is said to be powering roughly 70% of the internet, with much of that reach coming thanks to WordPress, Drupal, and Moodle. This widespread adoption also makes PHP security flaws an enormous risk. Depending on the vulnerability and how a server is configured, attackers could crash applications, corrupt memory, access sensitive information, or potentially execute malicious code on affected systems.

In other words, a critical PHP vulnerability can have implications far beyond a single website.

To secure their environments, admins should first identify which PHP versions their servers are running and then check if those installations are covered by these new security releases. After applying the appropriate patch, they should also verify the new versions are running correctly, and check for any unusual activity in server logs, as signs of potential compromise.

Installing the patch protects against future attacks but cannot secure already breached endpoints.

## AI disrupts the cybersecurity industry

Artificial Intelligence has flipped the established cybersecurity practice on its head. With a little pocket money and a cheap, off-the-shelf laptop, threat actors can find critical-severity vulnerabilities in major programming languages and core infrastructure solutions quickly, and then use AI agents to run fully autonomous, highly disruptive attacks.

So, when vulnerabilities such as these are discovered, admins are urged to install the fix immediately, since the window of time to secure their IT environment keeps shrinking. So far, there has been no evidence that any of these flaws are being abused in the wild, and they have not yet been added to the US Cybersecurity and Infrastructure Security Agency’s catalog of actively exploited flaws.

However, cybercriminals are known to scan the internet for vulnerable endpoints, even months after a patch has been made available, betting on the fact that the defenders are understaffed, overworked, and sometimes miss the information on key updates.

PHP2Shell, for example, which was a major vulnerability discovered in late October 2026, was being actively abused both before the release of the fix, and in the weeks and months after.

*Via* * Cybernews*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
