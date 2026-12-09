---
title: Google patches flaw that exposed internal services to hackers
source_url: https://www.techradar.com/pro/security/google-patches-flaw-that-exposed-internal-services-to-hackers-through-python-code
source_site: TechRadar UK
source_slug: techradar-uk
description: By chaining multiple weaknesses, a researcher was able to trigger remote
  code execution on Google's infrastructure.
image: https://cdn.mos.cms.futurecdn.net/sqGgDPxHyGtqunPo56h9cL-2560-80.jpg
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-09T03:42:54Z'
categories:
- Technology & Software
people:
- Billy Mays
- Formbox
- Simon Koeck
locations: []
organisations:
- Cloud Storage
- Datastore
- Formbox
- Google App Engine
- Google Cloud
- Koeck
- RPC
- Stubby
- TechRadar Pro
---

![A pink triangle with a red exclamation mark inside on a blue digital landscape](https://cdn.mos.cms.futurecdn.net/sqGgDPxHyGtqunPo56h9cL-1920-80.jpg)

* **A researcher chained multiple flaws in Google’s internal Formbox service to achieve remote code execution on Google-owned infrastructure**
* **The exploit could have enabled access to cloud resources, internal services, and sensitive application data through overly permissive privileges**
* **Google patched the underlying vulnerability, and the researcher confirmed that the exploit chain no longer works**

An internal Google service contained a vulnerability which allowed malicious actors to run Python code directly on Google’s infrastructure, opening the doors to dozens of cloud services and internal systems. This is according to security researcher Simon Koeck, who recently wrote an in-depth analysis of his findings.

In his report, Koeck explains how he found the bug in Formbox, a Google service hosting simple web forms (for example newsletter sign-ups, or contact forms). By chaining multiple weaknesses together, Koeck was able to escalate a server-side template injection (SSTI) bug into a remote code execution (RCE) flaw directly on google.com.

As Koeck explained, he discovered a Content Security Policy (CSP) entry on ‘www.blog.youtube’ which allowed submissions to an endpoint under ‘services.google.com/fb/’. He later determined the endpoint belonged to Formbox, an application running on Google App Engine, which accepted unauthenticated submissions and processed user input as Django templates.

This essentially means that a specially crafted submission could force the app to run template instructions instead of simply displaying the submitted content.

## Working his way to Stubby

By exploiting this flaw, Koeck managed to access Python objects that the application is allowed to use. He was also able to read server files and eventually pull authentication tokens for Google’s Datastore service. The same access allowed him to read information about other stored forms, their configurations and settings.

Formbox uses a specific Python function to process certain definitions, the researcher then says, adding that a threat actor with Datastore write access could insert Python code that would execute when the application loaded a form. He even created a temporary form to run code and steal information about the underlying server, including its process ID, hostname, and Python version.

The researcher also discovered that the compromised service account had 58 permissions in Google's google-formbox project, meaning it had access to a lot of Google Cloud services, including Datastore, Cloud Storage, Cloud SQL, Kubernetes secrets, Artifact Registry, deployment services, and service-account operations. In other words, the vulnerability was a lot more serious than your typical website compromise.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

As the late and great Billy Mays would say: But wait, there’s more. Koeck found another, perhaps even bigger issue: Formbox was a first-party Google deployment, which means running code inside it could allow threat actors to interact with Google’s internal RPC infrastructure, Stubby.

## Accessing internal Google systems

"That’s the real impact of code execution here: code running inside Formbox could potentially call internal Google services directly, beyond anything the service account’s Cloud permissions allow," Koeck said. In theory, an attacker could reach not just Google cloud services, but also internal Google systems, as well.

He didn’t dare try, though: "I stopped at the proof above and didn’t make any Stubby calls, so I can’t say which internal services this instance could reach."

The entire attack chain included multiple weaknesses: unsafe template rendering, excessive access to Python objects, executing stored data, and overly broad credentials, it was explained.

Google has since fixed the initial template injection flaw, Koeck confirmed. Formbox now treats submitted answers as plain text on both `services.google.com` and `www.google.com`, preventing user input from being interpreted as Django template instructions. As the initial hole is now plugged, the rest of the exploit is impossible to pull off.

Koeck tested the fix and confirmed it to be working. In his report, he said he submitted the same template expressions that previously triggered the vulnerability, but this time Formbox returned them as ordinary text, instead of evaluating them. His custom payload was also returned unprocessed, which confirmed Google had closed both routes through which submitted content could have been interpreted as executables.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
