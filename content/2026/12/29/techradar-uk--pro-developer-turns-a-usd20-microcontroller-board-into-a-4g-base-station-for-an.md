---
title: Developer turns a $20 microcontroller board into a 4G base station for an iPhone
  — just don't expect more than dial-up speeds
source_url: https://www.techradar.com/pro/developer-turns-a-usd20-microcontroller-board-into-a-4g-base-station-for-an-iphone-just-dont-expect-more-than-dial-up-speeds
source_site: TechRadar UK
source_slug: techradar-uk
description: ChipCell squeezes an LTE cell onto one ESP32-S31
image: https://cdn.mos.cms.futurecdn.net/r2kpJcUv9hiWSEHTCEBCD9-1920-80.png
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T06:58:50Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- ChipCell
- Hackaday
- NoModem
locations:
- Safari
- Toronto
- US
organisations:
- Bluetooth
- ChipCell
- ESP32-S3
- Espressif
- FCC
- LTE
- NoModem
- Raspberry Pi 5G
- SMS
- Tarlogic
- TechRadar Pro
- Vodafone
---

![A chip shown with a graphic depicting data above it](https://cdn.mos.cms.futurecdn.net/r2kpJcUv9hiWSEHTCEBCD9-1920-80.png)

* **ChipCell turns a single ESP32-S31 microcontroller, found on a roughly $20 board, into an LTE base station for one phone**
* **An iPhone 16 and a vivo S17t both joined the cell in shielded tests and loaded a web page stored on the chip**
* **There is no voice, SMS, or multi-user support, and no independent reproduction has been posted to the repository**

A $20 development board, built around a chip meant for smart speakers and home hubs, has been turned into a working 4G base station, and an iPhone 16 has already used it to load a web page in Safari.

The open source project, called ChipCell, was published by a developer going by whstudio123.

A single ESP32-S31 microcontroller transmits the LTE signal, authenticates the test SIM, and serves the page, with no external software-defined radio or separate core network.

## One chip, one phone, one page — A 4G signal at dial-up speeds

Espressif put the chip into mass production in July for Wi-Fi 6 and Bluetooth, not cellular, and the board was selling for $19.70 in June 2026.

In shielded tests, an iPhone 16 and a vivo S17t both joined the cell on LTE Band 41 and opened a 660-byte page stored on the board. There is no voice, no SMS, and no support for a second phone.

Because the cell serves one subscriber with a fixed layout, most of its waveform is pre-recorded and replayed. The developer also reverse-engineered the chip's transmit bandwidth controls, not unlike how Tarlogic turned up undocumented commands in the older ESP32 in 2025.

One could argue that the "single chip" claim has footnotes despite the achievement: The waveform tables were generated offline, and a blank board must hear an existing LTE signal before it can broadcast.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

ChipCell's own benchmarks put downloads at 56.2 kbps, roughly a 56k modem. In a ten-minute run, 99.3% of requests came back intact.

Those tests ran on the vivo, not the iPhone, a distinction one popular X post missed. The figures are also the developer's own. ChipCell's roadmap lists the next milestone as "a second person reproducing the phone demo from a clean checkout."

In October 2026, Hackaday reported that some ESP32 chips could expose raw radio data, but guessed that processing it on the same chip "might be beyond their capabilities." By December 17, NoModem had an ESP32-S3 acting as an LTE phone. ChipCell followed four days later, in the other direction.

Hobbyists had already used the family to run a small language model and block ads. By contrast, Vodafone's 2023 Raspberry Pi 5G base station needed a dedicated radio board.

## A shielded box for legal reasons

Powering up or resetting the board can start a transmission, and the documentation warns that shielding alone isn't permission to transmit. FCC rules bar operating a radio station without authorization in the US. Hackaday called NoModem impressive "as it is likely to get you in trouble," and the same applies here.

Fake base stations are a real threat, too. SMS blasters lure phones with a bogus 4G signal, and Toronto police tied one operation to 13 million network disruptions. ChipCell isn't that kind of tool, since it handles one phone and needs a test SIM with matching keys.

The developer says more upgrades are due soon, writing: "I'm still pushing the little tiny chip higher in speed and stability."

For now, ChipCell is a proof of concept, not a bargain cell tower. The most useful next step would be for someone else to get the same page to load.
