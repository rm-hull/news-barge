---
title: Invisible 1-pixel image triggers credit card skimmer hidden inside a fake CSS
  font — disguised JavaScript steals details while allowing the purchase to go through
source_url: https://www.tomshardware.com/uk/tech-industry/cyber-security/malicious-1-pixel-image-on-checkout-page-triggers-credit-card-skimmer-disguised-javascript-steals-details-while-allowing-the-purchase-to-go-through
source_site: Tom's Hardware
source_slug: toms-hardware
description: These aren't new methods of stealing personal data, but they're still
  subtle and effective.
image: https://cdn.mos.cms.futurecdn.net/W7PqeVz6NKt9FfjmdTMC9F-1920-80.png
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T17:19:56Z'
categories:
- Technology & Software
- Hardware
- Arts & Culture
people:
- Jowi Morales
- Scott Helme
locations: []
organisations:
- CPP
- CSS
- Common Point of Purchase
- Google
- Helme’s X
- Jowi Morales
- PCI
- Report URI
---

![a laptop with malicious software stealing credit card details](https://cdn.mos.cms.futurecdn.net/W7PqeVz6NKt9FfjmdTMC9F-1920-80.png)

Security researchers discovered malicious JavaScript that stole customers’ card details on affected webpages while disguising itself as a font. According to Scott Helme, the CEO of cybersecurity firm Report URI, the attack is triggered when a 1-pixel image loads on the page, which then fires a browser’s onload event to execute the malware hidden inside an icon.

The malicious code then hides the real Stripe form, and displays a fake one that captures the customer’s card data. To cover its tracks, it forwards the stolen data to complete the transaction, meaning the buyer would receive their item and the merchant gets paid.

> We found a card skimmer hiding inside an icon! An invisible 1px image runs the "font" as JavaScript using onload. It hides the real Stripe form, shows a fake one, steals the card data, then completes the payment through Stripe. The customer gets their order and the attackers get their full card details, nobody would notice.December 30, 2026

This isn't a new attack vector; security researchers have seen fake fonts carrying malicious JavaScript as far back as 2022, and they discovered an image that triggered an onload for a malicious file from an external server a year later. However, what makes this attack different from the incidents mentioned earlier is that the malicious code is embedded directly in the website's CSS. It’s encoded in Base64, so that it’s not human-readable without conversion and looks like a harmless or inconsequential “font” file.

Another security researcher replied to Helme’s X post, saying that the attack sends the stolen data to a public webhook-testing page. This makes the data visible to anyone with the correct URL without requiring authentication to access it. It remains unclear how the malicious image and code were introduced on the client side of the website, though.

The troubling part is that both the customer and the website owner have no indication that the checkout page has been compromised, as the transaction still completes. These incidents are usually discovered after card providers generate Common Point of Purchase (CPP) reports that point to a possibly compromised merchant, with a subsequent Payment Card Industry (PCI) Forensic Investigation pinpointing the compromised checkout page. Cybersecurity is only as strong as its weakest link, and client-side security is crucial as malicious actors look for subtle ways to steal personal information.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Jowi Morales](https://cdn.mos.cms.futurecdn.net/gM7E2WSDg2wgCFoaDPz9yK-140-80.jpg)

Jowi Morales is a tech enthusiast with years of experience working in the industry. He’s been writing with several tech publications since 2021, where he’s been interested in tech hardware and consumer electronics.
