---
title: Kamatera VPS hosting review
source_url: https://www.techradar.com/pro/kamatera-vps-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: A highly configurable cloud VPS with low entry pricing and useful infrastructure
  controls, although backups cost extra and hourly billing requires closer attention
image: https://cdn.mos.cms.futurecdn.net/WrevSvjSkMakFAgHqrTFQK-1920-80.png
published: '2026-12-06T00:00:00Z'
scraped_at: '2026-12-06T11:46:00Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Hetzner
- Kamatera
locations:
- Frankfurt
- Israel
- Kamatera
- London
- New York
organisations:
- Akamai Cloud
- DigitalOcean
- Docker
- GitLab
- HAProxy
- Jenkins
- Kamatera VPS
- Kubernetes
- Linode
- London Compute
- London Network
- PayPal
- Performance Kamatera
- RAM
- Support Kamatera
- TechRadar Pro
- TechRadar Verdict Kamatera
- Type D
- Ubuntu Server
- VPSBenchmarks
- Vultr
- WordPress
---

### TechRadar Verdict

Kamatera is a strong choice for developers, agencies, and technically capable businesses that want more control over VPS resources than conventional fixed packages provide. Its $4 entry configuration is competitive, servers can be tailored component by component, and the control panel exposes useful monitoring, firewall, networking, snapshot, and scaling controls without approaching hyperscaler levels of complexity. There are compromises, but Kamatera remains compelling for users who prioritize granular configuration and flexible deployment.

#### Reasons to buy

* +

  Granular CPU, RAM, and storage configuration
* +

  Competitive $4 monthly entry point
* +

  Hourly and monthly billing
* +

  Broad international infrastructure footprint
* +

  Built-in monitoring and firewall controls
* +

  Server, application, service, and desktop deployment options
* +

  Flexible snapshot and storage options
* +

  30-day trial for new customers

#### Reasons to avoid

* -

  Standard cloud servers are self-managed
* -

  Full daily backups are not included
* -

  Powered-off hourly servers still incur charges
* -

  Entry-level Type A CPU resources are not guaranteed
* -

  Signup and payment verification can add friction
* -

  Interface is less polished than DigitalOcean

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

Kamatera sits somewhere between a conventional VPS provider and a larger infrastructure cloud. Rather than presenting customers only with predetermined server packages, its customized server builder allows processor resources, memory, disk capacity, operating system, networking, and optional services to be selected separately.

The wider platform extends beyond individual virtual machines. Kamatera offers block storage, load balancing, private networks, firewall controls, cloud desktops, and preconfigured applications and services. Its marketplace covers containers, databases, CMS platforms, DevOps tools, and other infrastructure software, including familiar products such as Docker, Kubernetes, MySQL, PostgreSQL, WordPress, GitLab, Jenkins, and HAProxy.

That makes the platform suitable for websites, development and staging environments, databases, business applications, remote desktops, VPNs, and multi-server infrastructure. It remains cloud infrastructure rather than managed web hosting, however. Customers deploying a standard Linux server remain responsible for maintaining the operating system and applications unless they purchase additional management.

Kamatera currently advertises 24 data center locations worldwide. We deployed our test system in London.

## Kamatera VPS hosting: Plans & pricing

Kamatera’s current monthly Basic configuration costs $4 and includes one Type A Availability CPU, 1GB of RAM, 20GB of NVMe SSD storage, 5TB of internet traffic, and Ubuntu Server 24.04 LTS. The important point is that this is only the floor of the range: Kamatera’s customized builder allows CPU, memory, storage, and other resources to be adjusted individually instead of forcing users through a fixed ladder of server sizes.

For our test, we created essentially that entry configuration in London: Type A, one CPU, 1GB of RAM, 20GB of storage, Ubuntu Server 24.04 LTS, no management service, and no full daily backup. Monthly billing was quoted at $4.

Hourly billing showed a running price of $0.005 per hour, equivalent to approximately $3.65 across 730 continuously powered-on hours on the pricing screen we used. This makes Kamatera attractive for temporary development systems, testing environments, and other servers that do not need to exist permanently.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

There is an important complication. For our 20GB London server, the configuration screen quoted $0.008 per hour when powered off, compared with $0.005 per hour while running, and stated that the powered-off figure included $0.007 per hour for the WAN IP address. Kamatera also confirms more generally that hourly servers continue to incur charges for reserved storage and an IP address while powered off. Billing stops only after the server is terminated.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/xUZv5j5ouaLtkUKp4d7JKM-624-80.png)

Monthly and hourly billing also handle internet traffic differently, so customers should examine the detailed configuration price rather than treating the headline hourly rate as the complete cost of every deployment.

New customers receive a 30-day free trial covering one server configured up to $100, 1TB of cloud block storage, and 1TB of traffic under Kamatera’s general trial terms.

Our signup also demonstrated a less seamless edge case. After card verification failed, Kamatera offered account activation through a $10 refundable security deposit, which we paid through PayPal. The deposit did not remove the free trial and can be refunded on request.

## Kamatera VPS hosting: Features & configuration

Configuration flexibility is Kamatera’s most distinctive feature. Rather than requiring a move to a larger predetermined package whenever one resource becomes insufficient, the server builder allows individual resources to be selected according to the workload.

Our deployed server showed one CPU, 1024MB of RAM, a 20GB disk, public networking, and the London EU-LO location. We installed Ubuntu Server 24.04 LTS (Noble Numbat) 64-bit.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/JidhDPYJmRf4SMadWsCiLM-624-80.png)

Kamatera also exposes configuration after deployment rather than treating the original order as a static package. The Configure screen for our server displayed its Type A CPU, memory, disk size, management status, full daily backup status, and hourly billing cycle, with controls for changing resources.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/HR5hVKMtzrJeta9aFuGyMM-624-80.png)

Kamatera distinguishes between several CPU types. Type A Availability, which we used, runs on a non-dedicated physical CPU thread and does not guarantee processor resources. Type B General Purpose and Type T Burstable provide reserved processor resources, while Type D assigns a dedicated physical core. This gives customers a way to choose between inexpensive variable compute and more predictable processing capacity rather than simply increasing the number of virtual CPUs.

Advanced settings exposed CPU and RAM hot-add status, video memory, and the virtual disk adapter. Our instance used VirtIO SCSI Single, while both CPU Hot Add and RAM Hot Add were disabled in this configuration.

Networking can also be extended with additional interfaces, while the wider platform supports private networks, block storage, load balancing, applications, services, and desktops.

This resource-by-resource approach is more granular than the standard plans offered by many developer clouds. It is particularly useful for workloads that need an unusual ratio of memory, CPU, and storage, although the additional flexibility also gives customers more configuration and pricing decisions to make.

## Kamatera VPS hosting: Interface & ease of use

Kamatera’s control panel is functional and relatively straightforward, although visually it feels more utilitarian than DigitalOcean’s interface.

Once our server was deployed, information, statistics, firewall rules, snapshots, networks, configuration, reports, and server actions were grouped around the same resource. We could move between configuration and infrastructure controls without hunting through a large catalogue of unrelated cloud services.

Deployment itself follows a logical sequence of location, server image, resources, networking, authentication, optional services, and billing. Customers can install a conventional operating system or begin with preconfigured software instead.

The platform is nevertheless aimed at users with at least some infrastructure knowledge. Selecting Ubuntu takes little effort, but Kamatera does not make SSH, Linux updates, web-server setup, application security, DNS, firewall policy, or database administration disappear.

Users who want to avoid part of that manual setup can begin with application, service, or desktop images, while management services are available separately.

## Kamatera VPS hosting: Performance

Kamatera provides built-in graphs for CPU, memory, disk I/O, and network usage, as well as a simpler monthly utilization report. The statistics interface displays minimum, maximum, average, percentile, and total values where applicable, providing useful basic visibility without immediately requiring a separate monitoring service.

During our deployment, the server remained lightly loaded, while Kamatera’s monitoring tools continued to expose CPU, memory, disk I/O, and network activity. The network view separated transmitted and received traffic and displayed minimum, maximum, average, percentile, and total values.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/T2xchEXVzekG2nr3gVwzRM-624-80.png)

Independent testing shows why the selected CPU type matters. VPSBenchmarks buys and configures the servers it tests before running web, network, Sysbench, endurance, and YABS workloads. Its June 24, 2026 test of a two-vCPU, 4GB Type A Availability server in New York scored 38/100 overall and 54/100 when weighted for price, with a B grade for disk I/O but an E for web performance. A May 10 General Purpose test with one vCPU and 1GB of RAM in Frankfurt scored 45/100 overall and 68/100 when weighted for price.

Those results reinforce an important point: Kamatera’s flexibility means there is no single meaningful performance verdict for every server. Instance type, CPU allocation, location, and workload all matter, and buyers running sustained compute-heavy applications should select resources accordingly rather than assuming the $4 entry server represents the entire platform.

Kamatera’s own infrastructure status page also provides useful regional context. When we checked it on August 7, 2026, London Compute showed 97.55% uptime over the preceding 60 days, while London Network showed 100%. Both were operational at the time; the active incident displayed elsewhere on the page concerned infrastructure in Israel rather than London.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/jeVEvnHKS2sYYwYnvbrAPM-624-80.png)

Because these are rolling status figures, they will change over time. Their main value is the regional transparency they provide, and customers deploying critical workloads should check current status history and plan redundancy accordingly.

## Kamatera VPS hosting: Security & backups

Kamatera provides firewall controls directly through its cloud console. On our test server, the default configuration showed inbound traffic set to DROP and outbound traffic set to ACCEPT, with options for adding firewall rules, IP sets, and aliases.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/nEB9gUPuDPtmJzgaAVYMQM-624-80.png)

That provides a sensible starting posture, but administrators still need to define the access required by their applications and secure the operating system itself. A self-managed VPS remains dependent on appropriate SSH configuration, software updates, credential protection, service hardening, and application-level security.

Full daily backup was not enabled on our $4 configuration. Kamatera offers it as an optional service, while manual snapshots are available separately.

Our snapshot screen allowed up to four snapshots per server and quoted $0.05 per GB per month, with charges calculated by the minute for as long as each snapshot remained active.

![Testing Kamatera for our review](https://cdn.mos.cms.futurecdn.net/SUVX2vbxLbWqoVcWkAeRTM-624-80.png)

Snapshots are useful before upgrades, configuration changes, or other potentially disruptive work, but they should not be treated as the only backup of important production data. Critical systems should also maintain independent application or data backups outside the server itself.

## Kamatera VPS hosting: Support

Kamatera provides a ticketing system directly inside the cloud console. Our account offered departments for Technical Support, Billing, and Account Manager, while ticket priorities ranged from routine tasks through Low, Normal, Medium, High, Urgent, and Critical.

Kamatera also publishes phone and email contacts for its technical support operation and offers 24/7 technical support. The service-health interface is another useful troubleshooting resource because customers can check operational state and historical availability by infrastructure location before assuming that a problem originates inside their own server.

We also interacted with Kamatera’s billing process after completing the test. Once the VPS had been powered off and terminated, we disabled the account and emailed the billing department requesting return of the refundable $10 security deposit. The system immediately created a billing ticket and stated that the team normally responds within 72 hours. The refund request remained open at the time of writing.

Standard technical support should not be confused with managed system administration. Customers who expect the provider to maintain their operating system and applications should consider Kamatera’s separate management services rather than assuming that ordinary infrastructure support covers those tasks.

## Kamatera VPS hosting: The competition

DigitalOcean remains the stronger choice for users prioritizing interface polish, documentation, and a cohesive developer experience. Its regular 1GB Basic Droplet costs $6 per month, with one vCPU, 25GB of SSD storage, and 1,000GiB of transfer. Kamatera starts lower and provides more granular resource selection, while DigitalOcean makes the overall platform easier to understand.

Vultr is another close competitor, combining low-cost cloud compute with a particularly broad location network and numerous specialist infrastructure products. Kamatera’s attraction is less about offering another predetermined VPS size and more about letting customers construct configurations resource by resource.

Akamai Cloud, formerly Linode, offers its European Nanode at $5 per month, with one shared CPU, 1GB of RAM, 25GB of storage, and 1TB of transfer. It has a mature Linux ecosystem and strong documentation, while Kamatera provides a lower starting price and greater freedom over individual resource allocations.

Hetzner remains difficult to beat on raw European resource value. Following its June 2026 price adjustment, a new European CX23 order costs $6.49 per month before VAT and without a primary IPv4 address, while providing two vCPUs, 4GB of RAM, 40GB of storage, and 20TB of included traffic. A primary IPv4 address costs an additional $0.60 per month.

Kamatera cannot match that resource density at the same price, but raw specifications are not its main selling point. Its appeal lies in letting customers choose unusual combinations of CPU, RAM, storage, location, networking, and optional services without being confined to a handful of fixed bundles.

Kamatera therefore makes the most sense when configuration flexibility is the priority. It is neither the most beginner-friendly developer cloud nor the absolute value leader, but its combination of low entry pricing, granular resource selection, hourly deployment, international locations, and detailed infrastructure controls gives it a distinct position among VPS providers.

*For more like this, we've tested the*
*best VPS hosting*
*and the*
*best web hosting platforms*
*.*
