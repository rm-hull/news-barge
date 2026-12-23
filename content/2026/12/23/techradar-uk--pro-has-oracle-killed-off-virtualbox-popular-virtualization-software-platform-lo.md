---
title: Has Oracle killed off VirtualBox? Popular virtualization software platform
  looks set for the chop after users claim the future looks bleak
source_url: https://www.techradar.com/pro/has-oracle-killed-off-virtualbox-popular-virtualization-software-platform-looks-set-for-the-chop-after-users-claim-the-future-looks-bleak
source_site: TechRadar UK
source_slug: techradar-uk
description: VirtualBox isn't officially dead...yet
image: https://cdn.mos.cms.futurecdn.net/famK4nSTrmokSHXDQq2eGK-970-80.jpg
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:38:16Z'
categories:
- Technology & Software
people:
- Aleksey Ilyushin
- Alexander Eichner
- Andreas Loeffler
- Hudson
- Jenkins
- Klaus Espenlaub
- Knut St. Osmundsen
- Michael Larabel
- Vadim Galitsyn
locations: []
organisations:
- Broadcom
- Extension Pack
- FOSS
- Flathub
- Hardware Busters
- KVM
- Knut St. Osmundsen
- LinkedIn
- Linux
- Mac
- OVA
- OpenOffice.org
- Oracle
- Phoronix
- TechRadar Pro
- TechSpot
- The Register
- VirtualBox GitHub
---

![Oracle](https://cdn.mos.cms.futurecdn.net/famK4nSTrmokSHXDQq2eGK-970-80.jpg)

* **VirtualBox's public GitHub repository fell from about 247 commits a month to four in November 2026**
* **Longtime architect Knut St. Osmundsen and Linux module maintainer Vadim Galitsyn have reportedly left Oracle**
* **Former developers say they are evaluating a fork to continue VirtualBox under a new name**

Oracle may not have said anything official about killing off VirtualBox, but the evidence that its free, open source hypervisor is running on fumes is getting harder to ignore.

TechSpot says development of one of the most popular virtual machine tools has "pretty much halted," even as former developers now discuss a fork despite VirtualBox not being "dead" in any formal sense.

Oracle shipped version 7.2.24 on December 15 2026 and has not issued an end-of-life notice on display yet.

## From hundreds of commits a month to a handful at best

A quick look at the public GitHub repository for VirtualBox shows it averaged roughly 247 commits a month from January to September 2026.

October brought 18 and November just four - and while December shows 21, 15 of those arrived on December 14 as a batch of security checks ahead of 7.2.24. Since October 1 2026, all but two commits have come from a single Oracle engineer, Aleksey Ilyushin, and It's FOSS found most were routine library upgrades.

The official changelog agrees; the October and December releases list nothing beyond unspecified "security-related fixes." Phoronix founder Michael Larabel, who flagged the slowdown on December 14, wrote that code activity "certainly looks bleak."

The reason seems easy to spot, and it doesn't bode well for the software's future: Knut St. Osmundsen, VirtualBox's architect since its InnoTek days, has not been at Oracle since October 2026, according to Phoronix's reading of his LinkedIn profile.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

He was the project's most prolific contributor in 2026, with 616 commits, the last on September 29 2026. Linux kernel module maintainer Vadim Galitsyn left in November. Neither profile gives a reason, so it's unclear whether these were layoffs or resignations.

The official forum announcement for 7.2.18, released September 15 2026, carries an admin note crediting "the quickly evaporating proud dev team." That same day, TechRadar Pro reported another round of Oracle layoffs. Nothing public links the two, but the timing fits.

On November 28 2026, in a Flathub pull request, longtime developer Klaus Espenlaub wrote that "none of the people you pinged are able to update the official VirtualBox repository." Hours later, a newly created anonymous account claimed Oracle had laid off the entire team. That second claim remains unverified, and Espenlaub's comment concerns repository access rather than whether development has stopped.

## A fork in the road?

On December 17 2026, longtime developer Alexander Eichner posted a personal message, explicitly not an Oracle statement, on the VirtualBox GitHub tracker, saying former team members are "evaluating a path forward to continue VirtualBox under a new name." Several contributors co-signed, including Andreas Loeffler and Espenlaub, per Phoronix.

Eichner noted the proprietary Extension Pack now holds only the Intel PXE boot ROM and Oracle Cloud integration, so a fork would lose little while sidestepping the licensing traps advisers described to The Register in 2025, when Oracle was tracking downloads. Upstream code also began working with Linux's KVM in February, a possible shortcut. Oracle has seen this before: OpenOffice.org became LibreOffice, Hudson became Jenkins, and OpenSolaris lived on as illumos.

For current users, the choice seems clear: existing installs keep working, but Linux users depend on kernel modules that must keep pace with new kernels. Hardware Busters warns that "a hypervisor without a team is a security liability waiting to happen," and suggests exporting VMs to OVA now.

Our VirtualBox review still rates it solid for basic tasks, but alternatives abound: KVM on Linux, Hyper-V on Windows Pro, VMware Workstation (which Broadcom made free for everyone), and Parallels on Mac.

So, has Oracle killed off VirtualBox? Not officially - but with its architect gone and releases reduced to security fixes, it is in maintenance mode at best, and its future may belong to the people who built it, under a different name.
