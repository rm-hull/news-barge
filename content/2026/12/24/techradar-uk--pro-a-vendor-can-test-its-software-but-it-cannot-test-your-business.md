---
title: A vendor can test its software, but it cannot test your business
source_url: https://www.techradar.com/pro/a-vendor-can-test-its-software-but-it-cannot-test-your-business
source_site: TechRadar UK
source_slug: techradar-uk
description: Why businesses must own software resilience amid continuous vendor updates
image: https://cdn.mos.cms.futurecdn.net/ywSwn3oGxXv4PfcRPZmTrc-2560-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-24T18:42:29Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- UK
- US
organisations:
- CRM
- Future plc
- Microsoft Azure
- Original Software
- Salesforce
- TechRadar Pro
- TechRadarPro
---

![ Man coding programmer, software developer working on digital tablet with binary, html computer code on virtual screen](https://cdn.mos.cms.futurecdn.net/ywSwn3oGxXv4PfcRPZmTrc-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Outages such as those at Microsoft Azure and Salesforce, and September’s air traffic control failure in the UK, showed how quickly a software problem becomes a business problem.

Those incidents were visible because they were big. Most of the damage that software change does is smaller and quieter, and it often goes unnoticed until a customer complains.

CEO of Original Software.

For most organizations running on SaaS and cloud platforms, the vendor now decides when the software changes. The business has little say in the timing, but it is still the one that carries the consequences when an update breaks something.

## What the vendor can’t see

Vendors test their own applications, and they usually do it well. What they can’t test is your setup. They have no view of how you have configured the platform, what you have built on top of it, how your integrations are wired together or what state your data is in. And they certainly can’t see the processes that run across half a dozen systems and rely on all of them behaving in a particular way.

Failures rarely show up in the system that changed. Take a small update to how a CRM handles one field. The CRM works perfectly. Further down the chain, quotes stop reaching the finance system in the right format, invoices stall, and someone in accounts receivable spends a week working out why. The vendor did nothing wrong, and neither did you. The process broke in the gap between the two.

## The pace problem

When upgrades came once or twice a year, teams could book a testing window and work through a regression pack at a sensible speed. Continuous delivery has ended that. Updates now land weekly or monthly, on the vendor's calendar, across every platform a business depends on.

Most organizations are struggling to keep up. According to recent research, 75% of US enterprise IT leaders say business-critical updates are arriving faster than they can test them effectively, and only 48% are fully confident their testing would catch critical issues before they affect operations.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Manual testing is the obvious casualty. Each new integration adds to the regression pack, and the people who understand the processes best have day jobs that every release interrupts. Under time pressure, tests get sampled or skipped, and teams push ahead and hope. An approach designed for annual upgrades was never going to cope with continuous change.

## Automate the repetition, keep the expertise

Automation tends to prompt a worry that business users will be pushed out of testing. I'd argue it works the other way round.

People in finance and supply chain know what "right" looks like. They know how an order should flow through, or what a payment run should total. A script can't replace that knowledge.

What it can replace is the repetition. Nobody is using judgment when they re-run the same 200 checks for the fifth time in a year. Automating that work frees business users to define the scenarios that matter and investigate results that look odd. That only works if the tools can be used by people who don't write code. If every test needs a developer, testing joins the queue and falls behind the vendor's release schedule again.

## Resilience belongs to the business

Resilience is too often treated as an IT matter, handled in the background and reported on when it goes wrong. But the processes at risk belong to the business. When a billing run fails or a supply feed stops updating, the damage lands on revenue and customer relationships, not on a technology metric.

A shared-responsibility mindset is a sensible start: the vendor looks after the platform, and the business looks after how it runs on it. In practice, that means:

* Identifying the handful of end-to-end processes the organization can't afford to have break.
* Making the people who run those processes accountable for how they are tested.
* Testing them on every release, including the small ones.
* Agreeing in advance who signs off, and what happens when a check fails.

IT remains the enabler, but "would we know if this update broke something?" is a question boards should ask, just as they do about cyber security.

The next update will arrive when the vendor decides. What you control is whether you find out what it did before your customers do.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
