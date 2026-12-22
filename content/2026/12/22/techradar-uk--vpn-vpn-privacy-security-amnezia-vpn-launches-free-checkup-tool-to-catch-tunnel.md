---
title: Amnezia VPN launches free CheckUp tool to catch tunnel leaks and dirty IPs
source_url: https://www.techradar.com/vpn/vpn-privacy-security/amnezia-vpn-launches-free-checkup-tool-to-catch-tunnel-leaks-and-dirty-ips
source_site: TechRadar UK
source_slug: techradar-uk
description: The browser-based checker tests for DNS, IPv6, and WebRTC leaks while
  scanning whether your IP address has doubled as a residential proxy exit
image: https://cdn.mos.cms.futurecdn.net/jHwfZKVgojxNSdSS4u7CUa-791-80.png
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-22T16:40:39Z'
categories:
- Technology & Software
people:
- Mazay Banzaev
locations: []
organisations:
- Amnezia CheckUp
- Amnezia Checkup
- Android TV
- DNS
- Global Cyber Alliance
- Google
- IP & proxies
- No Trace
- Spur
- Synthient
- WebRTC
---

![Amnezia CheckUp free tool](https://cdn.mos.cms.futurecdn.net/jHwfZKVgojxNSdSS4u7CUa-791-80.png)

* **Amnezia launched a free browser tool requiring no account or download**
* **It flags DNS, IPv6, WebRTC leaks and scans for residential proxy exits**
* **It saves no scan history, though it cannot prove who abused an IP**

Even if you pay for the best VPN, a misconfigured setting can still leak your real traffic.

That's why open-source privacy provider Amnezia has just launched Amnezia CheckUp, a free browser tool built to catch those leaks fast. You need no account or download, and Amnezia says it saves zero scan history.

Where Amnezia CheckUp breaks from standard testers is its focus on residential proxy networks. These services quietly rent out home and mobile connections, often via proxy code hidden inside free apps or cheap, off-brand Android TV boxes.

Announcing the launch on X, the company wrote: "We launched Amnezia CheckUp to spot potential issues with IP & proxies, DNS, IPv6, and WebRTC — and explain how to fix them."

## How Amnezia CheckUp works

> 🔍 Even with a VPN on, your connection can still leak data to websites or your ISP We launched Amnezia CheckUp to spot potential issues with IP & proxies, DNS, IPv6, and WebRTC — and explain how to fix them. Free for everyone, no scan history stored: [https://t.co/xdL6wZedcmDecember](https://t.co/xdL6wZedcmDecember) 17, 2026

Load the page, and **CheckUp** identifies your public IP address, your internet provider, and whether the address belongs to a home network or a VPN server. It then scans a 90-day window against proxy exit points Amnezia observed proxy services handing out.

For tunnel flaws, the checker covers three spots worth testing whenever you check if your VPN is working. Its **DNS leak** test spots whether website lookups still head to your regular provider while a VPN runs.

Next, the **IPv6 leak** check catches newer IPv6 traffic bypassing an IPv4-only tunnel.

A **WebRTC leak** test rounds things out by flagging browser calls to STUN servers (used for voice and video chats, without camera or mic access) that expose your real IP.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday

## Why hijacked connections are a real headache

When strangers route spam or fraud through your address, websites fight back. You might suddenly face endless CAPTCHAs or find a bank declining your payments. And residential proxies are far bigger than an occasional login error.

Experts convened by the Global Cyber Alliance in 2026 estimated that 100 to 200 million exit nodes operate worldwide.

In January 2026, Synthient researchers showed that the Kimwolf botnet infected more than 2 million devices, mostly unofficial Android TV boxes, by tunneling through residential proxy networks into local networks. Google threat researchers also warned that other devices on the same home network can also be put at risk.

Big organizations miss it too. During three months of pre-launch tracking, Amnezia spotted proxy exits inside networks registered to 50 organizations across six countries, including banks and government agencies. Threat firm Spur has similarly reported residential proxies inside hundreds of government networks.

## Does a match mean I have been hacked?

No. **Amnezia CheckUp** cannot identify a person, device, or app, and it does not diagnose malware on your hardware.

A flag proves only that the IP appeared as a proxy exit point within the past 90 days. Internet providers regularly recycle old addresses and share them between homes, so you can inherit a bad score without installing a single sketchy app.

Amnezia founder Mazay Banzaev was blunt about those limits in the company's press release.

"We recommend that people check their IP address regularly, and that is exactly what Amnezia Checkup is for. It won’t solve every security problem, and we don’t claim it will. But it gives people the starting point for control: knowing what is actually happening with their connection," he said.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
