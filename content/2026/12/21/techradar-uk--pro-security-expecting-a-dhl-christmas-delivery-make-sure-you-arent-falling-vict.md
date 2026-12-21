---
title: Expecting a Christmas DHL delivery? Make sure you aren't falling victim to
  this devious phishing scam
source_url: https://www.techradar.com/pro/security/expecting-a-dhl-christmas-delivery-make-sure-you-arent-falling-victim-to-this-devious-phishing-scam
source_site: TechRadar UK
source_slug: techradar-uk
description: Scammers employ new Kylin phishing kit
image: https://cdn.mos.cms.futurecdn.net/4dAHj4cNZnXwoRVDib4TB3-1268-80.jpg
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:34:09Z'
categories:
- Technology & Software
people: []
locations:
- Europe
organisations:
- DHL
- Kylin
- PXLSec
- TechRadar Pro
- Zimperium
---

![Two people texting on smartphones](https://cdn.mos.cms.futurecdn.net/4dAHj4cNZnXwoRVDib4TB3-1268-80.jpg)

* **Cybercriminals are impersonating DHL through phishing messages targeting customers across Europe**
* **The Kylin phishing kit steals payment details and tricks victims into sharing banking credentials**
* **Researchers identified 471 disposable domains used to evade detection, all hosted on one server**

If you’re expecting DHL to deliver a parcel this holiday season, be extra careful - scammers are impersonating the company and sending phishing SMS messages designed to steal your banking details and, ultimately, your money.

Researchers PXLSec and Zimperium, who claim that behind the campaign is a highly advanced, yet surprisingly heavily centralized, phishing kit called Kylin.

The researchers said Kylin is unique due to its mobile-only operation, as it only works with SMS and iMessage messages - victims opening the phishing links from a computer browser will only get an empty 404 page, since the kit “refuses to serve anything to desktop browsers at all.”

## Mobile only

In its analysis, Zimperium says victims across Europe recently started receiving SMS and iMessage messages claiming to be from the international shipping company.

In the messages, the targets are told that their package could not be delivered, and that they need to pay a small fee (3.99 zł - $0.99) and provide more details, first, via a link shared in the message. Victims that click the link are redirected to a fake CAPTCHA page in Polish, and then, once again, to a spoofed DHL page.

There, they are asked to pay the small “delivery fee”, which is nothing but a way to harvest payment card details from the victims. After that, an actual human attacker takes over, reaches out to the victim via an encrypted communications channel, and tries to trick them into sharing a one-time passcode, a card PIN, or an app approval credential, to be able to access their banking account.

The last step is to withdraw the money from the victim’s account, either by wiring it to somewhere else, or making purchases directly.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

While we can’t be certain, we can speculate that the threat actors are targeting mobile phones since their defenses are arguably weaker compared to laptops or desktop computers.

Another thing that makes Kylin unique is domain rotation which, as the researchers put it, is “at industrial scale”: “Our research team identified 471 disposable domains on a single server in 25 days, ~19 per day on average, uninterrupted, as of December 17, making static blocklisting ineffective.”

Under takedown pressure, rotation speeds up even more, they said. Between December 8 and 9, the operation abandoned more than a dozen cheap TLDs and pivoted almost completely to algorithmically generated .bond domains, with 15-23 appearing every day.

## Highly concentrated infrastructure

The entire infrastructure, Zimperium said, is “highly concentrated” into just one IP address, hinting that it could be taken down rather easily.

However, the researchers did not say if the phishing kit was taken down in the meantime, or if it is still actively used. We also don’t know the scale of the operation - how many people received these fraudulent messages, or how many acted on them and shared access to their banking accounts with the threat actors.

The holiday season is a traditionally busy period for scammers and cybercriminals. The combination of increased online shopping, gift deliveries, hectic schedules, and consumers rushing to get everything done by Christmas, gives scammers plenty of opportunities to catch people off guard.

Delivery-themed phishing campaigns are quite widespread because they are super effective. They exploit something millions of people are already expecting - a parcel arriving at their doorstep. Therefore, a message claiming their package is stuck in transit, that their address is incorrect, or that a small delivery fee needs to be paid, might not raise suspicion, especially for someone waiting on multiple packages.

Scammers are also banking on the fact that people act faster when they’re afraid the package won’t make it home on time.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
