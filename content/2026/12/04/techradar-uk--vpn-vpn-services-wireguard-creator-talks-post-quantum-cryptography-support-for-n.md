---
title: WireGuard creator talks post-quantum cryptography support for new version following
  NSA warning
source_url: https://www.techradar.com/vpn/vpn-services/wireguard-creator-talks-post-quantum-cryptography-support-for-new-version-following-nsa-warning
source_site: TechRadar UK
source_slug: techradar-uk
description: WireGuard v2 is set to bring new post-quantum protections to the popular
  VPN communication protocol
image: https://cdn.mos.cms.futurecdn.net/FmBcHAhmsKa3JQ9DaDUbmX-1920-80.jpg
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:43:54Z'
categories:
- Technology & Software
people:
- Jason Donenfeld
locations:
- WireGuard
organisations:
- ExpressVPN
- IPVanish
- ML-DSA
- NIST
- NSA
- NSS
- National Institute of Standards and Technology
- National Security Agency
- National Security Systems
- No Trace
- NordVPN
- PQC
- Surfshark
- VPN
- VPNCompare
- WireGuard
---

![Photo illustration of the WireGuard logo displayed on a smartphone screen.](https://cdn.mos.cms.futurecdn.net/FmBcHAhmsKa3JQ9DaDUbmX-1920-80.jpg)

* **WireGuard developer begins work on post-quantum cryptography for v2**
* **NSA tells cybersecurity community to "accelerate" PQC rollout**
* **Hybrid PQC is already available on the networks of several top VPNs**

WireGuard is working to upgrade the popular VPN protocol with post-quantum cryptography (PQC).

In a message shared with its mailing list on Wednesday (December 2), as reported by VPNCompare, WireGuard's creator, Jason Donenfeld, claims he has already begun "charting a path forward" for a quantum-hardened WireGuard v2.

The announcement came after the National Security Agency penned a press release in which the agency advised owners, operators, and vendors of National Security Systems (NSS) to "immediately accelerate the transition to post-quantum cryptography." And the VPN industry is also responding in kind.

Because the current version of WireGuard uses Curve25519 for its initial key exchange, the protocol is vulnerable to future attacks from quantum computers known as "harvest now, decrypt later". Though the technology to crack Curve25519 doesn’t exist today, the concern is that encrypted data can still be collected and stored now, and a quantum computer will break it at some point in the future.

## What we know about WireGuard v2

![Quantum computing concept. Digital communication network. Technological abstract.](https://cdn.mos.cms.futurecdn.net/UVm4pWzxzFfM3waNQDdPrD-1200-80.jpg)

Though Donenfeld is just getting started on his native implementation of PQC for what he's inventively calling "WireGuard v2", the original WireGuard protocol has become a preferred choice for some of the best VPNs today, including NordVPN, ExpressVPN, Surfshark, and IPVanish.

Each of these providers (plus around five more) has already implemented their own versions of post-quantum cryptography on top of their WireGuard deployments since WireGuard is an open-source software project.

Almost every implementation is unique depending on the VPN provider, but they mostly use a key exchange method known as Module-Lattice-Based Key-Encapsulation Mechanism, or ML-KEM, to protect your connection from quantum attacks.

Submitted under the name Kyber, it was the first protocol to be certified by the National Institute of Standards and Technology (NIST) as quantum-safe back in August 2024.

By utilizing what’s known as "lattice-based" mathematics, Kyber creates problems that are exceptionally difficult for quantum computers to solve due to the noise in the equation itself. It introduces small variations which, if calculated incorrectly by even a small amount, cause the end result to appear as a string of garbled numbers. Without a private key to sort through the static, attempts to solve the equation will always come out wrong.

Rather than each virtual private network (VPN) service injecting its own post-quantum protections into the handshake process on a piecemeal basis, WireGuard v2 could make Kyber-based post-quantum encryption possible for many VPN providers to implement all at once.

Donenfeld tempered expectations, however, stating that WireGuard v2 was still in the early, "exploratory" stages.

WireGuard was built from the beginning to support what Donenfeld calls "versioned crypto", giving the protocol a clean upgrade path without needing to build an entirely new architecture from scratch. That said, Donenfeld noted that integrating PQC without sacrificing WireGuard's speed and simplicity remains a significant engineering challenge.

![Leave No Trace logo](https://cdn.mos.cms.futurecdn.net/Z7QHFc4GHoMhdps5XmntoC-1200-80.png)

**NEW**:** Leave No Trace** — A weekly newsletter on digital privacy and online surveillance.

Leave No Trace investigates the companies and governments putting our digital freedom at risk — and the people fighting back.

📩 Subscribe now to get every edition delivered to your inbox every Friday.

## Which VPNs already support PQC?

Until WireGuard v2 makes its way to the masses, though, VPN users can start encrypting their communications for a post-quantum future by using any of the services listed below:

* Mullvad
* NordVPN
* ExpressVPN
* Surfshark
* IPVanish
* Windscribe
* IVPN
* Le VPN

However, it should be noted that for the time being, all of these providers except Surfshark offer quantum protection for just the initial key exchange.

Surfshark also protects the authentication exchange, but only on iOS or macOS devices, using a protocol known as ML-DSA to prevent active quantum man-in-the-middle spoofing attacks.

Sign up for breaking news, reviews, opinion, top tech deals, and more.
