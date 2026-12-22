---
title: LastPass warns users a dangerous new phishing attack is now targeting master
  passwords
source_url: https://www.techradar.com/pro/security/lastpass-warns-users-a-dangerous-new-phishing-attack-is-now-targeting-master-passwords
source_site: TechRadar UK
source_slug: techradar-uk
description: LimoLane references actual LastPass features
image: https://cdn.mos.cms.futurecdn.net/7Q34GM2RgrdwsWnK6jBAeP-2000-80.png
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-22T23:00:53Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- Kazakhstan
- LimoLane
organisations:
- DontCallMeBaby
- LastPass
- LimoLane
- MFA
- TechRadar Pro
---

![LastPass](https://cdn.mos.cms.futurecdn.net/7Q34GM2RgrdwsWnK6jBAeP-1920-80.png)

* **LastPass warns users about an ongoing phishing campaign targeting master passwords and MFA codes**
* **Attackers impersonate legitimate account notifications, redirecting victims to fake login pages**
* **Users should avoid suspicious links, verify sender domains, and enable phishing-resistant authentication**

Password manager giant LastPass is warning users of an ongoing phishing campaign that seeks to steal their master passwords and multi-factor authentication (MFA) codes.

The campaign is particularly dangerous because the email references actual LastPass features, but there are ways to identify it as fake.

LastPass said it identified ‘LimoLane’, a phishing campaign that likely started on December 16 2026, and in which victims are urged to open a link and review a pending change. The changes pertain to actual LastPass features, such as Emergency Access, account recovery, two-step verification, authenticator keys, and item sharing.

## How to spot the attacks

In one example it showed, the phishing email told the victim someone in Kazakhstan “disconnected” their authenticator, and that they can easily reconnect it from their settings page. Conveniently enough, the email also contained a link to the settings page which, in reality, sent the victims to fake login pages hosted on unrelated domains, designed to harvest the master password.

This is also the first way to spot the attack - the landing pages were hosted on subdomains of aged business domains, which also used a disposable redirector and a bot check.

So, if you get redirected from stretchlimorentals[.]com or shortrunpostcards[.]com, via redir212[.]at, assume you’re being targeted with phishing. When the victim types in their password, it gets relayed to the genuine LastPass service in the backend, and if the login request requires an MFA code, it is automatically relayed back to the victim, as well.

Another easy way to spot the attack is to double-check the domain from which the email arrived. According to the company, LimoLane attackers do not use brand new, spoofed addresses, but rather those compromised and stolen in previous breaches. “These emails came from several different domains, and at least one reported phishing email was sent through a bulk-email service,” the company explained. “Each of the reported emails we’ve analyzed so far come from different sender mailboxes.”

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Therefore, seeing the email does not originate from LastPass’ domain should be enough to label the message as spam.

## Don’t call me ‘baby’.

LimoLane could be an evolution of a previously documented campaign called DontCallMeBaby, LastPass also said, saying there are significant similarities and overlaps between the two. LastPass tracked DontCallMeBaby earlier this year and claims both campaigns use the same templates, same error messages, same backend processes and session-handling mechanisms.

However, LimoLane also has a couple of new bells and whistles - such as victim-specific login pages with pre-filled email addresses, expiring URL tokens and more sophisticated attempts to relay login credentials and MFA codes. The researchers believe it is possible that the same threat actor is behind both campaigns, although they could not claim so beyond reasonable doubt - after all, shared code does not necessarily mean the same attackers are responsible, as phishing kits can be sold, leaked or copied.

If you have received one of these emails, you should avoid clicking on the links and instead just visit LastPass by bringing up the browser and typing in the address yourself, the company recommends. In case you fell for the trick and entered your master password or one-time authentication code, you should immediately change your master password, as well as all other passwords stored in your vault. Review MFA settings as well, because they can be compromised, too.

Finally, LastPass recommends using phishing-resistant authentication methods such as FIDO2/WebAuthn passkeys or physical security keys, which are generally not vulnerable to this type of credential relay threats. Lastly, you can help the company by forwarding suspicious emails to [abuse@lastpass.com](mailto:abuse@lastpass.com) for further investigation.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
