---
title: 'From data to token: Rethinking compute and storage for edge AI'
source_url: https://www.techradar.com/pro/from-data-to-token-rethinking-compute-and-storage-for-edge-ai
source_site: TechRadar UK
source_slug: techradar-uk
description: Why efficient compute, memory and storage will define edge AI
image: https://cdn.mos.cms.futurecdn.net/YoQ7bF6XQjs33SMa72NcwK-2560-80.jpg
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-07T13:09:18Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- AI
- Arm
- Future plc
- Gartner
- TechRadar Pro
- TechRadarPro
---

![Light blue folders from a computer operating system on a dark blue background](https://cdn.mos.cms.futurecdn.net/YoQ7bF6XQjs33SMa72NcwK-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

As AI becomes more widely deployed, inference is becoming a continuous operational workload, with every interaction consuming compute, memory bandwidth and energy. Delivering useful intelligence efficiently, while balancing performance, power consumption and cost, is becoming an increasingly important competitive differentiator.

Larger AI models require more memory to run, while complex interactions demand that models retain more information as they generate responses. Supporting multiple users simultaneously adds further pressure, as each interaction requires its own memory resources. Together, these demands can limit how effectively a system uses its available processing power.

Senior Product Manager at Arm.

Sustained AI performance therefore depends on more than the processor alone. Working memory must have the capacity and bandwidth to supply the information models need during execution, while persistent storage must accommodate large models, AI assets and local knowledge. How efficiently data moves between these resources is critical to system performance, energy consumption and cost.

The scale of this challenge becomes clear when considering the emerging token economy. If one million devices each perform 20 AI interactions per day and generate 500 tokens per interaction, the result is 10 billion output tokens daily. At this scale, even small improvements in efficiency can have significant economic implications.

The key question for the industry is no longer how many tokens can be generated, but how efficiently and cost-effectively useful intelligence can be delivered.

## Why agents change the cost picture

The 10 billion token figure above is a straightforward scenario that treats every interaction as a single question and answer; however, the reality is that agents aren’t this straightforward.

Most agents plan, re-read previous results, and go back to their model, repeating this interaction until the task is complete, meaning one task involves multiple calls. And each of these has an associated cost. Gartner recently forecast that AI inference costs per agentic workflow will rise more than fivefold through 2028.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Similarly, repeated agentic interactions increase compute and memory traffic, while growing context and concurrent workloads place additional demands on working memory. Storage requirements depend on the workflow, particularly how data is accessed, cached and retained.

## Distributed AI enables the right workload in the right place

One step to striking this balance is focusing on how to run the right AI workloads in the right place and moving beyond the binary question of “cloud or edge?”

Different AI workloads have different requirements for performance, latency, privacy, power consumption, and cost, which means they should run at different layers of the computing stack.

Lightweight workloads such as always-on sensing, wake-word detection, and anomaly detection are best suited for low-power endpoint devices. AI assistants and multimodal experiences that require low latency and stronger privacy are better executed on high-performance edge devices such as smartphones, PCs, XR devices, and robots.

Similarly, industry-specific models and localized AI services can run on edge infrastructure. But large foundation models, complex reasoning workloads, training, and globally shared services remain best suited to the cloud.

Consider an on-device assistant that manages a user’s email and documents. In a balanced design, a compact model and a local index of the user’s files sit in storage, while the working context for the current task sits in memory.

What the agent learns about the user is written back to storage, so it remains when the device is switched off. Only the hardest requests, such as deep research across many sources, would then go to the cloud.

For battery-powered devices in particular, this balance becomes even more important. Delivering sophisticated AI experiences requires not just processing capability, but sustained performance within tight power and thermal constraints. Moving data between processing resources, or unnecessarily sending workloads to the cloud, can introduce additional latency and energy consumption.

Distributing AI workloads across devices, edge infrastructure and the cloud enables organizations to balance technical requirements with business priorities, while delivering more responsive, reliable and personalized AI experiences.

## Storage has become a critical building block for edge AI

As AI becomes more deeply embedded into everyday devices, storage is taking on a more active role in supporting intelligent experiences. Beyond holding applications and user data, it must support locally deployed AI models, knowledge bases and the persistent information that enables AI systems to maintain context across interactions.

Even with powerful AI accelerators, as more AI capabilities move onto devices, performance can be constrained if data cannot move efficiently between storage, memory, and compute resources. This also places greater emphasis on heterogeneous computing, where CPUs, GPUs and dedicated AI accelerators work together to handle different parts of an AI workload.

Minimizing unnecessary data transfers and ensuring these resources are supplied with data efficiently can be just as important as increasing processing capability.

The next phase of AI competition will not be defined by raw compute power alone, but by how effectively compute, memory, storage, and data movement are designed to work together. As AI tools become more continuous, contextual and autonomous, the ability to deliver sustained performance within real-world power and cost constraints will become a critical differentiator.

The companies that get this balance right will be best positioned to turn sophisticated AI capabilities into practical, scalable and economically sustainable experiences.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
