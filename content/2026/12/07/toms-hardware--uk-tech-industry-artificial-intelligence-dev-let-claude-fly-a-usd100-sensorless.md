---
title: Dev let Claude fly a $100 sensorless drone with no floor plan to find a hidden
  picture — 5.6-second AI thinking time slows each step to 9 seconds
source_url: https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/dev-let-claude-fly-a-usd100-sensorless-drone-with-no-floor-plan-to-find-a-hidden-picture-5-6-second-ai-thinking-time-slows-each-step-to-9-seconds
source_site: Tom's Hardware
source_slug: toms-hardware
description: Developer Oleksandr Gorpynich had Anthropic’s Claude fly a Ryze Tello
  drone through a doorway to find a picture on a wall.
image: https://cdn.mos.cms.futurecdn.net/LXZJeBPNpbu4da5QoHZLmV-1920-80.jpg
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-07T13:08:24Z'
categories:
- Technology & Software
- Hardware
people:
- Claude Fable
- Oleksandr Gorpynich
- Shane Downing
- Tom
locations:
- Ryze Tello
organisations:
- AI
- Anthropic
- Get Tom's Hardware
- Google News
- Mac
- Pokémon Red
- Ryze
- Shane Downing
- Tom’s Hardware
- YouTube
---

![A small Ryze Tello drone hovering in a hallway beside a wooden door, with an inset showing its own camera view.](https://cdn.mos.cms.futurecdn.net/LXZJeBPNpbu4da5QoHZLmV-1920-80.jpg)

Software developer Oleksandr Gorpynich had Anthropic’s Claude navigate a $100 Ryze Tello drone through a doorway and locate a picture all on its own, even without a floor plan, detailed in a blog post. Each flight found the picture in less than two minutes at about 9 seconds per step, with Claude’s thinking taking up about 60% of that. Gorpynich showed off two test flights, with no collisions or hands on the controls, on his YouTube channel.

![claude x drone - YouTube](https://img.youtube.com/vi/37oPKedHoZQ/maxresdefault.jpg)

There’s not much to the drone, with one forward camera and a downward height sensor, but no obstacle sensors. It produces its own Wi-Fi network and accepts plain text commands via UDP, a simple network protocol — like “forward 50” to move forward 50 cm — from a computer through Ryze’s software development kit, with telemetry at 10 ticks a second. Claude, the decision-maker, only sees the newest frame at every decision. It also never sends the command itself, instead relying on tool calls, and for good reason, as we’ll get to.

The developer’s Mac, in the middle, decodes the video, sourced at 960 x 720 and 30 FPS, and runs a depth-estimating AI on the latest picture. Gorpynich uses Depth Anything V2, an openly available depth-estimation model, to translate the camera picture into meter distances for each step. If the depth reading shows the drone would end closer than 0.35 m (about 14 inches) to something the camera has seen — a number arrived at through trial and error — the collision guard will refuse the move. This way, only moves the guard clears are sent to the drone once Claude has made its choice.

The first flight has the drone starting in the hallway, where it spins once to look around. Then, it flies down the hall, checks the doorway, goes through it, and climbs to see over the furniture. Here, it spots the target picture above a sofa. The second flight works similarly but is harder: it starts in a different room, and the picture isn’t in view at all, so Claude must make the decision to leave. This doesn’t indicate it would work every time or in more nuanced cases, but demonstrates the theory of operation. See the diagram for a visual representation of the first flight.

![Floor plan showing the drone&amp;rsquo;s path in four numbered stages from a hallway through a doorway to a picture above a sofa.](https://cdn.mos.cms.futurecdn.net/cBExXgQ2fczDrGEQvj7Xtm-1200-80.png)

The drone’s progress looks slow, but the drone isn’t the holdup: Claude is. Of the approximately 9 seconds needed per step, only 0.5 seconds are needed for the picture, 0.1 for the depth model, 5.6 for Claude to decide, and 2 to 3 seconds to actually carry out the move. Claude decides within around 14 seconds 99% of the time, but Gorpynich writes that in real-time flight, most drone decisions “must be made at millisecond latency.” Quick decisions are necessary not only for rapid navigation, but also to reduce flight time, as that is limited by battery life. See the table for general latencies for the test flights.

|  |  |  |
| --- | --- | --- |
| Where each step’s time goes (Gorpynich’s measurements) |  |  |
| Stage | Median | 99th percentile |
| Fresh picture (0.4 s settle) | 0.49 s | 2.0 s |
| Depth model | 104 ms | 198 ms |
| Claude deciding | 5.6 s | 13.9 s |
| A move | 3.2 s | 4.9 s |
| A turn | 2.2 s | 8.9 s |
| A scan | 18.5 s | 32.5 s |

Gorpynich doesn’t mention it, but his test closely resembles Anthropic’s own Project Pilot, published in July, where AI models flew a DJI Tello EDU around an office to locate and follow a person. The model would build its own map of the office from video, but Claude Fable 5 actually flew the drone into a wall due to a mapping mistake. His setup sidesteps that by removing mapping altogether, using a live depth reading and a collision guard instead.

His first fix is speed: a specialized provider, or a specialized model of his own, much like the purpose-built model Claude coached through Pokémon Red. From there, the model could run locally, either on the Mac or on the drone itself, though running it on board would take a larger drone with hardware like the Nvidia Jetson. The end goal, he argues, is autonomous drones taking on dangerous, tireless work people shouldn’t be doing, such as search and rescue after hurricanes. He says he’s going to try to push the project further.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
