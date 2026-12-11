---
title: Suspected Russian spies allegedly use Starlink in espionage campaign
source_url: https://www.techradar.com/pro/security/russian-linked-hackers-allegedly-use-starlink-and-decades-old-microsoft-word-macros-to-spy-on-government-agencies
source_site: TechRadar UK
source_slug: techradar-uk
description: Russian-linked hackers allegedly use Starlink and decades-old Microsoft
  Word macros to spy on government agencies
image: https://cdn.mos.cms.futurecdn.net/q9MDh9arRbmRkXvjiD4649-970-80.jpg
published: '2026-12-10T00:00:00Z'
scraped_at: '2026-12-11T05:49:04Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Caspian Raven
locations:
- Armenia
- Azerbaijan
- Bulgaria
- Central Asia
- Cloudflare Tunnel
- Georgia
- Kazakhstan
- Russia
- Türkiye
- Uzbekistan
organisations:
- CPR
- Caspian Raven
- Check Point Research
- Elon Musk
- Fortinet FortiGate
- Microsoft Exchange
- Starlink IP
- TechRadar Pro
- VBA
---

![Russia](https://cdn.mos.cms.futurecdn.net/q9MDh9arRbmRkXvjiD4649-970-80.jpg)

* **Researchers say Russian-linked espionage group Caspian Raven targeted government, energy, defense, aviation, and logistics organizations across Central Asia and beyond**
* **The attackers combined phishing, credential attacks, and legitimate remote-access tools to steal emails and maintain long-term access**
* **Investigators observed connections originating from Starlink IP addresses, although the reasons for using Starlink remain unclear**

Suspected Russian state-sponsored actors have been operating across Central Asia and neighboring regions, compromising organizations across the energy, defense, government, and aviation sectors. Their goal was to exfiltrate as much sensitive information as possible and establish persistence for continuous monitoring.

This is according to a new report from Check Point Research (CPR), which says the attackers used a combination of some very old tech and some very new tech to achieve their goal.

## Word macros and Starlink

The campaign took place between April and November this year and targeted organizations in different industries across Central Asia and beyond, including Kazakhstan, Uzbekistan, Armenia, Georgia, Azerbaijan, Türkiye, and Bulgaria. There were at least 36 confirmed attack cases and some six confirmed breaches. Of those breaches, the attackers exfiltrated data from two victims. CPR says the number of attacks is likely higher since this is just the number of confirmed attacks.

The group behind it is called Caspian Raven. It is a relatively new threat actor allegedly associated with the Russian government and tasked with obtaining vital intelligence about business operations in neighboring countries. CPR believes the group is associated with TAG-110, a threat actor previously documented by Recorded Future.

To target its victims, the group used a well-established technique — malicious Microsoft Word macros. These are miniature programs that automate tasks inside Word documents and are usually written in the Visual Basic for Applications (VBA) programming language. A macro can format documents, insert predefined text and tables, and perform other repetitive editing tasks. Macros have long been widely used in enterprise environments, making them an attractive tool for cybercriminals. Roughly a decade ago, macro-laden Word attachments were commonly used in phishing campaigns to gain system access or deploy malware.

Microsoft began blocking VBA macros in Office files downloaded from the internet by default in 2022, and the number of macro-based attacks dwindled. Caspian Raven, however, seems to have opted for this very method, despite it being mostly considered an outdated attack technique.

Besides targeted phishing, the group also used credential-based attacks. “Researchers observed password spraying against internet-facing services, including Outlook Web Access servers, alongside activity targeting Fortinet FortiGate firewalls and VPN gateways,” CPR said in its report.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The attackers also used Plink, a legitimate SSH utility for remote access, through which they established reverse connections to their infrastructure, as well as Cloudflare Tunnel, installing its cloudflared client as a Windows service.

## Probing Outlook

The primary goal was to collect sensitive email communications from Microsoft Exchange mailboxes, the researchers said. “Correspondence between energy producers, government ministries and international buyers could reveal confidential contract negotiations, anticipated production changes or plans to redirect oil exports through routes that bypass Russia,” they added. “Similar access to government and defense communications could provide insight into regional security partnerships and diplomatic developments.”

However, the researchers could not determine exactly which files the attackers stole — only that the data was taken from organizations in Kazakhstan. To nab the data, Caspian Raven used a post-compromise tool designed to connect to Exchange servers and download mailbox contents in bulk, including messages in Inbox, Sent, Drafts, Trash, and Junk folders.

But perhaps the most interesting thing about this campaign was the apparent use of Elon Musk’s Starlink internet. Most of the attackers' connections were routed through as many as three virtual private servers before reaching targeted networks, and some of the connections originated from Starlink IP addresses in Bulgaria.

Starlink users in neighboring countries can also appear under Bulgarian IP addresses, CPR stressed, so the devices were not necessarily located there.

“While the multiple server hops indicate a deliberate effort to conceal the origin of connections, CPR could not confirm whether Starlink was specifically selected for that purpose,” CPR concluded.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
