---
title: DreamHost VPS hosting review
source_url: https://www.techradar.com/pro/website-building/dreamhost-vps-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: Excellent WordPress performance, thoughtful monitoring and managed maintenance
image: https://cdn.mos.cms.futurecdn.net/ovdkRs6DrCyZXXyGwVTxkf-1920-80.png
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-04T09:39:02Z'
categories:
- Technology & Software
people: []
locations:
- Amsterdam
- Ashburn
- Hillsboro
- Singapore
- US
organisations:
- Apache
- Auto-Boost
- Bunny CDN
- DNS
- Desktop
- DreamHost Managed VPS
- DreamHost Panel Login
- DreamHost VPS
- FCP
- Google PageSpeed Insights
- Hostinger
- IONOS
- IP
- LCP
- Managed VPS
- MySQL VPS
- NGINX
- OpenSSL
- SFTP
- SSH
- ScalaHosting
- Seattle GTmetrix
- TechRadar Pro
- TechRadar Verdict DreamHost
- Ubuntu
- WAF
- WP Super Cache
- WordPress
---

### TechRadar Verdict

DreamHost's Managed VPS Business plan combines protected resources with WordPress tools, backups, analytics and server maintenance. Our Amsterdam instance took about 15 minutes to provision and achieved perfect performance scores in DreamHost's scanner and Google PageSpeed Insights. It targets websites rather than unrestricted server administration, and its regular price is much higher than the introductory offer.

#### Reasons to buy

* +

  Excellent clean WordPress performance
* +

  Fast provisioning and straightforward WordPress setup
* +

  Friendly control panel with strong monitoring and logs
* +

  Daily backups, free SSL, WAF and unmetered bandwidth
* +

  Managed updates and Auto-Boost RAM Protection
* +

  Multiple data-center regions, unlimited websites and email

#### Reasons to avoid

* -

  No root or sudo access on Managed VPS
* -

  Large increase after the introductory month
* -

  SSH activation and live chat caused trouble in our test
* -

  Backup retention is short and long-term backups are not included
* -

  Databases use a separate shared MySQL server by default
* -

  Managed VPS and self-managed VPS naming is confusing

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

Founded in 1997, DreamHost is an independently owned US provider offering hosting, managed and self-managed VPS products, dedicated servers, domains, email and cloud services.

Data centers are in Ashburn, Hillsboro, Amsterdam and Singapore. We chose Amsterdam. Bunny CDN was unavailable on our temporary domain, so CDN performance was not part of the test.

DreamHost now sells two different VPS products. Its self-managed range provides root access and selectable Linux images, while Managed VPS trades that freedom for maintenance, backups, website tools and an approachable control panel. It is an upgrade for growing websites, not a blank virtual machine for Docker or OS-level administration.

Managed VPS provides shell access without root privileges; the separate product called VPS is an unmanaged virtual machine with full root access and selectable Linux images. Buyers needing Docker, custom kernel-level tools or complete server control should choose the latter.

Our Amsterdam-based Business plan included two CPU cores, 2GB of RAM, 60GB of NVMe storage, unmetered bandwidth, an included server IP address, unlimited websites and email, and Auto-Boost RAM Protection. It cost €15 for the first month, then €37.99 monthly.

Provisioning took about 15 minutes, the custom panel organized websites, logs, backups, security and resource graphs effectively, and clean WordPress performance was excellent. Three GTmetrix runs produced 99% performance and LCP results between 820ms and 850ms, while Google PageSpeed Insights awarded 100 for performance on mobile and desktop.

There are meaningful limitations. Managed VPS has no root or sudo access, and the steep renewal rate makes lower-cost self-managed services more attractive if you can maintain a server yourself. SSH setup was also rough: initial connections closed, live chat failed to load, and support confirmed that the server and panel ED25519 keys were out of sync. After escalation, administrators regenerated the keys and a password reset restored access, but resolution took several days and multiple contacts.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## DreamHost VPS: Pricing & plans

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/xRpF8an6XXoT5aymYnsjKB-1200-80.png)

The Managed VPS range has four tiers. Business supplies two CPU cores, 2GB of RAM and 60GB of NVMe storage; Professional doubles RAM and storage to 4GB and 120GB while retaining two cores; Enterprise moves to four cores, 8GB and 240GB; and Premier has six cores, 12GB and 360GB.

All plans include unlimited websites and email, unmetered bandwidth subject to fair use, daily backups, SSL, performance scans and Auto-Boost RAM Protection. Auto-Boost temporarily adds memory during traffic spikes without overage charges, subject to available capacity.

Prices vary by region and commitment. Our European checkout charged €15 for the first month and scheduled renewal at €37.99. The cart and two emails disclosed the increase clearly, but it remains substantial. Multi-year promotions reduce the introductory rate at the cost of a longer commitment.

DreamHost's Managed VPS offer and support promised a full refund when the plan is canceled within 30 days, with eligible refunds normally returned within about two business days.

## DreamHost VPS: Features & configuration

Apache was selected by default, with NGINX offered as an alternative. Users can enable SFTP and SSH separately, choose among four shells and manage multiple website users. Root and sudo are unavailable, although permitted software can be installed in a user's home directory.

Managed VPS hosts the website files, but MySQL databases run on a separate shared MySQL server by default. Customers who want dedicated database resources must purchase a separate MySQL VPS. This division is easy to miss and matters when comparing the plan with conventional all-in-one virtual servers.

Setup supported existing, subdomain and temporary addresses, followed by manual, migration or WordPress paths. WordPress offered WP Super Cache and DreamHost Panel Login, and defaulted to PHP 8.3. The temporary dreamhosters.com address was useful for testing before connecting a permanent domain.

## DreamHost VPS: Interface & ease of use

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/TPwdoMFms5s6QFp5H4QmTB-970-80.png)

The VPS became available in about 15 minutes. WordPress reported completion after six more minutes, but DNS propagation delayed the public site until roughly 22 minutes after installation began. HTTPS activated automatically.

The custom panel is a major strength. It combines CPU, RAM and storage graphs with separate website tabs for content, performance, traffic, logs, WordPress, security and settings. One-click WordPress login worked, and files, databases, restore points and migration tools were easy to find.

Traffic analytics distinguish visitors from bots, while access and error logs support useful filters. Our new site recorded no application errors during testing. The panel also exposed SFTP and SSH credentials, shell selection, PHP version, web-server choice and per-site settings without requiring command-line administration.

## DreamHost VPS: Performance

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/EARxwkXo9nbjhFGaxPksUB-1152-80.png)

We tested clean WordPress 7.1.4 with PHP 8.3, Twenty Twenty-Five and the default WP Super Cache plugin. These are lab results for a lightly loaded starter site, not a busy store or uncached application.

DreamHost's Singapore-based scanner scored mobile performance at 100 and passed Core Web Vitals. FCP and LCP were 1.2 seconds, Speed Index 2.3 seconds, blocking time 7ms and CLS zero. Desktop also scored 100, with 0.5-second FCP and LCP, 1.0-second Speed Index, zero blocking time and 0.007 CLS.

Google PageSpeed Insights also scored mobile and desktop performance at 100. Mobile FCP was 0.8 seconds and LCP 1.5 seconds; desktop produced 0.2-second FCP and 0.4-second LCP. Both recorded zero blocking time, with CLS of zero and 0.006 respectively.

Three Seattle GTmetrix runs produced 99% performance, structure scores of 98% to 99%, LCP between 820ms and 850ms, zero blocking time and no layout shift. The consistency across repeated runs was as encouraging as the headline scores.

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/aKbWpPhAH2okpanKXDt9bB-968-80.png)

After support corrected the SSH key mismatch, the shell reported Ubuntu 26.04.1 LTS, two cores, 2GB of RAM and no swap. OpenSSL's SHA-256 test reached 1.37GB/s with 16KB blocks. Three synchronized 1GiB dd writes returned 787, 787 and 919MB/s, averaging 831MB/s.

The overlay and shared-mount layout appeared consistent with DreamHost's managed architecture rather than a conventional single 60GB block device. Two public network-test endpoints returned invalid data, so we excluded those attempts instead of reporting misleading bandwidth figures.

## DreamHost VPS: Security & backups

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/EDDVQcSPzVCvq2sTkBd4NB-970-80.png)

HTTPS was automatic and the Web Application Firewall was enabled by default. DreamHost also advertises DDoS protection and managed server security. DreamShield malware monitoring was unavailable on our temporary domain and is separate from the included WAF.

DreamHost-installed WordPress sites receive automatic core and eligible plugin updates. Managed major upgrades can be rolled back on error; themes and premium plugins remain the customer's responsibility.

The panel offered file restore points ranging from one hour to more than two weeks. Database restoration is separate. DreamHost averages two weeks of website backups and five days for databases, does not guarantee them and recommends an off-site copy.

![Testing out DreamHost VPS during our review](https://cdn.mos.cms.futurecdn.net/mQM3vFXF7GjrfLTSNkdHWB-970-80.png)

The 100% uptime guarantee offers one day of credit per hour of qualifying downtime, capped at 10% of the next prepaid renewal. Measurement begins when a ticket is opened, so customers must report an outage rather than assume that credits are automatic.

## DreamHost VPS: Support

DreamHost advertises 24/7 in-house chat and email support, and the panel also offered callbacks. Its knowledge base is extensive and usually clear, particularly on the distinction between managed and self-managed products.

Technical support was less smooth in practice. Initial live chat failed to load. Email support confirmed that our IP was not blocked, then asked us to refresh the stored host key. That exposed a mismatch between the ED25519 fingerprint shown in the panel and the key presented by the server. A later live chat agent reproduced the problem and escalated ticket 16161888 to administrators.

Administrators regenerated the host keys, after which the panel and server fingerprints matched. A final email also identified password-authentication failures in the logs. Resetting the SFTP/SSH user's password and waiting for reprovisioning finally restored access. The agents were polite and kept investigating, but resolution required several contacts over four days for an issue that should not have appeared on a new account.

## DreamHost VPS: Alternatives

DreamHost's self-managed VPS provides root, selectable Linux images and more control for less money, but leaves maintenance and backups to the customer. Developers should prefer it; website owners may value the managed product's unified panel.

Hostinger and IONOS offer cheaper self-managed plans with root access and higher headline allocations but require more administration. ScalaHosting is a closer managed rival, combining maintenance and its SPanel interface with root access on request, generally at a higher price.

DreamHost Managed VPS suits WordPress sites and small businesses that have outgrown shared hosting but do not want to administer Linux. Its performance, monitoring and approachable panel are persuasive. Developers needing root, custom system packages or the lowest price should choose DreamHost's separate VPS range or a self-managed competitor.
