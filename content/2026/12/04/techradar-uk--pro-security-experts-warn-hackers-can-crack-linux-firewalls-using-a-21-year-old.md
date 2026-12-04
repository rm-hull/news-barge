---
title: Experts warn hackers can crack Linux firewalls using a 21-year-old security
  flaw
source_url: https://www.techradar.com/pro/security/experts-warn-hackers-can-crack-linux-firewalls-using-a-21-year-old-security-flaw
source_site: TechRadar UK
source_slug: techradar-uk
description: Time to get patching...again
image: https://cdn.mos.cms.futurecdn.net/XPeygQKsauMqATxQynZwWL-1920-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:45:53Z'
categories:
- Technology & Software
people:
- Jérémy Jean
- Trixie
locations:
- France
- Salt Typhoon
- US
organisations:
- ANSSI
- Bookworm
- CISA
- Cryptography Lab
- Debian 13
- National Agency for the Security of Information Systems
- Palo Alto Networks
- RCE
- Red Hat
- TechRadar Pro
- Trend Micro
---

![INUX - word on Computer keyboard keys](https://cdn.mos.cms.futurecdn.net/XPeygQKsauMqATxQynZwWL-1920-80.jpg)

* **Researchers disclose critical Linux kernel flaw in the Netfilter connection-tracking system that can allow attackers to bypass firewall protections**
* **The vulnerability reportedly remained undiscovered for nearly 21 years and affects a wide range of Linux kernel versions**
* **Administrators are urged to apply available patches promptly, as successful exploitation could expose otherwise restricted internal services and systems**

Researchers have uncovered a critical-severity vulnerability in the Linux kernel which allowed malicious actors to get around firewall rules and possibly access internal applications, databases, or admin interfaces.

To make matters worse, the flaw has been hiding in the Linux kernel for more than two decades - almost 21 years to be exact.

The bug is tracked as CVE-2026-139281, and is described as an integer truncation bug in Linux kernel's Netfilter connection tracking (conntrack) subsystem. This subsystem monitors network connections and tracks incoming and outgoing packets, so firewalls can determine which traffic to allow or block.

## Who patched and who's still working?

In its advisory, Red Hat explained: "A remote attacker can exploit this vulnerability by sending specially crafted IPv6 packet fragments with long extension headers, causing an internal byte offset calculation to overflow and truncate."

"This error corrupts packet header data during reassembly, leading connection tracking to misclassify network traffic. Consequently, malicious network traffic may bypass firewall rules and reach restricted services." The bug has since been rated 9.1/10 (critical).

Citing the CVE record, *BleepingComputer* reports the bug was introduced in Linux kernel version 2.6.15, which was released in January 2006. It was discovered last summer by Jérémy Jean, Deputy Head of the Cryptography Lab at France's National Agency for the Security of Information Systems (ANSSI).

Patches are available for the upstream Linux kernel, but different distribution maintainers are still working on implementing the fix. Linux kernel versions 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6, and 7.4-rc1 now have a patch available. Debian 12 (Bookworm) and Debian 13 (Trixie), the publication says, are currently listed as vulnerable, while Canonical is still analyzing which Ubuntu versions need patching. The organization deemed the bug “medium” in severity (6.9/10), arguing it has no impact on data confidentiality, and that its impact on system integrity is “limited”.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Still, Red Hat advises all admins to install the patch without delay, and those that cannot do that at this time should disable IPv6 on systems that don’t necessarily need it. "The remote attack vector can be mitigated by disabling IPv6. Please see [https://access.redhat.com/solutions/8709](https://access.redhat.com/solutions/8709) for how to disable IPv6 in Red Hat Enterprise Linux," Red Hat concluded.

## What happens after a firewall breach?

For businesses with internet-facing infrastructure, firewalls can be seen as their first line of defense. They’re designed to prevent unauthorized inbound connections and protect internal applications, databases, and management interfaces from probes and break-ins. A vulnerability that allows attackers to circumvent these restrictions could expose services and data that should otherwise remain private.

That being said, firewalls are also the number one thing threat actors target, especially Chinese nation-state attackers. Volt Typhoon, Salt Typhoon, APT31 and APT41 are just some of the numerous groups that were observed using firewall flaws to break into US government infrastructure and exfiltrate sensitive data.

In October 2026, for example, we reported that Chinese threat actors compromised Palo Alto Networks firewalls belonging to organizations affiliated with the US government, pivoted deeper into internal networks, and launched further attacks against corporate infrastructure from there.

In another campaign documented by Trend Micro, hackers used a remote access tool to establish connections to attacker-controlled servers, bypassing firewall restrictions. This allowed them to maintain access to compromised computers, execute commands, and steal data while evading traditional security measures.

2026 has been a big year for high- and critical-severity vulnerabilities in the Linux kernel. It is difficult to pinpoint the exact number of patched flaws, but this year we’ve had Fragnesia (RCE), Dirty Frag (privilege escalation flaw), and a handful of flaws CISA labeled as used-in-the-wild.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
