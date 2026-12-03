---
title: Experts warn Microsoft Store infiltrated by fake 2FA and AI apps to hide malware
source_url: https://www.techradar.com/pro/security/experts-warn-microsoft-store-infiltrated-by-fake-2fa-and-ai-apps-to-hide-malware
source_site: TechRadar UK
source_slug: techradar-uk
description: Four malicious apps wiggled their way into Microsoft's official app repository
image: https://cdn.mos.cms.futurecdn.net/YveYK6wYHsvJugwBuGQtsN-1920-80.png
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-03T12:00:40Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- 2FA Code Engine
- Apple’s App Store
- Ascalora
- Caphyon SRL
- FILIP KOZJAK
- Google Ads
- Google’s Play Store
- LinkedIn
- MFA
- Meta Ads
- Microsoft Defender
- Microsoft Store
- Palo Alto
- TechRadar Pro
- Telegram
- UAC
- Unit 42
- Velora Auth
- Vespera Auth
---

![Windows 11 showing Microsoft Store](https://cdn.mos.cms.futurecdn.net/YveYK6wYHsvJugwBuGQtsN-1920-80.png)

* **Researchers found four malicious apps in the Microsoft Store posing as authenticator tools and an AI image upscaler**
* **The apps functioned as malware loaders, collecting system information and downloading additional payloads from attacker-controlled servers**
* **Users who installed the apps are advised to remove them, scan their devices, rotate credentials, and reconfigure MFA using trusted applications**

Security researchers from Palo Alto’s Unit 42 found four apps in Microsoft’s official app store that were actually malicious, serving as launchpads and backdoors. They have since been removed from the repository, but if you have already installed them, now would be a good time to remove them and sanitize your devices and online accounts.

In its report, Unit 42 listed 2FA Code Engine, Velora Auth, Vespera Auth, and Ascalora as the malicious apps. The first three are fake multi-factor authentication apps, claiming to provide local 2FA for the users, while the last one was advertised as a local AI image upscaler for Windows.

Instead, all four acted as malware loaders - they collected identifying information about infected computers, established a connection to the attackers’ C2 infrastructure and downloaded additional malicious payloads, as instructed.

## Malvertising and SEO poisoning

Aside from 2FA Code Engine, the apps worked as advertised, which made spotting the attack that much harder. According to *BleepingComputer*, they have been downloaded “hundreds of times” before being taken down.

Most of these payloads installed trojanized versions of legitimate software, such as Boost Note or GitHub desktop, established persistence through Windows scheduled tasks and registry entries, and allowed attackers to execute additional malicious code remotely. On computers with third-party antivirus solutions installed, the apps went into silent mode, withholding further actions, while on computers with Microsoft Defender, they requested admin privileges through a UAC prompt and tried to get the C: drive excluded from antivirus scans.

“We discovered four trojanized apps on the Microsoft Store and coordinated with Microsoft for takedown,” Unit 42 said in a brief announcement on LinkedIn.

“These apps bypassed sandboxing, used Telegram XOR markers for C2 & deployed persistent Trojans.”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The researchers did not explain exactly how these apps made it into Microsoft’s store, and whether or not there were any counterparts on Google’s Play Store, or Apple’s App Store.

They did not attribute them to any specific threat actor, aside from saying the first one used an installer signed by FILIP KOZJAK and Caphyon SRL, while the remaining three used Microsoft-signed installers. The distribution was also split the same way - 2FA Code Engine was the first one to emerge, followed by the remaining three. 2FA Code Engine was also the only app to have been Win32-based, while the others were MSIX-packaged.

The attackers spread the word through malvertising and SEO poisoning, the researchers said. They likely used stolen payment cards and compromised business accounts to purchase ads on reputable ad networks such as Google Ads or Meta Ads, and published numerous articles across the web, all linking back to the apps. That way, when victims searched for 2FA apps or AI-powered image upscalers, Google, Bing, and other search engines would recommend these apps.

## What to do if you downloaded malicious MFA apps

The campaign started in September this year and apparently lasted until the apps were removed. If you have downloaded any of the abovementioned apps, consider all accounts you enrolled as potentially compromised. Therefore, make sure to uninstall the apps as soon as possible, run a deep antivirus scan, rotate all credentials, and re-enroll multi-factor authentication (MFA) using a trusted authenticator.

Instead of searching for one and risking being offered a malicious alternative, you could read our in-depth guide on best authenticator apps and choose from there.

An even better alternative would be to activate passkeys and biometric authentication wherever possible. When you create a passkey, your device generates two cryptographic keys: one stored on your device and another shared with the website. When you log in, the two keys work together to verify your identity so, by design, they cannot be stolen through phishing websites or infostealer malware such as these apps.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
