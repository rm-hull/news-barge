---
title: '''I really didn''t want to drop this as a 0 day'': Researcher releases iOS
  security flaw after getting annoyed at Apple''s lack of reply'
source_url: https://www.techradar.com/pro/security/i-really-didnt-want-to-drop-this-as-a-0-day-researcher-releases-ios-security-flaw-after-getting-annoyed-at-apples-lack-of-reply
source_site: TechRadar UK
source_slug: techradar-uk
description: A researcher found a flaw in July 2026 which still hasn't been fixed
image: https://cdn.mos.cms.futurecdn.net/WDQdPBSmJqJCpznr5ipA3Z-2000-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T19:44:30Z'
categories:
- Technology & Software
people:
- AKA ‘lostfnm
- Hotd0g
- Lostfnm
- Simon Munch
locations:
- Hotd0g
organisations:
- AI
- App Group
- App Store
- Apple Insider
- FaceTime
- GitHub
- Hotd0g
- TechRadar Pro
---

![The iPhone keyboard](https://cdn.mos.cms.futurecdn.net/WDQdPBSmJqJCpznr5ipA3Z-1920-80.jpg)

* **A researcher disclosed a sandbox-escape iOS vulnerability called Hotd0g**
* **The flaw reportedly affects a wide range of iOS versions and could expose photos**
* **Apple has not yet released a fix, but there is currently no evidence the vulnerability has been exploited in real-world attacks**

A malicious iOS app could break out of its sandbox and access files belonging to other apps - files it should not have access to without explicit permission, meaning that, in theory, an iPhone app could steal people’s photos, edit documents, and even delete files from the device - permanently.

Cybersecurity researcher Simon Munch, AKA ‘lostfnm’ recently published his work as a way of pressuring Apple into coming back with a fix (but also as a way to protect his work and make sure it doesn’t get claimed by someone else).

The vulnerability Munch apparently found is a missing authorization check in a background process that runs and syncs shortcuts. By chaining it to a vulnerability in Apple’s photo file handling system, he was able to read documents stored on the devices, view photos, and even edit files used by other apps. He claims to have found it roughly five months ago and reported it to Apple on July 24 2026, naming it ‘Hotd0g’.

## Whose discovery is it, anyway?

Lostfnm said the vulnerability is present in all versions of iOS from 15.0 through 27.3 release candidate, which developers received a week ago. It cannot be used, however, to access Keychain data, or live Health data. Encrypted files are most likely not readable, either.

Apple allegedly planned on releasing a fix in autumn 2026 but subsequently dropped it from its plans. In the meantime, two other people got their hands on the exploit, even though Munch said he never shared it with anyone. So, in order to pressure Apple into releasing a fix, and to make sure some of those other people don’t take credit for his work, the researcher published his findings on GitHub on December 11.

"I really didn't want to drop this as a 0 day," Munch said.

*Apple Insider* notes that publicly disclosing security issues before a fix is released disqualifies the researcher from receiving any bounty. Munch, however, did not share the details of his findings, so it’s difficult to tell if he disqualified himself this way or not. Apple claims it fixes most reports within a 90-day window, although it doesn’t guarantee a patch being released on time.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

A handful of iOS sandbox escape vulnerabilities were recently discovered. In November, security researchers found one dubbed ‘worse\_query’, which allowed apps with certain App Group entitlements to access data belonging to other apps.

Apple has also addressed multiple sandbox escape flaws in its December security updates, including CVE-2026-132413 and CVE-2026-132466. The former involved a race condition that could allow an application to escape its sandbox, while the latter was an out-of-bounds write vulnerability in FaceTime.

## How to defend against Hotd0g

So far, there is no evidence that the vulnerability was discovered by malicious actors or used in the wild. Still, iPhone and iPad users would do good by avoiding installing software from unofficial sources and making sure they removed all apps installed from outside the App Store. Even apps found in the App Store can sometimes turn out to be malicious, so it is also advised to read user reviews before installing anything. If the reviews seem too artificial or vague, it might mean they were spoofed with the help of AI.

Keeping the operating system up to date at all times is another good advice to follow. Users should navigate to Settings - General - Software Update on their devices and make sure to install new security updates as soon as they arrive. Any third-party updates claiming to have a fix for Hotd0g should be considered malicious.

At press time, the newest versions of iOS and iPadOS were 27.2.1, and neither claimed to have a fix for Hotd0g.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
