---
title: Attackers spam Hugging Face and GitHub with thousands of fake game-cheat pages
  steering users toward malware
source_url: https://www.techradar.com/pro/security/attackers-spam-hugging-face-and-github-with-thousands-of-fake-game-cheat-pages-steering-users-toward-malware
source_site: TechRadar UK
source_slug: techradar-uk
description: No, it's not an auto-farming script, it's an infostealer
image: https://cdn.mos.cms.futurecdn.net/6ANmq4eB3PR27ggGYySMeC-1280-80.png
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-03T12:01:19Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- GitHub
locations:
- JFrog
organisations:
- GitHub
- Hugging Face
- Hugging Face Spaces
- JFrog Security Research
- TechRadar Pro
---

![Roblox logo, with the feed of games on the background ](https://cdn.mos.cms.futurecdn.net/6ANmq4eB3PR27ggGYySMeC-1280-80.png)

* **Attackers abused thousands of Hugging Face Spaces and GitHub repositories to distribute malware disguised as Roblox automation and scripting tools**
* **Victims were redirected through fake software-release pages and tricked into running commands that installed credential-stealing malware**
* **The infostealer targeted browser passwords, session cookies, Roblox and Steam tokens, screenshots, and other sensitive data**

If you find a Hugging Face Spaces or a GitHub promising scripting and automation tools for Roblox, turn back - it could be a trick to get you to download an infostealer that will grab your passwords, Roblox and Steam session tokens, and other valuable secrets.

Cybersecurity researchers JFrog Security Research uncovered a large-scale campaign abusing these two popular platforms.

The hackers, whose identities or names were not mentioned, created at least 3,501 Hugging Face Spaces and linked them to at least 1,559 GitHub repositories. They also built at least 201 model repositories, some of which contained spoofed pages, while others were completely empty.

## How the attack plays out

According to JFrog, the bulk of the activity took place on November 29 and 30 2026, when the attackers created more than 1,500 repositories in a span of 11 hours. The accounts boosted each other, trading some 340,000 GitHub stars among themselves (roughly 200 stars per repository).

On Hugging Face, JFrog found 175 accounts hosting the 3,501 pages. Most of them were registered last year, while all of the pages were created on the same day.

The attack plays out like this: a victim lands on a Hugging Face Space (a hosted application or demo that lets developers run AI models directly in the browser) and is then redirected to the corresponding GitHub repository where they’re shown more details about the “tool”. In one instance, the attackers advertised a Roblox scripting and automation tool called Peroxide Script GUI, with features such as auto-farming, visual overlays and teleportation profiles.

They are then redirected once again, this time from GitHub to an external website spoofing a verified software release page. On this page, the victims were shown a classic ClickFix bait: in order to download the game cheat, they were told to copy a command, open the Windows Run dialog, and paste it to start the installation process. There was also the option to download a password-protected ZIP archive, as well.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

But instead of getting game cheats, all victims would get is an infostealer. The researchers said it grabbed browser passwords, cookies, browsing history, autofill information, Roblox and Steam session tokens, clipboard contents and screenshots. They didn’t attribute the malware to any specific malware family or known threat actor.

## Attacking in waves

JFrog says there were at least three “waves” of activity, in which attackers created new repositories and promotional pages, while letting older ones deprecate and disappear. One earlier wave involved around 500 repositories GitHub had already taken down, along with the associated accounts. A separate one, taking place on (or around) November 25, was found when researchers found a Hugging Face link that was pointing to a nonexistent repository.

The waves don’t last long, but the researchers think it is by design. The attackers don’t expect the pages to last more than a couple of days before being terminated, and by the time that happens, they will have already prepared the next batch.

The company said it had reported the incident to both Hugging Face and GitHub, and the former has “already disabled the affected Spaces and taken action”. GitHub was said to be currently investigating the incident.

Defending against these kinds of scams is relatively simple - don’t download game cheats. Also, any solution that requires the user to copy and paste a command in Windows Run or PowerShell is most likely a ClickFix attack that will just download infostealers or backdoors. Anyone who has already run a suspicious installer should disconnect the affected device, revoke potentially compromised sessions and change passwords from a clean device.

*Via* * The Hacker News*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
