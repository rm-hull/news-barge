---
title: Vercel pulls over 9,000 malicious 'top rated' AI skills it found stealing Windows
  credentials
source_url: https://www.techradar.com/pro/security/vercel-pulls-over-9-000-malicious-top-rated-ai-skills-it-found-stealing-windows-credentials
source_site: TechRadar UK
source_slug: techradar-uk
description: Prompt injection is not the only way to abuse AI agents
image: https://cdn.mos.cms.futurecdn.net/MZeWJhJjT34M4nQvMMX7fg-1376-80.jpg
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:37:38Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Vercel
locations:
- GitHub
organisations:
- C2
- Ethereum
- GitHub
- Hugging Face Spaces
- JFRog
- JFrog
- Leaderboard Coup
- TechRadar Pro
- Vercel
---

![an ai agent sat at a laptop](https://cdn.mos.cms.futurecdn.net/MZeWJhJjT34M4nQvMMX7fg-1376-80.jpg)

* **Researchers discover over 9,100 malicious AI skills distributed through Vercel's skills.sh platform**
* **The skills install infostealing malware targeting passwords, browser sessions, and cryptocurrency wallets**
* **Vercel removed malicious entries and introduced additional warnings**

In what appears to be the latest way to abuse artificial intelligence, cybercriminals have been flooding the skills.sh platform with malicious AI skills which download all sorts of malware on people’s devices.

The practice was first spotted by security researchers JFRog, and later confirmed by the platform’s owners, Vercel.

But first, a little context: If you haven’t heard of AI skills, these are tiny packages of instructions that teach AI agents how to perform specific tasks, such as analyzing code, searching the web, or creating documents. They give AI tools a repeatable set of steps to follow, instead of having to figure out everything from scratch every time, essentially personalizing them and customizing them for each individual’s specific needs.

On January 20, 2026, Vercel launched skills.sh, an open directory where users can share and install AI skills. It became an overnight success, now growing to host more than a million skills, with almost 280 million recorded installations by August 2026. But just as any other open directory, it wasn’t long before cybercriminals started using it as a launchpad for malware distribution.

## What happens when you download a malicious AI skill?

Which brings us to today: JFrog recently detected a malicious skill and, after a little investigating, discovered a massive campaign of more than 9,100 weaponized entries. It named it “Leaderboard Coup” and says it uses two distribution channels: 3,778 skills hosted on 33 surge.sh websites, and 5,327 skills hosted on 448 GitHub repositories. All of the repositories have names ending in ‘-kit’.

Surge.sh shows the skills were downloaded more than 100 million times, but the researchers believe these numbers are fake and most likely artificially blown up

As per the researchers, when a victim downloads and installs the skill, it instructs their agent to download and run an executable file pretending to be a diagnostics script, but in fact being just a simple malware loader. In turn, that loader downloads a fake graphics card utility executable called ‘dxgibudget.exe’ which is essentially an infostealer grabbing passwords stored in browsers, session cookies and cryptocurrency wallet information. It can also grab screenshots, track the clipboard, collect system information, and steal Steam and Roblox sessions.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The infostealer targets Windows users only, for now, and pulls its command-and-control (C2) address from an Ethereum smart contract. This practice, known as EtherHiding, makes it a lot more difficult to take down the C2 infrastructure and, as was seen in the past on attacks against Hugging Face Spaces.

## Vercel's response

All of the skills from surge.sh were missing audit results, the researchers further said, adding that many of the skills hosted on GitHub also had safe ratings.

Vercel reacted quickly, the publication further states, saying the malicious skills that impersonated popular, legitimate ones on the Hot and Trending lists of its platform were removed. The company also urged users to check if source URLs in install commands, or shell history, match the legitimate hostname and the GitHub repository.

As for the fact that many skills lacked audit results, Vercel said its auditing systems failed to do their job properly and confirmed it was working on making the process better, going forward. In the meantime, surge.sh has been removed as a source on the platform. Other skills hosted on GitHub are being investigated, as well, and skills that haven’t been scanned for security yet will now get a warning label.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
