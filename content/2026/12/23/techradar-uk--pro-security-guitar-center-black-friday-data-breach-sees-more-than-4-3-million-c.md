---
title: Guitar Center Black Friday data breach sees more than 4.3 million customers
  have info stolen
source_url: https://www.techradar.com/pro/security/guitar-center-black-friday-data-breach-sees-more-than-4-3-million-customers-have-info-stolen
source_site: TechRadar UK
source_slug: techradar-uk
description: The crooks also stole payment card information
image: https://cdn.mos.cms.futurecdn.net/WmtFhTVVhViSSBcQVGopM7-2560-80.jpg
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:39:21Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Swee Lee
locations:
- France
- Guitar Center
- Iowa
- Japan
- Massachusetts
- Oregon
- Singapore
- US
- Vermont
organisations:
- API
- Equifax
- FBI
- Guitar Center
- Star's Music
- TechRadar Pro
- Tower Records
---

![Man playing guitar, looking at phone.](https://cdn.mos.cms.futurecdn.net/WmtFhTVVhViSSBcQVGopM7-1920-80.jpg)

* **Guitar Center suffers data breach exposing payment information belonging to 4.37 million customers**
* **Hackers exploited a legacy system vulnerability, stealing encrypted card details and their encryption key**
* **Guitar Center secured its systems and offered affected customers free credit monitoring**

If you bought anything from Guitar Center over the last decade, now might be a good time to replace the card, as the company has disclosed a hacking attack in which payment information from millions of users was taken.

The company has filed data breach notifications with regulators in four US states: Iowa, Massachusetts, Oregon and Vermont, saying it detected the attack on November 27 2026, and launched an investigation which determined, a few days later, that the hackers “used an API key embedded in a legacy cloud application to reach an internal search component.”

In other words, the credential was either hardcoded, or stored somewhere within the app’s configuration or deployment environment where the attackers picked it up.

## Decrypting stolen card info

Then, they found a server-side request forgery (SSRF) vulnerability in a legacy proxy and used it to query Guitar Center’s internal e-commerce transaction database and, ultimately, steal a file out of that environment. That file was the motherload: it “held records of online orders placed between 2015 and November 27, 2026.”

The payment card numbers were encrypted, but the attackers managed to steal the encryption key, as well, which means they were probably able to read card numbers and other details. Card security codes (CVVs), needed to make online purchases, were not taken because they weren’t stored, Guitar Center stressed. However, the crooks did take people’s names, postal addresses, email addresses, phone numbers, and card expiration dates.

In total, 4.37 million people are affected, across these four states. In the Iowa breach notification, Guitar Center said that about 87% of all cards on file had already expired, meaning roughly 3,600 people could be at risk of wire or payment fraud. For other states, no such figures were shared.

In response to the attack, Guitar Center took the vulnerable proxy offline which ousted the attackers. It then rotated keys and credentials, removed legacy components no longer in use, removed sensitive records from log destinations, and removed certain development and testing environments from the public internet.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## No one claimed it (yet)

It brought in third-party cybersecurity experts to investigate the incident and notified both local authorities and the FBI. Payment processors, and payment card brands were also notified, so that they may monitor and reissue affected cards. Finally, the company offered all affected individuals a year’s worth of credit monitoring through Equifax.

Being the largest musical instrument retailer in the US, Guitar Center employs around 13,000 people selling music instruments, as well as renting and repairing them, but also offering lessons to aspiring musicians.

The company did not disclose the identities or names of the attackers, and so far no groups claimed responsibility for the attack. The data has not yet surfaced on the dark web, and no one is asking for ransom, in exchange for the stolen data.

This seems to be Guitar Center’s first attack, since there is no publicly available information showing previous breaches. The company has not reported any major previous incidents involving customer data, nor have there been documented reports of earlier cyberattacks against its systems. However, music shops are frequent targets. Singapore's Swee Lee, France's Star's Music, and Japan's Tower Records all disclosed data breaches in late 2026.

*Via* * The Record*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
