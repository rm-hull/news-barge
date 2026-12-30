---
title: 12-year-old 'BunkerBuster' Linux kernel security flaw could let attackers get
  past firewalls
source_url: https://www.techradar.com/pro/security/12-year-old-bunkerbuster-linux-kernel-security-flaw-could-let-attackers-get-past-firewalls
source_site: TechRadar UK
source_slug: techradar-uk
description: BunkerBuster allows remote attackers to bypass host-based IPv6 firewall
  rules
image: https://cdn.mos.cms.futurecdn.net/4df2346ff72793b08163ca192630a245-1464-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-30T21:17:30Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- BunkerBuster
organisations:
- Ikotas Labs
- Linux
- TechRadar Pro
---

![Close up of the Linux penguin.](https://cdn.mos.cms.futurecdn.net/4df2346ff72793b08163ca192630a245-1464-80.jpg)

* **Researchers discover 12-year-old Linux vulnerability allowing attackers to bypass IPv6 firewall rules**
* **The flaw could expose restricted services, including SSH, without bypassing their authentication**
* **A patch is available, and administrators are urged to update affected Linux systems**

For 12 years, a vulnerability in Linux kernel’s IPv6 stack was hiding in plain sight, allowing threat actors to bypass firewall rules and access otherwise restricted services.

There is no evidence anyone abused it in the past, but it has now been fixed, and Linux users are urged to apply the patch without delay.

Japanese security researchers Ikotas Labs disclosed finding a bug in the kernel’s Netfilter subsystem they named BunkerBuster. It allows remote attackers to bypass host-based IPv6 firewall rules and access restricted services (for example, SSH), even if the firewall was set up to block external access. It is now being tracked as CVE-2026-157642, but it has not yet been assigned a severity score.

## How serious is BunkerBuster?

"The Linux host firewall checks fields such as the protocol and destination port to decide whether to allow a packet through,” Ikotas Labs explained in their security advisory. “When the kernel reassembled an IPv6 packet containing certain extension headers, it could record the wrong position for the transport header, which contains the destination port."

"An attacker can exploit this discrepancy to make a packet match traffic the firewall allows,” the researchers further explained. “The server's TCP stack then reads the actual destination port from the same packet. This lets the attacker connect to the protected service while the rule blocking external connections is still in effect."

Ikotas managed to confirm the flaw on Ubuntu and Arch Linux, reaching services that were blocked by the host firewall over the internet, through an IPv6 connection.

They recorded a video of them testing the proof-of-concept (PoC) exploit, targeting Ubuntu 24.04 LTS Server (Linux 6.8.0-147-generic) and ultimately logging in to a restricted service as a regular user.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

If your organization relies on host-based firewalls to protect internal services, you have reason to be worried. Some admins use these rules to keep databases, remote admin tools, or management interfaces inaccessible from the public internet, and sometimes don’t add extra security controls, thinking they are unnecessary.

The good news is that bypassing the firewall doesn’t automatically give attackers admin privileges, or unrestricted access. They still need to work around any authentication mechanisms protecting the exposed services or find additional vulnerabilities to exploit.

Still, having access to begin with is a first, major step, towards creating new opportunities for compromise, and as such should be taken seriously.

In theory, all Linux distributions are affected. However, in order to fully exploit the flaw, the target server needs fragmented IPv6 packets reaching an unpatched Linux host, and that depends primarily on what other traffic the firewall allows to go through.

## A fix already submitted

Ikotas built a fix and submitted it upstream, it said.

“We reported the issue to the Linux kernel developers and submitted a patch. The upstream fix is based on our patch and keeps the transport header position correct after reassembly,” the advisory reads. The fix can be found on this GitHub link, for Linux 6.6.166, 6.12.123, 6.18.69, 7.3.10, and 7.4. Linux distros are expected to backport the patch to older supported kernels.

If your Linux distribution still hasn’t received a kernel fix, a temporary mitigation is available. You can disable IPv6 packet handling, thus eliminating exposure to IPv6 fragment reassembly flaws. According to *BleepingComputer*, here’s how to do it:

net.ipv6.conf.all.disable\_ipv6 = 1

net.ipv6.conf.default.disable\_ipv6 = 1

Still, there is a caveat. Disabling IPv6 disables all IPv6 networking capabilities system-wide, which means applications, services, or container networks that depend on IPv6 interfaces or IPv6 loopback connectivity might break.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
