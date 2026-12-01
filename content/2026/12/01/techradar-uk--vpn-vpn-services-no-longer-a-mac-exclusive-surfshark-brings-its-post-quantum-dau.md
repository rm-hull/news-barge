---
title: No longer a Mac exclusive — Surfshark brings its post-quantum Dausos protocol
  to Windows
source_url: https://www.techradar.com/vpn/vpn-services/no-longer-a-mac-exclusive-surfshark-brings-its-post-quantum-dausos-protocol-to-windows
source_site: TechRadar UK
source_slug: techradar-uk
description: Update logs reveal Dausos has quietly arrived on Windows PCs alongside
  single-click dedicated IP upgrades and a redesigned protocols screen
image: https://cdn.mos.cms.futurecdn.net/Be2biKBJvmWNyid55bUKKY-2560-80.jpg
published: '2026-12-01T00:00:00Z'
scraped_at: '2026-12-01T16:02:28Z'
categories:
- Technology & Software
people:
- Karolis Kaciulis
- Surfshark
locations: []
organisations:
- AES
- Black Friday
- Cure53
- Dausos
- ExpressVPN
- Mac
- No Trace
- NordLynx
- NordVPN
- OpenVPN
- Surfshark
- TechRadar
- WireGuard
- iOS
---

![Surfshark](https://cdn.mos.cms.futurecdn.net/Be2biKBJvmWNyid55bUKKY-1920-80.jpg)

* **Surfshark has quietly introduced its Dausos protocol on Windows**
* **Dausos promises up to 30% faster speeds and dedicated user tunnels**
* **The update also adds one-click dedicated IP upgrades**

Surfshark has rolled out its homegrown Dausos protocol to Windows PCs, marking the technology's first major expansion beyond macOS.

Spotted in Surfshark's Windows changelog for version 7.0.0, dated December 1, 2026, the release notes state: "Dausos, our proprietary VPN protocol, is now available on Windows."

Until now, Dausos had been limited to macOS since its launch in April 2026. Windows subscribers of one of the best VPN on the market still had to stick with WireGuard or OpenVPN, even after Surfshark brought full post-quantum WireGuard to Windows in October.

Version 7.0.0 also refreshes the Windows protocols screen so you can check every connection option at a glance. Alongside that, you can add a dedicated IP to your plan in one click, or join Surfshark's beta testing program directly in Settings under App settings > Help us improve > Beta testing.

![Surfshark – the best cheap VPN$2.29/month30-day money-back guarantee]([https://cdn.mos.cms.futurecdn.net/pSwRio45uPDhdN5egHcYF-200-80.jpg.webp](https://cdn.mos.cms.futurecdn.net/pSwRio45uPDhdN5egHcYF-200-80.jpg.webp) "Surfshark – the best cheap VPN$2.29/month30-day money-back guarantee")

**Surfshark – the best cheap VPN** Surfshark is a fast, easy-to-use VPN that seriously beats the competition when it comes to subscription pricing. The provider is still offering its Black Friday discount at the moment, so this means that you can get the two-year Starter plan for the equivalent of**$2.29/month**($61.83 upfront). Unsure? Try it out with its** 30-day money-back guarantee**.

## A quick overview of Dausos

Named after the Lithuanian word for "heaven," Dausos was built "to address the limitations of existing protocols, which were originally created for enterprise environments and later adapted for consumer use," Surfshark said on its blog.

Leading System Engineer Karolis Kaciulis told TechRadar that connectivity speeds and security were the top priorities when developing Dausos for macOS. That's why, unlike shared-tunnel protocols, Dausos gives each session its own dedicated tunnel to cut peak-time slowdowns.

"Using the innovative design of the Dausos data channel that transfers users’ traffic allowed us to deliver higher performance than standard VPN protocols," Kaciulis said.

On Windows, the protocol works differently under the hood. While Mac uses AEGIS-256X2 encryption, Kaciulis explains that Windows needed deeper integration inside the kernel, the core OS layer handling network traffic.

"Alongside all of Dausos’ high-level security features, we wanted a kernel-level implementation. To achieve this, we built AES encryption into Dausos, allowing it to operate at the kernel level on Windows,” said Kaciulis.

Dausos pairs AES encryption with a hybrid X25519 and ML-KEM-768 key exchange plus ML-DSA certificates to defend against future quantum attacks. Every session rotates keys and randomizes ports.

Cure53 audited Dausos in March 2026 and found no critical or high-severity protocol flaws, though that check predates this Windows build.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday, launching this September.

## What Dausos on Windows means for users

For Windows users, the biggest selling point is speed without giving up quantum-resistant encryption. Surfshark claims Dausos delivers up to 30% faster speeds than rival protocols, putting it up against NordVPN's NordLynx and ExpressVPN's Lightway Turbo on Windows.

Does it actually deliver those speed gains on Windows? TechRadar hasn't benchmarked the Windows build yet, and Dausos had a rough start on Mac.

In April, TechRadar testing found that Dausos broke encrypted HTTPS browsing on some residential broadband connections due to packet size limits, forcing Surfshark to issue a hotfix. It also needed a June update to connect reliably on locked-down school and office networks.

There are clear limits to what the Windows release confirms right now. Unlike macOS, where Dausos recently became an automatic default option, the Windows changelog does not say whether Dausos is enabled by default or whether it supports Surfshark's category-based web filtering on Windows yet.

Subscribers on iOS, Android, and Linux are still waiting for Dausos support too.
