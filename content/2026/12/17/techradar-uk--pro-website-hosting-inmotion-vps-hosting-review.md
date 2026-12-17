---
title: InMotion VPS hosting review
source_url: https://www.techradar.com/pro/website-hosting/inmotion-vps-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: Generous resources, fast US networking and excellent clean WordPress
  results
image: https://cdn.mos.cms.futurecdn.net/tH66gYc9v6JQVn64tsE2sK-1920-80.png
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T12:54:24Z'
categories:
- Technology & Software
people:
- GTmetrix
locations:
- 1Gbps
- Amsterdam
- Germany
- Los Angeles
- North America
- Seattle
- Singapore
- US East
- Western Europe
organisations:
- AMP
- Apache
- Backup Manager
- CPU
- CacheFly
- DigitalOcean
- DreamHost Managed VPS
- Hetzner
- Hostinger
- InMotion Hosting
- OpenSSL
- OpenVZ
- PayPal
- RAM
- SSH
- TechRadar Pro
- WordPress
- lscpu
---

### TechRadar Verdict

This is a capable, generously specified VPS for an experienced Linux administrator who values root access, monthly billing and strong US connectivity. The dated AMP interface and difficult route to technical support weaken the experience, while beginners and anyone expecting the provider to maintain or repair the software stack should choose a managed service instead.

#### Reasons to buy

* +

  Four assigned vCPUs, 8GB RAM and 160GB NVMe storage
* +

  Fast US network performance in our tests
* +

  Full root access and a clean Linux installation
* +

  Monthly option with a 30-day money-back guarantee
* +

  Useful resource graphs and one free temporary snapshot

#### Reasons to avoid

* -

  Renews at $36.99 after a $19.99 introductory month
* -

  Dated AMP interface and a failed first checkout in our test
* -

  No server management, control panel or automatic backup by default
* -

  OpenVZ container platform with no published sustained CPU limit
* -

  Slow ticket handling and a broken new-chat workflow in our test

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

Founded in 2001, InMotion Hosting sells shared and WordPress hosting, managed and self-managed VPS products, and dedicated servers. Its self-managed VPS line provides the operating system and root access while InMotion looks after the physical hardware, network and data center. The customer is responsible for everything above that boundary, including system updates, firewall configuration, application installation, malware response, backups and recovery.

That distinction is more than a support disclaimer. This is not a simplified website-hosting product with a VPS label. There is no one-click WordPress installer in the base configuration, no graphical web stack and no safety net if a package upgrade breaks the server. InMotion offers optional control panels, but we deliberately selected no panel to evaluate the underlying service.

Our server was in the US East facility. InMotion also advertises Los Angeles and Amsterdam, while Singapore was described as coming soon at the time of review. Three active locations provide reasonable US and European coverage, but this is not the broad regional choice available from hyperscale cloud platforms.

## InMotion VPS: Plans & pricing

We paid $19.99 for the first month of the VPS 4 vCPU plan. The account showed a $36.99 monthly renewal price. Longer initial terms reduced the effective rate: $13.99 a month for one year, $10.99 for two years and $8.99 for three years, paid in advance at $167.88, $263.76 and $323.64 respectively. These were the prices presented during our checkout and should be checked again before purchase, as hosting promotions can change between one browser refresh and the next.

The monthly plan is useful because it lets you conduct a realistic test without prepaying for years, but the 85% increase at renewal is substantial. InMotion makes the renewal amount visible in AMP, and we were able to turn off automatic renewal. The monthly VPS is covered by a 30-day money-back guarantee, while VPS terms of six months or longer qualify for 90 days. Domains, add-ons and professional services are excluded, so a refund does not necessarily reverse every item on an order.

The base specification is competitive: four vCPUs, 8GB RAM, 160GB NVMe storage, 5TB bandwidth and two dedicated IPs. Our Linux filesystem reported 158GB, which is the expected usable result after formatting and system allocation. The port is rated at 1Gbps, DDoS protection is included, and InMotion advertises a 99.99% uptime guarantee.

Costs rise once you recreate the conveniences of managed hosting. Checkout offered Backup Manager for an additional $2.99 a month, and commercial control panels are extra. We removed the backup add-on for testing and selected no control panel. That kept the first bill to $19.99, but it also meant we had to install, secure and maintain every component ourselves.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## InMotion VPS: Features & configuration

![Testing out InMotion VPS for our review](https://cdn.mos.cms.futurecdn.net/2ZXAkj8aHLso9XyWJnugtS-970-80.png)

The server became available quickly after checkout. InMotion provided a temporary hostname and a public IP, and its root-access workflow required us to accept the limits of self-managed support. The panel warned that changes made with root access are not covered by normal assistance and that paid administrative work can cost up to $149 an hour.

Rather than rely on the briefly displayed root password, we generated an Ed25519 key locally and added its public half in AMP. SSH then connected normally. The process is secure and standard, although AMP makes it feel more procedural than the guided key workflows at developer-focused cloud services.

The clean Ubuntu 24.04 server reported four processors, 8GB of RAM, no swap and roughly 150GB of initially available disk space. We installed Apache, PHP 8.3, MariaDB 10.11, WP-CLI and WordPress without compatibility problems. After the installation, the system used only 185MB of RAM and 2.2GB of disk, leaving ample headroom for applications and caching.

The main server page provides restart and stop controls, root-password management, technical details and snapshots. Its four monitoring graphs show bandwidth, disk space, RAM and load average. They are useful for a quick health check, but they do not replace detailed operating-system monitoring, alerting or historical observability. Anyone running a business-critical service will still want tools such as Netdata, Prometheus, an external uptime monitor or an equivalent managed service.

InMotion’s Re-OS feature can reinstall the server with Ubuntu, Debian or AlmaLinux. The menu we saw included current releases alongside old options such as Ubuntu 18.04 and Debian 10, so administrators need to choose carefully rather than assuming every listed image has ordinary upstream support. Reinstalling is destructive: it removes the server’s data, settings and snapshots and changes the SSH host key.

The virtual environment deserves attention. lscpu reported a Parallels hypervisor and container virtualization, while systemd-detect-virt returned OpenVZ. The host CPU was an Intel Xeon E5-2670 v3 at 2.30GHz. A container can still provide root access and reserved resources, but it shares the host kernel rather than giving the customer an independent virtual machine kernel. InMotion’s product page says its vCPU and RAM allocations are guaranteed and are not shared or burstable.

Technical support confirmed that OpenVZ is the expected platform and initially described the four cores as dedicated rather than shared. When we asked what that meant at the host level, the agent clarified that processors are shared across the node and the container is assigned four cores that it can fully utilize. In other words, the service assigns the container four usable cores rather than pinning four host CPU cores exclusively to one VPS. Finally, InMotion does not publish a numerical limit for sustained CPU use. Support said heavy workloads are reviewed case by case if they affect neighboring containers, with warnings or suspension possible.

## InMotion VPS: Interface & ease of use

![Testing out InMotion VPS for our review](https://cdn.mos.cms.futurecdn.net/L4pAbD6q43qPtJWChFT74T-1095-80.png)

AMP covers account management, billing, products, domains and server tools in one place. The home screen surfaces the subscription, status and public IP, then provides large shortcuts for cloud-server management, snapshots, technical details, SSH and reinstallation. It is not difficult to learn, and the important destructive actions are labelled clearly.

The presentation nevertheless feels dated. Screens are dense, typography and iconography vary between sections, and some tasks jump between the general account view and a separate cloud-server page. Many modern rivals do a better job of turning first-time server setup into a coherent sequence. InMotion also assumes that customers who choose self-managed hosting already understand root access, SSH keys, DNS and Linux administration.

Our payment experience added friction. The first card transaction was authorized, but no AMP account or server appeared. Support located the processor transaction and voided it, explaining that the card authentication had not completed as expected. We then paid through PayPal and the order was provisioned normally. Support handled the failed transaction courteously, and the authorization was not captured, but the account-creation failure is still somewhat of an onboarding blemish.

Once provisioned, routine management was reliable. We could connect over SSH, install a complete stack, view resource use, create a snapshot and disable renewal without hidden steps. In other words, the interface looks older than it behaves, and that is meant as a compliment.

## InMotion VPS: Performance

![Testing out InMotion VPS for our review](https://cdn.mos.cms.futurecdn.net/WeZwzCqtvNEsPapaLn547T-1051-80.png)

We tested the new server before putting any production data on it. CPU performance was adequate rather than exceptional. OpenSSL’s SHA-256 benchmark reached about 279MB/s with 16KB blocks on one process and about 882MB/s across four processes. Scaling across the four assigned vCPUs was useful, but the older Xeon E5 host is not aimed at buyers seeking the highest modern per-core performance.

Our three 1GiB dd writes, using fdatasync, returned 395MB/s, 705MB/s and 792MB/s, for a 631MB/s average. The spread is too wide to present as a guaranteed storage rate, and a zero-filled sequential write is a simpler test than a mixed-workload fio run. It nevertheless confirms that the volume is fast enough for ordinary web hosting, databases and development work. The later runs were much faster than the first, which may reflect cache, storage state or neighboring activity.

Network performance was a highlight. Three 100MB downloads from CacheFly averaged 109MB/s, equivalent to roughly 873Mbps. That is close to the practical ceiling of a 1Gbps port after overhead. Downloads from Hetzner’s Germany test server were much slower and more variable, averaging about 12.5MB/s, or 100Mbps. The contrast shows why a single nearby speed-test endpoint is not a universal measure of real-world throughput: route, distance and the remote server all matter.

For an application-level check, we installed WordPress on Apache, PHP and MariaDB with the default theme and no page cache or CDN. GTmetrix tested the public page twice from Seattle. Both runs received an A grade, 100% performance and 97% structure, with zero blocking time and zero layout shift. TTFB was 255ms and 265ms; Largest Contentful Paint was 528ms and 545ms; the pages fully loaded in 774ms and 808ms.

This is an intentionally lightweight workload, so it does not prove that a plugin-heavy store will remain below one second. It does show that the underlying server, database and US network can deliver a clean WordPress page very quickly before optimization. The four vCPUs and 8GB RAM also leave room for an object cache, PHP workers and a modest database, provided the administrator tunes them properly.

## InMotion VPS: Management, security & backups

![Testing out InMotion VPS for our review](https://cdn.mos.cms.futurecdn.net/2uV7bKUtdeA6QrLULYhXyS-970-80.png)

InMotion secures the data-center and network layer and includes DDoS protection, but the self-managed boundary leaves most server security to the customer. You must apply operating-system and application updates, configure SSH and firewall rules, protect the database, monitor logs and decide how to respond to compromise. There is no bundled malware-cleanup promise or managed patching for software you install.

SSH keys are supported and should be used instead of routine password logins. Our key worked as expected after being added through AMP. Full root access is valuable, but because the service uses container virtualization, it is root inside the allocated environment rather than control of a private kernel.

The free snapshot is helpful but limited. InMotion allows one temporary snapshot, retained for up to seven days, and AMP can revert the whole server to that state. We created clean-ubuntu-before-testing before installing the web stack. The snapshot page also offers paid long-term storage slots, priced at $1 a month per slot at the time of review, and can enable a schedule.

A snapshot is not an off-server backup strategy. It is tied to the VPS service, restores the entire server rather than an individual file, and can be deleted during service changes. InMotion explicitly says snapshots should supplement rather than replace proper file and database backups. If the site matters, keep versioned backups in separate storage and test the restore process. Backup Manager can reduce the work, but it is an extra purchase rather than part of this self-managed plan.

## InMotion VPS: Support

Support follows the same boundary as the product. InMotion provides 24/7 chat and ticket help for account, hardware, network and data-center issues, while AMP listed telephone hours as 9am to 9pm Eastern Time, Monday to Friday. Self-managed customers remain responsible for the operating system and applications. The knowledge base has useful guides for AMP, root access, snapshots and reinstallation, and was sufficient for the normal setup tasks in this review.

The human experience was much less reliable. Our question about OpenVZ, vCPU allocation and sustained CPU limits remained in Submitted status for roughly 35 hours despite an estimated response time below six hours. The authenticated Launch Chat button only reopened the existing ticket widget, with no option to begin a new conversation. We eventually reached Technical Support by starting a separate sales chat and asking to be transferred.

Once connected, the agent investigated rather than guessing and provided the OpenVZ, CPU-allocation and usage-policy clarification described above. The answers were useful, but obtaining them was far more complicated than a 24/7 support promise suggests.

## InMotion VPS: Alternatives

![Testing out InMotion VPS for our review](https://cdn.mos.cms.futurecdn.net/uGjrVw43Gm9hH43R6TiCwS-970-80.png)

Hostinger is the easier choice for a buyer who values a modern panel, templates and guided security tools. Its hPanel makes deployment and day-to-day management feel more cohesive, and our previous testing found a polished VPS experience. InMotion counters with a strong entry allocation and a genuine month-to-month option without demanding a long prepayment. Experienced administrators may prefer that flexibility; less experienced users will probably achieve a safer result with Hostinger’s guidance.

Namecheap’s entry VPS is cheaper and simple to buy monthly, but its smaller plans provide fewer resources and paid management substantially increases the total. InMotion is the more capable starting point for several sites or a heavier application, although both providers use account tools that feel dated beside newer cloud dashboards.

DreamHost Managed VPS takes the opposite approach. It includes server maintenance, daily backups and a website-oriented control panel, but withholds root access and costs substantially more at its regular monthly rate. InMotion provides more control and stronger raw specifications; DreamHost is better for website owners who do not want to administer Linux.

DigitalOcean takes a more cloud-oriented approach. Its Droplets offer hourly billing, APIs, images, snapshots and clearer paths to load balancers, managed databases and automation. InMotion instead provides a large fixed monthly allocation, two dedicated IPs and traditional hosting-company account tools. It is attractive as a single capable server, while DigitalOcean is better suited to infrastructure that may expand beyond one instance.

InMotion Hosting’s self-managed VPS delivered excellent local network speed, solid storage performance and a remarkably quick clean WordPress site. Its combination of four vCPUs, 8GB RAM and 160GB NVMe storage is generous, and monthly billing makes the service unusually easy to test without a long contract.

The trade-off is substantial. You receive infrastructure, root access and basic account tools, not a managed platform. AMP is dated, the support workflow was poor, and the marketing language around dedicated resources required clarification. For a capable Linux user running web applications in North America or Western Europe, this can still be a strong-value VPS, especially during the introductory month. Everyone else should price the managed alternative before being won over by the specification sheet.

*For more like this, we've tested the*
*best VPS hosting*
*and the*
*best web hosting platforms*
*.*
