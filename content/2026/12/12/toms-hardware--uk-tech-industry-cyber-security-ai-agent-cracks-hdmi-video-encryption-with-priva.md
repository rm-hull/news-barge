---
title: AI agent cracks HDMI video encryption with private keys pulled from monitor
  firmwares, intercepts and records 4K Netflix video — keys decrypt HDCP 2.x protected
  HDMI video; revoking them could cut off owners of up to 303 models
source_url: https://www.tomshardware.com/uk/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models
source_site: Tom's Hardware
source_slug: toms-hardware
description: Xusheng Li broke HDCP 2.x copy protection with 12 private keys left in
  public firmware for 303 monitors, including Samsung and LG.
image: https://cdn.mos.cms.futurecdn.net/zaere5swET9V7ULpttPGr6-1920-80.jpg
published: '2026-12-12T00:00:00Z'
scraped_at: '2026-12-12T14:43:37Z'
categories:
- Technology & Software
- Hardware
- Film & TV
people:
- Matthew Green
- Shane Downing
- Tom
- Xusheng Li
locations:
- Chrome
- Safari
organisations:
- AMD
- Asus
- Binary Ninja
- ChatGPT
- DCP
- DRM
- Get Tom's Hardware
- Google News
- HDCP
- Intel
- LC128
- LG
- Netflix
- Pixio
- Samsung
- Shane Downing
- Tom’s Hardware
- Vector 35
---

![Samsung ViewFinity S6 monitor at an angle on its stand, against a dark background.](https://cdn.mos.cms.futurecdn.net/zaere5swET9V7ULpttPGr6-1920-80.jpg)

HDCP 2.x, the copy protection on HDMI links, has been cracked with private keys extracted from Samsung, LG, and Asus monitor firmware, as detailed in a post by Xusheng Li on the Binary Ninja blog. The researcher’s AI agent went through 814 different firmware images for 303 different monitor models, discovering 12 private keys that, with the assistance of a development board programmed to pass itself off as a monitor, allow decryption of protected video. Li reported the leak to monitor makers and DCP, the group that licenses HDCP, but revocation could cut legitimate users off from protected playback.

HDCP is digital rights management (DRM) used on HDMI as a layer between a playback device — a PC, console, or streaming box — and the screen. The video signal traveling over the cable is scrambled so that it cannot be recorded. Before sending the signal, the device checks that the screen is licensed, presented as a certificate or form of ID signed by DCP. It proves it’s genuine by using secret code in the form of a private key. If that key is extracted, a device built to use it can pass the check, the first step to unscrambling the video, but a licensed maker that leaks keys faces a potential $1 million in damages.

Li, of Vector 35, the company that produces the Binary Ninja reverse-engineering platform, didn’t set out to break HDCP. His initial foray with ChatGPT was intended to see if monitors report what’s on screen the same way smart TVs do, which has led to multiple privacy uproars recently. It did not find that capability and, instead, stumbled upon the first key, which led to the discovery of the shared issue.

The list of exposed monitors includes many from the most popular brands; please see the table below. The relatively wide breadth may be because manufacturers reuse the same HDCP receiver chip, scaler — the chip in a monitor that accepts the incoming signal and drives the panel — or third-party component, which has a key already provisioned in its code. But a key in a monitor’s firmware doesn’t prove the monitor actually uses it, so Li recorded the handshake between a MacBook and three monitors to verify.

|  |  |
| --- | --- |
| Monitor models with a leaked HDCP key in firmware |  |
| Brand | Models |
| Samsung | 71 |
| LG | 68 |
| Asus | 27 |
| Gigabyte/Aorus | 18 |
| KTC | 15 |
| HP | 13 |
| I-O Data | 13 |
| MSI | 11 |
| 23 other brands | 67 |
| Total | 303 |

As it turned out, both the Pixio PX278 Wave and the Samsung U32J590 presented certificates matching exposed keys, so those keys are actually in use in monitors on sale. Pixio’s security team has already confirmed its monitor uses the exposed key and is working on a fix. It has meanwhile pulled its firmware downloads.

![Diagram of a MacBook connected to a monitor through an HDMI breakout board, with three pins wired to a Saleae logic analyzer.](https://cdn.mos.cms.futurecdn.net/v3VvY6ixtYHJ58LEyGRPMh-1200-80.jpg)

One monitor with the key exposed in firmware, the LG 27GR83Q-B, actually presented a different certificate during the handshake process. It instead uses a different key, stored somewhere else, although the key in firmware still works as expected to decrypt video. Getting to the real key is more difficult, and Li is saving the full explanation for Part 2 of his post.

Not that the process in Part 1 is simple. Getting the keys alone is only half the battle, and HDCP 2.x mixes in a second secret, LC128, a 16-byte number every HDCP 2.x device shares. Li had to get this from a used OnePlus 7 Pro phone, which can send video to displays, with some help from his agent. Using a known bug, the agent rooted the phone in about 5.5 hours.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Then, he played a game of match, guessing the LC128 one byte at a time through brute force, with the phone’s secure software confirming each guess. This takes up to 256 tries for each of 16 bytes. While that method works, Li later discovered LC128 in 627 different monitor firmware files, anyway.

![Diagram showing a MacBook Pro sending HDCP-encrypted video over HDMI to a homemade FPGA receiver that uses 12 leaked monitor keys and the shared LC128 constant to decrypt it.](https://cdn.mos.cms.futurecdn.net/FQ4FY557Um5pEZqhqHHDXM-1200-80.png)

Then it was a matter of seeing if he could get spoofed hardware working with HDCP. Li used an AMD/Xilinx ZCU104, a development board built around an FPGA, a programmable chip with software-rewirable circuits, to this end. AMD’s HDCP circuit for the board requires a license that AMD gives only to DCP licensees, but Li, instead, had his agent write HDCP into the chip from scratch, which took more than 24 hours. It was worth the wait: all 12 keys passed the check, and the board decrypted *Sintel*, a free Blender short, played in Chrome. Li says it also captured Netflix in 4K in Safari, but this was omitted “out of an abundance of caution.”

![A frame from the open movie Sintel, captured from an HDMI link and decrypted on an FPGA board, with a Chrome window still visible.](https://cdn.mos.cms.futurecdn.net/ozmUhRYB48wq4wofAyymh6-1200-80.jpg)

HDCP was broken before, in 2010 and 2012. The master key for HDCP 1.x was published in 2010, allowing the generation of keys by anyone. In 2012, cryptographer Matthew Green analyzed design flaws in HDCP 2.1. DCP addressed these in version 2.2. The newest finding has nothing to do with a design flaw but rather reveals that manufacturers left their keys in public files. In this case the exposure is narrower — only 12 keys, which can be blocked. Li did not share the keys, although given the method they are unlikely to stay hidden for long.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Three HDCP breaks compared |  |  |  |  |
| Year | Version | What broke | What it allowed | Response |
| 2010 | HDCP 1.x | Master key published online | Valid keys for any device | Intel confirmed the key was real |
| 2012 | HDCP 2.1 | Protocol flaws analyzed by Matthew Green | Recovering the master secret behind session keys; faking that a display is nearby | DCP revised the spec to HDCP 2.2 |
| 2026 | HDCP 2.x | 12 monitor private keys in public firmware, plus the shared LC128 constant | Posing as a licensed monitor and decrypting its video | No keys revoked; DCP declined to answer Li |

DCP can make a blocklist of receiver IDs — the identity attached to each key — that is checked before origin devices begin sending video. Currently, there are no receiver IDs on DCP’s published HDCP 2.x list. Blocking these 12 would have repercussions as it could cut off legitimate owners of these monitors from legal 4K and other protected playback, and meanwhile older players might be updated more slowly or not at all. Each monitor would need a new secret with no public download. Meanwhile, Li says he has found ways of getting keys that aren’t in firmware, so a stiff reaction may be waging a losing battle.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
