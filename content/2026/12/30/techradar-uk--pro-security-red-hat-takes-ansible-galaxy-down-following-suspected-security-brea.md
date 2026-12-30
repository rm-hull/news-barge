---
title: Red Hat takes Ansible Galaxy down following suspected security breach
source_url: https://www.techradar.com/pro/security/red-hat-takes-ansible-galaxy-down-following-suspected-security-breach
source_site: TechRadar UK
source_slug: techradar-uk
description: The community hub was still offline at press time
image: https://cdn.mos.cms.futurecdn.net/NGKiUcJVFBC8HkMp9dTo9a-1920-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-30T21:18:11Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- API
- AWS
- Ansible Community
- Ansible Galaxy
- ETA
- GitHub
- Lava
- Red Hat
- TechRadar Pro
---

![A stylized depiction of a padlocked WiFi symbol sitting in the centre of an interlocking vault.](https://cdn.mos.cms.futurecdn.net/NGKiUcJVFBC8HkMp9dTo9a-1920-80.jpg)

* **Red Hat took Ansible Galaxy offline following a major security breach**
* **Attackers exploited a zero-day vulnerability to steal credentials, API tokens, and database information**
* **Users should audit downloaded collections, rotate credentials, and revoke potentially compromised GitHub access tokens**

Red Hat has taken down its Ansible Galaxy service to investigate and remedy a “major breach” that was discovered this past weekend.

Ansible Galaxy is a public registry where IT administrators and developers can share reusable automation packages called roles and collections, receiving hundreds of millions of downloads per month, from tens of thousands of registered accounts.

These packages come with prebuilt instructions for automating different software-related tasks such as server configurations, IT infrastructure management and software installation.

## Lava reports the findings to Red Hat

On December 28 2026, security researchers Lava published a new report saying Ansible Galaxy was compromised earlier that month, on December 7. An unidentified threat actor exploited a previously unknown vulnerability (a zero-day), through which they had Galaxy run Python code, hidden in documentation files, whenever the platform processed uploaded packages.

As a result, they were able to run malicious code on production servers, uploading six weaponized collections in 14 versions over just 16 minutes, gaining access to sensitive credentials, database information and GitHub authentication tokens. In total, they were able to obtain 31 Galaxy API tokens, 62 GitHub user tokens, an AWS access key pair, the production database password and password hashes belonging to four administrators.

They also tried creating a new AWS access key to access additional cloud roles but apparently failed.

"The attacker's code also counted what the database held: 38,215 user accounts, 6,686 API tokens and 20,432 linked GitHub accounts. Galaxy's configuration asked GitHub for permission to read users' email addresses and organization membership, so the GitHub tokens may give access to both."

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

“Infrastructure automation operates with some of the highest privileges in an organization,” Lava explained. “A single automation workflow can make changes across thousands of servers, network devices and storage systems. A compromised collection running within that workflow could inherit those same privileges.” In its reports, Lava does not mention if the vulnerability was assigned a CVE or a severity score.

The researchers disclosed their findings with Red Hat on December 26 - the same day they discovered it. In response, Red Hat took Ansible Galaxy down.

“The Ansible Community leadership is aware of a security incident related to Ansible Community Galaxy, a free community site for Ansible automations,” a pinned post on the Ansible forum reads. “An active investigation of the matter has activated incident response procedures. Containment measures (including taking the site offline, credential rotation and invalidation of all Galaxy sessions) have been implemented to reduce risk while forensic analysis, remediation, and validation activities continue.”

## No ETA

The post concludes that the investigation is still ongoing and that the website will remain offline until it concludes. At press time, Ansible’s website still said the application was not available. “This is still being worked on, no ETA yet,” a forum admin said.

“The application is currently not serving requests at this endpoint,” the notice reads. “It may not have been started or is still starting.”

If you are an Ansible Galaxy user, Lava suggests you check the integrity of downloaded collections by comparing the source files with a known, trusted copy, from a previous build. Alternatively, you can validate the manifest signature using a trusted signing key. YOu should also audit all collections downloaded between December 7 and the moment the site was taken offline, and check automated CI/CD workflows, internal package repositories, and third-party mirrors or proxies for potential signs of attacks.

Finally, if you signed into Galaxy with GitHub at any point in time, make sure to rotate the API tokens used to publish, and revoke the Ansible Galaxy app in GitHub’s settings.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
