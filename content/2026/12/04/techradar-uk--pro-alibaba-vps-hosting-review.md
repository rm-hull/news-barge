---
title: Alibaba VPS hosting review
source_url: https://www.techradar.com/pro/alibaba-vps-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: A capable low-cost VPS wrapped in a sprawling cloud platform
image: https://cdn.mos.cms.futurecdn.net/dV3jRjxE4hUWLihT8ehtR4-1920-80.png
published: '2026-12-04T00:00:00Z'
scraped_at: '2026-12-04T20:46:40Z'
categories:
- Technology & Software
people:
- Hetzner
locations:
- Asia
- Europe
- London
- OVHcloud
- Running
- UK
- US
organisations:
- Akamai Cloud
- Alibaba Cloud
- Alibaba Cloud Linux
- Alibaba Cloud Workbench
- Alibaba Group
- Alibaba VPS
- Anolis OS
- CloudMonitor
- Debian
- DigitalOcean
- ECS
- Elastic Compute Service
- Google
- Hetzner
- OVHcloud
- SSH
- Simple Application Server SLA
- TechRadar Pro
- Vultr
---

### TechRadar Verdict

Alibaba Cloud Simple Application Server offers solid entry-level specifications, a useful choice of operating-system and application images, built-in firewall and monitoring tools, and straightforward subscription pricing. The current General-purpose plan also removes the usual transfer-quota calculation by listing data transfer as free, although its 200 Mbps figure is a peak rate rather than a guaranteed connection speed. The product is easier to approach than Alibaba Cloud's full Elastic Compute Service, but the wider account system remains complex.

#### Reasons to buy

* +

  Competitive prices
* +

  Affordable first-month offer for eligible new users
* +

  Free transfer on the current General-purpose plan
* +

  Up to 200 Mbps bandwidth and one public IPv4 address included
* +

  OS, application, and custom image options
* +

  Built-in firewall, monitoring, snapshots, and browser-based access
* +

  Regions across Asia, Europe, and the US

#### Reasons to avoid

* -

  Registration and identity checks add considerable friction
* -

  Account and support workflows can be confusing
* -

  Simple Application Server uses fixed subscription plans rather than hourly billing
* -

  No IPv6 support
* -

  Only three manual snapshots per instance, with no scheduled snapshots
* -

  Advertised bandwidth is a peak rate, not a guaranteed minimum

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

Alibaba Cloud is the cloud-computing business of Alibaba Group. Its portfolio spans infrastructure, databases, storage, networking, security, analytics, and artificial intelligence, but that breadth can make the platform look imposing to someone who only needs a small virtual server.

Simple Application Server is Alibaba Cloud's attempt to simplify that starting point. It bundles compute, storage, networking, security, monitoring, and application deployment in fixed plans managed through a dedicated console. Alibaba positions it for personal websites, blogs, development environments, small e-commerce deployments, and other lightweight workloads.

It is important to distinguish this product from Elastic Compute Service (ECS). ECS is Alibaba Cloud's broader infrastructure platform, with more instance families, billing models, networking options, automation, and scaling controls. Simple Application Server is the closer equivalent to a conventional VPS and is the product covered in this review.

We created an individual account, completed identity verification, and purchased a General-purpose Simple Application Server in the UK (London) region. The selected image was Ubuntu 24.04, and the instance entered the Running state shortly after payment.

## Alibaba VPS hosting: Plans & pricing

Alibaba Cloud divides Simple Application Server into several plan families. General-purpose instances balance compute and memory for websites and small applications, while CPU-optimized plans allocate more processing resources. Multi-IP, International, and larger-capacity options address more specialized networking, geographic, or storage requirements. Availability and exact configurations vary by region.

Our General-purpose plan included 2 vCPUs, 2 GiB of RAM, 40 GiB of ESSD storage, one public IPv4 address, and bandwidth advertised at up to 200 Mbps. Its regular price was $8 per month. Alibaba Cloud applied a new-user discount of $7.01, bringing the amount charged for the first month to $0.99 before tax.

That distinction matters: $0.99 was an introductory price for the first month, not the plan's permanent monthly rate. The checkout page displayed both the $8 regular price and the discounted amount, and auto-renewal was not selected in our order. Buyers should review the duration, quantity, renewal setting, and final payable amount before confirming payment.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

![Testing out Alibaba VPS during our review](https://cdn.mos.cms.futurecdn.net/ikJyLmiTMtzZvq6CuXr6Zj-624-80.png)

Current General-purpose plans list transfer as free, and Alibaba Cloud's instance-family documentation describes them as having no fixed data-transfer plan and no traffic charge. That is simpler than older Simple Application Server packages that included a monthly outbound allowance and charged for overage. Incoming traffic is not billed on those older quota-based plans either, but the current purchase page should always take precedence because plan generations and regional availability can differ.

Simple Application Server uses prepaid subscription billing rather than ECS-style pay-as-you-go charging. Available terms include monthly and annual durations, depending on the selected offer. Optional data disks and other separately purchased resources can increase the total.

Alibaba Cloud also publishes an unsubscription and refund process, but eligibility and the refunded amount depend on the order and promotion rules. When we unsubscribed after testing, the console calculated $0.52 as consumed and $0.47 as refundable from the $0.99 payment. It recorded the unsubscription as paid, removed the active subscription and server immediately, and said the refund would be returned through the original payment channel and could take up to 30 days. Immediate unsubscription releases the server and its data, so it should not be treated as a reversible pause button.

## Alibaba VPS hosting: Features & configuration

The creation page separates the main choices into instance type, image, region, and purchase settings. This makes Simple Application Server substantially easier to configure than a fully customizable ECS deployment.

The image selector included Alibaba Cloud Linux, Anolis OS, Ubuntu, Debian, and CentOS options, with Ubuntu 24.04 available for our server. Application images provide a faster route to common software stacks and packaged tools, while custom images can be used to reproduce an existing configuration. Alibaba Cloud's catalog changes over time and varies by region, so the current console is the definitive list.

Each instance receives a default virtual private cloud, a public IPv4 address, and a built-in firewall. The server can be reached through SSH using a password or key pair, or through Alibaba Cloud Workbench’s browser-based connection. Other controls include password reset, system reinstallation, plan upgrades, DNS management, firewall templates, snapshots, custom images, and Command Assistant for remote commands.

The main server overview presents the operational essentials without requiring a trip through multiple dashboards. It showed the Running state, operating system, region, public and private addressing, expiration date, and the status of both Command Assistant and the CloudMonitor agent. Summary panels displayed peak public bandwidth against the 200 Mbps plan limit, CPU usage, memory use, and occupied system-disk capacity. Connect, Restart, Stop, and additional management actions were available from the same view.

![Testing out Alibaba VPS during our review](https://cdn.mos.cms.futurecdn.net/CVCXQCH7e5osRBJbVyMBaj-624-80.png)

The fixed-plan approach has meaningful limits. Simple Application Server does not support IPv6, provides one default public IP address that cannot be replaced independently, and supports only one attached data disk. It also lacks ECS features such as Auto Scaling, deployment sets, Resource Orchestration Service, and the more granular selection of network and instance components. Buyers who need those controls should start with ECS rather than trying to force a lightweight server into a larger architecture.

## Alibaba VPS hosting: Interface & ease of use

The dedicated server console is clearer than Alibaba Cloud's broader account and billing interfaces. Navigation groups servers, snapshots, images, domain names, key pairs, firewall templates, Command Assistant, and related services in a conventional sidebar. Region selection is visible at the top, which is helpful because resources are organized geographically.

Creating the instance was also understandable once the correct product page was open. The selected configuration, image, region, quantity, duration, monthly price, and payable amount were all visible before purchase. Provisioning took only a short time, after which the instance appeared as Running in the London server list.

The surrounding account experience was less streamlined. Registration involved Google sign-in, personal-account billing information, a payment method, and passport-based identity verification. The verification page advised that document review could take up to three business days, although the account subsequently showed a successful verification status without a separate approval email.

We later triggered a temporary security lock after trying password login on an account originally created through Google. The recovery screen first required a slider verification; completing it opened an email-verification form, the code arrived, and access was restored. The protection itself was reasonable and the direct verification route worked, but the sequence was not immediately obvious.

Before finding that route, we submitted a separate account-access appeal. The automated ticket response offered broad troubleshooting advice and almost immediately marked the case as pending confirmation. Selecting the option to contact an Alibaba Cloud engineer produced an assignment notice and later an email requesting more details, but we recovered the account through the login verification flow before support resolved the case. This left the support process looking slower and less focused than the product console, even though the login verification ultimately succeeded.

## Alibaba VPS hosting: Performance

The tested plan's specification is appropriate for small sites, development environments, self-hosted utilities, and lightweight application servers. Its two vCPUs and 2 GiB of memory provide more room than the smallest single-core plans, while the 40-GiB ESSD allocation is sufficient for an operating system and a modest application stack.

Alibaba Cloud advertises up to 200 Mbps for this General-purpose package. The wording is significant. According to the product's published limits, this is a peak bandwidth value rather than a guaranteed minimum, and inbound and outbound traffic share that cap. Host and network contention can therefore reduce the available throughput. Workloads that require predictable public-network performance should use a service designed around guaranteed bandwidth rather than treating 200 Mbps as a constant line rate.

The console includes monitoring for CPU, memory, network bandwidth, and disk activity. Administrators can select periods ranging from one hour to one month or specify a custom range, while links lead to alert-rule management and additional metrics. Operation records and risk warnings complement these graphs by showing management activity and highlighted issues. These controls are useful for diagnosing a small server, although they are not a replacement for application-level monitoring, alerting, or external availability checks.

The Simple Application Server SLA promises 99.95% monthly uptime for eligible paid instances. That allows roughly 21.6 minutes of unavailability in a 30-day month before the service falls below the stated target. Service credits range from 10% to 100% depending on monthly uptime, subject to the agreement's claim procedure, exclusions, and deadlines. Applications that need higher availability still require multiple resources and a design that can tolerate an individual instance failure.

## Alibaba VPS hosting: Security & backups

Simple Application Server includes a built-in firewall rather than leaving every port exposed. On our Ubuntu server, the default rules allowed inbound TCP traffic on ports 22, 80, and 443, plus ICMP, from 0.0.0.0/0; all four rules were enabled. That is convenient for immediate SSH and web access, but administrators should restrict SSH to trusted source addresses where practical. The console supports up to 50 firewall rules per server and lets users add individual rules or apply templates. SSH keys are preferable to password-only access, and the platform provides key-pair management for that purpose.

![Testing out Alibaba VPS during our review](https://cdn.mos.cms.futurecdn.net/CoxwdxSsNWTgX54tqbTnbj-624-80.png)

Alibaba Cloud also applies its infrastructure-level DDoS protection. Unusual traffic can be scrubbed, while an attack that exceeds the applicable protection threshold can trigger blackhole routing to protect the wider platform. This baseline defense is valuable, but it does not remove the need to patch the operating system, restrict administration ports, secure applications, and maintain separate credentials.

Disk storage uses Alibaba Cloud's distributed storage system, which the company says keeps three copies of data and provides 99.9999999% data reliability. Snapshots add a recovery point, but their limits are important. Creating them is free, but only three can be stored for each instance. The account-wide allowance is three times the number of Simple Application Server instances, capped at 15. Snapshots must be created manually, scheduled snapshots are unavailable, and they are released with the server rather than retained as an independent archive.

We created a system-disk snapshot through the console. The interface warned that the process normally takes 10 to 30 minutes and advised against stopping or restarting the server, but our snapshot appeared in the completed list after roughly one minute. From that list, Alibaba Cloud offered controls to create a custom image, roll back the disk, or delete the snapshot. Rollback permanently discards data written after the snapshot and requires separate confirmation.

Snapshots should consequently be treated as a convenient rollback tool, not as the only backup strategy. Important data needs an additional copy outside the instance and outside its attached snapshot lifecycle.

![Testing out Alibaba VPS during our review](https://cdn.mos.cms.futurecdn.net/t4gaXYrQnP85qvhmDbL8dj-624-80.png)

## Alibaba VPS hosting: Support

Alibaba Cloud includes its Basic support plan free with any Alibaba Cloud service. Its published support tiers then step up to Developer at $19.99 per month, Business from $100 per month, and Enterprise from $8,000 per month. Higher tiers add faster responses and more direct technical assistance, while Basic support is designed for general after-sales questions rather than intensive production guidance.

The free tier's limitations matter for a low-cost VPS. Basic support may be adequate for billing or console questions that can wait, but buyers running a business-critical service should compare the response commitments and access methods of the paid plans rather than assuming the included tier is an emergency channel.

The account-access appeal exposed a less convincing side of the included support. Submission generated a query number and tracking portal, but the first response repeated general verification-code troubleshooting rather than addressing the screen we described. The ticket was then marked pending confirmation almost immediately, with a warning that it would close after three days without feedback. An engineer was assigned after we explicitly requested escalation, and an email notification arrived at that stage. Buyers using Basic support should expect to describe the issue precisely, monitor the portal, and escalate when an automated answer does not address the problem.

## Alibaba VPS hosting: The competition

Simple Application Server competes most directly with VPS products from DigitalOcean, Akamai Cloud, Vultr, Hetzner, OVHcloud, and similar providers, but Alibaba Cloud's strongest differentiator is its position inside a much larger cloud ecosystem with particularly broad coverage across Asia.

DigitalOcean and Akamai Cloud present cleaner, more developer-focused onboarding and offer hourly billing, which makes them more convenient for short experiments. Their entry plans are also easier to compare because pricing and resource selection are presented with less surrounding platform complexity. Alibaba Cloud counters with its $8 package, high advertised peak bandwidth, free transfer on the current plan, and an unusually wide collection of adjacent services.

Hetzner is difficult to beat on European value. Its CX23 configuration supplied 2 vCPUs, 4 GB of RAM, 40 GB of disk, and 20 TB of traffic for €5.49 per month, with IPv4 adding €0.50. That is twice the memory of this Alibaba Cloud plan at a lower regular price, although Hetzner's available regions are far more limited.

OVHcloud is another strong European alternative. Its VPS range combines IPv4, anti-DDoS protection, daily backups, and a simpler VPS-oriented product structure, while promotional prices and commitment terms vary by market. Alibaba Cloud is more compelling when deployment region, application-image selection, or integration with the rest of its platform matters more than the lowest possible European price.

Alibaba Cloud's own ECS is the correct internal alternative for hourly billing, IPv6, flexible networking, more disks, autoscaling, and production architectures that outgrow one fixed lightweight server. Simple Application Server should be chosen for its simplicity, not because it provides the full capabilities of ECS at a lower price.

For an individual developer who can complete the verification process and wants a small server in one of Alibaba Cloud's supported regions, the core product is good value and the $0.99 introductory month is genuinely inexpensive. The server, firewall, monitoring, snapshot, and cancellation controls all worked in our test, and the proportional refund was calculated automatically when the instance was released. Buyers who prioritize frictionless account management, fast included support, or maximum specification per dollar in Europe will find stronger alternatives.
