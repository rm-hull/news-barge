---
title: Expert warns fake Meta Muse apps on Apple App store are stealing Facebook accounts
source_url: https://www.techradar.com/pro/security/expert-warns-fake-meta-muse-apps-on-apple-app-store-are-stealing-facebook-accounts
source_site: TechRadar UK
source_slug: techradar-uk
description: Want Meta Muse on your iPhone? Be careful what you're downloading
image: https://cdn.mos.cms.futurecdn.net/n2dFzA7TpfgKDWytxEnzX4-1920-80.jpg
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:35:24Z'
categories:
- Technology & Software
people:
- Hussein Saleh
- Muse
locations: []
organisations:
- Agen AI
- App Store
- Apple
- Meta Ads Manager
- Meta Muse
- TechRadar Pro
---

![Meta Muse AI agent](https://cdn.mos.cms.futurecdn.net/n2dFzA7TpfgKDWytxEnzX4-1920-80.jpg)

* **Researcher discovers four fake Meta Muse apps on Apple's App Store**
* **Malicious apps appeared above legitimate results through paid advertisements, targeting Facebook credentials**
* **Attackers remotely activated phishing features after approval, bypassing Apple's security reviews**

If you’re interested in downloading Meta Muse to your Apple device, be extra careful - malicious variants have been spotted on the App Store, ranking even higher than the official app and stealing people’s Facebook credentials.

Software engineer and security researcher Hussein Saleh claims this is a continuation, and latest evolution, of an ongoing campaign that targets Apple users with fake Meta apps.

Launched in September 2026, Muse is Meta's personal AI agent, designed to be more than a simple chatbot, by independently handling tasks such as booking travel, sending emails, shopping online, filling out forms and managing schedules through connected apps, calendars, and websites. It is powered by Meta's Muse Spark AI model and operates through a dedicated virtual machine that asks for permission before carrying out sensitive actions. It's available through a standalone app, its website and WhatsApp.

Saleh says that all of these things create the perfect storm for a malicious variant to emerge. First - the app is brand new, so people are not yet used to it, its design language, logo, operations. As such, it is easy to mistake a malicious copycat for the original and install that one instead. Then, there is the question of permissions. Malicious apps can often be spotted by looking at the permissions it is asking for - a simple calculator app, or a camera filter, does not need access to your contacts list, or calendar. But for Muse to work properly it needs to be given broad permissions - access to email, calendar, even payment methods.

## Four apps discovered

This is “exactly the behavior a phishing app wants to normalize,” Saleh argues.

Saleh so far found four malicious apps on the repository, and they make themselves very easy to find. The attackers managed to buy ad slots on the App Store, so people searching for broad terms (‘Facebook’, ‘Meta Muse’, ‘Muse’, and similar) will first see this advertised version, and only then, below that one, the actual, legitimate variant.

Two key questions arise from this fact: 1 - How were threat actors able to buy ad slots on Apple’s App Store; and 2 - How did the apps pass Apple’s rigorous cybersecurity analyses and scans? Saleh does not give an answer for the first question, but it is safe to assume previously stolen App Store accounts, with already approved payment methods, were abused. Alternatively, threat actors could have used identities obtained in unrelated breaches to create new accounts and work their way from there.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

As for the second question, Saleh has the answer. Apparently, the apps hide their malicious nature quite well and only activate it after installation. The login part does not happen in the app itself, but is rather loaded from a third-party server, which is how the attackers managed to trick Apple’s security scanners into approving the apps. Obviously, this is a brutally simplified version of events, but here is how Saleh describes it:

## Hiding in plain sight

“The Meta login is remote configuration, not code, and it is delivered switched off. During review the app is a clean tool, so it passes. Afterwards the operator flips the flag over the realtime channel and changes what the app shows, on real phones, with no new app version and no second review. Agen AI above is that flip, live.”

According to the researcher, this is the third time attackers tried to smuggle Facebook-themed infostealer apps into the App Store. Before Muse, the attackers tried spoofing Meta Ads Manager on two occasions.

The first batch was removed on December 2 2026, and the second one shortly after. Since Apple started monitoring the ‘Meta Ads Manager’ tags for attacks, the threat actors pivoted to Meta Muse.

“This is a hosted phishing service,” Saleh says. “An operator registers, adds their iOS app by bundle id, uploads a hosted screen, and turns it on in real time. That is why different App Store developer accounts, with unrelated names and random bundle ids, phone the same backend: at least two of these apps, on separate developer accounts, are verified calling the same host with their own tokens, and the service's own pages advertise room for many more customers. Remove one app and the service, and the next customer, are untouched.”

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
