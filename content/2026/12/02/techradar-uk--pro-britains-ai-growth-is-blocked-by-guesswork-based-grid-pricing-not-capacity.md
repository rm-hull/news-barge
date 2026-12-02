---
title: Britain’s AI growth is blocked by guesswork-based grid pricing, not capacity
source_url: https://www.techradar.com/pro/britains-ai-growth-is-blocked-by-guesswork-based-grid-pricing-not-capacity
source_site: TechRadar UK
source_slug: techradar-uk
description: Britain has all the pieces to power its AI boom. It’s putting them together
  wrong.
image: https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-2560-80.jpg
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-02T15:08:31Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- Britain
organisations:
- Future plc
- Ofgem
- Rosso
- TechRadar Pro
- TechRadarPro
---

![Data centre.](https://cdn.mos.cms.futurecdn.net/h8PtKoPckFsFwU8xPtXRhk-1920-80.jpg)
![](https://cdn.mos.cms.futurecdn.net/iGCEJhusMZf623FQovppd9-200-100.png)

Right now in Britain, 315 data center projects are waiting to connect to the grid. Together, they’ll need 73 gigawatts of power, even though the country’s peak usage is only 45 gigawatts.

Each project houses the chips that train and run AI. Without a connection, there’s no power and no compute, no matter how advanced the model is.

It might seem like Britain has run out of electricity, but that’s not actually the case.

General Manager of Rosso.

The cost of running these models keeps dropping. But power supply hasn’t kept up, and that gap (not chips or planning) is what’s really holding back Britain’s AI growth.

## When is a shortage not a shortage?

Grid capacity really is limited, and building new generation and transmission takes years. But a lot of what looks like a shortage is actually just promised capacity that isn’t being used yet. New data centers reserve much more power than they’ll need for years, and Ofgem has suggested charging a fee to hold a spot in line because so many reservations are speculative.

No one is acting unreasonably here. Developers have to guess, years ahead, how much power their projects will need. If they ask for too little, they might wait years for more capacity. If they ask for too much, the downside is limited because holding a spot in the queue is cheap. So, they tend to overestimate. The connection queue is just the most obvious example – any part of the energy market based on a single, long-term guess has the same issue.

Policymakers have also proposed flexible connections, which let a data center connect sooner if it agrees to use less power during busy times. This is a good step, but it only works if the power contract can actually price and fulfil that flexibility. A single guess made years in advance can’t.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

## Where have we seen this before?

I’ve worked with this kind of problem throughout my career, in payments, shipping, and now energy. The pattern is always the same: when a system's foundation relies on guesswork, everything built on top is uncertain too. Payments sped up when fraud and risk became ongoing forecasts instead of one-off judgements. Shipping improved when capacity planning shifted from yearly estimates to regular updates as things changed. Britain’s grid connection queue is still stuck with the old version of this problem that payments and shipping have already solved.

There’s a helpful analogy from software engineering. Early programmers had to write every instruction in assembly language because that was the only option. Things only sped up when someone invented the compiler – a tool that let people describe what they wanted, and let a machine handle the details, quickly and accurately, and at a scale much bigger than a team of humans could achieve.

Right now, the connection queue is still stuck doing things the assembly-language way. Developers make a single, static guess about demand years in advance and have to live with the results. What’s missing is the compiler: a system that keeps updating supply and demand, and turns that into real-time prices and allocations, instead of asking someone to make a perfect guess today for 2037.

## How can we move from guessing to pricing?

This is really a forecasting and pricing problem, which is exactly what modern machine learning does well. We can forecast demand and supply in detail and keep updating those forecasts as things change, right up to delivery.

Grid access should be priced based on this live picture, not a single static guess, so the price signals when power is plentiful and when it’s not. Flexibility should be rewarded, so if a data center can shift its load to a windy night, it gets paid for it, and the freed-up capacity goes to someone else instead of sitting unused behind someone else’s conservative estimate.

None of this requires new hardware. The tools to forecast and price at this level already exist and are used in other markets. And because this is a technology solution, not a negotiation, it works for everyone, not just large users who can negotiate bespoke deals.

## What is the cost of guessing?

Britain should keep building new generation and transmission, even though it takes years. But every new gigawatt gets queued the same way as before – by guesswork, with people asking for more than they’ll use. This matters because investment doesn’t wait for Britain to finish building. It goes where power is available now and where costs are predictable for the life of a project. If the system relies on guesswork, investment will go elsewhere, no matter how much capacity is eventually built.

This matters locally as well as nationally. People often worry that new data centers will compete with homes and businesses for power. But that’s only because of how power is allocated now, not because data centers are built to do that. If power is transacted properly, data centers don’t have to compete with anyone for power.

This isn’t a chip problem, and it’s not really a planning problem either. It’s a pricing problem, and for once, it’s one we already know how to fix.

*This article was produced as part of* * TechRadar Pro Perspectives**, our channel to feature the best and brightest minds in the technology industry today.*

*The views expressed here are those of the author and are not necessarily those of TechRadarPro or Future plc. If you are interested in contributing find out more here:* * [https://www.techradar.com/pro/perspectives-how-to-submit*](https://www.techradar.com/pro/perspectives-how-to-submit*)
