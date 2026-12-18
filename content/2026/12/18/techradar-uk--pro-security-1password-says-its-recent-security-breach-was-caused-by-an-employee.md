---
title: 1Password says its recent security breach was caused by an employee accepting
  a fake job interview
source_url: https://www.techradar.com/pro/security/1password-says-its-recent-security-breach-was-caused-by-an-employee-accepting-a-fake-job-interview
source_site: TechRadar UK
source_slug: techradar-uk
description: A job interview that asks you to download and run code? Where do I sign
  up?
image: https://cdn.mos.cms.futurecdn.net/i9zSZktoeHmTBwmxCzjmba-2560-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-18T21:54:03Z'
categories:
- Technology & Software
- Careers & Productivity
- Business & Entrepreneurship
people: []
locations:
- China
- GitHub
- Thailand
organisations:
- 1Password
- App Store
- BAE Systems
- Boeing
- GitHub CLI OAuth
- Lazarus Group
- LinkedIn
- Lockheed Martin
- SSH
- TechRadar Pro
---

![1Password app is displayed in the App Store on an iPhone. 1Password is a management tool designed for securely storing and organizing login credentials](https://cdn.mos.cms.futurecdn.net/i9zSZktoeHmTBwmxCzjmba-1920-80.jpg)

* **1Password suffered a cyberattack after an employee downloaded malware disguised as a coding challenge during a fake job interview**
* **Hackers stole GitHub credentials, compromised backend systems, and accessed customer data and private source code**
* **1Password detected the breach, rolled back the compromised service, and blocked subsequent attempts**

Your boss knowing you’re actively looking for a new job is embarrassing enough, but having that job hunt cause a major cybersecurity incident at your current employer is probably even worse. Yet, that’s exactly what happened to a software developer working at the password manager company 1Password.

In late November 2026, 1Password disclosed suffering a cyberattack and a data breach, saying a threat actor stole an employee’s GitHub login credentials and used them to access 1Password’s source code and push an infostealer to backend servers. The malware ended up pulling “administrative data pertaining to our customers.”

1Password did not say how many people were affected by the incident, but said the data included customer names and email addresses, as well as “non-secret internal metadata” about the account (account user identifiers, dates the accounts were created and last signed into, public keys and Secure Remote Password Protocol parameters). They also stole tokens found in certain email links for invitations, provisioning and account recovery, as well as various version numeric identifiers and file numeric identifiers, and copied source code from private repositories.

## Fake interviews and coding challenges

Now, a couple of weeks later, 1Password has concluded its post mortem and determined that the employee was targeted with a fake job interview.

Apparently, they were approached on LinkedIn by a person claiming to be a recruiter looking to hire for a backend development role for a large European fintech company. The developer agreed to apply and to participate in a “live coding challenge” so, on November 14 2026, they downloaded a repository onto their personal computer to complete the “challenge” and by doing so, they downloaded malware.

“While exploitation occurred on a personal device, our investigation indicates that the threat actor leveraged an established SSH connection to pivot to the developer’s 1Password Linux device which only had partial security tooling deployed,” 1Password said in its report. “This compromise enabled the threat actor to steal the developer’s 1Password GitHub CLI OAuth token for our internal GitHub organization.”

After that, the attackers tampered with GitHub workflows to steal secrets and used them to push malware into a production backend service. This code helped them pull certain customer records and file-reference data, but were eventually spotted. 1Password ended up rolling back the compromised service and suspending its deployment system. The threat actors subsequently tried, on multiple occasions, to get back in, but ultimately failed.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Operation DreamJob

While the researchers did not discuss who the threat actors were and where they come from, fake job interviews are a staple tactic of North Korean state-sponsored hacking collective known as the Lazarus Group.

Called “Operation DreamJob”, the campaign usually targets software developers working at aerospace and defense companies, engineering and manufacturing businesses, as well as technology and media organizations.

Some of its most notable publicly documented targets and incidents include the 2020 hit on European defense and aerospace companies Boeing, Lockheed Martin and BAE Systems, the 2022 hit on a Spanish aerospace company, the 2021 attack on a Dutch aerospace company and a Belgian journalist, and the 2023 hits on Indian technology companies and Polish defense contractors.

The goal is primarily to get inside organizations and steal intellectual property, technical information and other sensitive data.

But just as these hackers can create fake companies, jobs, and recruiters, they can also create fake employees and try to smuggle themselves into major companies like that, as well. So far, security researchers identified at least two separate campaigns doing that, called Contagious Interview and WageMole, in which criminals use fake identity documents, laptop farms from China and Thailand, and generative AI to pass interviews and get hired.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
