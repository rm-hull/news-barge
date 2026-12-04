---
title: Reducing the blast radius of a destructive cyberattack
source_url: https://www.techradar.com/pro/reducing-the-blast-radius-of-a-destructive-cyberattack
source_site: TechRadar UK
source_slug: techradar-uk
description: Containing destructive cyberattacks before impact and recovering from
  trusted devices
image: https://cdn.mos.cms.futurecdn.net/sqGgDPxHyGtqunPo56h9cL-2560-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:44:13Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- Future plc
- HP
- MFA
- System Security Research and Innovation
- TechRadar Pro
- TechRadarPro
---

![A pink triangle with a red exclamation mark inside on a blue digital landscape](https://cdn.mos.cms.futurecdn.net/sqGgDPxHyGtqunPo56h9cL-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Destructive cyberattacks are less common than ransomware, but they are far less forgiving. When they succeed, the damage goes far beyond encrypted files or stolen data. Organizations can face weeks-long shutdowns, unreliable recovery and little confidence that rebuilt devices can be trusted. In critical sectors, disruption can put human life at risk.

Chief Technologist for System Security Research and Innovation at HP.

In recent years, wiper malware has been deployed against medtech, telecoms, energy and governments, causing major disruption and wiping thousands of devices and servers. The NotPetya attack of 2017 remains an infamous case study. It masqueraded as ransomware, but had no functioning decryptor.

But disaster is not inevitable. These attacks are typically multi-stage. Every step before impact offers a chance to contain the threat, limit the attacker's reach and preserve recovery.

## Step one: block initial entry

If attackers cannot gain a foothold, they cannot launch a destructive attack. Today, that initial access often comes from stolen session tokens and credentials obtained through phishing, initial access brokers or infostealer infections triggered by malicious downloads and poisoned search results.

Defenders should assume some malicious content will reach users and make sure that exposure does not lead to credential theft, code execution or privileged access.

That means isolating risky activity on the endpoint, so untrusted links, downloads and attachments are contained away from the host operating system and sensitive data. It also means enforcing phishing-resistant MFA across all accounts, starting with privileged users and administrators. Defenders should monitor for exposed credentials and session tokens linked to the organization, then revoke them before attackers can use them to reach tools that manage and wipe devices at scale.

## Step two: stop access becoming control

Destructive attacks follow a distinctive pattern. Before deploying the payload or wiping devices, attackers go after the systems that make recovery possible. They delete or disable backups and seek administrative access to platforms used for fleet-wide configuration.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Defenders should pay close attention to backup environments, identity systems, device-management platforms, hypervisor consoles and remote monitoring tools. These systems need the highest level of protection because they can disable defenses, push malicious commands across the estate or block recovery.

Security teams need a clear view of every administrative console, remote access path and identity system in the environment. Privileged management sessions should be isolated from everyday user activity such as browsing and email, so a compromised endpoint cannot become a bridge into systems used to manage device fleets.

Privileged access should be tightly controlled with phishing-resistant MFA, strict controls over where administrative sessions can originate, and robust identity verification for password and MFA resets. Backups should be immutable, offline or otherwise isolated from the same credentials used in production.

Defenders should monitor for warning signs such as bulk policy changes, unusual access to administrative consoles, attempts to disable security tools, mass device commands, unexpected backup deletions and lateral movement toward systems that can push changes across the estate.

Disaster recovery plans should be tested against realistic destructive scenarios, including cases where identity systems, device-management platforms or backup infrastructure have already been compromised.

## Step three: rebuild from trusted foundations

When destructive attacks take systems offline, recovery has to start from trusted foundations.

Organizations need recovery processes that do not depend on infrastructure the attacker may already control. Firmware resilience should be part of that planning because compromise below the operating system can persist across rebuilds and evade many traditional security tools.

A resilient device should be able to validate its own firmware, detect tampering or corruption, and recover to a known-good state if compromise is found. Firmware configuration, including BIOS settings on PCs, should be protected against unauthorized change. Pre-boot protections should help prevent malicious code from being introduced before the operating system loads.

Firmware resilience is the foundation, but trusted recovery has to extend to the full device. Organizations should be aiming for endpoints that can rebuild securely when trust is broken, including restoring the operating system from a clean, verified state. Fast recovery matters, but speed alone is not enough because a rebuilt device is only useful if it can be trusted.

Printers are part of the endpoint estate and should be included in resilience planning. They connect to networks, run firmware and support critical workflows in sectors such as health care, logistics, manufacturing and government. In a destructive incident, secure print infrastructure may be needed when digital workflows are disrupted. Printers should be able to validate firmware, detect suspicious behavior, restrict unauthorized code and recover from trusted firmware.

## Keeping disaster at bay

Destructive attacks do their worst damage when they make recovery uncertain. The organizations that recover best will be those that isolate untrusted content at the endpoint rather than relying on users to avoid it, and separate privileged management sessions from everyday user activity so an attacker’s foothold cannot become fleet-wide control.

Recovery then depends on endpoints and printers that can be verified and restored from a trusted state. That is what keeps a destructive incident from becoming a recovery crisis.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
