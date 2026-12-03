---
title: Nvidia is throwing its weight behind a new start-up promising a chiller-free
  data center cooling system
source_url: https://www.techradar.com/pro/nvidia-is-throwing-its-weight-behind-a-new-start-up-promising-a-chiller-free-data-center-cooling-system
source_site: TechRadar UK
source_slug: techradar-uk
description: Madrone says it can cool data centers without mechanical chillers
image: https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-2560-80.jpg
published: '2026-12-03T00:00:00Z'
scraped_at: '2026-12-03T11:56:44Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Akshay Trikha
- Alex Cordovil
- Ali Heydari
- CTO Erik Meike
- Forbes
- Jensen Huang
- Madrone
- Vera Rubin
locations:
- Madrone
- North Texas
- Rubin hall
- West Texas
organisations:
- Apple
- Blackwell
- Dell'Oro Group
- Ferveret
- Fierce Network
- Forbes
- Frore Systems
- GPUs
- HVAC
- Hull City Council
- Madrone
- NVentures
- Nvidia
- QuantumScape
- Rubin
- TechRadar Pro
- Tekedia Capital
- Trikha
- University of Hull
- Y Combinator
---

![Data centre.](https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-1920-80.jpg)

* **YC startup Madrone says its dew-point cooler delivers 20°C data center water without chillers, using 30% less power and water in Texas**
* **Nvidia's role appears to be its free, equity-free Inception program, with no NVentures investment on record**
* **Texas summer humidity and Nvidia's own 45°C chiller-free Rubin designs both might be limiting factors for the startup's addressable market**

A two-person Y Combinator startup called Madrone says it can supply cool water to data centers without mechanical chillers, and has raised $500,000 in a seed round from backers including Nvidia, Y Combinator, and investment firm Tekedia Capital.

Founded by CEO Akshay Trikha and CTO Erik Meike, Madrone is building a modular system outside the data hall that feeds facility water to servers.

The company's website promises 20°C supply water and claims the system uses 30% less power and water than a conventional chiller and cooling tower in Texas conditions; It has a 100kW demonstrator, no named customers, and no published independent test data.

## A small check with a big name?

Nvidia now holds equity in Madrone, though neither company has disclosed how much, and Nvidia has not said whether the investment came through NVentures, its venture arm for strategic investments.

Regardless, Nvidia's check can be no larger than the $500,000 round itself, making this a modest bet by the standards of AI infrastructure funding.

The seed investment sits on top of a looser relationship. Madrone's website also lists the Nvidia Inception Program among its backers, and Inception is a support scheme with no application fees, membership fees, or equity requirements, offering members preferred hardware pricing, cloud credits, and investor introductions. Plenty of startups carry the Inception badge; far fewer have Nvidia on the cap table.

Nvidia has made this kind of early bet on data center infrastructure before. In 2025, it joined the $24.5 million seed round of a startup aiming to turn data centers into flexible grid assets rather than liabilities. Cooling is a logical next target, because every watt a facility stops spending on chillers is a watt that can go to GPUs, which is precisely Madrone's pitch.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Madrone hasn't explained its process in detail, but its Y Combinator launch post offers a key clue: the system chills water toward the dew point, rather than the wet-bulb temperature that limits ordinary evaporative cooling.

The approach has been commercialized for years, and researchers at the University of Hull ran a 100kW dew-point cooler at Hull City Council's data center in 2021, reporting an 80% cut in cooling electricity use.

The founders at Madrone bring adjacent, non-HVAC-specific experience; Meike spent four years at Apple on iPhone power and thermal systems, and Trikha built machine learning systems at battery firm QuantumScape.

Madrone says it designs its own electronics, heat exchangers and software, and it scaled from a 1kW prototype to 100kW during the YC batch, a 100x jump Forbes also highlighted. The founders told Forbes data center cooling is "the biggest sustainability challenge we could be solving right now."

Physics sets a hard floor here: A dew-point cooler can only approach the dew point of the air it draws in, and real heat exchangers never quite get there. Texas, which Madrone calls its target market, is not uniformly dry.

That leaves a process that cools toward the dew point with essentially no margin to deliver 20°C water on an average July day in North Texas, and no way to do it on muggier days, before any heat exchanger approach temperature is counted. West Texas might offer perhaps two degrees of headroom, but it is unclear if the design can be accomodated across the state or cherry-picked locations.

## Why would Nvidia back a chiller-free startup?

On the face of it, the investment is a curious fit. At CES 2026, Nvidia CEO Jensen Huang used his keynote to introduce Vera Rubin and said the platform could be cooled with 45°C water, adding that "no water chillers are necessary for data centers," a line that sent HVAC stocks lower

Nvidia then detailed the approach in a June 2026 blog post built around dry coolers - but even there, Nvidia's Ali Heydari conceded that chillers may still be needed "maybe 1% of the year" in some climates.

That 1%, and the installed base, explain much of the logic. Chiller-free 20°C water matters less for a new Rubin hall designed around 45°C water than for existing facilities built around colder loops, air-cooled loads that still need chilled coils, and the hottest hours of the year.

Madrone's site lists retrofit capacity expansion alongside new hyperscale builds, and says its installations are compatible with Blackwell and Rubin systems. Dell'Oro Group's Alex Cordovil told Fierce Network that operators still prefer to run GPUs slightly cooler, and that "nobody wants a data center to go down when a heat wave strikes."

There is a simpler commercial logic too. Madrone's tagline, "Same grid permit. More compute.", is essentially Nvidia's own sales pitch. In a power-constrained market, any megawatt freed from cooling is a megawatt available for more accelerators, so a small stake in a company promising exactly that costs Nvidia little and keeps it close to a technology that, if it works, sells more of its hardware.

Madrone is far from alone. Ferveret is pitching water-free immersion cooling borrowed from nuclear reactor science, and chip cooling specialist Frore Systems raised $143 million at a $1.64 billion valuation in March. The pressure behind them is real: water use is the leading objection in a study of public comments on new data centers, and Texas is one of the seven states in a Ceres analysis of the water used to generate power for data centers.

A chiller-free unit that saves both water and power is an appealing pitch in that climate, and Nvidia's name on the cap table will open doors with operators. Madrone still has to show the physics holds up in a Texas July. Worth watching and waiting for are a named pilot customer, measured performance through a full Texas summer, and whether Nvidia follows on when Madrone raises a larger round.
