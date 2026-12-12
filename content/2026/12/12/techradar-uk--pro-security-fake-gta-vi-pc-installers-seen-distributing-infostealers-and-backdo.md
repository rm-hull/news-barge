---
title: Fake GTA VI PC installers seen distributing infostealers and backdoors
source_url: https://www.techradar.com/pro/security/fake-gta-vi-pc-installers-seen-distributing-infostealers-and-backdoors
source_site: TechRadar UK
source_slug: techradar-uk
description: No, GTA VI is not out for PC yet
image: https://cdn.mos.cms.futurecdn.net/d6hyJSK4zeovfpUATgzRGZ-1024-80.jpg
published: '2026-12-12T00:00:00Z'
scraped_at: '2026-12-12T14:45:33Z'
categories:
- Technology & Software
people:
- Cyberleek
- Grant Wilsey
- Huntress
- Matt Poto
locations:
- GitHub
- Hongdae Station
- Seoul
- South Korea
organisations:
- Cyberleek
- DLL
- Discord
- GTA
- GitHub
- Grand Theft Auto VI
- Huntress
- ISO
- Leonida
- Microsoft
- PC
- Rockstar Games
- Sony
- Take-Two Interactive
- TechRadar Pro
---

![People walk by a subway advertisement for the newly released Grand Theft Auto VI at Hongdae Station in Seoul, South Korea on Thursday, Nov. 19, 2026](https://cdn.mos.cms.futurecdn.net/d6hyJSK4zeovfpUATgzRGZ-1024-80.jpg)

* **Cybercriminals are exploiting demand for a PC version of Grand Theft Auto VI by distributing malware disguised as game downloads and unofficial ports**
* **Researchers observed campaigns using GitHub repositories, fake installers, ClickFix lures, and DLL sideloading to deploy infostealers and backdoors**
* **Victims risk losing browser credentials, gaming accounts, session tokens, cryptocurrency wallets, and other sensitive data through these fake GTA VI downloads**

If, anywhere in the vast jungles of the interwebs, you stumble upon something claiming to be a working PC version of Grand Theft Auto VI (GTA), resist the urge to download and run it. It is, almost certainly, either an infostealer, or a backdoor. This the warning given out by cybersecurity researchers Huntress, who have been tracking the hype following up to the release of GTA and how criminals are taking advantage of the event to distribute malware.

## Grand Malware Distribution

GTA VI is, without a doubt, the most anticipated game of the decade. More than 13 years in the making, the hype surrounding it was unlike anything we’ve seen in the gaming industry, probably ever. As such, it served as a great lure for cybercriminals, as well. People were looking for leaked versions, alpha versions, or demos, anywhere from the dark web to the comment sections on YouTube videos.

Security researchers Huntress were following along, tracking how criminals were using this hype to deliver infostealers, backdoors, and various trojans. Numerous websites emerged, propped up by SEO poisoning, offering ISO files with a fake game’s installation executables. Then came someone with the alias Cyberleek, who claimed to have stolen a working version of the game. They released YouTube videos showing gameplay, and even the game’s ending.

Soon after, the game was officially released. On November 19, Rockstar Games released it for Sony’s Playstation and Microsoft’s Xbox, but not PC. The fact, together with Cyberleek’s earlier efforts, kicked off a community that sought to get the game up and running on Windows. Huntress says that one of the projects, called Leonida, drew more than 180,000 members on Discord and even forced developers Take-Two Interactive to issue a DMCA notice and remove the project, together with roughly 3,000 GitHub forks.

Cyberleek’s efforts, as well as those of the wider gaming and hacking communities, drew a lot of interest, both from the gamers, and from the media. A person searching for “GTA 6 for PC” might find reputable sources discussing the idea. Unfortunately, this makes the job of a cybercriminal even easier, since it blurs the line between a ‘clean’ project with somewhat good intentions, and a ‘dirty’ one whose only goal is to distribute malware.

## A new wave of malware

This is what Huntress is now warning about. In its newest report, “GTA VI Release Sparks a New Wave of Malware,” written by Grant Wilsey and Matt Poto, the researchers said they found alleged GTA downloads “in many places”, including notorious piracy sites, clearweb websites, and even YouTube.

GitHub seems to be a particularly attractive target, though, as “many of the current attempts (sans malware) to bring the game to PC are also hosted there.” In other words, it’s easy to confuse a legitimate attempt with an outright scam.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

“GitHub is also a trusted domain, so threat actors can avoid using a sketchy-looking link,” Huntress explained. “Attackers also boosted credibility by inflating star counts and polishing READMEs, making brand-new malicious repositories look like established, trustworthy projects.”

In the weeks and days following up to the release of the game, most of the scams were revolving around ISO files (virtual disks that can be ‘mounted’ to install the contents). This time around, the attacks have diversified and include ClickFix lures, DLL sideloading, and more.

In one of the attacks Huntress observed, threat actors created a GitHub lookalike page that told the victim to “temporarily pause” Microsoft Defender’s real-time protection, open PowerShell, and paste a command to download and run a remote script. This is a typical ClickFix-styled attack.

In a different attack, the researchers saw attackers distributing gVim (the graphical version of the Vim text editor) together with a malicious vim64.dll file. The victim would download both, run the legitimate text editor which would, in turn, run the malicious DLL file and drop an infostealer. While the malware was being installed, the DLL would repeatedly prompt for admin rights until the victim accepts, check for sandboxes, patch certain Windows components, create multiple scheduled tasks to survive reboots, and display a fake “Application Error” to make the victim believe the install simply failed.

The infostealer grabs browser passwords, session cookies, Steam and Roblox sessions, and more.

The third observed scam was the most straightforward one - the victim would receive RuntimeBroker.exe, an executable which installs REVSTEALER, an infostealer nabbing browser logins and cookies, crypto wallets, password manager files, messenger and gaming sessions, VPN and remote access clients, and documents.

So, if you’re still looking for the PC version of GTA VI, it’s not yet released. Everything else probably just wants your passwords.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
