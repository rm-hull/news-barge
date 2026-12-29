---
title: Citrix confirms hackers hit its Endpoint Management service, stole sensitive
  data, including credentials and API keys
source_url: https://www.techradar.com/pro/security/citrix-confirms-hackers-hit-its-endpoint-management-service-stole-sensitive-data-including-credentials-and-api-keys
source_site: TechRadar UK
source_slug: techradar-uk
description: It's still not known exactly how many people are affected
image: https://cdn.mos.cms.futurecdn.net/oyKgE5jTrnx6fQA6dwPuCj-2560-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T17:13:50Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations: []
organisations:
- CEM
- Citrix Endpoint Management
- Cloud Software Group
- DEP
- Endpoint Management
- TechRadar Pro
- XenMobile Server
---

![Password recovery concept image showing man typing on a keyboard with an overlay imitating password recovery and data recovery principles](https://cdn.mos.cms.futurecdn.net/oyKgE5jTrnx6fQA6dwPuCj-1920-80.jpg)

* **Citrix confirms a cyberattack affecting its Endpoint Management cloud service**
* **Attackers exploited a critical Apache Axis vulnerability, potentially exposing customer credentials, tokens, and certificates**
* **Citrix rebuilt affected systems and urged customers to rotate credentials and apply security patches**

Citrix has warned customers to rotate some of their credentials, because they were most likely exposed in a cyberattack.

The cloud computing and virtualization company said that on Christmas Eve, unidentified threat actors managed to break into its Endpoint Management (CEM) cloud service, an enterprise platform organizations use to manage employee smartphones, tablets, computers, and other devices, all from a centralized console. It was previously called XenMobile.

Citrix revoked the attackers’ access, rebuilt the CEM cloud environment on new servers, rotated Citrix-managed secrets and notified affected customers, but not before the attackers managed to steal some sensitive data.

## Abusing a zero-day

In its data breach notice, Citrix said the incident affected “some CEM cloud customers” and the data they stored in CEM. Depending on the customer, the data can include usernames, email addresses, mobile phone numbers, device details (including location history), directory and gateway settings, credentials, tokens, certificates and keys configured in the service.

“We are treating every credential and key stored in the service for an affected customer as exposed, including values that were encrypted,” Citrix said.

Describing how the attack unfolded, Citrix said the attackers gained control of one of CEM cloud servers by exploiting a critical vulnerability in Apache Axis 1.x. Tracked as CVE-2026-90436 and given a severity score of 9.8/10 (critical), this vulnerability allows unauthenticated threat actors to remotely execute malicious code on vulnerable servers by sending specially crafted SOAP messages. It affects different products using the outdated software, including Citrix Endpoint Management and could allow attackers to compromise systems without logging in.

“From that server, the attacker reached other parts of the CEM cloud production environment, including service credentials, customer databases and backup data,” Citrix then explained, adding that right now there is no evidence of any other Citrix or Cloud Software Group products having been accessed.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The attack has also not been attributed to any particular, or known, threat actor groups.

## What Citrix did and what users should do

The company said the incident is now “contained” and added that the CEM cloud service is now “rebuilt and hardened, with ongoing monitoring.”

In response to the attack, the company removed the access the attacker used and blocked their network addresses, isolated the servers they worked from and preserved them for forensic analysis. Then, it rebuilt the service so that every CEM cloud customer runs on newly built servers and, finally, replaced all Citrix-managed credentials, keys and certificates that may have been exposed.

“We have fixed the cause of the incident and patched the CEM cloud service to remove the vulnerable component and issued a patch for XenMobile Server (an on-premises alternative to CEM cloud), as detailed in security bulletin CTX697472,” the company concluded. Since Citrix only released the patch yesterday, as part of its remediation efforts, it seems the attackers actually discovered, and used, a zero-day.

While it seems to have done its part, there are also steps customers can take to defend against potential attackers. In fact, Citrix said it “recommends them for every CEM cloud customer, whether or not we have contacted you.”

Those steps include rotating API keys and access tokens configured in CEM, including Apple VPP and DEP tokens, renewing or replacing certificates associated with CEM instances (such as APNs certificates), resetting the Active Directory and Microsoft Entre ID credentials provisioned to or through CEM (LDAP bind password, for example), changing the passwords set in device policies (Wi-Fi and VPN), reviewing the devices enrolled through CEM and the accounts provisioned through it.

Users running XenMobile Server on their own infrastructure were not at risk, Citrix said, but still recommended they install the patch.

*Via* * BleepingComputer*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
