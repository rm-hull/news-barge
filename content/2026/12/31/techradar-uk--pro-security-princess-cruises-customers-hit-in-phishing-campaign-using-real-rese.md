---
title: Princess Cruises customers hit in phishing campaign using real reservation
  information and company emails to steal credit card data
source_url: https://www.techradar.com/pro/security/princess-cruises-customers-hit-in-phishing-campaign-using-real-reservation-information-and-company-emails-to-steal-credit-card-data
source_site: TechRadar UK
source_slug: techradar-uk
description: Customers were getting phishing emails from official domains
image: https://cdn.mos.cms.futurecdn.net/4pYU7rxPNMfpqd5NQosFCN-970-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T21:22:33Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Princess Cruises
locations: []
organisations:
- BleepingComputer
- DMARC
- Princess Cruises
- Reddit
- TechRadar Pro
---

![](https://cdn.mos.cms.futurecdn.net/4pYU7rxPNMfpqd5NQosFCN-970-80.jpg)

* **Princess Cruises customers face phishing emails containing accurate booking and payment details**
* **Attackers used official company email domains to bypass authentication checks and appear legitimate**
* **Princess Cruises is investigating and warns customers against unsolicited payment requests**

Customers of Princess Cruises, one of the largest cruise providers in the world, are being targeted by highly sophisticated phishing attacks that could catch even the most cyber-aware people by surprise.

Not only did the unnamed attackers mention things only the customers should know, but they also managed to send the emails from official Princess Cruises domains, making the entire ordeal extremely difficult to identify for what it is - a scam.

According to multiple people who shared their experience on Reddit, the attacks most likely started on December 27 2026. Victims received an email saying their payment information was inaccurate and that their reservations would be canceled unless they updated the information.

## Knowing all the details

The email was sent from the address "[airfamilyassistance@princesscruises.com](mailto:airfamilyassistance@princesscruises.com)", meaning anyone relying on the domain name to spot if the email was fraudulent, or not, would be tricked here.

The subject line then made things even worse, as it said, "Payment incomplete: update payment method for booking [booking number]", using the actual booking number customers received when booking their cruise.

In the email body, the attackers start listing all the different details that only Princess Cruises and its customers should know: their names, the voyage names, booking numbers, travel dates, and the price of the cruise. Customer full names, booking references, sailing dates, cabin numbers, number of guests, were also mentioned.

In some instances, the emails also contained details that were changed less than two weeks earlier.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The victims were told they needed to update their payment method or they would lose the trip.

"We were unable to complete the payment of USD [trip price] for booking [booking number]. Please update the payment method for this booking so we can confirm your reservation," the email said.

Those who fell for the scam and clicked the “Update Payment Method” button were redirected to a phishing site at princesscruises-booking[.]com, which is probably the first place where the recipients could actually realize something was amiss.

According to *BleepingComputer*, the phishing site has since been taken down and is no longer accessible.

## How did they pull it off?

There are two separate things to keep in mind here. First one is all the sensitive information the attackers were able to find and use in the attack, and the second one is the email domain used in the attack. The first one means that either Princess Cruises, or whichever third party managed this data for the company, was breached at some point in the near past, and all of that data was stolen.

We don’t know when it happened, how, or how many people had their data taken. The last time Princess’ data was exposed in a cyberattack was in April 2026, when roughly six million people lost sensitive data. However, there is no confirmation the two incidents are related.

The second thing to keep in mind - the email domain - is potentially an even bigger problem. According to*BleepingComputer*, phishing emails were sent from the company’s actual domain and managed to pass SPF, DKIM, and DMARC security checks, including a valid DKIM signature for princesscruises.com.

“This may mean the threat actors gained access to email infrastructure authorized to send messages on behalf of Princess Cruises," *BleepingComputer* concluded.

The company told the publication it was aware of the attacks and was investigating:

"We're aware that a number of guests have recently been contacted by individuals falsely claiming to represent our company and demanding payment or refunds," Princess Cruises told the publication.

"We take guest security extremely seriously. In an abundance of caution, we want to remind guests: we will never call, email or text demanding immediate payment, and we will never send an unsolicited link asking for payment information."

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
