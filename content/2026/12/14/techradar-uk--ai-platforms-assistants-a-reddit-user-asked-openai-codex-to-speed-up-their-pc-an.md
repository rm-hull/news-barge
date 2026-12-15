---
title: A Reddit user asked OpenAI Codex to speed up their PC — and it accidentally
  found a hidden crypto miner that was running for over a year
source_url: https://www.techradar.com/ai-platforms-assistants/a-reddit-user-asked-openai-codex-to-speed-up-their-pc-and-it-accidentally-found-a-hidden-crypto-miner-that-was-running-for-over-a-year
source_site: TechRadar UK
source_slug: techradar-uk
description: Codex helped spot a hidden malicious crypto miner
image: https://cdn.mos.cms.futurecdn.net/ZBZBgPXCmc2BbFJoUUxX8W-1920-80.jpg
published: '2026-12-14T00:00:00Z'
scraped_at: '2026-12-15T08:25:28Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- AI
- Codex
- DRM
- Microsoft Defender
- PC
- Reddit
- Task Manager
- XMRig
---

![On the left, a close-up of a smartphone screen displaying the Codex app. On the right, a macro shot of tiny miners digging for bitcoin on a motherboard.](https://cdn.mos.cms.futurecdn.net/ZBZBgPXCmc2BbFJoUUxX8W-1920-80.jpg)

* **OpenAI Codex was used to free up space and optimize boot times**
* **The AI tool found an XMRig crypto miner that had bypassed Windows Defender**
* **The malicious miner had been running undetected since March 2025**

Having an AI agent improve boot speeds and declutter storage isn’t most people’s idea of a cybersecurity strategy, but in a strange stroke of luck one Reddit user managed to uncover a hidden piece of malware that had gone undetected for over a year.

On the r/ChatGPT subreddit, the user described how an initial prompt for Codex to clean up old files and increase the boot speed led the AI to uncover an XMRig miner disguised as an executable named Drag.

As far as the user could recall, the crypto miner had been running on the PC since at least March 2025 — meaning the malicious file had been silently mining away for over a year without being detected.

## How did a crypto miner hide for so long?

Malicious crypto miners are designed to hide in plain sight, siphoning off some of your CPU or GPU usage to quietly ‘mine’ cryptocurrency using your hardware to solve complex mathematical problems. In many cases, they will try to remain incognito by throttling their own usage when Task Manager is opened to prevent them from being detected. In this case, that’s exactly what had happened.

Even more sneakily, the crypto miner had added itself directly to Microsoft Defender’s exclusion list. So even if the user ran a full system scan, the crypto miner would remain undetected.

As Codex had been granted permission to inspect running processes, startup directories, and system logs directly, it immediately spotted the anomalous background task. The crypto miner had been set to run in the background using half of the available CPU threads, and was connected to five external cryptocurrency mining proxies using encrypted connections.

Even if the process was spotted by a user and ended, the malicious file also had a failsafe that would restart the process every 30 minutes while the PC was on.

Sign up for breaking news, reviews, opinion, top tech deals, and more.

While Codex had identified the culprit and removed it successfully, commenters were quick to point out that the user’s PC may not be entirely safe. Given that the user had likely become infected while trying to dodge DRM, it's entirely possible that a secondary backdoor or kernel-level rootkit was installed to maintain persistent access — something only a full OS reimage will fix.

When it comes to using AI tools to diagnose PC issues and run routine cleanup, we’ve already seen the horror stories of AI agents accidentally deleting entire databases of information. So if you don’t know what you’re doing it might be best to ask someone who does. And when it comes to keeping your PC free of harmful files, stick to legitimate software from verified sources. While AI agents like Codex could prove surprisingly useful for diagnosing PC problems, they’re no substitute for dedicated antivirus software or good cybersecurity habits.

![An Apple MacBook Air against a white background](https://cdn.mos.cms.futurecdn.net/LocVgRosBUWfJzDitFzhKR-140-80.png)

➡️ **Read our full guide to the best laptops1. Best overall:**Apple MacBook Air 13-inch M5** 2. Best budget:**Apple MacBook Neo** 3. Best Windows 11 laptop**Microsoft Surface Laptop 13-inch** 4. Best thin and light:**Lenovo Yoga Slim 9i** 5. Best Ultrabook**  
Asus Zenbook S 16
