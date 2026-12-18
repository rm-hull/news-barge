---
title: Why warmer water could improve cooling efficiency in AI data centers
source_url: https://www.techradar.com/pro/why-warmer-water-could-improve-cooling-efficiency-in-ai-data-centers
source_site: TechRadar UK
source_slug: techradar-uk
description: Could warmer water unlock more efficient AI cooling?
image: https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-2560-80.jpg
published: '2026-12-18T00:00:00Z'
scraped_at: '2026-12-18T17:41:45Z'
categories:
- Technology & Software
people:
- Vera Rubin
locations:
- AI
- Dallas
organisations:
- ASHRAE
- CDU
- CDU's
- CDUs
- Future plc
- LiquidStack
- NOAA
- NVIDIA
- Offer & Capture Management
- TechRadar Pro
- TechRadarPro
---

![Data centre.](https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

When it comes to liquid cooling for data centers, it’s only reasonable to assume that colder is better. And to a point, it is; colder coolant does carry heat away from ultra-hot processors more readily.

But as AI infrastructure pushes rack densities and thermal loads higher, the industry is discovering chilling a cooling agent beyond necessary levels comes at a cost. Producing colder water takes energy, so cooling it well below what the silicon requires can increase overall cooling energy use without a corresponding improvement in chip performance.

The real objective in liquid cooling is not to make coolant as cold as possible. It’s to keep the silicon safely within its operating limits while using as little water, energy, and supporting infrastructure as possible.

Global Director of Offer & Capture Management for LiquidStack.

NVIDIA's Vera Rubin NVL72 rack-scale design illustrates just how important that distinction is becoming. The design is intended for 100% warm-water direct liquid cooling, with coolant supplied at the server inlet at temperatures as high as 45°C (113°F). That higher temperature may allow facilities in favorable conditions to optimize their use of mechanical cooling, potentially boosting efficiency and reducing cooling water consumption.

The significance of 45°C, however, isn’t really about the number itself. It’s about what happens throughout the rest of the data center when the IT equipment within it can tolerate warmer water.

## Why temps matter well beyond the chip

Cooling a GPU is only one step in a much larger thermal process. Heat moves from the silicon into a cold plate and then into the technology cooling system. From there, it passes through a coolant distribution unit (CDU), into the facility water loop and ultimately to heat rejection systems such as dry coolers, chiller plants or economizers.

Each one of these transfers matters. For example, a CDU's heat exchanger requires a temperature differential between the technology cooling system and facility water system to transfer heat effectively. That means the facility supply water must be a few degrees cooler than the 45°C coolant arriving at the server inlet. These considerations are also needed as facility water reaches the final heat-rejection equipment. That’s why the 45°C mark at the IT equipment can’t really be considered in isolation.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

In their Emergence and Expansion of Liquid Cooling in Mainstream Data Centers, ASHRAE makes this distinction explicit. Its liquid cooling classifications extend through W45, which refers to a maximum facility supply-water temperature of 45°C, and W+, which covers temperatures above that. ASHRAE also cautions facility designers to account for the CDU's approach temperature when determining the facility water temperatures necessary to meet IT requirements.

As a result, operators need to look at cooling as a complete thermal system. Every degree gained or lost along the way can influence the equipment, energy and water required to effectively remove heat from the facility.

## A few degrees can change the entire facility

This becomes particularly important at the point of final heat rejection. Chillers provide precise, reliable temperature control regardless of conditions outside, and they are essential for most facilities’ operations. In fact, whenever IT equipment requires cooler water than outdoor air can deliver on its own, they are non-negotiable. And the colder that requirement, the more demand is placed on mechanical cooling throughout the year.

Raise the allowable water temperature, though, and the equation begins to change. When facilities elevate loop temperatures, modern high-efficiency chillers may operate at higher thermodynamic efficiency, potentially consuming less power while supporting reliable cooling year-round. In this way, warmer water cooling provides systemic benefits, in which the chillers and the facility loops are able to work in tandem.

A difference of five or ten degrees can look relatively insignificant on an equipment spec sheet. Across a multi-megawatt AI facility, however, those degrees can fundamentally change the overall cooling efficiency of the entire data center.

## From cooling towers to dry coolers

The very same principle outlined above applies to water. Cooling towers are highly effective at rejecting large quantities of heat, but they typically do so through evaporation. Dry coolers work more like giant radiators, moving outside air across heat exchangers while the coolant remains within a closed loop. Because dry coolers don’t depend on continuous evaporation, they may reduce a facility’s overall water consumption.

Their limitation, though, has traditionally been temperature. A dry cooler can only cool fluid to within a few degrees of the outside air. So, whether it can do the job on its own depends on delivering the required facility supply-water temperature at local outdoor temperatures, allowing for both the dry cooler’s approach temperature and the CDU’s.

That’s the real goal of raising coolant temperatures: keeping the required water temperature above ambient for as many hours of the year as possible, including the hottest ones.

Consider, for illustration, a 45°C server inlet. Liquid-to-liquid CDUs are typically rated for an approach of roughly 4–5°C, putting the required facility supply water at around 40–41°C. Dry coolers are commonly selected with approaches of roughly 5–10°C, which means they could deliver that water without mechanical assistance whenever outdoor air is at or below roughly 30–36°C (86–97°F).

That covers a lot of ground. Even in hot climates such as Dallas, extreme temperatures represent a relatively small portion of annual operating hours. According to NOAA, average daily highs in July and August remain below 36°C (97°F), illustrating why cooling systems should be evaluated against year-round temperature conditions rather than summer peaks alone.

For many major markets, free cooling stops being a winter and shoulder-season bonus and can carry the load through most, or even all, of the summer peak. That’s how NVIDIA arrives at near-zero cooling-water consumption in favorable climates.

That doesn’t mean every data center can rely on dry coolers alone. Geography and footprint still play a major role. For hot climates or tight footprints where dry coolers' physical size is prohibitive, the solution is often pairing dry coolers with high-efficiency mechanical chillers. This hybrid setup allows for a kind of win-win as it maximizes free cooling when ambient conditions allow, while reducing the physical land area and infrastructure footprint required for heat rejection.

So, the real important question goes beyond simply whether a server supports 45°C cooling. Instead, data center operators need to understand how that temperature interacts with CDU and dry-cooler approach temperatures, facility return temperatures, local climate conditions, and heat-rejection equipment throughout the entire year. Temperature must be considered holistically, from each chip to the changing weather outside the facility’s walls.

## Warmer is not automatically better

It’s important to note that there’s another side to this whole equation. Higher coolant temperatures can reduce the burden on facility infrastructure, but the first responsibility of any cooling system remains keeping the silicon itself within its safe operating limits.

As inlet temperatures rise, there is less margin between the coolant temperature and the maximum temperatures that processors and other components can tolerate. Cold plates still have to remove enormous amounts of heat. CDUs still have to transfer those loads effectively. Flow rates, pressure drops, pumping energy and heat-exchanger performance all remain very important parts of the equation.

ASHRAE clearly acknowledges this tradeoff: higher supply-water temperatures can lower the cost and complexity of facility cooling, but they can also produce a need for enhanced thermal designs within the IT equipment itself. The goal, then, should not be the warmest possible water. It should be the warmest practical water that preserves reliable IT performance.

That distinction will become increasingly important as chip power continues to climb. A cooling architecture that works at 45°C for one generation of hardware should not automatically be assumed to work for every future generation.

## Cooling design has to become a system-level exercise

Perhaps the most important lesson from the move toward 45°C cooling is that the industry can no longer afford to design IT and facility cooling infrastructure independently.

Chip manufacturers, server OEMs, liquid cooling providers, CDU manufacturers, mechanical engineers, facility designers and operators are all working on different portions of the same thermal system. And a decision made at one point in that chain will inevitably affect the others.

Design a facility around colder water than the IT equipment requires, and operators could end up sizing infrastructure, energy use and water consumption around conditions the silicon doesn’t actually need. Push temperatures up too aggressively without understanding the IT thermal envelope, and performance and reliability could suffer. The aim is to match cooling infrastructure to actual IT requirements and local conditions.

In practice, the strongest designs often combine approaches. Free cooling can carry the load for much of the year, while mechanical cooling is designed in from the start to deliver year-round performance, handle peak conditions, support equipment with different temperature requirements and preserve headroom for future hardware generations. Warmer water gives operators more options in deciding how much mechanical cooling they need, when they need it and what role it plays in the overall system.

One approach is to start with the workload and chip requirements you’re dealing with and work outward: determine how much heat must be removed, understand the temperatures at which it can reliably be transported, account for every heat-transfer interface and then design facility infrastructure around those conditions.

For AI data centers, that means temperature needs to join megawatts and rack density as a fundamental design variable. The industry understandably spends a great deal of time asking how much heat the next generation of AI infrastructure will produce. Increasingly, though, we ought to also be asking how best to prepare for whatever comes next.

The answer could be one defined by hybrid design. The future of high-density cooling may involve integrating a number of approaches, including a mix of chillers and dry coolers, into an intelligent, hybrid ecosystem where they work together to optimize efficiency and performance year-round.

And in an era when every available megawatt matters, warmer water may turn out to be one of the most powerful cooling resources we have.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
