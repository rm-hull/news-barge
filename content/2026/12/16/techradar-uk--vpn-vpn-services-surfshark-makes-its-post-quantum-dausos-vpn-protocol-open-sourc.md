---
title: Surfshark makes its post-quantum Dausos VPN protocol open source
source_url: https://www.techradar.com/vpn/vpn-services/surfshark-makes-its-post-quantum-dausos-vpn-protocol-open-source
source_site: TechRadar UK
source_slug: techradar-uk
description: Developers can now inspect, modify, and build on Dausos under an Apache
  2.0 license following recent NSA post-quantum warnings.
image: https://cdn.mos.cms.futurecdn.net/gHy6HaNpyYVUoQLtEWFsBT-1344-80.jpg
published: '2026-12-16T00:00:00Z'
scraped_at: '2026-12-16T17:05:43Z'
categories:
- Technology & Software
people:
- Dausos
- Karolis Kaciulis
locations:
- UK
- US
organisations:
- Dausos
- GitHub
- Leading System Engineer
- ML-KEM
- National Security Agency
- PPPoE
- Surfshark
- TUN
- TechRadar
---

![Windows laptop with the Surfshark app running](https://cdn.mos.cms.futurecdn.net/gHy6HaNpyYVUoQLtEWFsBT-1344-80.jpg)

* **Surfshark has open-sourced its post-quantum Dausos VPN protocol on GitHub under the Apache 2.0 license.**
* **The protocol uses private per-user data tunnels along with quantum-resistant key exchange and server authentication.**
* **Dausos still runs only on Surfshark's macOS and Windows apps, leaving iOS, Android, and Linux users waiting.**

Surfshark has published the source code for Dausos, its quantum-resistant VPN protocol, letting anyone read, tweak, and reuse the code on GitHub. Released under the Apache 2.0 license, the move opens Surfshark's flagship protocol to outside security researchers and rival developers.

"Open-sourcing Dausos under the Apache 2.0 license is a major milestone in the industry. It gives the community full access to the code and the freedom to build its own tools using the protocol," said Karolis Kaciulis, Leading System Engineer at Surfshark.

"Building Dausos from the ground up allowed us to take a fresh approach to VPN performance and security and provide a modern solution."

External contributors can now submit code changes and apply to become maintainers alongside Surfshark's engineers. A company steering committee will still set the project's overall direction, though future updates will ship in the open.

The timing is hard to miss. Two weeks ago, the National Security Agency told operators of sensitive US systems to speed up their shift to post-quantum cryptography immediately, putting pressure on the best VPN services to prove their encryption holds up.

## What Dausos does differently

![Surfshark&#039;s Dausos protocol graphic](https://cdn.mos.cms.futurecdn.net/3qRbEmyXmErTKTV8bm3qyW-1040-80.png)

Most VPN protocols squeeze multiple customers through shared server tunnels. Dausos gives each connection its own separate data tunnel and splits control traffic away from actual browsing data.

"While traditional VPNs consolidate all user traffic through a single digital tunnel (TUN network interface), Dausos was the first protocol engineered to give each user their own dedicated, private data tunnel. This allows it to achieve faster speeds than other VPN protocols, while also providing enhanced security and privacy."

"Combining this with multistream technology, we can improve performance even better without sacrificing security," said Kaciulis.

That multistream setup splits traffic across two transport channels, which Surfshark says can prevent a single socket from bottlenecking speeds in certain conditions.

To block future quantum snooping, Dausos pairs a hybrid key exchange (ML-KEM with X25519) with ML-DSA certificates that stop attackers from impersonating VPN servers.

## Does open-sourcing Dausos make your data safer today?

![Quantum computing](https://cdn.mos.cms.futurecdn.net/d4oN2QTeNf8QYJDmjZnAKE-1200-80.jpg)

Open-sourcing the code does not protect data captured before you turned quantum-safe encryption on, or keep traffic safe once it leaves the VPN server for an un-upgraded website.

Public code lets independent researchers look for flaws that even Surfshark's March 2026 Cure53 security audit might have missed. Open-sourcing software does not make it bug-free on its own, though, and Dausos had a rocky start.

When TechRadar tested Dausos back in April, the protocol broke encrypted HTTPS browsing on UK broadband lines running PPPoE until Surfshark rolled out a fix.

Once patched, Dausos ran 5.8% faster on downloads than WireGuard in our test, a decent bump, though well short of Surfshark's "up to 30%" headline claim.

There are big platform gaps, too. Dausos runs on macOS with AEGIS-256X2 and on Windows with AES-256, leaving iOS, Android, and Linux users waiting. Either way, its a positive step for transparency and security for Surfshark's flagship protocol.
