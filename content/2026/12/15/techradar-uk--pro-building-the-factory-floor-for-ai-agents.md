---
title: Building the factory floor for AI agents
source_url: https://www.techradar.com/pro/building-the-factory-floor-for-ai-agents
source_site: TechRadar UK
source_slug: techradar-uk
description: Open infrastructure gives enterprises control over increasingly autonomous
  AI
image: https://cdn.mos.cms.futurecdn.net/9WT9t3hZhDVD84bF8rSypL-2560-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-15T12:00:16Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Agentic AI
locations:
- AI
organisations:
- AI
- Future plc
- Kubernetes
- MCP
- Machine Learning Operations
- SUSE
- TechRadar Pro
- TechRadarPro
---

![A line of robots typing at computers](https://cdn.mos.cms.futurecdn.net/9WT9t3hZhDVD84bF8rSypL-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

AI agents are still big news, but at the moment, not for the reasons most people would prefer. Examples of frontier models, i.e., the most advanced iterations of the technology, going rogue, have been all over the media for several weeks. These problems have been predicted since agents burst onto the scene a couple of years ago, but to see real cases has brought the challenges associated with autonomous AI into much sharper focus.

The July 2026 Hugging Face security incident, in which autonomous agents breached remote production infrastructure at machine speed, provided a stark, real-world demonstration of this reality, and how the entire IT security landscape is being shaken up.

VP & General Manager, AI at SUSE.

As agents become even more capable, they may pursue an outcome through several steps and interact with connected systems in ways that are difficult to predict fully. This makes it especially important to establish clear and strict boundaries around their access and operation before they are deployed more widely.

No plant manager would put powerful autonomous machinery onto the factory floor without first marking out the safety zones, fitting the emergency stops and wiring it into a reliable power supply. AI agents deserve the same discipline.

Businesses everywhere will be watching developments very closely, particularly those already considering how AI agents might be used in their own operations, or have moved into the deployment phase. But behind the headlines, agents also represent a huge automation opportunity; the challenge is creating the conditions to use them safely and scale them with confidence.

But how did we get here? To understand where we are going, it helps to look at how rapidly enterprise AI has evolved through three distinct phases:

1. Generative AI (Inference): Early projects connected externally hosted Large Language Models (LLMs) to narrow use cases like basic chatbots or Retrieval‑Augmented Generation (RAG) via APIs. These were easier to contain due to limited access to internal systems and relatively constrained model capabilities.
2. Machine Learning Operations (MLOps) & Model Building: Organizations quickly progressed to building, fine-tuning, and distilling open-weight models internally to protect corporate context, domain expertise, and access to their intelligence.
3. Agentic AI: Today, we have entered the agentic era. AI is no longer passive and restricted to content generation; agents autonomously reason, infer, interact with software applications, and take multi-step actions across enterprise workflows and infrastructure.

As the next frontier, agentic systems promise to deliver immense operational intelligence, freeing human teams for high-value innovation and offering advanced capabilities, such as driving rapid, automated defense, from vulnerability patching to real-time intrusion detection.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

As we’ve seen of late, because an agent can act across distributed systems (even if it hasn’t been instructed to), the consequences of an error or inappropriate access can very easily extend beyond a single application. This makes it very important to control how AI workloads are deployed and the information they can access.

## Consistency and control

For organizations pursuing agentic strategies, what’s required is the AI equivalent of a well-designed factory floor: an underlying foundation that can support AI workloads consistently as they move from exploratory projects into operational use.

The core objective is to provide a consistent set of controls beneath those workloads, even when they run in different locations and deployment footprints, including right out to the edge, where the data is generated and low-latency inference is mandatory. The platform layer can be standardized while allowing the business to choose the models and tools that suit each use case, giving organizations a more dependable basis for introducing new AI use cases and retaining control over how they operate.

So how can this be achieved? Rather than inventing bespoke management tools for autonomous workloads, enterprise IT already possesses the ideal abstraction layer: cloud-native infrastructure. Think of it as the standardized power grid of the AI plant: Kubernetes provides a battle-tested, open management plane capable of orchestrating complex agentic workloads across fragmented footprints.

By decoupling operational governance from the underlying bare metal or cloud provider, organizations can standardize deployments, enforce uniform policies, and retain control whether workloads run in a core data center or at a remote industrial site.

Looking ahead, the underlying infrastructure must also evolve to support multi-agent orchestration, strict policy enforcement and security guardrails, Model Context Protocol (MCP) gateways, and human-in-the-loop management. These are the safety switches and interlocks of the AI factory floor, ensuring autonomous capabilities remain safely bounded without slowing the production line.

## The sovereignty question

This matters for more than day-to-day operations; it is also increasingly a question of digital sovereignty, which has shot up the order of priorities in the last few years. As far as AI workloads are concerned, sovereignty means retaining meaningful control over where they run and where sensitive information is processed. It also means being able to determine which models can access proprietary data.

Crucially, digital sovereignty should not be viewed as an all-or-nothing binary, but rather as a spectrum spanning silicon, operating systems, AI frameworks, and operational runtime. Instead of pursuing impossible technological isolation, sovereign AI is ultimately about operational resilience, giving organizations the flexibility to choose transparent, best-in-class capabilities across the stack while keeping data strictly within their defined jurisdiction.

There are important details to consider, such as the fact that some workloads may need to remain in a tightly controlled environment because of regulatory obligations or the sensitivity of the information involved. These considerations are becoming more prominent as organizations interpret requirements under the GDPR, the EU AI Act, and other regional legislation.

In practice, this means supporting AI workloads across diverse operational realities, including fully air-gapped environments isolated from public clouds. When autonomous agents operate at machine speed, relying on opaque commercial APIs or perimeter-based firewalls is no longer viable.

True digital sovereignty is about visibility and containment, much like the guarded cells that surround robots on a production line: running transparent, open architectures that allow security teams to inspect agent interactions, enforce human-in-the-loop controls, and remediate anomalous behavior the instant it occurs.

As frontier models evolve from assistive tools into fully autonomous operators, competitive advantage will not come down to who has access to the smartest model. Just as the most productive manufacturers are defined less by any single machine than by how well their plants are designed, the winners will be the organizations that build the safest, most dependable factory floor for their agents: clearly marked containment zones, reliable safety switches and a standardized power grid that keeps everything running without catastrophic failure.

By investing in resilient, open infrastructure today, enterprise leaders can give autonomous agents the freedom to innovate without handing over the keys to the plant.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
