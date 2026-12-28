---
title: '''We cannot confirm precisely what data was present'': Mistral reveals security
  incident hit AI ''vibe'' sandboxes'
source_url: https://www.techradar.com/pro/security/we-cannot-confirm-precisely-what-data-was-present-mistral-reveals-security-incident-hit-ai-vibe-sandboxes
source_site: TechRadar UK
source_slug: techradar-uk
description: If you used Vibe in November 2026, make sure to rotate your logins
image: https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-2560-80.jpg
published: '2026-12-28T00:00:00Z'
scraped_at: '2026-12-28T22:23:56Z'
categories:
- Technology & Software
people:
- Mistral
locations: []
organisations:
- AFP
- AI
- Agence France-Presse
- ChatGPT
- Cyberattaque.org
- Mistral
- TechRadar Pro
- Vibe
---

![A robot standing thoughtfully in front of a giant digital display with code on it](https://cdn.mos.cms.futurecdn.net/PAztEScphfxGJfYno5NjrL-1920-80.jpg)

* **Mistral confirms a cyberattack affecting customer AI sandboxes created on November 3 and 4 2026**
* **Potentially exposed data includes source code, documents, AI conversations, and sensitive credentials**
* **Mistral contained the breach and urged affected customers to rotate credentials and review activity logs**

French AI company Mistral has confirmed suffering a cyberattack last month in which it, most likely, lost some customer sensitive data - although which data exactly, from whom, and how much of it, remains unknown.

Mistral offers an AI agent called Vibe, which comes with two key services: Vibe Work (something like ChatGPT agents that can research topics, prepare reports, analyze documents, or draft emails), and Vibe Code, an AI coding assistant that helps with building websites and apps, writing or modifying code, fixing bugs, running tests, and such.

The agent itself works in a sandbox - an isolated computer environment where the agent can execute code, access files, or run commands without exposing local files and systems to potentially harmful operations.

## Data potentially exposed

Now, according to local French outlet Cyberattaque.org, the company started notifying affected customers of the breach on December 24 2026. In the notice, it said the unidentified attackers accessed some of the sandboxes used by its customers and accessed whatever files they uploaded as part of their work.

Only the sandboxes created on November 3 and 4 were exposed, the company stressed, adding that everything else - including data shared after November 4 - is safe.

“We cannot precisely confirm what data was present in each sandbox or what was actually copied,” the company said, according to a machine-translated notice.

“Depending on the usage and configurations of the users concerned, the information potentially exposed includes:

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

- The source code of projects hosted on GitHub

- Files and documents filed on Vibe

- The content and history of sessions with artificial intelligence

- Personal or professional information contained in these exchanges

- Identifiers, API keys, authentication tokens, and other computer secrets that may be stored in compromised environments.”

It seems Mistral doesn’t know exactly how many customers were exposed this way, or how much of their data was picked up by the attackers.

However, saying credentials might have been exposed makes this attack more dangerous than usual. API keys, authentication tokens, and “other computer secrets” having been stolen could mean whoever took them could access the victims’ IT systems and thus escalate this attack far beyond Mistral’s own environment.

The company told Agence France-Presse (AFP) the attack was contained “within a few hours” and added that it revoked the stolen system credentials, decommissioned all affected sandbox environments and took additional steps to secure and strengthen its platform.

## What to do if you're a Vibe user

Mistral stressed that an independent investigation had been conducted with the relevant authorities, but did not say if the intrusion resulted from a vulnerability in its sandbox infrastructure, compromised internal credentials, or other security weaknesses.

The company has not publicly attributed the attack to any known hacking group, but it did urge its customers to revoke and rotate all credentials and secrets and to investigate their logs for any signs of unusual activity.

Unfortunately, it’s been more than 50 days between when the attack was spotted, and when the company notified the victims. By now, the secrets have most likely traded hands more than once. Luckily enough, there is still no evidence of data misuse, and it has not yet surfaced for sale anywhere on the dark web.

If you’ve used Vibe on November 3 or 4, it would be wise to rotate all credentials even if there’s no evidence of theft. Replace API keys, GitHub access tokens, SSH keys, cloud service credentials, database passwords, and any other secrets that may have been accessible. Also, make sure to review GitHub, cloud, and other relevant audit logs for things like unexpected API calls, unauthorized repository changes, or deployments. Finally, make sure to double-check if exposed credentials were used to create new accounts, access tokens, or new privileged accounts.

*Via* * The Hacker News*

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
