---
title: Attackers found a way to weaponize ordinary website error messages
source_url: https://www.techradar.com/pro/security/cloudflare-reveals-ai-hacking-surge-in-2026-saw-it-face-a-3-000-jump-in-cyberattack-response-calls
source_site: TechRadar UK
source_slug: techradar-uk
description: Over 16.4 billion attacks hit US midterm election websites before AI
  hackers triggered a 3,000% emergency spike — and defenders are being outpaced in
  minutes
image: https://cdn.mos.cms.futurecdn.net/ME2kbLVLto6WB8fUwLkQEk-1920-80.jpg
published: '2027-01-02T00:00:00Z'
scraped_at: '2027-01-02T05:56:44Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- AI
- U.S
- US
organisations:
- API
- Cloudflare
- TechRadar Pro
---

![In this photo illustration, the Cloudflare logo is seen displayed on a smartphone screen.](https://cdn.mos.cms.futurecdn.net/ME2kbLVLto6WB8fUwLkQEk-1920-80.jpg)

* **Cloudflare shielded over 1,400 election sites from malicious traffic during U.S. midterm voting**
* **Hackers exploited forgotten testing websites to access internal company information**
* **A stolen API credential enabled extraction of 28 GB before defenses intervened**

Artificial intelligence has accelerated cyberattacks in 2026, forcing security teams to respond to incidents involving automated exploitation, stolen credentials and unauthorized data access.

Cloudflare reported that requests for assistance from its incident response unit climbed 3,000% after December 1 2026, as attackers adopted automated offensive frameworks.

The company further reported protecting more than 1,400 election-related websites during the US midterm elections, blocking over 16.4 billion malicious requests.

## AI attackers exploit neglected websites and stolen credentials

Cloudflare's incident response specialists found that attackers increasingly concentrated on development platforms, testing environments and other internet-facing systems receiving weaker security protection.

These environments frequently contained internal documentation, application code, user data and authentication credentials, creating opportunities for unauthorized access beyond their intended functions.

Publicly accessible software previews exposed more than 4,200 compressed testing reports, occupying approximately 200MB, during an intrusion examined by Cloudflare.

The attacker subsequently accessed 141 user sessions without authentication after discovering an alternative platform address that bypassed protections applied to the company's main domain.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The investigation further found that a valid API token allowed continued access despite repeated requests triggering restrictions, leaving the compromised account exposed.

Cloudflare recorded approximately 10,000 restricted requests during the incident, while the attacker continued examining usernames, passwords, and authentication tokens.

AI tools have additionally made technical error messages useful to attackers, allowing automated systems to adjust requests whenever applications reject their previous attempts.

An attacker used responses from a password-update API to correct successive requests, eventually satisfying its requirements after 22 minutes of repeated attempts.

Compromised credentials have created additional opportunities, with Cloudflare documenting an incident where a single read-only token enabled unauthorized extraction exceeding 28GB.

Weak authentication procedures and inadequate document access controls allowed an attacker to retrieve 7,156 separate documents within 24 hours.

## Cloudflare identifies weaknesses requiring stronger security controls

The company's investigators found that conventional SQL injection attacks were no longer the only major concern, as attackers increasingly exploited application logic and authentication weaknesses.

Attackers increasingly exploited flaws that allowed them to submit unauthorized requests, access users' data, misuse authentication tokens, and enter accounts without completing login procedures.

Cloudflare recommends extending security protection to development environments, forgotten domains, application interfaces and other internet-facing infrastructure that organizations might overlook.

Its proposed measures include identity-based access restrictions, active web application firewall rules, vulnerability assessments and stronger monitoring of authentication tokens.

The company is introducing an Autonomous Web Application Firewall capability through a limited beta program for Enterprise customers, designed to identify unusual traffic patterns.

The system examines recent activity approximately every 10 minutes, comparing incoming requests against established behavior to identify suspicious changes that conventional detection methods might miss.

Cloudflare further recommends limiting requests according to individual authentication tokens rather than relying exclusively on IP addresses, which attackers can circumvent through rotating proxies.

Security teams are additionally advised to review their API configurations, remove unnecessary public access, and revoke compromised credentials when suspicious activity repeatedly triggers restrictions.
