---
title: DigiCert website hit in supply chain attack — hackers use credit card skimmer
  to plant malicious code which stole payment card data
source_url: https://www.techradar.com/pro/security/digicert-website-hit-in-supply-chain-attack-hackers-use-credit-card-skimmer-to-plant-malicious-code-which-stole-payment-card-data
source_site: TechRadar UK
source_slug: techradar-uk
description: Multiple victims confirmed, including Barnes & Noble
image: https://cdn.mos.cms.futurecdn.net/J3fmnuXg4EhfMfqppxXGod-1920-80.jpg
published: '2026-12-24T00:00:00Z'
scraped_at: '2026-12-24T18:41:39Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- DigiCert
- Sansec
locations: []
organisations:
- AWS
- App Store
- Apple
- Barnes & Noble
- Boletia
- Clarip
- DigiCert
- Facebook
- Fandango
- Gap
- Google
- Lowe’s Spectrum
- Meta Muse
- Music & Arts
- OneLink
- PacSun
- Paper Source
- Penn Station
- QuickFetch
- RSA
- Sansec
- SeatEngine
- SparkNotes
- TechRadar Pro
- The Children’s Palace
- TransPerfect
- UserWay
- Uworld
---

![](https://cdn.mos.cms.futurecdn.net/J3fmnuXg4EhfMfqppxXGod-1920-80.jpg)

* **Hackers deployed credit card skimmers affecting Barnes & Noble, DigiCert, and other major websites**
* **The QuickFetch group compromised third-party JavaScript to steal payment details and personal information**
* **Researchers confirmed 72 earlier attacks, but the number of affected customers remains unknown**

Barnes & Noble can’t seem to catch a break, as less than two weeks after it reported a third-party data breach incident, it was now the victim of another third-party attack, seemingly even more dangerous.

Cybersecurity outfit Sansec disclosed that hackers had been planting credit card skimmers across ecommerce websites. The group known as QuickFetch first targeted dozens of smaller sites (72 confirmed hits) sometime between June and September 2026. A month later, in October, it took aim at medium-sized organizations only to finally, in December, start going for major enterprises.

According to the researchers, on December 21 2026, the group struck a privacy software provider Clarip, installing two JavaScript scripts which affected Barnes & Noble, SparkNotes, Paper Source, Music & Arts, and Musician’s Friend. These were allegedly discovered and removed the same day, but there is no information on how many people may have lost their payment card information during that time.

A day later, Sansec discovered a similar skimmer on DigiCert’s shopping cart, seemingly added through TransPerfect’s OneLink translation service.

## DigiCert gets struck

DigiCert is a major US-based cybersecurity company specializing in digital certificates, website authentication, and encryption. The irony of a cybersecurity company having been breached and used as a launchpad wasn’t lost on Troy Hunt of Have I Been Pwned? who, on X, said “DigiCert wasn’t on my “will probably be breached” holiday season bingo card.”

As per the researchers, the skimmer exfiltrated sensitive data such as payment card numbers, expiration dates, CVV numbers (needed for online payments), names, addresses, phone numbers, and email addresses. The data was encrypted using an RSA public key and then transmitted to the attackers via WebRTC.

This is as dangerous as breaches go. Cybercriminals can use the stolen credit card information to make fraudulent purchases, or to sell the information to the highest bidder on the dark web. Usually, crooks use stolen payment information to purchase gift cards (which are impossible to track), but they can also buy ad slots on popular advertising networks. By advertising fake software, they can distribute malware to countless victims who trust the ads they see on popular websites such as Google or Facebook.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

For example, researchers recently saw fake Meta Muse apps on Apple’s App Store being promoted and shown in a prominent position above the legitimate app itself. They can also use stolen identities to register accounts on cryptocurrency exchanges, buy crypto, and launder it through mixer services.

## Countless victims

Sansec believes QuickFetch used stolen credentials, or targeted misconfigured environments, to waltz into cloud platforms (Azure, GCP, AWS), and compromise JavaScript files sitting there. Then, when a victim visits DigiCert’s shopping cart, their browser loads the modified OneLink configuration, pulls the compromised JavaScript file, and executes it on DigiCert’s website directly.

The researchers managed to link this campaign with earlier victims, including Fandango, Gap, Lowe’s Spectrum, PacSun, Uworld, Penn Station, UserWay, SeatEngine, Boletia, and The Children’s Palace. However, with the exception of Fandango, there is no confirmation the skimmer was found on other victims, or that it managed to steal people’s payment card information.

When making purchases online, one way to protect your identity, payment information and money, is to use a virtual payment card instead of your actual card.

Many banks and payment providers allow users to generate a temporary or disposable card number linked to their account, which can be used primarily for online purchases. Some even let users set spending limits or restrict a virtual card to a single transaction, meaning that even if cybercriminals were able to steal the information from a compromised shopping website, they wouldn’t be able to spend any money.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
