---
title: Microsoft to bring native NVMe driver to Windows 11, dramatically improving
  SSD performance and reducing CPU usage — new driver ships alongside improvements
  for SLC drives to Windows Insiders
source_url: https://www.tomshardware.com/uk/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders
source_site: Tom's Hardware
source_slug: toms-hardware
description: After introducing a native NVMe driver to Windows Server last year, Microsoft
  confirms it's working on bringing the driver to Windows 11. In early tests, the
  driver shows significant improvements in SSD performance and lower CPU usage.
image: https://cdn.mos.cms.futurecdn.net/gcvqJobK3ytR69aF9RYcmQ-2000-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-24T18:41:18Z'
categories:
- Technology & Software
- Hardware
people:
- Greg Garbern
- Jake Roach
locations:
- Canary
organisations:
- Compusemble
- Dataset Management
- FMS
- Future of Memory and Storage
- Google
- Microsoft
- NVMe
- SSD
- StorageReview
- Tom’s Hardware
- Windows Insider
- Windows Server
---

![Inland Prime M.2 NVMe](https://cdn.mos.cms.futurecdn.net/gcvqJobK3ytR69aF9RYcmQ-1920-80.jpg)

Around a year ago, Windows Server received native NVMe I/O support, cutting CPU usage by up to 47% and boosting random read performance by up to 78%. Within days, users discovered a registry tweak to bring the NVMe driver to consumer Windows. Within months, Microsoft blocked that registry tweak. Now, native NVMe support is working its way back to consumer Windows in an official capacity, with the driver targeting Windows Insider builds in the Canary channel with build number 29500 or greater this year.

Windows has, up to this point, used a software bridge to translate NVMe requests into SCSI blocks. This undercut the multi-queue capabilities of modern NVMe controllers and added significant CPU overhead to run the translation. Testing conducted by StorageReview revealed large gains in random read performance, scaling as high as 64.89%. With just the tiny driver, the outlet said that it saw lower latency and CPU usage "across the board."

| Header Cell - Column 0 | Non-Native Driver | Native Driver | Improvement |
| --- | --- | --- | --- |
| 4K Random Read (GiB/s) | 6.1 | 10.058 | +64.89% |
| 64K Random Read (GiB/s) | 74.291 | 91.165 | +22.71% |
| 64K Sequential Read (GiB/s) | 35.596 | 35.623 | +0.08% |
| 128K Sequential Read (GiB/s) | 86.791 | 92.562 | +6.65 |
| 64K Sequential Write (GiB/s) | 44.67 | 50.087 | +12.13% |
| 128K Sequential Write (GiB/s) | 50.477 | 50.079 | -0.79% |

Greg Garbern, a principal software engineering manager at Microsoft, presented the updates at the Future of Memory and Storage (FMS) conference (spotted by Compusemble on X). The conference took place in August, but Garbern's talk was only published online a few weeks ago. During the talk, he said the native NVMe driver was targeting the Canary channel "later this year," with build number 29500 or greater. We've long-singe passed that build number (Microsoft is up in the 29700 range), so it's possible the rollout has been delayed on client.

Early benchmarks on client devices have been positive, however, even when using the hacked-on version from Windows Server 2025. One user found random write performance jump by up to 22%, while another saw gains as high 85% with the Crucial T705 4TB SSD. Gains this large aren't out of the question. The first NVMe specification was released over 15 years, and Microsoft hasn't supported native NVMe storage since then. For the rollout, Microsoft says it plans to maintain compliance with the NVMe 2.0 spec, released in 2021.

> Native NVMe for Windows 11 is coming. Microsoft is also planning on making Windows more SLC aware + adding Dataset Management (DSM) hints, which could potentially deliver greater system responsiveness, better write performance, and improved SSD endurance. [https://t.co/z07UkUt6IKDecember](https://t.co/z07UkUt6IKDecember) 23, 2026

In addition to the native NVMe driver, Microsoft says it's also working on making Windows more aware of dynamic SLC caching. Although the SSD's controller manages dynamic SLC caching, Windows still needs to send the proper TRIM commands to make the controller aware of which blocks in the cache pool are empty. Microsoft wants to improve that communication to make pSLC drives perform better on Windows.

One way Microsoft is trying to do that is using Dataset Management (DSM) hints, which are metadata tags defined in the NVMe spec. Assuming SSD controller firmware can leverage these hints, that could improve both performance and endurance by grouping data, as well as reducing write amplification during garbage collection.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Jake Roach](https://cdn.mos.cms.futurecdn.net/h6PRM8bTimCTnNfoAYfjAi-140-80.jpg)

Jake Roach is the Senior CPU Analyst at Tom’s Hardware, writing reviews, news, and features about the latest consumer and workstation processors.
