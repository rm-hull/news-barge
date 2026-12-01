---
title: Ambitious homelabber builds 9TB data center inside coffee table, ditching cloud
  five subscriptions for local storage — Ryzen 9 5900 desktop, HP Envy laptop, and
  Google Pixel smartphone rig replace four GDrives and iCloud
source_url: https://www.tomshardware.com/uk/desktops/servers/ambitious-homelabber-dumps-five-online-storage-services-for-coffee-table-data-center-with-9tb-of-local-storage-ryzen-9-5900-desktop-hp-envy-laptop-and-google-pixel-smartphone-rig-replace-four-gdrives-and-icloud
source_site: Tom's Hardware
source_slug: toms-hardware
description: A crafty homelabber has shared some images and details of their new coffee
  table data center (CTDC) design.
image: https://cdn.mos.cms.futurecdn.net/sUogpZSpEagKeeLnVKTfsg-1920-80.jpg
published: '2026-12-01T00:00:00Z'
scraped_at: '2026-12-01T16:04:23Z'
categories:
- Technology & Software
- Hardware
- Business & Entrepreneurship
people:
- Anti-Hero25
- Mark Tyson
- Mondrian
- Tom
locations: []
organisations:
- AdGuard
- Anti-Hero25
- CTDC
- Google Drive
- Google News
- HP Envy
- NAS
- Ollama/Qwen LLM
- Reddit
- Samba Share
- Tom's Hardware
---

![The coffee table data center (CTDC)](https://cdn.mos.cms.futurecdn.net/sUogpZSpEagKeeLnVKTfsg-1920-80.jpg)

A crafty homelabber has shared some images and the design details of their new coffee table data center (CTDC). Anti-Hero25's project shows some design flair by using a coffee table with a molded transparent top, displaying some choice server hardware beneath, and a Mondrian paint job on the sides. Powering the 'data center' is a trio of servers, plus 9TB+ of local storage.

Anti-Hero25 had a problem with cloud storage account proliferation – and likely the spiraling subscription costs and management associated with them. The above Reddit post notes that they had accrued four Google Drive accounts and an iCloud. They thus decided to make a CTDC to replace the bulk of these cloud subscriptions.

Within the embedded Reddit post, you can see Anti-Hero25's homelab architecture diagram. This breaks down the functions of each of the three servers that constitute the CTDC. The Google Pixel 8 smartphone is the always-on compute component, and hosts a web page for CTDC control, hosts a few scripts, and can wake up the other servers as and when required.

The secondary server was made from a repurposed HP Envy laptop motherboard. Anti-Hero25 says that it is powered by a Ryzen 5 chip, has 32GB of RAM, and has 2TB of storage. The main duties of this server are to host Samba Share, AdGuard, and Ollama/Qwen LLM. With 2TB of storage, that leaves quite a lot spare for Anti-Hero25's ex-cloud files.

The primary server is powered by a 12-core, 24-thread Zen 3 architecture Ryzen 9 5900 desktop PC. This has 64GB of RAM and 7TB of storage. In the CTDC diagram, you can see that this hosts numerous services like Nextcloud, Immich, and i-Storage, and is where the bulk of the self-hosted online storage is located. Remember this powerful server will sleep or shut down to save energy after a certain idle time, with the Pixel poking it into action via Wake-on-LAN when it is needed.

Overall, many a tech enthusiast would probably be happy to replace their boring wooden coffee table with the CTDC or something similar. Anti-Hero25 admits that the design "feels a bit slap dash but works great." Hopefully they've kept at least one cloud storage provider for remote backup of important data, and/or have some more storage (like an external drive) for backup purposes.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also follow* * Tom's Hardware on Google News**, or* * add us as a preferred source**, to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.

* This is just a local NAS, not quite a "data center". Now if they had actually built local infrastructure, which is possibly nowadays with older COTS PC components, then it would be a mini-datacenter.Reply
