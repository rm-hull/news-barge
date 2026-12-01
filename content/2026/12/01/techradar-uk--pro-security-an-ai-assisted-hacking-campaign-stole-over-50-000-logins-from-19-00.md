---
title: An AI-assisted hacking campaign stole over 50,000 logins from 19,000 servers
  in 10 days
source_url: https://www.techradar.com/pro/security/an-ai-assisted-hacking-campaign-stole-over-50-000-logins-from-19-000-servers-in-10-days
source_site: TechRadar UK
source_slug: techradar-uk
description: Most of it was paid for by the victims, too
image: https://cdn.mos.cms.futurecdn.net/SLmgkMJuz3NYNoquuEJf8R-2560-80.png
published: '2026-12-01T00:00:00Z'
scraped_at: '2026-12-01T19:41:40Z'
categories:
- Technology & Software
- Business & Entrepreneurship
- Personal Finance & Investing
people: []
locations:
- Telegram
organisations:
- AWS
- Azure AI Foundry
- Claude Code
- CloudSEK
- Cloudflare
- Google Cloud
- Google Gemini
- Groq
- Microsoft Azure
- OpenAI Codex
- OpenRouter
- PayPal
- PostgreSQL
- Razorpay
- Redis
- Slack, Telegram
- Stripe
- TechRadar Pro
- Vercel
---

![A close-up of a person’s finger hovering over a glowing, futuristic biometric scanner.](https://cdn.mos.cms.futurecdn.net/SLmgkMJuz3NYNoquuEJf8R-1920-80.png)

* **Attackers exploited the React2Shell vulnerability to compromise thousands of servers and steal more than 50,000 credentials in just ten days**
* **Stolen secrets included access to AI platforms, cloud services, databases, payment systems, DevOps tools, and communication platforms**
* **Researchers say the operation used AI to automate target discovery, credential validation, and prioritization, effectively funding itself through hijacked cloud and AI accounts**

In just ten days, cybercriminals broke into more than 19,000 servers and stole more than 50,000 credentials, including passwords for AI platforms, cloud infrastructure, payment systems, corporate databases, and even cryptocurrency services.

A report from cybersecurity researchers CloudSEK found the campaign, which they named React2Keys, was paid for by the victims themselves after an unidentified threat actor took aim at servers vulnerable to React2Shell (CVE-2025-55182), a critical (10/10) unauthenticated remote code execution (RCE) vulnerability in React Server Components.

They used AI to set up an automated credential-harvesting operation, in which the agents were tasked with surfacing targets, stealing the credentials, checking to see if they work, and then ranking them according to their estimated value on the black market.

## Who is paying for the mess?

In a nutshell, the attack played out like this: the threat actors were monitoring public Certificate Transparency logs for the issuance of digital security certificates. That way they were able to spot newly deployed applications. Once spotted, they would scan the apps to see if they were vulnerable to React2Shell and if it were the case, used the flaw to access sensitive information stored within the environment.

Once inside, the threat actors extended their reach to connected cloud services, corporate databases, private source code depositories, and secrets management platforms.

Many of the stolen credentials granted access to paid Claude Code, OpenAI Codex, Google Gemini, OpenRouter, and Azure AI Foundry accounts which the attackers then used to propagate the campaign further. Stolen cloud credentials were also used to pay for additional servers and to deploy scanning infrastructure.

In other words, cybercriminals hijacked people’s cloud and AI subscriptions and spent their money to steal even more passwords.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The entire campaign lasted just ten days, starting on November 9 2026 and concluding on November 19. In that window, the attackers grabbed:

* 20,636 application secrets, including application-specific tokens and keys.
* 9,581 authentication credentials, including session secrets and OAuth tokens.
* 7,778 database credentials, associated with services such as PostgreSQL, MySQL, MongoDB and Redis.
* 7,777 cloud credentials, associated with AWS, Microsoft Azure, Google Cloud, Cloudflare and Vercel.
* 3,100 communication platform credentials, including those associated with Slack, Telegram, Twilio and email services.
* 2,989 AI-related credentials, associated with platforms including OpenAI, Anthropic, Google Gemini and Groq.
* 2,091 payment credentials, associated with services such as Stripe, Razorpay and PayPal.
* 166 DevOps credentials, associated with GitHub, GitLab and npm.

## Labeling stolen data

CloudSEK found all this after recovering a 1.9-million-line data exfiltration log, as well as an attacker toolkit with more than 900,000 files. They also found stolen data neatly sorted in folders and uncovered more than 1.48 million additional target entries.

Communication infrastructure was targeted, as well. The researchers uncovered nine active Telegram bot tokens, eight of which were actually victim bots hijacked to do the attackers’ bidding. Only one bot actually belonged to the threat actor.

After harvesting all of the above, the AI bots went to work, sorting the information based on their functionality and potential financial value. It was split into seven categories, based on their operational status, activity, number of available credits, usage restrictions, and more. Functional AI credentials with no remaining credits were also retained, in case the victim restocks.

While patching React Server Components and Next.js installations is a must, in order to remain secure, those who were already compromised will need to do more than that. According to CloudSEK, victims need to revoke and rotate AI, cloud, database, payment, and other service credentials, investigate the systems for unauthorized access, review cloud infrastructure and AI usage logs, isolate application secrets, and restrict access privileges.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
