---
title: PureVPN Mac security flaw could give hackers powerful access to your Mac —
  and the company hasn’t responded
source_url: https://www.techradar.com/vpn/vpn-services/purevpn-mac-security-flaw-could-give-hackers-powerful-access-to-your-mac-and-the-company-hasnt-responded
source_site: TechRadar UK
source_slug: techradar-uk
description: A public exploit code raises security concerns, but the risk to current
  PureVPN users remains unclear
image: https://cdn.mos.cms.futurecdn.net/6jCU7g69q5NmdHDHRede4N-1280-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:56:19Z'
categories:
- Technology & Software
- Business & Entrepreneurship
- Personal Finance & Investing
people:
- Mike Williams
locations: []
organisations:
- Mac
- PureVPN
- TechRadar Technical
- VPN
---

![PureVPN logo on laptop screen](https://cdn.mos.cms.futurecdn.net/6jCU7g69q5NmdHDHRede4N-1280-80.jpg)

* **CVE-2026-150717 is a high-severity vulnerability affecting PureVPN for macOS version 7.2.1 and earlier.**
* **The flaw could allow malicious local processes to execute commands with root privileges, potentially giving attackers extensive control over affected Mac systems.**
* **The researcher who found the flaw claims PureVPN never responded to the report.**

A high-severity vulnerability has been disclosed in an older version of PureVPN’s macOS app.

Published on December 13 as CVE-2026-150717, the flaw could allow malware already running on affected Macs to gain root access (the highest level of system access).

This doesn’t directly compromise the VPN’s encryption. Instead, it could let malicious software execute commands, install programs, or modify critical system settings.

Effectively, this could give attackers extensive control over the computer.

The researcher who found the vulnerability says that PureVPN never responded to the original report, and they have now published their technical findings and proof-of-concept code.

It’s unclear whether newer versions of the app remain vulnerable as no fix has been publicly confirmed for this specific flaw.

## How the PureVPN vulnerability could give attackers control of your Mac

The flaw centers on a privileged background helper that PureVPN’s macOS app installs to carry out system-level tasks.

According to the researcher’s technical report, where this helper fails is that it doesn’t properly verify the identity of the processes trying to communicate with it.

This means that a malicious program already running on an affected Mac could connect to the helper and persuade it to execute commands as root (the highest privilege level in macOS, normally reserved for trusted administrative operations).

As TechRadar Technical Editor Mike Williams explains, this vulnerability could allow malware to “run commands with more rights, essentially helping it take over your system.”

In practice, this could mean changing firewall rules, modifying DNS settings, installing malicious software with increased permissions, or even replacing PureVPN’s privileged helper with malicious code.

It’s worth noting that this is a local privilege-escalation flaw. An attacker needs an existing foothold on the Mac; just having PureVPN installed won’t allow someone to gain remote access. And the vulnerability itself doesn’t mean that the VPN’s encryption is compromised, or that users’ traffic will be exposed.

## Researcher claims PureVPN didn't respond—but is the flaw still present?

According to the vulnerability disclosure, PureVPN was notified about the flaw but never responded.

The researcher has since published a technical report and proof-of-concept exploit on GitHub, providing plenty of detail for others to attempt to reproduce the attack. This makes clarity around a fix particularly important, though as of now, there are no publicly confirmed reports of the vulnerability being exploited in the wild.

However, there’s an important caveat: the research focuses on PureVPN for macOS version 7.2.1, which PureVPN’s release notes date to December 19, 2019.

The company’s most recent listed version is 9.48.0, released on November 25, 2026. There’s no verified evidence that this newer release is affected, but PureVPN hasn’t publicly confirmed whether or not the underlying issue has been resolved.

TechRadar reached out to PureVPN to ask whether newer versions are vulnerable and what users should do, but received no response to our request for comment.

For now, Mac users should check their installed PureVPN version, apply available updates, and avoid untrusted software.

Keeping your app updated is good practice, but at the time of writing, updates haven’t been confirmed to fix this particular flaw. You can also contact PureVPN directly to establish whether your installation is affected.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
