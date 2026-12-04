---
title: BreachForums cybercrime site hacked, attackers leak 711,000 email addresses
  and even details of posts
source_url: https://www.techradar.com/pro/security/breachforums-cybercrime-site-hacked-attackers-leak-711-000-email-addresses-and-even-details-of-posts
source_site: TechRadar UK
source_slug: techradar-uk
description: The battle for prestige between BreachForums and Breached rages on
image: https://cdn.mos.cms.futurecdn.net/37uyEphcLreEFNUVCQzurn-2560-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-04T09:38:06Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- BreachForums
- Conor Fitzpatrick
- Diencracked
locations: []
organisations:
- BreachForums
- Breached
- Cisco
- European Commission
- HIBP
- MariaDB
- MyBB
- RaidForums
- Salesforce
- Samsung
- ShinyHunters
- TeamPCP
- TechRadar Pro
- The Register
---

![World Password Day 2025](https://cdn.mos.cms.futurecdn.net/37uyEphcLreEFNUVCQzurn-1920-80.jpg)

* **BreachForums breach exposes hundreds of thousands of records, including 711,000 unique email addresses and forum-related data**
* **Attackers leaked user information, private-message content, and Argon2-hashed passwords from the cybercrime forum**
* **The incident highlights ongoing infighting within underground communities, with a rival forum claiming responsibility for the breach**

BreachForums, one of the most popular underground cybercriminal forums on the internet, has itself been breached.

The attackers then leaked hundreds of thousands of records from the forums, including user information, 711,000 unique email addresses, and data posted about others.

The hack seems to be emotionally-driven, rather than motivated by profit or prestige, experts have said.

## Attack of the clones

To best understand what happened, here’s a little context:

In 2022 the most popular hacking forum on the dark web was called RaidForums. It was a place where virtually all cybercriminals went to leak stolen data, trade assets, and recruit affiliates for future attacks. When law enforcement took it down, a new forum claimed its place - BreachForums.

But this one did not last that long, as law enforcement struck it numerous times throughout the years, including in 2023, 2024, and 2025. At one point, the infamous ShinyHunters hacking group took control over an instance of BreachForums and at the same time, a rival emerged - called Breached.

Breached is operated by TeamPCP and an admin calling themselves Diencracked. TeamPCP is a relatively young hacking group (emerged in 2025) that’s made a name for itself hitting Samsung, Cisco, Salesforce, and the European Commission, among others.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

TeamPCP considers Breached as the legitimate successor to the 2022 version of BreachForums, not the one operated by ShinyHunters. That one they refer to as a “clone”.

Which brings us to today. On November 29, Diencracked posted a new thread on Breached, claiming responsibility for the hit on BreachForums:

"In retaliation against the clone forum BreachForums, we have breached them and obtained their full source code and database," Diencracked said in the post. "We recommend for you to not use any clone forum, especially not one which can be hacked so easily."

## Thousands of leaked emails

The leaked database ultimately made it to Have I Been Pwned? (HIBP), which now says it contains 711,000 unique email addresses. These belong to both registered users, as well as people whose email addresses appeared in forum posts and even private messages (essentially, these are the stolen ones).

The leaked archive also contains usernames and passwords for BreachForums accounts. These, however, were hashed using the Argon2 algorithm, which means they can’t be easily cracked and used. Argon2 is a modern password-hashing algorithm specifically designed to make password cracking computationally expensive because, unlike encryption, hashing is one-way and a criminal cannot simply decrypt the hash to recover the password.

However, threat actors can still try to guess passwords or compare their hashes against the stolen ones.

According to The Register, the forum runs on an open-source forum software called MyBB. It operates a MariaDB database the attackers somehow managed to access and then exfiltrate. The forum has around 380,000 registered members and more than a million posts.

This is not the first time BreachForums suffered an incident like this one. In November 2022, someone broke in and leaked a database with more than 212,000 unique email addresses, private messages, and password hashes. A year later, in June 2023, a similar thing happened but on a smaller scale - some 4,200 registered members lost their usernames, email addresses, IP addresses, and hashed passwords.

More recently, a backup of a BreachForums database and its PGP key were exposed during a restoration process, and the data exposed then ended up leaking in January 2026. In that instance, HIBP said some 324,000 unique email addresses were exposed.

As we mentioned earlier, the forum was also seized by law enforcement on a number of occasions and on one of them, its founder Conor Fitzpatrick was arrested. In September 2025, he was sentenced to three years in prison.

*Via* * The Register*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
