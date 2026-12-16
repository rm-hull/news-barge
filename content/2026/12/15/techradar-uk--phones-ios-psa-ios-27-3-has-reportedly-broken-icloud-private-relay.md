---
title: If you use iCloud Private Relay, you might want to avoid downloading iOS 27.3,
  as the update has reportedly broken it
source_url: https://www.techradar.com/phones/ios/psa-ios-27-3-has-reportedly-broken-icloud-private-relay
source_site: TechRadar UK
source_slug: techradar-uk
description: iCloud Private Relay is reportedly now leaking the IP addresses of users
  who've updated to iOS 27.3.
image: https://cdn.mos.cms.futurecdn.net/hq8dB5952PqZEJMSkKHFp-2000-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:56:17Z'
categories:
- Technology & Software
people: []
locations:
- Psylo
organisations:
- Apple
- CNET
- Psylo
- WebKit
- WebTransport
- iCloud Private Relay
- iOS Tor
---

![iOS 27 installation](https://cdn.mos.cms.futurecdn.net/hq8dB5952PqZEJMSkKHFp-1920-80.jpg)

* **iOS 27.3 is out now, and it's packed full of upgrades**
* **However, it's reportedly also leaking your IP address when you use iCloud Private Relay**
* **It's likely this issue will be fixed in iOS 27.3.1**

iOS 27.3 has landed, and it's a fairly substantial update, bringing new features like a redesigned Health app with new Insights and Longevity tabs, plus face unlock for the iPhone Duo, improvements to Siri AI, and a whole lot more. But it's also seemingly broken one existing feature.

According to @mysk\_co (via CNET), the update to iOS 27.3 is causing iCloud Private Relay to leak users’ real IP addresses. iCloud Private Relay is a premium service included with paid iCloud+ subscriptions, designed to hide your IP address and browsing activity when using Safari.

In other words, the latest iOS update reportedly breaks iCloud Private Relay’s main feature, which isn’t ideal, especially when users are paying to gain access to it.

> It looks like there's a regression in iOS 27.3: iCloud Private Relay is once again leaking the device's real IP address through WebTransport The issue was originally fixed in iOS 26.6.1 and remained fixed through iOS 27.2.1. One of our followers brought this to our attention over the weekend, and we waited until the public release of iOS 27.3 to write about it There appear to be some major changes to WebTransport in WebKit in iOS 27.3: Prior to these changes, WebTransport bypassed proxy configurations entirely and leaked the device's real IP address in iOS Tor browsers and Psylo. As we wrote on our blog at the time, the only way we could mitigate this in Psylo was by disabling WebTransport altogether In iOS 27.3, WebTransport now respects the proxy configuration and will only establish a connection if a compatible HTTP/3 proxy server is available. Otherwise, the connection fails rather than bypassing the proxy. We've verified this ourselves using a work-in-progress HTTP/3 proxy that we plan to deploy across Psylo's proxy network in the future. But somehow, in the process of making these changes, WebTransport is once again bypassing iCloud Private Relay. If we were to speculate, it looks like that some of the commits that were made to fix the original Private Relay leaks didn't make their way into the branch that introduced these WebTransport proxy changes, though we haven't confirmed this yetDecember 14, 2026

## Not the first time it's had this issue

This isn’t the first time this has happened — the same source reported a similar flaw with iCloud Private Relay back in August, and while Apple promptly fixed it, it seems this latest iOS release undoes that fix.

It’s likely that this issue will once again be patched in the coming weeks, perhaps with an iOS 27.3.1 update. But in the meantime, it’s worth being aware that if you rely on iCloud Private Relay, your IP address will no longer be private if you’ve downloaded the latest version of iOS. So if you haven’t yet downloaded it, you might want to hold off.

Anyone who doesn’t rely heavily on this service, though, should still download it, as iOS 27.3 fixes various other bugs, while adding and improving numerous features.

Sign up for breaking news, reviews, opinion, top tech deals, and more.

*And of course you can also* **follow TechRadar on TikTok** *for news, reviews, unboxings in video form, and get regular updates from us on* **WhatsApp** *too.*
