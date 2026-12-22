---
title: Microsoft is dropping the 1980s-era BIOS boot in Windows 11 27H2
source_url: https://www.techradar.com/pro/no-your-calendar-isnt-wrong-its-2026-and-microsoft-is-removing-legacy-bios-boot-support-from-future-versions-of-windows
source_site: TechRadar UK
source_slug: techradar-uk
description: Windows 11 27H2 is making UEFI mandatory and cutting off legacy BIOS
  — blocking Hyper-V Generation 1 virtual machines from installing or upgrading
image: https://cdn.mos.cms.futurecdn.net/eq7yLvJJjCzAhAWNLX4Prg-1762-80.png
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-22T06:37:12Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- DualBIOS
- Microsoft
- Secure Boot
- TechRadar Pro
- UEFI
---

![Windows 10 system information](https://cdn.mos.cms.futurecdn.net/eq7yLvJJjCzAhAWNLX4Prg-1762-80.png)

* **Microsoft will remove legacy BIOS boot support from future Windows releases**
* **Windows 11 27H2 is expected to enforce Microsoft's UEFI-only boot policy**
* **Computers using Legacy BIOS mode could lose access to future Windows versions**

Microsoft has confirmed it plans to eliminate support for older BIOS-based startup configurations in upcoming Windows releases, making UEFI the only supported boot environment.

The company will begin introducing the change through Windows Insider Preview builds in January 2027, before extending it to regular releases.

Windows 11 27H2 is expected to become the first mainstream version affected by the decision, which ends support for a firmware arrangement that has remained available on personal computers since the early days of modern computing.

## Microsoft prepares to make UEFI mandatory for Windows installations

Basic Input/Output System (BIOS) technology dates back to the 1980s, although its development draws on earlier computing systems.

In the 2000s, manufacturers began adopting Unified Extensible Firmware Interface (UEFI) as a replacement for the older startup technology.

Windows 8, released in 2012, helped accelerate adoption by bringing Secure Boot into mainstream Windows computers.

UEFI offers several capabilities that traditional BIOS implementations cannot provide through their original architecture, including support for larger storage devices, additional primary partitions, modern processor operating modes, and more flexible firmware components.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Secure Boot is particularly important because it checks digital signatures associated with startup software before allowing the operating system to load, helping prevent unauthorized boot components from running during the computer's startup process.

Despite these differences, many users still refer to UEFI as BIOS because motherboard manufacturers continue using familiar terminology.

Features such as BIOS Flashback and DualBIOS have also helped preserve the older name in product descriptions.

Microsoft says most recently manufactured computers and servers already support UEFI, meaning the change should affect relatively few conventional installations.

Windows 11 also introduced UEFI firmware with Secure Boot capability as a system requirement when Microsoft launched the operating system in 2021.

## Older installations and virtual machines face compatibility problems

The removal could nevertheless affect PCs that support modern firmware but currently start through the Compatibility Support Module (CSM), which allows newer motherboards to retain compatibility with operating systems designed around traditional BIOS startup.

Microsoft says affected computers with UEFI-capable hardware can probably continue running upcoming releases after changing their firmware configuration.

The company intends to provide instructions explaining the conversion process, although users can already seek assistance from their computer manufacturers.

Owners can determine their current configuration without installing additional diagnostic software or accessing complicated firmware settings.

Press Windows key + R, enter msinfo32, and select OK to open the System Information utility.

Under System Summary, locate the BIOS Mode entry to identify the configuration currently used by Windows.

A Legacy entry indicates that the installation relies on the older startup arrangement, while UEFI means the computer already uses the supported configuration.

Virtual machines represent another potential compatibility problem because some older configurations depend entirely on traditional BIOS startup.

Microsoft specifically identifies Hyper-V Generation 1 virtual machines as installations that cannot install or upgrade to the forthcoming operating system releases.

The change therefore extends beyond ordinary desktop computers, particularly for organizations maintaining older virtualized environments.

Administrators relying on Generation 1 machines will need alternative configurations before adopting the affected Windows versions.

Although the January 2027 rollout remains limited to preview builds initially, the eventual transition could require preparation.

The most immediate concern involves identifying older installations before upgrading, rather than assuming every existing Windows 11 computer will remain compatible.
