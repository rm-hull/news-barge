---
title: UpCloud VPS hosting review
source_url: https://www.techradar.com/pro/upcloud-vps-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: Fast deployment, a polished control panel and strong performance make
  UpCloud an attractive European cloud, but backups cost extra
image: https://cdn.mos.cms.futurecdn.net/6dszXeewAngkYjxYKovhXV-1920-80.png
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-08T04:18:40Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- Amsterdam
- Asia
- Australia
- Europe
- Frankfurt
- Helsinki
- London
- Lyon
- Madrid
- North America
- UK-LON1
- Warsaw
organisations:
- AMD
- AWS
- Azure
- CentOS Stream
- Cloud Native
- DigitalOcean
- Google Cloud
- Hetzner
- RAM
- Rocky Linux
- SSH
- TechRadar Pro
- Trustpilot
- Ubuntu
- UpCloud Hub
- Utility Network
- VPS
- Vultr
---

### TechRadar Verdict

UpCloud sits between low-cost VPS specialists and sprawling hyperscale clouds. It is more polished and feature-rich than many budget hosts, but remains easier to understand than AWS, Azure or Google Cloud. Its 15 data centers, strong European presence, hourly billing and wider range of managed services make it suitable for developers and smaller businesses that expect to grow beyond a single virtual machine.

#### Reasons to buy

* +

  Fast deployment and an excellent control panel
* +

  Stable CPU and solid storage performance
* +

  Public IPv4 and IPv6 included
* +

  Free firewall and SDN private networking
* +

  15 global data centers
* +

  24/7 support through live chat and email

#### Reasons to avoid

* -

  Backups cost extra
* -

  Starter uses older AMD hardware and standard SSD storage
* -

  Storage encryption is not enabled automatically
* -

  SSH-key-only deployment may challenge beginners
* -

  Cloud servers are unmanaged
* -

  Trial promotion and applied credit did not match

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

UpCloud is a Finnish cloud provider founded in 2011. Its infrastructure spans 15 data centers across Europe, North America, Asia and Australia, with ten European locations including London, Amsterdam, Frankfurt, Madrid, Warsaw and two sites in Helsinki.

Beyond virtual machines, UpCloud offers block, object and file storage, managed databases, Kubernetes, load balancers, private networking, GPU servers and private cloud infrastructure. It also supports API access and infrastructure-as-code deployments.

Our trial account required payment-card verification. It received €10 of prepaid credit valid for seven days and imposed a ceiling of two CPU cores, 4GB of RAM and one active server. UpCloud's public promotion advertised a much larger credit allowance, so the offer applied after registration was less generous than the landing page suggested. Keeping resources after the trial required a minimum €10 prepayment.

## UpCloud VPS hosting: Plans & pricing

UpCloud divides its general-purpose cloud servers into Starter, Premium and Cloud Native ranges. Starter plans begin at €3 per month for one core, 1GB of RAM and 10GB of storage. They use standard SSD storage, previous-generation AMD processors and a published 99.99% SLA. A public IPv4 address is included, and outbound transfer is covered by UpCloud's Fair Transfer Policy rather than a fixed monthly quota.

Our Starter configuration provided two cores, 4GB of RAM, 30GB of storage and a nominal 500Mbps network connection for €12 per month, or approximately €0.018 per hour. Starter servers are billed by the hour, with monthly charges capped at 672 hours, or 28 days.

Premium plans add newer AMD hardware, MaxIOPS storage, 1Gbps networking and a 99.999% SLA. Cloud Native plans separate compute and storage, allowing Standard, MaxIOPS or Archive volumes to be combined with more flexible CPU and memory allocations.

## UpCloud VPS hosting: Features & configuration

The deployment page gathers data-center location, server plan, operating-system image, storage, networking, login method, initialization script and server name in one workflow. A live summary shows projected hourly and monthly costs.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

![UpCloud VPS during our tests](https://cdn.mos.cms.futurecdn.net/qg8i7nVuc3W9rQ7XY45KAm-624-80.png)

Available Linux images include Ubuntu, Debian, AlmaLinux, Rocky Linux, Fedora and CentOS Stream, alongside Windows options and custom images. We selected Ubuntu Server 24.04 LTS in UK-LON1, which UpCloud labels as running on 100% renewable energy.

An SSH public key was required before the Ubuntu server could be deployed. That is a sensible security default, although it adds an extra step for first-time VPS users. The instance received public IPv4 and IPv6 addresses as well as access to UpCloud's private Utility Network. SSH worked immediately after the new host fingerprint was accepted.

## UpCloud VPS hosting: Interface & ease of use

UpCloud Hub is one of the provider's strongest features. Its sidebar separates servers, storage, networks, databases, load balancers, Kubernetes, developer tools, users and billing. The server page keeps power controls, console access, resizing, backups, firewall rules and recent activity in one place.

Provisioning was fast. The server was deployed and running in roughly 20 seconds. The event log clearly showed deployment, startup and running states, while deletion returned the dashboard to an unambiguous empty state.

![UpCloud VPS during our tests](https://cdn.mos.cms.futurecdn.net/CjpdRo2pvDdXQPSWbk3RBm-624-80.png)

## UpCloud VPS hosting: Performance

Ubuntu identified the host CPU as an AMD EPYC 7542 under KVM virtualization. The system exposed two virtual cores, 3.8GiB of usable memory and a 30GB root filesystem.

Two Sysbench CPU runs with two threads returned 1,256.87 and 1,255.06 events per second. Both completed in approximately ten seconds with average latency of 1.59ms and a 95th-percentile latency of 1.61ms. The difference between the two scores was below 0.2%, indicating consistent short-burst performance during the test period.

Three direct 1GiB sequential write passes reached 421MB/s, 415MB/s and 414MB/s, averaging about 417MB/s. A separate 30-second mixed random I/O test with 4KiB blocks produced 7,443.84 reads and 4,962.53 writes per second, or just over 12,400 combined IOPS. Read throughput was 29.08MiB/s, write throughput was 19.38MiB/s, and 95th-percentile latency was 0.22ms.

Our Speedtest run reached 579.39Mbps download and 327.59Mbps upload with 16.1ms latency to a server in Lyon. This is strong connectivity for a €12 instance and slightly exceeds the plan's advertised 500Mbps network allocation on the download side.

![UpCloud VPS during our tests](https://cdn.mos.cms.futurecdn.net/JXfXDG4T5HqAisGHBEstFm-624-80.png)

## UpCloud VPS hosting: Security & backups

The Public Firewall was enabled and used a sensible default posture: drop incoming traffic and accept outgoing traffic, with explicit inbound rules controlling allowed services. Rules are evaluated from top to bottom on a first-match basis. UpCloud also provides a stateful SDN firewall for private networks, and both firewall services are free.

![UpCloud VPS during our tests](https://cdn.mos.cms.futurecdn.net/4fiJuDppNmynczz742GhCm-624-80.png)

Account security includes TOTP-based two-factor authentication, access-control tags, user management and API tokens. Block-storage encryption uses AES-256 with UpCloud-managed keys and is available without an additional fee, but it must be chosen when the volume is created. Existing unencrypted storage cannot simply be switched in place.

Backups are straightforward but chargeable. For our €12 server, the Day plan cost €1.20 per month and retained one daily backup for 24 hours. The Week plan cost €2.40 and kept seven daily copies, the Month plan cost €4.80 and combined seven daily with four weekly backups, while the Year plan cost €7.20 and added monthly retention. Flexible backups started at €0.056 per GB per month per copy, while an on-demand backup of our 30GB disk was quoted at €1.68 per month.

![UpCloud VPS during our tests](https://cdn.mos.cms.futurecdn.net/vVbL7PKwXaNmJAFpvmFCEm-624-80.png)

## UpCloud VPS hosting: Support

UpCloud provides 24/7/365 customer support through live chat and email. The Hub links directly to relevant documentation.

The important distinction is that standard cloud servers remain unmanaged. UpCloud maintains the physical infrastructure, networking, hypervisor and cloud platform, while customers maintain the operating system and applications. Public feedback is divided: UpCloud promotes very short response times, while Trustpilot also contains complaints about account verification and support in more complicated cases.

## UpCloud VPS hosting: The competition

Hetzner remains the stronger choice when raw European price-to-resource value comes first. Its comparable servers are substantially cheaper, but UpCloud offers more cloud locations, included IPv4 on Starter, a broader managed-service portfolio and clearer round-the-clock support.

DigitalOcean provides a larger developer community, extensive tutorials and a mature Marketplace. UpCloud counters with Finnish ownership, a strong European footprint and a responsive Hub. Vultr offers more locations and specialized compute categories, while UpCloud presents a more focused platform with integrated private networking and three storage tiers.

UpCloud is best suited to developers, small businesses and technically independent teams that want a polished European cloud without hyperscaler complexity. Starter should suit smaller websites, development environments, VPNs and self-hosted services. Premium and Cloud Native provide stronger hardware, MaxIOPS storage and availability guarantees for more demanding production workloads.

*For more like this, we've tested the*
*best VPS hosting*
*and the*
*best web hosting platforms*
*.*
