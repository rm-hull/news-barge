---
title: Firefox's free built-in VPN finally lands on iPhone and iPad — and you don't
  even need an account
source_url: https://www.techradar.com/vpn/vpn-privacy-security/firefoxs-free-built-in-vpn-finally-lands-on-iphone-and-ipad-and-you-dont-even-need-an-account
source_site: TechRadar UK
source_slug: techradar-uk
description: Mozilla is bringing 5GB of free monthly VPN browsing to Firefox for iOS,
  though Apple's browser rules force a few trade-offs
image: https://cdn.mos.cms.futurecdn.net/NJyztpajazmL7p3THLCxoJ-1536-80.jpg
published: '2026-12-09T00:00:00Z'
scraped_at: '2026-12-09T20:46:33Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations: []
organisations:
- 9to5Mac
- App Attest
- Apple
- BBC iPlayer
- Fastly
- Firefox for iOS
- Mozilla VPN
- Mullvad
- Netflix
- No Trace
- TechRadar
- WebRTC
- WireGuard
---

![Moxilla Firefox 149&#039;s built-in VPN — promo image](https://cdn.mos.cms.futurecdn.net/NJyztpajazmL7p3THLCxoJ-1536-80.jpg)

* **Firefox for iOS now includes a free built-in VPN with 5GB of monthly data**
* **Unlike desktop and Android, iPhone users don't need a Mozilla account**
* **WebKit restrictions force Firefox to block WebRTC calls**

Mozilla is bringing its free built-in VPN to Firefox on iPhone and iPad, giving iOS users a quick way to hide their IP address without paying for a subscription or creating an account.

Announced in a Mozilla blog update on December 8, 2026, the tool is rolling out gradually in supported regions with 5GB of free browsing data each month. That makes it far lighter than the best VPN apps on the App Store, though removing the login wall eliminates the sign-up friction that stops many people from trying one.

Until now, Firefox's built-in browser VPN was limited to desktop and Android users, both of which require a Mozilla account. Dropping that requirement on iOS turns privacy on public airport Wi-Fi into a one-tap setting rather than another password to remember.

There is a catch, though. Alongside a tight 5GB cap, Apple's strict browser engine rules force Firefox to switch off several web features while the VPN is active.

## What you get on iPhone, and what stops working

![A firefox logo on a mobile phone](https://cdn.mos.cms.futurecdn.net/D4mnTJVP5ix3mmqD5b727T-1200-80.jpg)

If the rollout has reached your region, open Firefox on your iPhone or iPad, tap the menu button, go to **Settings > Built-in VPN**, and switch it on. You can let Firefox choose a recommended server or pick a country manually, according to Mozilla's iOS support guide.

Mozilla has previously promised that "you're not trading your browsing data for that protection", saying it does not sell browsing history or inject ads. Without an account, Firefox uses Apple's App Attest device check to verify genuine users and stop automated abuse of its servers.

Does the tool actually protect everything on your iPhone? No. It only routes traffic inside Firefox through Fastly's proxy network, leaving Safari, Mail, and every other app exposed, while websites can still track you through cookies or logged-in accounts.

Firefox for iOS also runs on Apple's WebKit engine, which can let certain web technologies bypass a browser proxy and leak your real IP address.

To stop those leaks, Firefox blocks WebRTC video calls, WebTransport real-time gaming features, DNS prefetching, and cross-site passkey sign-ins whenever the VPN is on. Mozilla says it will revisit those blocks as the tool improves and "Apple addresses the underlying WebKit limitations."

Your 5GB allowance resets each calendar month, and Mozilla plans to add an optional account sign-in in the coming months for extra data, though 9to5Mac reports the higher limit is not yet confirmed.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday.

## Built-in Firefox VPN vs Mozilla VPN: what's the difference?

Firefox's browser tool is separate from Mozilla VPN, the company's standalone paid app. The built-in tool acts as a free browser proxy with 5GB a month on iOS and 50GB normally on desktop and Android, though those platforms currently have unlimited data until January 31, 2027, alongside desktop per-site rules.

By contrast, Mozilla VPN costs $9.99 a month, or the equivalent of $4.99 monthly on an annual plan, and encrypts your entire device across up to five registered gadgets via Mullvad's WireGuard network.

Still, our Mozilla VPN review found it slower than rivals and unable to unblock Netflix or BBC iPlayer, and Mozilla recently told TechRadar it was "unable to provide any further comment" on post-quantum encryption plans for either VPN.

For quick iPhone browsing on shared Wi-Fi, Firefox's free update is a welcome upgrade. Anyone wanting full-device protection, streaming access, or bigger data limits should check our best free VPN picks instead.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
