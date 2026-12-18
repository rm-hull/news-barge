---
title: '''We’re deeply sorry’: GitHub apologizes after ‘hidden billing bug’ turned
  top open source project donations into bills instead'
source_url: https://www.techradar.com/pro/were-deeply-sorry-github-apologizes-after-hidden-billing-bug-turned-top-open-source-project-donations-into-bills-instead
source_site: TechRadar UK
source_slug: techradar-uk
description: A two-year-old GitHub billing bug kept open source donations as fees
image: https://cdn.mos.cms.futurecdn.net/pwcbaLVSvqWvfTPCXUPoQD-1920-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-18T21:54:28Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Ashley Wolf
- Cassidy Williams
- GitHub
- Once Ero
- Robin Goetz
- Zsolt Ero
locations:
- Cloudflare
organisations:
- EU
- Ero
- Ero's
- GitHub Sponsor
- GitHub Sponsors
- Hacker News
- OpenFreeMap
- Stripe
- TechRadar Pro
- The Register
---

![Man annoyed at laptop](https://cdn.mos.cms.futurecdn.net/pwcbaLVSvqWvfTPCXUPoQD-1920-80.jpg)

* **GitHub Sponsors swapped donation and fee on one-time sponsorships, paying maintainers 6% or nothing**
* **OpenFreeMap lost about $5,482 in September 2024 before its maintainer's blog post forced a fix**
* **GitHub says fewer than 20 maintainers lost under $20,000 in total, and has repaid them**

GitHub has apologized after a fault in its Sponsors program quietly routed one-time donations meant for open source maintainers into the company's own fee column, in at least one case for more than two years.

The problem came to light on December 10 2026, when Zsolt Ero, maintainer of the free map tile service OpenFreeMap, published a blog post showing that GitHub had never paid out his project's one-time sponsorships, instead seemingly swapping the donation and the fee.

A $1,000 one-time gift from an organization produced a $60 payout to Ero, exactly the 6% fee GitHub charges organizations, while the $1,000 itself was recorded as GitHub's fee.

## How a 6% fee became a 94% cut as personal donations fared worse

The payout wasn't even the worst-case scenario, as personal donations fared even worse. GitHub charges nothing on sponsorships from personal accounts, so swapping the two figures left Ero with nothing. "The project should have received over $4,200 from personal donations. $0 arrived," he wrote.

OpenFreeMap is hardly a hobby project, either. Ero says the service now reaches 219 million monthly unique visitors and serves around 2PB of data a month, running on donations plus free bandwidth from Cloudflare.

GitHub's own documentation states that sponsorships from personal accounts carry no fee, while organization sponsorships carry up to 6%, split evenly between card processing and GitHub's service charge.

Receipts Ero obtained from donors show that split running in reverse. One organization was charged $1,060 in total, with $60 listed as the sponsorship and $1,000 as fees, meaning GitHub kept roughly 94% of the payment. A personal donor's $200 receipt showed a $0 sponsorship and $200 in fees.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

It is worth being clear about what did not happen: donors were not overcharged. Each paid the amount they intended to give. The money simply landed in the wrong column, and the maintainer never saw it.

Ero traced the issue back to OpenFreeMap's very first one-time sponsorship in September 2024, and estimates GitHub kept about $5,400 of the project's one-time donations as fees.

The fault was surprisingly well camouflaged. Organization one-time donations appeared in Ero's transaction export marked as settled, just at 6% of their value, while personal one-time donations were missing from the export entirely. Monthly recurring sponsorships, which make up most of OpenFreeMap's roughly €1,100 a month in support, paid out normally.

GitHub also does not let maintainers message their sponsors, so checking receipts against payouts meant tracking donors down independently. In effect, sponsors saw receipts, maintainers saw exports, and only GitHub saw both.

The bug was not entirely unknown, though. In December 2024, developer Robin Goetz posted on GitHub's community forum that thousands of dollars in one-time sponsorships shown in his activity feed had never been paid out, and that support was not responding. A community moderator closed the thread the following day, explaining that the forum team could neither handle nor escalate support tickets.

When Ero's post revived that thread, Cassidy Williams, GitHub's senior director of developer advocacy, said the company had been "not able to reproduce this bug" at the time and, with only a single report to go on, never planned a fix.

Goetz wrote on December 10 2026 that his support ticket was still open, and that he had been told to keep pinging the staffer handling it so they could transfer the money manually.

## Fixed in a day, once Hacker News noticed

Once Ero's post reached the top of Hacker News and collected more than 3,000 points, GitHub moved quickly. Williams posted a timeline on the site saying a review found fewer than 20 maintainers affected by the bug, with a little under $20,000 affected in total, and promised that every one would receive what their sponsors intended.

"We're deeply sorry to the maintainers and sponsors this affected," she added.

The following day, Ashley Wolf, who leads open source programs at GitHub, confirmed the fix was live, the outstanding money had been paid to maintainers via Stripe, and GitHub was reviewing how it handled the original report.

A GitHub spokesperson told The Register that "a bug inadvertently caused some one-time GitHub Sponsor payments to be treated as fees."

Ero has since confirmed GitHub paid OpenFreeMap the full $5,482, says the company is auditing all past payments, and added on December 13 that GitHub had also sponsored every affected maintainer.

The bigger takeaway here is about trust; GitHub has spent years arguing that open source is critical infrastructure, and has even urged the EU to fund its maintenance through a dedicated sovereign tech fund. Organizations already pour an estimated $7.7 billion a year into open source, and much of the smaller, individual giving flows through platforms like Sponsors.

Coming in the same year GitHub confirmed thousands of its internal repositories were stolen after an employee installed a malicious VS Code extension, the episode is another reminder that the plumbing behind open source deserves the same scrutiny as the code itself.
