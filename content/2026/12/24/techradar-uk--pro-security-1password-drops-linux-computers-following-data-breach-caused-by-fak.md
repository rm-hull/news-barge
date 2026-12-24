---
title: Fake coding challenge breached a 1Password Linux workstation
source_url: https://www.techradar.com/pro/security/1password-drops-linux-computers-following-data-breach-caused-by-fake-job-interview-after-discovering-they-dont-have-the-necessary-security-tools
source_site: TechRadar UK
source_slug: techradar-uk
description: A fake recruitment test compromised a 1Password Linux device, leaked
  a GitHub token, and exposed U.S. customer records for 24 minutes
image: https://cdn.mos.cms.futurecdn.net/7XwhMHsBzdFcrGh5tBDhsf-1920-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-24T01:24:22Z'
categories:
- Technology & Software
people: []
locations:
- United States
organisations:
- 1Password
- CrowdStrike
- GitHub
- LinkedIn
- SSH
- TechRadar Pro
---

![password manager example](https://cdn.mos.cms.futurecdn.net/7XwhMHsBzdFcrGh5tBDhsf-1920-80.jpg)

* **Hackers exploited an employee's computer to infiltrate 1Password's corporate infrastructure**
* **1Password is abandoning Linux computers after discovering security deficiencies**
* **A fraudulent recruitment exercise gave attackers access to 1Password's internal systems**

1Password will phase out Linux computers used by employees after a recent intrusion exposed weaknesses in endpoint protection and software deployment safeguards.

The password manager linked the incident to a developer who ran a fraudulent recruitment exercise on a personal computer after contact through LinkedIn.

Investigators found that the compromised device provided a route into a corporate Linux device that lacked several required security protections.

## Linux devices lacked required protections

The company said the developer received an assignment from someone posing as a recruiter for a large European financial technology business.

The employee executed the supplied coding task on a personal computer, allowing malicious activity to compromise the device.

An existing SSH connection then enabled movement from that computer into the employee's company workstation.

Because the Linux device did not carry the complete security software package, it failed to meet the company's device requirements.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The intruder obtained the developer's GitHub authentication token and began copying private code repositories.

Two days later, the attacker introduced malicious code into 1Password's live production environment, bypassing the company's software release safeguards.

Although 1Password required code reviews before changes could be approved, its deployment system allowed unreviewed code to be released.

Additionally, automated processes exposed sensitive repository credentials when they ran on branches that had not received approval.

The malicious software remained active for 24 minutes before the company reversed the affected backend service, limiting the period of unauthorized access.

During that interval, the attacker obtained customer names, email addresses, account information, and tokens associated with certain recovery and invitation messages.

## 1Password strengthens security after breach

1Password has not disclosed the number of affected customers, although it confirmed that all compromised records came from its United States operating environment.

Its Canadian and European services operate on separate infrastructure, and investigators found no evidence that attackers accessed either environment.

The company also found no evidence that hackers accessed or downloaded customers' encrypted password vaults during the intrusion.

Although customer information and certain recovery tokens were stolen, 1Password says these details cannot independently provide access to affected accounts.

This is because account recovery and provisioning already require a separate confirmation code delivered through email, providing another verification step beyond the compromised information.

Following the incident, 1Password increased the length of these codes from six numeric digits to ten alphanumeric characters.

The company also announced changes to its internal device security requirements, including plans to phase out corporate Linux computers.

Until their retirement, any remaining Linux device must carry the complete mandatory security software package before accessing sensitive company resources.

Additionally, 1Password has blocked incoming remote connections to corporate devices, replacing its previous policy prohibition with a technical restriction.

It also tightened software release procedures and limited access to credentials used when publishing updates to production systems.

Although investigators have completed their internal examination, 1Password has not publicly identified the individual or group responsible for the intrusion.

1Password has commissioned CrowdStrike to independently examine its investigation findings and assess whether the corrective measures adequately address the security weaknesses.

Via The Register
