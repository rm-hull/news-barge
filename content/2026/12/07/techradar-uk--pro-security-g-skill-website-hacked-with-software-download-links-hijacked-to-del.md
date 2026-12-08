---
title: G.SKILL website hacked, with software download links hijacked to deliver malware
source_url: https://www.techradar.com/pro/security/g-skill-website-hacked-with-software-download-links-hijacked-to-deliver-malware
source_site: TechRadar UK
source_slug: techradar-uk
description: Some users felt something was amiss
image: https://cdn.mos.cms.futurecdn.net/BsnMKVyyNGEZMWVUsFD6vn-2560-80.jpg
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-08T04:18:48Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- BleepingComputer
- G-SKILL
- G.SKILL
- PC
- Reddit
- Ripjaws RAM
- TechRadar Pro
- Trident Z
---

![Proactive Cybersecurity Service That Neutralizes Threats Within a Digital Network - Conceptual Illustration](https://cdn.mos.cms.futurecdn.net/BsnMKVyyNGEZMWVUsFD6vn-1920-80.jpg)

* **Attackers compromise G.SKILL official website and replaced software download links with malware-laced installers**
* **Victims who downloaded the affected software received a backdoor capable of profiling systems and executing attacker-controlled code**
* **Users who installed the malicious package are advised to disconnect affected devices, change passwords, and consider a clean Windows reinstall**

Downloading software from shady sources and getting a malware infection must be painful - but being careful to only open official, recognized websites and suffering the same fate stings a lot more - but this is exactly what happened to some G.SKILL users who recently tried to download software from the company’s main website.

G.SKILL is a Taiwanese hardware manufacturer which builds RAM chips, SSDs, gaming peripherals, computer cases, CPU cooling systems, and more. Its RAM solutions are particularly popular among PC gamers and hardware enthusiasts and its well-established global brands, Trident Z and Ripjaws RAM, are widely recognized in the PC hardware community.

In late November 2026, someone managed to break into its website and replace the download links for some of its software products. Instead of navigating visitors to the company’s actual domain (.com) to download official software, the site was sending them to gskill[.]cfd, a domain built primarily to hide the malware in plain sight.

## Six days of infections

*BleepingComputer* reported some visitors realized what happened when their uBlock Origin browser extension blocked access to the malicious domain and instead displayed a warning.

It seems the attackers replaced the download link for G-SKILL’s Trident Z Lighting Control software, a utility for controlling the RGB lighting effects on compatible RAM modules. They bundled a modified version of Twake Desktop, which is a legitimate app for cloud-based file sync and collaboration, into the malicious installer so when victims tried to install the lighting program, they ended up with a trojanized sync app instead.

The malware was apparently planted on November 30 2026, and it was removed almost a week later, on December 5. On G.SKILL’s download page, a warning says “if you downloaded any software from our website on or after November 30, 2026, please do not run the installer. If you have already run the installer, please immediately disconnect the affected computer from the network and perform a full malware scan. We also strongly recommend changing your passwords using a separate, trusted device while the affected computer is powered off.”

The company also advised victims to perform a clean Windows installation if possible, “as it remains unclear whether any additional commands were executed or malware was deployed on affected devices.”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## A potent backdoor

According to *BleepingComputer*, whose experts analyzed the malware’s sample, G.SKILL’s site was used to disseminate a backdoor which, once installed, first establishes persistence by configuring the executable to automatically start when users log into Windows.

It then profiles the computer by generating a unique identifier, and sends the computer’s name, Windows username, victim identifier, and campaign identifiers, back to the attackers. After that it goes into standby, pinging for new commands every three minutes. Attackers can remotely launch JavaScript code or download and launch additional malware as needed.

At this time, it is impossible to tell how many people fell victim.

On Reddit, there are multiple threads warning users about the compromised website, and they have hundreds of likes and dozens of comments. Some Redditors said they only realized what had happened after getting infected, while others explained installing the infected software but quitting halfway through since the entire installation process “felt weird”. Some also said they scanned the executables with their antivirus solutions and found nothing: “Still extremely suspicious,” one redditor said.

General consensus is that whoever installed the malicious software should reinstall a clean version of Windows, just to be on the safe side. Users are also disappointed how “easy” it is to break into official websites and to use them as malware launchpads.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
