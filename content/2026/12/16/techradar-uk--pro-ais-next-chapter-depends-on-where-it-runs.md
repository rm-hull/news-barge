---
title: AI’s next chapter depends on where it runs
source_url: https://www.techradar.com/pro/ais-next-chapter-depends-on-where-it-runs
source_site: TechRadar UK
source_slug: techradar-uk
description: Making enterprise AI work through smarter infrastructure decisions
image: https://cdn.mos.cms.futurecdn.net/EXMLBYo5k7EwcuyYg9vmmM-2560-80.jpg
published: '2026-12-16T00:00:00Z'
scraped_at: '2026-12-16T17:05:19Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations: []
organisations:
- AI
- CTO
- Digital Realty
- Future plc
- TechRadar Pro
- TechRadarPro
---

![A long corridor with a sleek black floor, glowing green lights in the ceiling and rows of LEDS on either wall](https://cdn.mos.cms.futurecdn.net/EXMLBYo5k7EwcuyYg9vmmM-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

There’s a big difference between getting an AI tool to work in a controlled environment and making it work reliably across an enterprise.

Once AI moves into production, the demands of the infrastructure change. Compute must be available in the right location, with sufficient power and cooling, but on top of that, models must connect quickly and reliably to enterprise data and applications.

Businesses also need confidence that the entire system will perform at scale in key moments.

CTO, Digital Realty.

The shift from training to everyday inference makes location even more important. A training run can sit in one large campus for weeks. Inference, however, which uses a trained model to produce an answer, serves repeated live interactions and business processes.

You now have someone waiting for an answer, so how quickly the model reaches the data becomes an important part of whether the application works.

## Inference changes where infrastructure belongs

A useful example is an assistant that checks inventory, confirms a price and schedules a delivery. That’s a chain of round trips between the model, the data it needs and the systems it acts on, with each step waiting on the one before it.

Every round trip adds delay. The more agents talking back and forth, the more their connections and location matter. In a workflow making 20 sequential calls, reducing network delay by just 50 milliseconds per call saves a second across the task. That might sound small, but when a customer is waiting to confirm stock or book a delivery, repeated delays can be enough to make them abandon the process or try another platform.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

No two AI workloads are alike. A customer-facing assistant, a quality system on a factory floor and an internal research tool have different needs for speed, data access, scale and control. Some belong in a large, centralized campus. Others belong in a metro location next to enterprise data and connections to cloud services. A few belong closer still to the operation they support.

Start with those requirements.

Ask questions early such as: Where is the data? Which systems does the application need to reach? How long can the user wait? Some information may also need to stay within a particular country or environment. These are all things that need to be established before deciding where to put the compute.

## Power and connectivity need to meet

Connectivity alone does not run AI. Networks are essential to distributed AI, and connections to cloud providers, data sources and partners are what make a metro site useful. But the power has to be in the same place, with the cooling and operational support to make that capacity usable.

That is what makes AI different from the two shifts that came before it. The internet needed places where networks could meet. Cloud needed places where those networks could reach the platforms. AI needs both of those and power at a scale neither of them required. It is the third exchange, and the first one that fabric alone cannot solve.

A building can have available floor space and excellent connections yet lack the power delivery or cooling the equipment needs. High-density AI systems concentrate heat into racks at levels many existing facilities were never designed to handle. Liquid cooling can become necessary to keep them operating reliably, carrying heat away from the equipment more efficiently than air alone.

Buying more GPUs won’t fix that. You have to establish whether the facility can support the equipment under sustained load, and whether it can keep doing so as demand grows. Compute, power, cooling, connectivity and data access need to be designed together.

Security and resilience also have to extend across the environments the workload touches. A reliable connection to one system is little comfort if another essential part of the task is unavailable.

## Build the base, rent the spike

When you work out what an AI application will cost to run, the hardware is only the starting point. You also need to account for powering and cooling it, connecting it to business systems, moving data and keeping everything running reliably. Price per token or GPU hour captures only part of that bill.

Response time, throughput, cost and control will carry different weight for a research tool than for an assistant answering customers in real time.

Location affects those economics. If you put a workload far from its data, you face paying for long-distance connections and additional copies that someone has to manage. A smaller deployment closer to that data may serve the application better.

An important thing to remember is that you don’t always need the biggest model for every job. Summarizing documents, classifying tickets and answering questions from an internal knowledge base may suit an open-weight model running privately. Save frontier models for the work that needs them.

Then look at how much capacity you actually need week to week. What you want to avoid is building for your busiest period, as then you could spend the rest of the year paying for hardware you barely use. I call this ‘build the base, rent the spike’: build private capacity around steady, predictable demand, then rent extra capacity for peaks and heavier jobs. The hardest part is being honest about how much of that demand really belongs in the base.

Before committing, test the application with realistic data and sustained demand. Measure what it takes to power, cool and connect it. Use those findings to size the base, including the cost of accessing extra capacity when you need it. The private and rented environments also need consistent data access and controls. You shouldn’t have to rebuild the pipeline every time a workload moves between them.

## Build for movement

AI requirements will keep changing. Organizations will learn through production experience which workloads belong in a central campus and which need to sit closer to data and users. The infrastructure has to leave room for that: support different generations of compute, let power and cooling grow with demand, and connect environments without a rebuild every time something changes.

Compute, power, cooling, connectivity and location have to be designed together. Build the base for the workload you understand today, rent the spike when you need it, and leave yourself room to change co

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
