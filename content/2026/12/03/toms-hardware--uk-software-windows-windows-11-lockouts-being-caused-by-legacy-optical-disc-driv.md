---
title: Windows 11 lockouts being caused by legacy optical disc driver, says Microsoft
  — recent updates clash with a driver used by old Adobe, Roxio, Corel, and Sonic
  software
source_url: https://www.tomshardware.com/uk/software/windows/windows-11-lockouts-being-caused-by-legacy-optical-disc-driver-says-microsoft-recent-updates-clash-with-a-driver-used-by-old-adobe-roxio-corel-and-sonic-software
source_site: Tom's Hardware
source_slug: toms-hardware
description: Microsoft has updated its Release Health pages to inform users that updates
  delivered to Windows 11 since October can clash with older software that uses a
  CD/DVD burning driver from Sonic Solutions.
image: https://cdn.mos.cms.futurecdn.net/t7c2xSNeTUHrGokxv22Hpa-1920-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-03T17:16:13Z'
categories:
- Technology & Software
- Hardware
people:
- Mark Tyson
locations: []
organisations:
- Get Tom's Hardware
- Google
- Microsoft
- Release Health
- Roxio
- Sonic Solutions
- Tom's Hardware
---

![Microsoft Windows RE used in workaround](https://cdn.mos.cms.futurecdn.net/t7c2xSNeTUHrGokxv22Hpa-1920-80.jpg)

Microsoft has updated its Release Health pages to inform users that updates delivered to Windows 11 since October can clash with older software that uses a CD/DVD burning driver from Sonic Solutions. It is a pretty serious clash, as the devices of affected users “might restart repeatedly, stop responding at the Windows logo, or open Automatic Repair or the Windows recovery screen.” There’s already a workaround, but thankfully Microsoft is working on a full resolution which you should expect shortly.

This issue could be quite widespread among longtime Windows veterans. Many will have kept hold of their optical disc hardware and be using old software for occasional disc burning sessions. However, there are a number of specific conditions that must be met for the lockout issues to occur.

Firstly, you must have updated your Windows 11 26H2, 26H1, 25H2, or 24H2 OS with the KB5127936 updates. Secondly, those affected will have virtualization-based security (VBS) toggled on. And lastly, you’ll be running version 3.1.16 or earlier of the PxHlpa64.sys driver.

Thus, if you have yet to install the KB5127936 updates to your Windows 11 system, it is wise to check that your version of PxHlpa64.sys is version 3.1.17 or newer. You can find that file in C:\Windows\System32\drivers and check the version in the right click file properties/details tab. Microsoft says this driver from Sonic Solutions comes with software such as Adobe Photoshop Elements 9 and older versions of Roxio, Corel, or Sonic disc-burning software. Newer versions of each of these packages may come with newer versions of PxHlpa64.sys. But if you’ve stopped using the software that deposited this driver, it might be a good time to uninstall it.

If it is too late for you and you are already suffering from the start-seizure-ups and reboots that are precipitated by this driver clash, the workaround isn’t the trickiest we’ve seen. If Windows doesn’t start, open the Windows Recovery Environment, select Troubleshoot Command Prompt, and type the following:

ren C:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old

Of course, change the drive letter to match your Windows installation drive. Once the command has been executed, you can choose the restart option. Also, if you have BitLocker turned on, you’ll need to type in that huge key, which you can find in your Microsoft account online, before you can access the drive data.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

As we mentioned in the intro, Microsoft is working on fixing this startup/restart issue soon. On Wednesday, it wrote that it would be fixed by a release “in the coming days.”



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
