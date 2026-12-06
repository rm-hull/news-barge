---
title: Home tinkerer builds a data center in his coffee table made up of a Ryzen 9
  5900 desktop, HP Envy laptop, and Google Pixel smartphone
source_url: https://www.techradar.com/pro/home-tinkerer-builds-a-data-center-in-his-coffee-table-made-up-of-a-ryzen-9-5900-desktop-hp-envy-laptop-and-google-pixel-smartphone
source_site: TechRadar UK
source_slug: techradar-uk
description: The smartest part of the build is how little of it stays switched on
  at a time
image: https://cdn.mos.cms.futurecdn.net/VLq3bGJRUjVYwefQW3JW3o-2560-80.jpg
published: '2026-12-06T00:00:00Z'
scraped_at: '2026-12-06T02:18:35Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Nelson Duann
- Rory Mir
locations: []
organisations:
- AI
- AMD
- EFF
- Google Drive
- Google One
- Google Photos
- HP Envy
- IKEA
- Nextcloud
- Ollama
- Samba
- Silicon Motion
- TechRadar Pro
- Tom's
---

![A picture of the &quot;coffee table data center&quot;](https://cdn.mos.cms.futurecdn.net/VLq3bGJRUjVYwefQW3JW3o-1920-80.jpg)

* **A homelabber built a three-machine, 9TB personal cloud into a Mondrian-painted coffee table to replace four Google Drives and iCloud**
* **A Pixel 8 stays on around the clock and uses Wake-on-LAN to wake a Ryzen 9 5900 desktop only when it's needed**
* **The main desktop runs Nextcloud and Immich, while a repurposed HP Envy laptop board handles file sharing, ad blocking, and a local Qwen model**

Hobbyists have been hiding servers in furniture ever since someone noticed that the legs of IKEA's LACK side table sit exactly 19 inches apart, the width of a standard rack slot, a hack that has long been part of home data center lore.

The newest entry in the genre is a coffee table with a molded transparent top, Mondrian-style blocks of color on its sides, and three computers tucked inside.

Its builder, who posts on r/homelab as Anti-Hero25, shared the design in a thread titled "My Coffee Table Data Center Update", and Tom's Hardware picked it up soon after; The trigger was sprawl: four Google Drive accounts plus an iCloud subscription, most of which the "coffee table data center," or CTDC, is now meant to absorb and replace.

## Three machines, one tabletop and plenty of cloud service savings

The heavy lifting happens on a desktop built around AMD's Ryzen 9 5900, a 12-core, 24-thread Zen 3 chip, paired with 64GB of RAM and a mammoth 7TB of storage. It runs Nextcloud for file sync, which TechRadar's review recommended for anyone who has outgrown Google Drive, alongside Immich, an open-source Google Photos alternative that reached its first stable release in October 2025.

The processor is an interesting but understandable pick: The non-X 5900 was an OEM-only, 65W part announced at CES 2021 as a lower-power sibling of the Ryzen 9 5900X. In the comments under the *Tom's Hardware* story, a user who says they built the table explained that they chose the lower-power chip to keep temperatures in check, because airflow through the table's enclosed channel was never going to be its strong suit.

The secondary server is a repurposed HP Envy laptop motherboard with an unspecified Ryzen 5, 32GB of RAM, and 2TB of storage. It handles a Samba file share, AdGuard (which typically filters ads and trackers at the DNS level), and Ollama running a Qwen language model.

The model size hasn't been shared, but for context, TechRadar's testing of a 16GB mini PC found a 7B model at 4-bit quantization perfectly usable through Ollama, so 32GB leaves headroom for small and midsize models, though performance expectations for a laptop board should stay modest.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The third node is the clever one. A Google Pixel 8 is the only component that stays on around the clock. It hosts a control web page and a handful of scripts, and when a service is needed, it sends a Wake-on-LAN packet to rouse the Ryzen 9 machine, which otherwise sleeps or shuts down after inactivity.

The Pixel 8 is a feasible choice for an always-on box; Google has committed to seven years of updates for the Pixel 8 and later models, which should keep security patches flowing into 2030 for a device that sits permanently on the home network.

Building local storage from new parts costs far more than it did a year ago: TechRadar reported in June 2026 that hard drives were 58% pricier year over year, citing 3DCenter data, while Silicon Motion VP Nelson Duann warned that "The retail SSD market has almost disappeared."

This build mostly sidesteps that by recycling hardware already on hand, which is its more repeatable lesson. Cloud pricing isn't standing still either, with Google raising Google One prices in select countries from July 2026.

Backups remain the open question. Tom's said it hoped the builder had kept at least one cloud provider or an external drive for backups, and the self-described builder didn't describe a backup plan in the comments.

The EFF's Rory Mir, speaking to TechRadar for its feature on why home servers are trending, warned against treating a home server as the only copy of your files, even while praising the freedom of "not being beholden to a huge company."

The standard answer is the 3-2-1 rule: three copies of your data, on two kinds of media, with one kept off-site. The cloud is no perfect safety net either, as Google showed when it confirmed a Drive issue that may have lost user files in 2023. A coffee table can replace a subscription, but it can't replace an off-site copy. With the builder joking in forum comments that an AI armoire could be next, the furniture budget might be better spent on one.
