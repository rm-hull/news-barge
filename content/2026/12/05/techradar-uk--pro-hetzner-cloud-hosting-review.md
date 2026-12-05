---
title: Hetzner Cloud hosting review
source_url: https://www.techradar.com/pro/hetzner-cloud-hosting-review
source_site: TechRadar UK
source_slug: techradar-uk
description: Aggressive European pricing, hourly billing, and a polished cloud console
  make Hetzner easy to recommend to experienced users, but this is still unmanaged
  infrastructure with strict account screening
image: https://cdn.mos.cms.futurecdn.net/phcqoTt3yLbehv9PDrUcRT-1920-80.png
published: '2026-12-05T00:00:00Z'
scraped_at: '2026-12-05T20:23:20Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Hetzner
locations:
- Ashburn
- Europe
- Falkenstein
- Finland
- Germany
- Helsinki
- Hetzner
- Hillsboro
- Nuremberg
- OVHcloud
- Oregon
- Singapore
- US
- Virginia
organisations:
- AMD
- AWS
- Akamai Cloud
- AlmaLinux
- CX23
- CentOS Stream
- Cloud Console
- Cloud Credit
- Debian
- Delete
- Docker
- EU
- General Purpose
- Google Cloud
- Hetzner Cloud
- Hetzner Cloud Console
- IPv6
- LAMP
- Linode
- Microsoft Azure
- OVHcloud
- Rocky Linux
- SLA
- SSH
- TechRadar Pro
- TechRadar Verdict Hetzner Cloud
- Ubuntu
- VPS
- Vultr
- WordPress
---

### TechRadar Verdict

Hetzner Cloud offers an unusually strong combination of low prices and capable infrastructure tooling. Our cost-optimized CX23 in Helsinki provided two shared vCPUs, 4GB of RAM, 40GB of local storage, and 20TB of outgoing traffic for a maximum server charge of EUR5.49 per month. The Cloud Console is one of Hetzner's biggest strengths. It presents server resources, current cost, traffic, graphs, backups, networking, firewalls, rescue tools, rebuild controls, and deletion in a coherent project-based interface. The trade-off is responsibility: this is self-managed Linux infrastructure rather than managed hosting. Hetzner is best suited to developers and administrators who want excellent European value and are comfortable securing and maintaining their own systems.

#### Reasons to buy

* +

  Excellent price-to-resource ratio in Europe
* +

  Hourly billing with a monthly price cap
* +

  20TB of included outgoing traffic on the tested EU plan
* +

  Clean, fast project-based Cloud Console
* +

  Free configurable Cloud Firewalls
* +

  Private networks, Floating IPs, and IPv6 support
* +

  Automatic DDoS protection at no extra charge
* +

  Seven daily backup slots available as a paid option

#### Reasons to avoid

* -

  Standard Cloud servers are unmanaged
* -

  Account verification can require an identity document or credit-card prepayment
* -

  Primary IPv4 addresses and backups cost extra
* -

  Only six cloud locations across four network zones
* -

  Prices and traffic allowances vary outside Europe
* -

  A firewall was not attached to our server automatically

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

Hetzner is a German infrastructure provider founded in 1997. It operates its own data center parks in Falkenstein and Nuremberg in Germany and Helsinki in Finland, while its Ashburn, Hillsboro, and Singapore cloud locations use colocation facilities. This distinction matters because claims that every Hetzner location is company-owned are inaccurate.

The company is best known for dedicated servers and low-cost virtual infrastructure, but its product range also includes web and managed hosting, colocation, storage, domains, DNS, load balancers, and object storage. Hetzner Cloud is the self-service platform for virtual machines and related resources. It is separate from Hetzner's managed-server offering and does not include operating-system or application administration.

Cloud servers are available in six locations: Falkenstein, Nuremberg, Helsinki, Ashburn in Virginia, Hillsboro in Oregon, and Singapore. Hetzner groups them into four network zones: eu-central, us-east, us-west, and ap-southeast. Prices and included traffic vary by zone, and some products are not available everywhere. Object Storage, for example, is limited to the European locations at the time of review.

Our account was selected for additional fraud-prevention checks during registration. Hetzner offered verification with an identity document or a credit-card prepayment; we used the document route and received confirmation that the account was fully verified. This is a legitimate anti-fraud process described in Hetzner's documentation, but it adds more friction than the near-instant registration offered by some competitors.

For hands-on testing, we created a cost-optimized CX23 in Helsinki with Ubuntu 24.04. The server used x86 shared resources and provided two vCPUs, 4GB of RAM, 40GB of local storage, and 20TB of outgoing traffic. We added a public IPv4 address, retained the free IPv6 allocation, enabled backups, and created a Cloud Firewall. The server was deleted after the management and recovery controls had been tested.

## Hetzner Cloud hosting: Plans & pricing

Hetzner separates Cloud servers into three broad categories. Cost-Optimized instances use older hardware generations and target low CPU use and medium-traffic applications. Regular Performance plans use newer shared hardware and are positioned for low-to-medium CPU use. General Purpose plans provide dedicated AMD vCPUs for sustained workloads where predictable processor access matters more than the lowest price.

The authenticated configurator displayed the cost-optimized x86 range available in Helsinki when we checked. The quoted figures covered the server only, before the separately billed primary IPv4 address, backup option, and VAT.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The interface rounded the CX23 rate to EUR0.009 per hour in the plan selector, while the detailed usage record used EUR0.0088. Hetzner charges the lower of the accumulated hourly rate or the monthly cap and rounds server use up to complete hours. A server that exists for only a few minutes is therefore billed for one hour, but a temporary instance does not incur the full monthly price.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/s24WGu9FKtk5KPLDb2B2FR-624-80.png)

The server price is not the complete cost of a typical internet-facing deployment. Our primary IPv4 address cost EUR0.0008 per hour with a EUR0.50 monthly cap. IPv6 was free. Enabling backups added 20% of the server price, or EUR1.10 per month on the CX23. The checkout total was therefore EUR7.09 per month before VAT: EUR5.49 for the server, EUR0.50 for IPv4, and EUR1.10 for backups.

Hetzner bills only outgoing public traffic; incoming and internal traffic are free. Our European CX23 included 20TB, and the Console stated that excess traffic would cost EUR1 for each commenced TB for this account. Allowances and excess rates differ in the US and Singapore, so buyers should check the selected location rather than applying the European figure globally.

Billing is retrospective. Invoices are generated on the account's fixed billing day after usage has occurred, and credit cards are charged after the invoice is issued. Deleting a Cloud server stops new server charges, but it does not erase usage that has already accrued. Hetzner also bills Primary IPs separately, including unattached IPv4 addresses, so unused IP resources must be deleted as well.

Our final usage preview recorded approximately two billed hours: EUR0.0176 for the CX23, EUR0.0016 for IPv4, and EUR0.0035 for backups. Individual lines were displayed to two decimal places, but Hetzner summed the underlying amounts before rounding the invoice total to EUR0.02. This confirms that the hourly model works for brief tests rather than merely advertising an hourly equivalent of a monthly contract.

## Hetzner Cloud hosting: Features & configuration

The server builder puts most important choices on one page. Customers select a resource category, processor architecture, server size, location, operating-system image or application, networking, SSH keys, volumes, firewall, backups, placement group, labels, cloud-init configuration, and server name before confirming the total.

Standard images cover widely used Linux distributions, including Ubuntu, Debian, Fedora, CentOS Stream, Rocky Linux, and AlmaLinux. Application images can deploy software such as Docker, WordPress, or Nextcloud, while the rebuild menu also showed options including LAMP and Jitsi. These images shorten installation, but the resulting system remains self-managed.

We installed Ubuntu 24.04 without supplying an SSH key. Hetzner warned that SSH keys were recommended and sent the root password by email because no key had been selected. The workflow is flexible, but key-based authentication is the safer choice for a real deployment and should be combined with restricted SSH access and routine operating-system patching.

The server became available in less than a minute. Its Overview page immediately showed two vCPUs, 4GB of RAM, 40GB of local disk, current usage cost, traffic consumption, the monthly server price, recent activity, backup state, placement-group status, and public-network status. Tabs provided direct access to graphs, backups, snapshots, load balancers, networking, firewalls, volumes, power controls, rescue mode, ISO images, rescaling, rebuilding, and deletion.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/bpDveRbdxuvuRt38XBMpPR-624-80.png)

Additional SSD-based Volumes can be attached when the local disk is insufficient. Hetzner says a Volume can be expanded to 10TB, but it must be created in the same location as the server. Placement groups offer a spread policy that places grouped servers on different physical hosts, helping users design around a single-host failure. Neither feature was needed for our one-server test.

Automation options are strong for this price class. Cloud-init accepts startup configuration, while Hetzner also provides an API and tooling suitable for repeatable deployments. Projects can contain multiple members with different roles, and labels can group resources or apply firewalls automatically through label selectors.

## Hetzner Cloud hosting: Interface & ease of use

Hetzner Cloud Console is more focused than the dashboards of providers that combine dozens of unrelated cloud services. The account landing page separates Projects, Usage, Activities, Limits, Support, and Referrals. Inside a project, the sidebar groups compute, networking, storage, and security resources without burying the server behind several product menus.

Creating the CX23 was straightforward because the configurator kept specifications, location, optional services, and the running total in the same workflow. Some regions and sizes appeared unavailable to our account at that moment, but Helsinki could be selected and provisioning completed quickly. Hetzner notes that location availability can be restricted temporarily when capacity is limited.

The interface also makes ongoing cost easier to understand. The server page showed both the monthly price and accrued usage, while the project Usage screen generated a detailed preview covering the server, IP address, and backup. This is clearer than waiting for an invoice to discover which resources are still billable.

Resource deletion is equally direct. The Delete tab warns that removing a server stops its processes and destroys its disk data and backups, while snapshots remain. After deletion, we separately confirmed that no servers, Primary IPs, or Firewalls remained in the project. That extra check matters because an unattached Primary IPv4 address continues to incur charges until it is deleted.

The main usability drawback arrives before the Console. Automated risk checks may require identity verification, and the user is not told which specific factor caused the account to be flagged. Once the account was approved, however, the Cloud interface itself was fast, consistent, and easier to navigate than many low-cost VPS panels.

## Hetzner Cloud hosting: Performance

Our CX23 server became available in less than a minute. This Cost-Optimized instance combined two shared vCPUs with 4GB of RAM, 40GB of local storage, and a 20TB outgoing traffic allowance. Hetzner positions this range for low CPU use and medium-traffic applications, while its Regular Performance plans use newer shared hardware and General Purpose instances provide dedicated AMD vCPUs.

The Cloud Console’s Graphs page began displaying CPU usage, disk throughput, disk IOPS, and network traffic shortly after deployment. This built-in monitoring provides immediate visibility into server activity without requiring a separate monitoring agent.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/r9GFC29ToBesCGnN5vdfKR-624-80.png)

Shared-vCPU instances are best suited to workloads that do not require continuous processor access. Databases, busy ecommerce sites, continuous integration systems, and other sustained workloads may benefit from one of Hetzner’s dedicated-vCPU General Purpose plans.

Hetzner introduced a Cloud server SLA in March 2026. It targets 99.9% monthly instance availability and compensates qualifying downtime with Cloud Credit. Since 99.9% availability still allows approximately 43 minutes of downtime in a 30-day month, applications that require higher availability should use multiple instances with appropriate load balancing rather than relying on a single VPS.

## Hetzner Cloud hosting: Security & backup

Hetzner provides automatic network-level DDoS recognition and filtering at no additional charge. This can reduce the effect of volumetric attacks, but it does not protect an unpatched operating system or vulnerable web application. Customers remain responsible for software updates, credentials, exposed services, malware protection, and application security.

Cloud Firewalls are configurable and free. No firewall was applied automatically to our new server, so we created one and attached it manually. Our test rules allowed inbound TCP port 22 and ICMP from IPv4 and IPv6 sources. Hetzner drops inbound traffic that is not permitted by a rule, while outbound traffic is allowed unless outbound rules are added.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/SmcqAKntBBNrwG56daihUR-624-80.png)

For a production server, allowing SSH from every IPv4 and IPv6 address would be unnecessarily broad. Access should normally be restricted to trusted addresses where practical, and key-based authentication should replace an emailed root password. Hetzner's Cloud Firewall complements rather than replaces a firewall and hardening inside the operating system.

Networking controls include public IPv4 and IPv6, reverse DNS, private Networks, and Floating IPs. A public network can be disabled after a private network has been attached, allowing internal-only systems. Floating IPs can be reassigned between servers in the same network zone, which is useful for failover designs. We used only the public addresses and did not attach a private or Floating IP.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/SdegDyDheaGWWR46BCjzUR-624-80.png)

The Networking page also stated that outbound traffic to ports 25 and 465 is blocked by default on all Cloud servers. Customers who need those SMTP ports must request that they be unblocked. This anti-abuse restriction is important for anyone planning to run a mail server and should be considered before deployment.

Backups are optional and cost 20% of the server plan. When enabled, Hetzner creates daily disk copies and keeps seven slots per server, deleting the oldest backup when another is created after all slots are full. A manual backup can also be started, but it occupies one of the seven slots and the schedule for automatic backups cannot be selected.

Our manual backup completed successfully and appeared as Available with a compressed image size of 0.62GB. Hetzner recommends powering off the server before a backup or snapshot to ensure disk consistency; copies can be created while the server is running, but consistency is not guaranteed. Attached Volumes are not included.

![Testing out Hetzner during our review](https://cdn.mos.cms.futurecdn.net/shZmMRNNQVeZK73BcuKuSR-624-80.png)

Backups are deleted automatically with their server. Snapshots are separate, customer-created images that remain after server deletion until removed and can be protected against accidental deletion. Neither should be the only copy of important data. Application-aware backups and an independently controlled off-provider copy remain necessary for production systems.

## Hetzner Cloud hosting: Support

Hetzner Cloud is self-managed. The provider supports its infrastructure and account services, but a standard Cloud customer is responsible for installing, configuring, updating, monitoring, and repairing the software inside the virtual machine. Users expecting someone to manage WordPress, tune a database, or harden Linux should choose a managed service instead.

Support requests can be opened from the Console, and Hetzner also provides official documentation, a status page, a user forum, and a large library of community tutorials. The company states that its German team supports Cloud servers in every region. General customer service for Cloud, billing, and sales is listed from Monday to Friday, 8am to 6pm CET; the 24-hour data-center telephone numbers shown on the support page are for dedicated servers and colocation, not general Cloud administration.

The practical conclusion is straightforward: Hetzner's support model fits technically independent customers. Its low server price does not buy managed system administration, and operators should maintain monitoring, recovery procedures, and off-provider backups that do not depend on a support response.

## Hetzner Cloud hosting: The competition

DigitalOcean is easier to recommend to newcomers. Its documentation, onboarding, Marketplace, and broader managed-service ecosystem provide a smoother path from a first virtual machine to databases, Kubernetes, and application deployment. Hetzner generally offers more compute, memory, storage, and European traffic for the money, while its Console is nearly as clean once account verification is complete.

OVHcloud is the closest comparison for European infrastructure value. Its entry VPS included a public IPv4 address, daily backup, and automatic anti-DDoS protection in our previous test, reducing the number of mandatory extras. Hetzner's hourly billing and more focused Cloud Console were easier to understand, while OVHcloud offers a broader infrastructure portfolio and more geographic options within Europe.

Vultr has a much wider location footprint and a larger range of specialized compute options. It is a better fit when proximity to users outside Hetzner's six locations is decisive. Hetzner is more compelling for cost-sensitive Linux workloads in Germany or Finland, particularly when the 20TB European traffic allowance matters.

Akamai Cloud, formerly Linode, combines conventional virtual machines with Akamai's wider networking and security portfolio. Its developer experience and documentation are strong, but Hetzner is difficult to match on raw European price-to-resource value. Akamai Cloud makes more sense when broader global reach and integration with edge services matter more than the lowest monthly cost.

Hetzner does not try to be a hyperscaler. AWS, Microsoft Azure, and Google Cloud offer far more managed services, compliance tooling, regions, and enterprise integrations, but with greater complexity and usually a higher cost for straightforward virtual machines. Hetzner's narrower approach is an advantage when the requirement is simply a well-priced Linux server with solid networking and self-service controls.

For experienced users deploying in Europe, Hetzner is one of the strongest VPS values available. The important qualifications are equally clear: choose the correct shared or dedicated CPU class, budget for IPv4 and backups, complete the verification process, configure the firewall yourself, and treat the server as infrastructure you are responsible for operating.

*For more like this, we've tested the*
*best VPS hosting*
*and the*
*best web hosting platforms*
*.*
