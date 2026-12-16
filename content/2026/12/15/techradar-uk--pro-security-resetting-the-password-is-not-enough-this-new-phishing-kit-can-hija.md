---
title: '''Resetting the password is not enough'': This new phishing kit can hijack
  Microsoft accounts in as little as 18 seconds'
source_url: https://www.techradar.com/pro/security/resetting-the-password-is-not-enough-this-new-phishing-kit-can-hijack-microsoft-accounts-in-as-little-as-18-seconds
source_site: TechRadar UK
source_slug: techradar-uk
description: Hostile Harbor can create a new MFA device in 18 seconds
image: https://cdn.mos.cms.futurecdn.net/wBA63zhGK4GEWGaAEY7UHd-2560-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:56:16Z'
categories:
- Technology & Software
people:
- Huntress
locations:
- Hostile Harbor
- RedLogin
organisations:
- Hostile Harbor
- Huntress
- MFA
- Microsoft
- TechRadar Pro
---

![Close up of a person touching an email icon.](https://cdn.mos.cms.futurecdn.net/wBA63zhGK4GEWGaAEY7UHd-1920-80.jpg)

* **Researchers uncover Hostile Harbor phishing kit which can take over Microsoft 365 accounts**
* **The attack relays legitimate MFA prompts, then registers a new authenticator**
* **Organizations are urged to revoke active sessions, remove unauthorized MFA devices, and inspect inbox rules**

Cybercriminals are using a brand new, and rather sophisticated, phishing kit which allows them to take over Microsoft 365 accounts in as little as 18 seconds - and to make matters worse, victims cannot simply change their password and consider the attack mitigated.

Cybersecurity researchers Huntress spotted the kit in the wild and wrote an in-depth report analyzing the threat, naming it Hostile Harbor, and describing it as an “adversary-in-the-middle” type of threat in which attackers intercept legitimate Microsoft sign-ins, and then register an authenticator of their own.

This technique grants the attackers persistent access, even after the victims reset their passwords, or revoke existing sessions.

## A fake Microsoft sign-in is only the beginning

The researchers linked this campaign to more than 2,890 successful logins on 286 accounts, belonging to 265 partner organizations - so quite a large campaign with a significant number of victims. The researchers first saw the kit in use in September this year, although they claim the main server appeared in their detections in February, half a year prior.

"Hostile Harbor doesn't just steal a session token; it launches a scripted account takeover," Huntress explained in its report.

The threat actors behind the campaign were not identified. However, Huntress believes Hostile Harbor is a customized variant of another phishing kit known as RedLogin. The two share multiple infrastructure and technical traits, but they also differ enough to warrant a new name.

A usual attack starts with a phishing email, typically from a trusted contact - someone whose inbox was compromised prior to the attack. The messages mimic routine business communications, including HR updates, invoices, e-signature requests, shared documents, and the likes. As is usual with phishing emails, these too come with links the victims are supposed to click.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The links often send the victim to a legitimate, benign address, before redirecting them to a fake Microsoft sign-in page. In some cases, the initial link even points to Microsoft’s genuine sign-in service, which then redirects the browser to the attackers’ infrastructure.

“This can be thought of as a letter posted with a deliberately bad delivery address and the attacker's address written in the "return to sender" corner,” Huntress explains. “The post office does exactly what it is supposed to do with undeliverable mail, and the letter arrives at the attacker's door carrying a genuine postmark.”

Once the victim logs in, Hostile Harbor relays the password to Microsoft through residential proxies. If possible, the proxies provide IP addresses associated with the city the victim lives in, to avoid triggering any login protection mechanisms. Then, if the account has multi-factor authentication (MFA) set up, the kit presents the prompt to the victim, and relays the results back to Microsoft.

As Huntress put it, "MFA is relayed, not bypassed." When the victim approves the prompt, the authentication token is issued directly to the attackers’ server instead of the victim’s browser. The kit then uses the token to access the victim’s account management services and register a new authenticator. The entire process is done in 18 seconds, which is quite impressive.

With a new authenticator registered, the attackers can generate their own MFA codes and maintain access to the now-compromised account. In some cases, Huntress also saw additional authenticators registered under names such as "iPhone" and "iPad."

## More than 800 successful logins in eight days

The operation may have started in February 2026, but it expanded rapidly in November. Between November 15 and 23 2026, a single IP address associated with the attackers hosted more than 800 successful logins across over 90 organizations. Huntress analyzed 256 samples and saw 206 following the full chain attack, while two-thirds had a new authenticator added within two hours.

In some instances, the attackers created hidden inbox rules to hide messages from specific senders or with particular subjects. In many cases, the emails were then used to attack additional targets, as well.

The researchers warned that simply changing the password won’t suffice, noting that, "Resetting the password is not enough.". Instead, victims should revoke all sessions and refresh tokens, remove all unrecognized authentication methods, and then reset their password. Finally, they should check for suspicious inbox rules, as well as forwarding settings.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
