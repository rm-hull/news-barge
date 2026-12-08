---
title: Mozilla accelerates Firefox post-quantum security, leaving VPN users with big
  questions
source_url: https://www.techradar.com/vpn/vpn-privacy-security/mozilla-accelerates-firefox-post-quantum-security-leaving-vpn-users-with-big-questions
source_site: TechRadar UK
source_slug: techradar-uk
description: Mozilla is moving Firefox away from aging P-256 cryptography, while its
  built-in browser proxy and standalone VPN service still lack clear post-quantum
  commitments
image: https://cdn.mos.cms.futurecdn.net/ekFDjsuTuJ9dBnwffa3qQ-1920-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:10:52Z'
categories:
- Technology & Software
people:
- Jason Donenfeld
- Mozilla
- Nadim Kobeissi
locations: []
organisations:
- Avesta Hojjati
- CTLogs.dev
- Chrome
- Fastly
- Firefox VPN
- Google
- ML-KEM
- Mozilla VPN
- Mullvad
- NSA
- Netwrix CTO
- No Trace
- NordVPN
- PQE
- Proton VPN
- Reuters
- Symbolic Software
- TLS
- TechRadar
- US National Security Agency
- WireGuard
---

![The Mozilla Firefox logo appears on the screen of a smartphone](https://cdn.mos.cms.futurecdn.net/ekFDjsuTuJ9dBnwffa3qQ-1920-80.jpg)

* **Mozilla accelerated Firefox's post-quantum encryption (PQE) rollout**
* **Firefox is moving away from P-256 cryptography following an NSA warning**
* **It has not yet clarified PQE plans for Firefox's built-in VPN or Mozilla VPN**

Mozilla is speeding up its shift to quantum-resistant encryption inside Firefox, responding to a December 2 US National Security Agency (NSA) warning that recent AI-driven discoveries threaten widely used cryptography.

In a December 3 blog post, Mozilla's cryptography engineers said they will reconfigure Firefox to prefer stronger P-384 encryption ahead of older P-256 and X25519 methods whenever hybrid post-quantum keys are unavailable.

That comes alongside Google setting a March 15, 2027, deadline for Chrome to display full-page warnings on sites using P-256 certificates, according to Reuters.

Does Mozilla's browser announcement actually protect your VPN traffic, though? Right now, Mozilla hasn't said. We have contacted the company for clarity on both Firefox's built-in VPN and its standalone Mozilla VPN app, but a spokesperson told TechRadar that they were "unable to provide any further comment" at this stage.

## What Mozilla changed, and why P-256 is on the way out

![A hand typing on a keyboard in the dark](https://cdn.mos.cms.futurecdn.net/tK5zxeNyP5eH7ZfSrgUnS-1200-80.png)

Firefox has supported hybrid post-quantum key exchange (X25519MLKEM768) since October 2024, and Mozilla says 52% of Firefox-initiated encrypted connections already use it.

Now, the company pledges to accelerate the post-quantum deployment, while "taking interim measures to protect our users today," including moving away from weaker cryptosystems.

The push follows an NSA advisory urging an "immediate transition" to post-quantum cryptography after "recent discoveries that impact the security of some cryptographic systems currently in use".

Mozilla says it hasn't been told what those discoveries are, though it assumes a well-funded state actor could target high-value keys. Even without working quantum computers today, the NSA warns that "Adversaries are already collecting encrypted information to decrypt once the capabilities become available." That threat is widely known as a "harvest now, decrypt later" attack.

The company, however, explains that securing a web browser is only half of the battle. "We need more website operators to deploy support for post-quantum encryption in TLS," Mozilla wrote, adding that whenever PQE cannot be deployed, P-384 for key exchange in TLS should be enabled.

That said, dropping P-256 won't happen overnight. "When a certificate authority uses P-256 to sign certificates for its customers, one key can affect millions of sites," Netwrix CTO Avesta Hojjati told Reuters, citing CTLogs.dev data showing just over half of the hundreds of millions of web certificates issued last month carried a P-256 key.

Even so, "None of this indicates that they believe there's a practical break of P-256 today," Symbolic Software cryptographer Nadim Kobeissi told the outlet.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday.

## Where Firefox VPN and Mozilla VPN stand right now

Neither of Mozilla's two VPN products appeared in its December 3 update.

Firefox's built-in VPN only proxies browser traffic through Fastly's network and leaves other apps exposed. Although Fastly added ML-KEM post-quantum support for TLS 1.3 connections in April 2025, Mozilla hasn't confirmed whether the proxy tunnel benefits from its latest browser changes.

The gap looks sharper for the standalone Mozilla VPN app, priced at $9.99 a month (or $4.99 monthly on an annual plan) for up to five registered devices. As our Mozilla VPN review notes, the service runs on Mullvad's WireGuard network. Yet while Mullvad made quantum-resistant tunnels the default on desktop in January 2025, Mozilla VPN hasn't rolled out PQE just yet.

Rivals are already moving faster. NordVPN has announced that post-quantum encryption will become the default across all its apps, while Proton VPN confirmed its own rollout begins this month. WireGuard's creator Jason Donenfeld has also begun "exploratory" work on a quantum-hardened v2 protocol.

Until Mozilla clarifies its roadmap, anyone wanting quantum-safe protection across every app today will need to look elsewhere.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
