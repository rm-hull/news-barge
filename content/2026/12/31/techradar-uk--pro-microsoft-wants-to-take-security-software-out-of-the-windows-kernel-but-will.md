---
title: Windows 11's massive driver and security overhaul could save your PC
source_url: https://www.techradar.com/pro/microsoft-wants-to-take-security-software-out-of-the-windows-kernel-but-will-that-just-raise-a-whole-new-world-of-problems
source_site: TechRadar UK
source_slug: techradar-uk
description: Windows 11 just rolled out a major security overhaul to stop bad updates
  from crashing your PC — but the shift could break older hardware and legacy apps
image: https://cdn.mos.cms.futurecdn.net/2K2JxErMbsFktAPB2aKWwn-1920-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T21:22:56Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- Bitdefender
- CrowdStrike
- Driver Quality Initiative
- ESET
- Microsoft
- SentinelOne
- Sophos
- TechRadar Pro
- Trellix
- TrendAI
- Via Techspot
- WinDbg MCP
---

![Windows 11](https://cdn.mos.cms.futurecdn.net/2K2JxErMbsFktAPB2aKWwn-1920-80.jpg)

* **Microsoft wants security software outside the kernel to reduce system vulnerabilities**
* **Windows antivirus providers must adapt to Microsoft's changing security architecture**
* **Older applications could struggle with Microsoft's increasingly restrictive driver requirements**

Microsoft is changing the way Windows handles security software, seeking to reduce the amount of protection-related code operating inside the operating system's kernel.

The company wants antivirus providers to adopt a newer Windows security framework, while strengthening safeguards for drivers that must retain privileged access.

That approach could improve system stability, although moving established security products and hardware components into different operating environments may introduce compatibility problems.

## Windows security tools move toward user mode

Microsoft's new endpoint security framework, WESP, became available in Windows 11 on November 17, 2026, giving security providers another way to monitor threats.

Rather than relying on kernel-level components, compatible products can use interfaces that expose information about file activity, running processes, Registry changes, and other system behavior.

The framework is intended to let endpoint protection applications inspect suspicious activity and use Windows security functions without placing their main components inside the kernel.

Bitdefender, CrowdStrike, ESET, SentinelOne, Sophos, Trellix, and TrendAI have either adopted WESP or indicated plans to support the platform.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Security software has traditionally relied on kernel drivers to obtain deep access to Windows, making faults in those components potentially disruptive for affected computers.

Microsoft's approach could reduce that exposure, although providers must adapt existing products and ensure their user-mode components retain the capabilities customers expect.

Moving protection software out of the kernel does not mean every driver can be treated in the same way, particularly those controlling hardware.

Microsoft outlined a wider driver program at its Ignite 2026 conference, including plans to replace many third-party components with drivers maintained by the company.

These standardized components, known as class drivers, are intended to support common equipment such as audio devices, USB Ethernet adapters, and I3C hardware.

A common driver model could reduce the number of outside code packages required by Windows, limiting third-party software with privileged system access.

However, replacing established drivers may affect older peripherals, specialized equipment, and applications that depend on manufacturer-specific behavior or legacy interfaces.

## Microsoft strengthens protections for remaining drivers

For drivers that continue running with kernel privileges, Microsoft is pursuing safeguards covering development, verification, deployment, and ongoing performance across supported Windows systems.

Its Driver Quality Initiative is organized around four areas: architecture, trust, lifecycle management, and measures of driver reliability throughout their operating lives.

The company is tightening signing requirements, updating support for the newest Windows Driver Kit, and introducing AI-supported debugging through WinDbg MCP.

Since October 2026, drivers meeting Microsoft's quality requirements have been eligible to enable protections including HVCI, a virtualization-backed defense for sensitive kernel memory.

That safeguard can prevent unauthorized changes to protected code, although enabling it may interfere with older software that cannot meet its requirements.

Microsoft is additionally working on compiler safeguards, isolation techniques, and improved memory handling to reduce vulnerabilities in drivers that retain privileged execution.

Other planned measures include stronger partner checks, automated source-code inspection, certification procedures, and quality assessments that consider more than system crashes.

For users, the central question is whether improved protection can arrive without disabling older devices, disrupting specialist applications, or creating new support burdens.

The answer will depend partly on how quickly software vendors update their products and how carefully Microsoft manages the transition across different hardware generations.

Via Techspot
