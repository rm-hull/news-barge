---
title: '''Let’s just kill them’: How an Intel engineer helped make AMD’s older Ryzen
  chips faster on Linux'
source_url: https://www.techradar.com/pro/lets-just-kill-them-how-an-intel-engineer-helped-make-amds-older-ryzen-chips-faster-on-linux
source_site: TechRadar UK
source_slug: techradar-uk
description: Got a Ryzen chip from Zen 1 to Zen 4?
image: https://cdn.mos.cms.futurecdn.net/zhAb8cZaza2MWZm9DAzFGn-922-80.jpg
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T06:39:48Z'
categories:
- Technology & Software
people:
- Dave Hansen
- Kiryl Shutsemau
- Rick Edgecombe
- Zen
locations: []
organisations:
- AMD
- CPU
- Intel
- Linux
- Meta
- Phoronix
- Shutsemau
- TechRadar Pro
- TechSpot
- Tom's Hardware
- Zen 1
---

![AMD Ryzen Pro 7000 graphics](https://cdn.mos.cms.futurecdn.net/zhAb8cZaza2MWZm9DAzFGn-922-80.jpg)

* **A patch merged for Linux 7.5 deletes 67 lines of kernel code and adds none**
* **AMD chips from Zen 1 to Zen 4 should free up memory as much as 8% faster**
* **The deleted checks did nothing on most systems, but calling them still cost time**

Linux developers have reportedly found a way to make older AMD processors faster at freeing up memory, and it didn't take a single new line of code.

A patch by Meta engineer Kiryl Shutsemau deletes 67 lines from the Linux kernel. and as a result, in his tests on a Zen 4 system, shared memory was freed 8% faster and ordinary app memory 6% faster.

The change, which should see every AMD generation from Zen 1 to Zen 4 benefit was merged on December 22 2026 for Linux 7.5, and Phoronix spotted it two days later.

## The code that did nothing, very slowly

The story starts with Inception, a security flaw found in AMD's Zen chips in 2023. Linux's default defense "forces the CPU to mispredict every function return," which costs a little time whenever one piece of kernel code hands control back to another. Early tests of the various Inception fixes found some tasks running 54% slower.

Most of the 67 lines came from a 2023 patch by Intel engineer Rick Edgecombe and were there for debugging. In the kernels most people run, they were empty, yet Linux still called them for every standard 4KB page of memory it released. AMD's optimization guide lists 13 clock cycles as the usual cost of a wrong guess on Zen 4, so essentially skipping them saves roughly a millisecond per gigabyte of memory being freed.

Deleting the code wasn't the original plan. Shutsemau's first version of the patch added four lines to skip the checks, and it listed exactly the same gains. Dave Hansen, an Intel engineer who helps maintain this part of Linux, preferred something simpler: "Or, heck, I'm not that attached to these checks. Let's just kill them." Edgecombe had found them useful, but admitted that they "have never triggered."

So the deletion makes Linux tidier, but it isn't entirely where the speed comes from. The same was largely true in November, when a developer "deleted Linux" to make AI run faster. Hansen has helped AMD before, too. In 2022, he wrote the fix for a 20-year-old workaround that was slowing its chips on Linux.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The results come only from a virtual machine on one Zen 4 system, and Tom's Hardware points out they don't reflect overall performance. Servers that constantly claim and release memory are likely to gain the most, and Meta runs large numbers of AMD's EPYC chips. Zen 5 and Zen 6 don't need this defense, so they won't benefit. Older chips keep the Inception fix.

TechSpot expects Linux 7.5 around the end of February, and most people will only get it when their Linux distro moves to that version. The gain is modest, but it costs nothing, and nobody has to give up a security fix to get it.
