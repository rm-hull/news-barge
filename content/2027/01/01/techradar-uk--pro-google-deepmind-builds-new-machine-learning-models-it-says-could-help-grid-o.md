---
title: DeepMind just built AI tools that reroute power grid bottlenecks
source_url: https://www.techradar.com/pro/google-deepmind-builds-new-machine-learning-models-it-says-could-help-grid-operators-relieve-power-congestion
source_site: TechRadar UK
source_slug: techradar-uk
description: A pair of new AI models can reroute overloaded power grids up to 1,000
  times faster than conventional tools
image: https://cdn.mos.cms.futurecdn.net/N8pG2akbPrLtria7pdbe9C-2560-80.jpg
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T06:39:52Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- James Rubin
locations:
- U.S
organisations:
- CANOS
- CANOS-PST
- CANOS-Switch
- Google DeepMind
- TechRadar Pro
- Via DCD
---

![Google DeepMind CodeMender](https://cdn.mos.cms.futurecdn.net/N8pG2akbPrLtria7pdbe9C-1920-80.jpg)

* **DeepMind's AI models could help electricity grids manage congestion more efficiently**
* **CANOS-PST reduced overloaded transmission lines by 31% during network simulations**
* **CANOS-Switch achieved a 21% reduction through alternative substation configurations**

Google DeepMind has developed two AI systems designed to help electricity network operators manage bottlenecks without depending heavily on expensive generation adjustments.

Named CANOS-PST and CANOS-Switch, the AI tools calculate equipment configurations capable of redirecting electricity through transmission networks when particular routes become overloaded.

DeepMind claims the systems can generate recommendations within milliseconds, completing calculations between 100 and 1,000 times faster than established optimization techniques.

## New models seek to reduce expensive electricity congestion

Electricity congestion occurs when transmission networks cannot deliver sufficient power from generating facilities to locations experiencing higher demand.

This can leave some regions with available electricity generation while other areas struggle to receive enough power through existing transmission infrastructure.

Operators frequently respond by adjusting generation schedules and activating plants closer to consumers, even when those facilities charge more for electricity production.

“When a power line hits its limit, the lines right next to it often have spare capacity, and the grid already has equipment to reroute electricity onto those lines,” said James Rubin, product management lead at Google.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

“But the challenge for grid operators is deciding how to set them. Every change shifts power across the whole grid, so the possible combinations of settings explode,” Rubin added.

DeepMind estimates that congestion-related expenses exceeded $17 billion across the U.S. in 2025, while European management costs reached €8.9 billion in 2024.

The company says existing computational methods can take too long to identify suitable equipment adjustments, forcing operators to rely on alternative generation instead.

“The traditional software takes too long, so operators usually pay more expensive power plants closer to where the power is needed instead. What's been missing is software fast enough to decide,” Rubin said.

The CANOS systems are intended to address this limitation by calculating equipment configurations that could redirect electricity toward transmission lines with available capacity.

Rather than requiring immediate investment in additional infrastructure, the approach seeks to improve how existing electrical equipment handles changing power distribution requirements.

## CANOS models produce faster calculations in transmission network simulations

CANOS-PST determines appropriate settings for phase-shifting transformers, electrical devices that influence how electricity moves between different transmission lines.

CANOS-Switch examines switching arrangements inside substations, identifying alternative configurations that change electricity pathways across interconnected parts of transmission networks.

Both models combine graph neural networks with conventional power flow calculations to assess network configurations and determine suitable equipment adjustments.

Their calculations incorporate information about electricity consumption, available generation and transmission infrastructure before identifying configurations that satisfy operational requirements.

DeepMind tested the systems through simulations involving American transmission networks containing more than 1,000 substations and thousands of electricity transmission lines.

The assessments examined whether the models could reduce congestion by identifying adjustments that conventional optimization software would otherwise calculate through more demanding processes.

CANOS-PST reduced transmission line overloads by 31% during testing, achieving results comparable with established optimization software used for similar network calculations.

This suggests the system could identify effective transformer adjustments while completing calculations considerably faster than conventional computational approaches.

CANOS-Switch achieved a 21% reduction in overloaded transmission lines during a separate simulation involving alternative substation configurations.

For comparison, a faster approximate computational method achieved 10%, while a more demanding optimization system recorded a 20% reduction during testing.

However, neither system has entered live electricity network operations, and further testing remains necessary before commercial deployment becomes possible.

Via DCD
