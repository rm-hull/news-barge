---
title: Thousands of Visa and Mastercard payment cards and CVVs stolen after hackers
  launch inexpensive AI-enabled cyberattacks
source_url: https://www.techradar.com/pro/security/thousands-of-visa-and-mastercard-payment-cards-and-cvvs-stolen-after-hackers-launch-inexpensive-ai-enabled-cyberattacks
source_site: TechRadar UK
source_slug: techradar-uk
description: Hundreds of thousands of credit card numbers stolen
image: https://cdn.mos.cms.futurecdn.net/VSFtYFhVtk7dRf6UFDEfSA-1920-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-04T09:39:04Z'
categories:
- Technology & Software
- Business & Entrepreneurship
- Personal Finance & Investing
people:
- SOCRadar
locations:
- Australia
- Europe
- Ireland
- Lithuania
- Russia
- Spain
- UK
organisations:
- ANZ
- BBVA
- Bank of Scotland
- Barclays
- Bunq
- Cairn
- CaixaBank
- Capital One
- CommBank
- HSBC
- Lloyds
- Mastercard
- Monzo
- NAB
- National Westminster
- Nationwide
- OpenRouter
- Revolut
- SOCRadar
- Santander
- Starling
- Strix
- TSB
- TechRadar Pro
---

![Mastercard close up](https://cdn.mos.cms.futurecdn.net/VSFtYFhVtk7dRf6UFDEfSA-1920-80.jpg)

* **Researchers uncovers operation that exposed hundreds of thousands of valid payment cards and CVV codes after attackers compromised payment-service providers**
* **The campaign used AI-powered offensive security tools to automate vulnerability discovery, exploitation, credential harvesting, and data prioritization**
* **Criminals spent only a few hundred dollars on AI infrastructure while stealing card data affecting victims across Europe and other regions**

With just a few AI-powered pentesting tools, and a handful of dollars, cybercriminals were able to steal hundreds of thousands of valid Mastercard and Visa cards, as well as their CVV numbers. The victims are scattered throughout Europe, but those in the UK and Spain seem to be the hardest ones hit.

Cybersecurity researchers SOCRadar reported in late November 2026 an exposed server with 737,793 unique payment card numbers.

Of those cards, 400,250 were still valid at the moment they were discovered, and 184,965 came with CVV codes. Having valid cards with CVV numbers means cybercriminals can go do some Christmas internet shopping, spending other people’s money.

## Cheap attack, expensive outcome

The researchers also uncovered various personal information that was exposed, and said crooks could use it to create a detailed victim profile, which could probably later be used for phishing and other social engineering scams.

As per the report, the unnamed threat actors targeted just three organizations: a payment gateway in the UK, a payment orchestration platform in Spain, and a payment aggregator in Russia.

The attack trickled down to multiple other organizations and in the end, eight ended up compromised. Five of those accounted for more than four million records, including both payment and personal information. Credit card numbers were pulled just from the three payment processors, it was said.

On the exposed server, the researchers found a number of AI-powered tools the attackers used in the campaign, including Strix, and Cairn. Both are AI-powered cybersecurity frameworks capable of automating vulnerability discovery, penetration testing, and exploitation. Strix was used, between November 17 and 25, to analyze 26 affiliate and payment providers and see if there are any software vulnerabilities that could be exploited.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

It found 105 bugs in 28 assessments, of which three were considered critical in severity, 13 high in severity, and 76 medium. 11 were deemed low-severity bugs, and two were just informational.

After identifying the most potent flaws, the attackers started planning the heist: they decided to skip every online store that doesn’t receive payment details during the transaction. Finally, with all the victims identified, they switched over to Cairn for the break-in and data exfiltration.

Interestingly enough, neither Strix nor Cairn are malicious by design. Both are legitimate tools hijacked by various criminals, and Cairn is not “just” a pentesting tool - it is a general-purpose problem-solving framework that simply proved super effective at offensive security tasks. In late October 2026, a single Chinese hacker used Cairn to break into more than 100 company websites in less than a month.

## A "single prompt" wreaks havoc

"Instead of manually searching for vulnerabilities, the operator simply instructed the agent with a single prompt," SOCRadar explained. "Operating about $3 per target on average, Strix autonomously handled reconnaissance, flaw discovery, and exploit verification.

"Throughout the process, the agent categorized its activities as an 'authorized security assessment,' briefly raised a single scope concern, and promptly reasoned past it."

The entire process was dirt cheap apparently, since the threat actors spent 7.44 billion tokens on Strix and paid $230.03 to use OpenRouter.

Breaking down victim data, SOCRadar stressed that banks were not breached - the attack was focused on payment providers, instead. That being said, exactly 4,217 Barclays customers in the UK have had both card numbers and CVVs exposed, out of 13,187 victims in total.

Other notable mentions include Bank of Scotland, Capital One, HSBC, Lloyds, Nationwide, National Westminster, Santander, and TSB, Bunq, Monzo, Revolut, and Starling. In Spain, BBVA, CaixaBank, and Santander, were named as banks with the highest number of stolen cards, while Revolut in Ireland and Lithuania had “tens of thousands” of affected customers. It was the same with CommBank, NAB, and ANZ in Australia.

*Via* * The Register*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
