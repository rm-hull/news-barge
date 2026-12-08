---
title: X-VPN unlocks free post-quantum encryption for everyone, no subscription needed
source_url: https://www.techradar.com/vpn/vpn-privacy-security/x-vpn-unlocks-free-post-quantum-encryption-for-everyone-no-subscription-needed
source_site: TechRadar UK
source_slug: techradar-uk
description: Free and paid users on Windows, macOS, iOS, and Android can now switch
  on hybrid post-quantum key exchange
image: https://cdn.mos.cms.futurecdn.net/pD2FfACHDHUzQviXDeDdr9-512-80.png
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-08T04:18:15Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Jason Donenfeld
- Julian Kwek
locations: []
organisations:
- Apple
- CyberGhost
- Cybersecurity Engineer
- Google
- Microsoft
- NIST
- NSA
- No Trace
- NordVPN
- PCWorld
- Proton VPN
- TechRadar
- US National Institute of Standards and Technology
- US National Security Agency
- WireGuard
- X-VPN
---

![Screenshot of X-VPN app on Google Play Store](https://cdn.mos.cms.futurecdn.net/pD2FfACHDHUzQviXDeDdr9-512-80.png)

* **X-VPN expands post-quantum encryption (PQE) to free, guest users**
* **PQE is available on both the Talaria and Everest-TLS protocols**
* **The update comes as the NSA releases post-quantum warning**

X-VPN made its post-quantum encryption feature free for every user, with no paid subscription or account required.

The rollout covers Windows, macOS, iOS, and Android, and even guest users can switch it on.

"We believe everyone should have access to this technology, regardless of whether they pay for a VPN," said Julian Kwek, Cybersecurity Engineer at X-VPN, in a sponsored PCWorld post announcing the change on Friday (December 4).

Does flipping one toggle actually make your browsing quantum-proof? Not quite. As with most of the best VPN services, X-VPN's update hardens only the opening handshake of a connection rather than overhauling everything your data touches.

Free privacy apps often trade away features or bandwidth, as TechRadar's guide to the best free VPN notes. Still, offering quantum-resistant cryptography at no cost raises the bar for rivals that charge for the same defense.

## How X-VPN deploys post-quantum encryption

![Security padlock in circuit board, digital encryption concept](https://cdn.mos.cms.futurecdn.net/WM6ovpb9L3msvjTnWARTZA-1200-80.jpg)

Before any data travels through a VPN tunnel, your device and the server agree on encryption keys in a step called a key exchange. X-VPN secures that handshake inside TLS 1.3 using a hybrid setup that combines X25519, a standard elliptic-curve algorithm, with ML-KEM-768, a post-quantum algorithm standardized by the US National Institute of Standards and Technology (NIST) in 2024.

Your session keys remain safe as long as either algorithm holds, while AES-256 (today's standard algorithm for end-to-end encrypted systems) continues to encrypt your actual internet traffic.

Because the post-quantum handshake carries extra data, your device does slightly more work at the start of a session, though X-VPN says speeds should feel normal once connected.

Turning it on takes four steps. **Update the app**, open** Me**, then** VPN Settings**, toggle on** Post-quantum Encryption**under Security, and connect using** Talaria**or** Everest-TLS**.

There are clear limits to what this setting does. It's **not on by default** and protects only the tunnel between your device and X-VPN's servers on those two protocols.**Desktop users** also face a catch: on Windows and macOS, the feature only appears in the version downloaded directly from X-VPN's official website.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday.

## Why the push to post-quantum encryption is speeding up

Quantum computers capable of breaking today's RSA and elliptic-curve encryption do not exist yet. The real worry today is "harvest now, decrypt later" attacks, where snoops record encrypted traffic such as banking logins or health records now and wait until future quantum machines can unlock them.

That threat pushed the US National Security Agency (NSA) on December 2, 2026, to advise national security systems to speed up their move to post-quantum cryptography immediately. Eight major tech firms, including Apple, Google, and Microsoft, backed that federal guidance in a joint statement reported by TechRadar.

VPN makers are moving quickly in response. NordVPN plans to enable post-quantum encryption by default in an upcoming update, while WireGuard creator Jason Donenfeld has begun planning a quantum-hardened WireGuard v2. Meanwhile, rivals such as Proton VPN and CyberGhost still lack live quantum-safe tunnels, giving X-VPN a timely talking point for privacy-minded free users.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
