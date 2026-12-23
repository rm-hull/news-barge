---
title: HostGator VPS review
source_url: https://www.techradar.com/pro/website-hosting/hostgator-vps-review
source_site: TechRadar UK
source_slug: techradar-uk
description: Strong CPU scaling, generous storage and competitive renewal pricing
  make HostGator’s Snappy 4000 a capable choice for Linux users
image: https://cdn.mos.cms.futurecdn.net/97NivQhrVbJNst6eqSBhNZ-1920-80.png
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:37:56Z'
categories:
- Technology & Software
people:
- Dify
- HostGator
- Ollama
locations:
- HostGator
- Loading
- Milan
- OpenVZ
- Seattle
organisations:
- 6GiB
- AI Tooling
- AlmaLinux
- Amazon S3
- Apache
- CPU
- CloudPanel
- Coolify
- Debian
- DigitalOcean Spaces
- Docker, Portainer
- DreamHost
- Dropbox
- Fastweb
- Fedora
- GPU
- GTmetrix
- Google Drive
- HTTP
- HostGator
- HostGator’s Reimage
- IPv4
- InMotion Hosting
- LAMP
- LEMP
- LTS
- MySQL
- NVMe
- Open Console
- Open WebUI
- PHP-FPM
- Plain OS
- Portal
- PowerShell
- RAM
- Remote Backup
- Rocky Linux
- SSH Keys
- Sysbench
- TechRadar Pro
- Ubuntu
- VNC
- VPS
- Varnish
- Wasabi
- WordPress
---

### TechRadar Verdict

HostGator’s Snappy 4000 is a strong, sensibly priced KVM VPS for Linux users who are happy to manage their own server. Its four vCPUs, 8GB of RAM and 200GB of NVMe storage proved their worth, and CPU performance impressed, with Sysbench throughput nearly quadrupling from one thread to four. Fast sequential writes, a 1.4-second Largest Contentful Paint on our WordPress homepage and 6GiB of memory free for applications under CloudPanel round out a capable package. Uneven download speeds and the lack of backups and snapshots hold it back, but the hardware and renewal price still make it easy to recommend.

#### Reasons to buy

* +

  Excellent CPU scaling across four vCPUs
* +

  Full KVM virtualization and 200GB of NVMe storage
* +

  Six Linux distributions and 43 application templates
* +

  Useful VNC recovery console and straightforward SSH key management
* +

  Competitive monthly renewal rate

#### Reasons to avoid

* -

  No automatic backups or manual snapshots included
* -

  Wide variation in download speeds across three tests
* -

  Portal incorrectly reported a failed server rebuild
* -

  Monthly plans excluded from the 30-day money-back guarantee

Why you can trust TechRadar We spend hours testing every product or service we review, so you can be sure you're buying the best. Find out more about how we test.

HostGator sells managed and self-managed virtual private servers alongside its shared, WordPress and dedicated hosting. Its self-managed range starts with a single virtual CPU and 2GB of RAM and extends to eight vCPUs and 16GB. All four plans include root access, one dedicated IP address and unmetered bandwidth, subject to HostGator’s usage policy. The number after NVMe indicates the amount of RAM in gigabytes.

HostGator recommended Snappy 4000 (NVMe 8) on its pricing page. It matches the four vCPUs and 8GB of RAM we tested on InMotion Hosting’s entry-level self-managed VPS. It is also the least expensive HostGator plan that meets the company’s recommended specifications for CloudPanel.

All our benchmarks, including the WordPress test, ran on a clean Ubuntu installation. We then swapped it for HostGator’s CloudPanel image to assess setup, management tools and memory use. In either configuration, responsibility for software updates, security and recovery rests firmly with the customer.

## Hostgator VPS: Plans & pricing

![Testing out HostGator&#039;s VPS offering](https://cdn.mos.cms.futurecdn.net/WGES72pz9bcVtzhueqqhEf-1002-80.png)

We bought Snappy 4000 for $24.99 without cPanel or paid extras. At the $28.99 monthly renewal rate, a further year would cost $347.88. The two-year offer worked out to $17.99 a month, or $431.76 upfront. At the advertised renewal rate of $21.99 a month, another two years would cost $527.76. The longer terms lower the headline rate, but they also demand a much larger commitment.

HostGator’s four-plan comparison showed Snappy 1000 at $6.99 a month in December 2026, renewing at $7.99. That buys one vCPU, 2GB of RAM and 50GB of NVMe storage. The two-year configurator showed $5.99 for the same entry plan that day. The other three introductory prices matched.

Snappy 2000 doubled the entry allocation to two vCPUs, 4GB of RAM and 100GB of storage for $9.99 a month, renewing at $12.99. Moving up to our Snappy 4000 doubled all three again for another $8 a month at the introductory rate. Snappy 8000 offered eight vCPUs, 16GB of RAM and 450GB of storage for $34.99 a month, rising to $42.99.

For a small WordPress site with a local database, we would choose Snappy 2000. An extra $3 a month over the advertised entry price buys a second vCPU and twice the memory. The Upgrade link beside the plan name lets you increase CPU, RAM and storage later. HostGator says you keep your IP address and data.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

HostGator’s refund policy excludes monthly subscriptions from its 30-day money-back guarantee. That is worth knowing before you treat a monthly plan as a risk-free trial.

All four plans advertise free migration. Both servers must use cPanel and the new order must cover at least 12 months. You have 30 days from purchase to request the transfer. Our monthly Ubuntu order without cPanel fell outside the offer. Free migration, in other words, comes with conditions that are easy to miss.

## Hostgator VPS: Features & configuration

![Testing out HostGator&#039;s VPS offering](https://cdn.mos.cms.futurecdn.net/W6HcQkCY3cLAeqYAinvtme-1073-80.png)

Ubuntu reported an AMD EPYC 9J45 processor, four virtual CPUs and KVM full virtualization. The guest runs its own Linux kernel, a useful distinction from the OpenVZ container we tested at InMotion, where several customers share the host kernel. Thus, administrators who need to load a particular kernel module should have more freedom with HostGator.

Support told us we had guaranteed access to four vCPUs and that other customers could share the physical processors. We found no commitment to reserve four physical cores exclusively for our VPS.

HostGator’s VPS terms limit the 15-minute load average to twice the number of allocated cores. On Snappy 4000 that works out to eight. Linux counts tasks running or waiting for CPU time and those in uninterruptible sleep, often while waiting for disk I/O. A backlog of storage requests can therefore push the load average up even when the CPU graph shows spare capacity.

Ubuntu 24.04.5 LTS reported 7.8GiB of RAM, with 387MiB used, 7.4GiB available and no swap configured. The main ext4 file system had about 192GiB free. Apache was absent, so we installed it along with PHP 8.3 and MariaDB 10.11 before creating a database and installing WordPress. We used the public IP address for the external WordPress test.

HostGator lets you choose a data center and provides SSH and API access across the range. We used the Reimage button on the server overview to explore the software options. The Plain OS tab offered AlmaLinux, CentOS, Debian, Fedora, Rocky Linux and Ubuntu. There was no Windows Server option.

The Applications tab listed 43 templates, from LAMP, LEMP, Docker, Portainer and Coolify to control panels such as cPanel, CloudPanel and HestiaCP. We found n8n for workflow automation, Moodle for online courses, Odoo for business applications and Magento and WooCommerce for stores. WordPress came in standard and OpenLiteSpeed versions.

Ollama, Dify and Open WebUI also made the list. HostGator’s self-managed plans lack dedicated GPUs, so local models rely on the CPU. The separate AI Tooling tab offered access to several models through a common API with paid credits. Our balance started at zero. The choice is broad, but a template cannot make up for the missing GPU.

For CloudPanel, HostGator lists a minimum of two vCPUs, 2GB of RAM and 20GB of storage. That rules out Snappy 1000 on CPU count alone. Snappy 2000 clears the minimum, while HostGator’s recommended configuration matches Snappy 4000 exactly.

With CloudPanel installed on Ubuntu 24.04.4 LTS, the system used 1.7GiB of RAM before we added any sites. That is around 1.3GiB more than the original clean installation, including the panel’s supporting services. We had 6GiB available and all 2GiB of the newly configured swap space was unused.

## Hostgator VPS: Interface & ease of use

![Testing out HostGator&#039;s VPS offering](https://cdn.mos.cms.futurecdn.net/LB35xUKrqb7uHNt5bHtYye-1200-80.png)

The My Plans page displays server status, disk use, the operating system and a public IP address you can copy with one click. You can reboot the server, power it off or open a terminal from the same screen. Manage repeats much of that information, adding a Reimage button and tabs for licenses, server access, SSH keys and AI tools. The layout is easy to follow, although a persistent banner advertising AI services is an unwelcome use of space on the longer configuration screens.

We generated an Ed25519 key pair in Windows PowerShell, added the public key under SSH Keys and connected as root without typing a server password. The Access tab also offers two browser tools. The SSH terminal supports copying and pasting, while the VNC recovery console provides access independently of SSH.

After the rebuild, our SSH client warned that the same IP address was presenting a different host key. We clicked Open Console, signed in through VNC and verified the fingerprint displayed in PowerShell against the one on the server before updating the saved entry on our PC. As promised in the portal, our authorized key survived the rebuild. We logged in with the same private key. The process worked, though it assumes you understand why a changed host key matters.

HostGator could make the first CloudPanel login easier. The console welcome screen displayed the address, but we had to consult HostGator’s setup instructions to find the administrator credentials in a file under the root user’s home directory. A direct link from the server overview would have saved us a trip to the knowledge base. It is a small omission, but an unnecessary one.

CloudPanel 2.5.4 displayed graphs for CPU, memory, disk usage and load average. Its Services page offered individual restart controls for MySQL, NGINX, Redis, Varnish and ten versions of PHP-FPM. This is particularly handy on a server hosting sites with different PHP requirements, as you can restart the relevant service without disturbing sites using another version.

To add another WordPress site, use CloudPanel’s Add Site screen. It offers WordPress, PHP, Node.js, static HTML, Python and a reverse proxy. Selecting WordPress from HostGator’s Reimage menu instead would wipe the existing installation. The distinction is worth remembering.

## Hostgator VPS: Performance

![Testing out HostGator&#039;s VPS offering](https://cdn.mos.cms.futurecdn.net/JnwQ7FxUPQ8Ur7Ciz4HEQf-970-80.png)

We ran Sysbench 1.0.20 with a prime number limit of 20,000. A single thread produced 1,885 events per second over ten seconds, while four threads managed 7,517, a 3.99-fold increase. Extending the four-thread test to a minute returned 7,548 events per second. That is excellent scaling for short jobs you can divide among several workers. It is not, however, proof of sustained capacity: even the longer run covered just one minute of HostGator’s 15-minute load measurement period.

We tested storage with fio, using direct I/O, a 4GiB file and a queue depth of 32. Sequential writes in 1MiB blocks averaged 2,932MiB/s over 30 seconds. Reads reached an extraordinary 29.3GiB/s. The small test file and virtual disk make caching a likely explanation, so we would put little weight on that figure when estimating how quickly the server could read a large database.

With 4KiB blocks and a mix of 70% reads and 30% writes, fio recorded about 98,900 random reads and 42,300 random writes per second. Average latency was 0.21ms for reads and 0.26ms for writes at the same queue depth.

Network performance was less predictable. Three speedtest-cli runs from our VPS to the same Fastweb endpoint in Milan produced downloads of 415Mbps, 1.21Gbps and 2.93Gbps. Ping times stayed between 11.8ms and 14ms, and uploads varied much less, ranging from 739Mbps to 940Mbps with a median of 867Mbps. With a sevenfold spread, the median of 1.21Gbps is a more useful guide to this route than the flattering peak.

Our WordPress site used the default theme on Apache 2.4.58, PHP 8.3 and MariaDB 10.11, without a caching plugin or CDN. A single GTmetrix run from Seattle earned an A, with 91% performance and 94% structure. First Contentful Paint took 1.3 seconds and Largest Contentful Paint followed at 1.4 seconds. Total Blocking Time and Cumulative Layout Shift were both zero. These are respectable results for a clean site, but they say little about how a busy store would behave.

The 765ms time to first byte looked sluggish for such a simple site. GTmetrix attributed 160ms to redirection, 408ms to connecting and 197ms to the backend. We also requested the homepage five times over the VPS’s loopback interface with curl, preserving the HTTP Host header. All five returned HTTP 200. Time to first byte ranged from 33ms to 42ms and averaged 36ms. Those local requests skipped the external network and redirect, suggesting that the server itself was not the main cause of the delay. Before choosing a data center, test from the regions where most of your visitors live.

The page finished loading in 3.1 seconds despite making only 11 requests. Fonts accounted for 394KB of the 438KB transferred, or about 90%. We would review the redirect and reduce the font download before spending more on a larger VPS.

HostGator advertises a 99.99% uptime guarantee on the VPS page and lists a network guarantee in its hosting comparison chart. It is still worth monitoring your site separately, since a database failure can take it offline while the network remains available.

## Hostgator VPS: Management, security & backups

![Testing out HostGator&#039;s VPS offering](https://cdn.mos.cms.futurecdn.net/xREYbMcbEPSAg8bE6yoF6f-1106-80.png)

HostGator includes network-level DDoS protection. Customers handle operating system patches, application updates, database security and firewall configuration. CloudPanel made the last task easier with a graphical rule editor for IPv4 and IPv6. The default rules allowed connections from any address to SSH and the panel’s administration port as well as HTTP and HTTPS. That is a permissive starting point. We would restrict administrative access to trusted addresses where practical. The panel also offers HTTP Basic Authentication as an extra login step.

The biggest omission is a quick way to restore the whole server. Support confirmed that our subscription included neither automatic backups nor manual snapshots. HostGator warned that replacing the server image would permanently erase the existing data and settings and required us to type “reimage” to proceed. A temporary snapshot would be particularly useful before a major upgrade or a change to a working configuration. Without one, a mistake could be far harder to undo.

CloudPanel’s Remote Backup menu offered Amazon S3, Wasabi, DigitalOcean Spaces, Dropbox, Google Drive, SFTP and a custom Rclone configuration. Selecting Google Drive brought up fields for an email address, service account and destination directory. We could schedule backups every three, six or 12 hours or daily, exclude selected files and retain copies for 3, 7, 14, 21 or 30 days.

We inspected the settings without connecting a storage account or testing a restore. You will need to provide the storage and keep a record of the server configuration so you can recreate the environment before restoring your sites. Until a restore has been tested, a backup schedule should not be mistaken for a recovery plan.

## Hostgator VPS: Support

HostGator’s scope of support leaves backups, DNS changes and SSH troubleshooting to self-managed customers, even if they pay for a cPanel license. Our problem, however, was with HostGator’s own portal.

After we selected CloudPanel, the portal displayed “Re-imaging didn’t complete” and left the server status stuck on Loading for several minutes. Our first chat session was read-only. On the next attempt, the automated assistant connected us to an agent in seconds.

The fix was impressively quick. Within about a minute of our report, the agent had resynced the server and asked us to refresh the page. The status changed to Online, with CloudPanel on Ubuntu 24.04 listed as the new image. The agent then confirmed the installation, and we were able to log in and use CloudPanel without repeating it.

The advice on resource limits was less reliable. The agent initially told us there was no published CPU threshold for self-managed plans. We had to point out the load average provision in HostGator’s terms before the agent confirmed it applied to Snappy 4000, adding that consistently exceeding the limit could result in throttling.

## Hostgator VPS: Alternatives

Hostinger’s KVM 4 is the tempting choice for buyers who can prepay for two years. At $12.99 a month for the first 24 months, it matches Snappy 4000’s four vCPUs and 200GB of NVMe storage, doubles the RAM to 16GB and adds weekly backups. Renewal costs $28.99 a month for another 24 months. HostGator asks the same renewal rate on a monthly term, without tying you in for so long.

DreamHost’s Managed VPS takes a different approach, maintaining the operating system and handling daily backups for you. The price of that convenience is root and sudo access, so Snappy 4000 is the better fit if you need to make system-level changes.

InMotion Hosting’s entry VPS starts lower at $19.99 and includes two dedicated IPs, a free temporary snapshot and, in our tests, faster WordPress loading from Seattle. HostGator becomes cheaper by the second month, thanks to its $28.99 renewal against InMotion’s $36.99. It also gives you 40GB more storage, easier access to recovery tools and, in our experience, a quicker route to a technician.

HostGator’s Snappy 4000 delivered excellent CPU scaling, fast sequential writes and plenty of free memory under CloudPanel. With 200GB of NVMe storage and a competitive renewal price, it has the room and value to host several sites.

The compromises are uneven download speeds and the absence of backups and snapshots. For a capable Linux user who can arrange off-site protection, this is still a very good VPS. Anyone who wants the provider to look after the server should choose a managed service.

*For more like this, we've tested the*
*best VPS hosting*
*and the*
*best web hosting platforms*
*.*
