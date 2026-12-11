---
title: Nvidia finally launches Reflex 2 in The Finals – claims up to 74% latency reduction
source_url: https://www.pcgamer.com/hardware/nvidia-finally-launches-reflex-2-in-the-finals-claims-up-to-74-percent-latency-reduction-and-hopefully-more-games-to-join-soon/
source_site: PC Gamer
source_slug: pcgamer
description: And hopefully more games to join soon.
image: https://cdn.mos.cms.futurecdn.net/eGamKtyphm56YS2LYUXS5m-1907-80.jpg
published: '2026-12-10T00:00:00Z'
scraped_at: '2026-12-11T05:52:00Z'
categories:
- Technology & Software
- Video Gaming
people: []
locations: []
organisations:
- CPU
- Corsair Scimitar Elite Wireless SE7
- GPU
- Lightspeed8
- Mchose
- Nvidia
- PC
- Razer Viper
- Reflex
---

![A screenshot showing the difference between Nvidia Reflex 2 with inpainting on and off.](https://cdn.mos.cms.futurecdn.net/eGamKtyphm56YS2LYUXS5m-1907-80.jpg)

Nvidia's Reflex 2 input latency-reducing tech has been a long, *long* time coming. We first saw the company unveil it for CES 2025—yes, 2025, not 2026. But now, at last, it's officially out, though only for The Finals to begin with.

The claim is that latency can be reduced by up to 74% on RTX GPUs and RTX Spark. That's a bold claim (though it's the same they made way back when, in 2025). We'll have to try it ourselves to see how it stacks up.

It's using tech that Nvidia is calling 'Frame Warp', which promises a reduction in mouse movement and camera rotation latency (not click latency). Given Nvidia's push into predictive generation with DLSS frame gen and neural rendering, I'm sure many of you will have guessed at the kind of thing Frame Warp is. It's predictive, naturally.

From Nvidia's description, however, it doesn't seem like a complete AI-generated prediction to the same extent as frame gen is.

Essentially, with Reflex 2, just as a frame is about to be rendered, your CPU takes your most recent mouse or controller input and adjusts the camera position (and therefore the crosshair position), warping that most recent frame to display from the new position.

It's not that an entirely new frame is rendered like with frame gen—that would *increase* latency, as the process would have to begin again and go through the whole render pipeline—but instead the existing frame is warped to align more closely with your most recent mouse movement.

![An Nvidia slide showing the claimed latency improvement of enabling Reflex 2 in The Finals.](https://cdn.mos.cms.futurecdn.net/p9g4j3vAuo4CkpWLUeSgKV-1200-80.jpg)

There's a problem, however, this being that the warping can create, erm, *holes* in the image when it warps. But Nvidia has a predictive solution:

The PC Gamer Circuit Breaker newsletter breaks down the latest PC gaming tech, and finds you the best deals on the best products

"When Frame Warp shifts the game pixels, small holes in the image are created where the change in camera position reveals new parts of the game scene. Through our research, we’ve developed a latency optimized predictive rendering algorithm that uses camera, color and depth data from prior frames to in-paint these holes accurately.

"Players see the rendered frame with an updated camera perspective and without holes, reducing latency for any mouse movements or actions that shift the in-game camera. This helps players aim better, track enemies more precisely, and hit more shots."

As you can see from the video below, this filling-in is pretty necessary. The visuals aren't great without it.

![Reflex Frame Warp Inpainting Comparison | THE FINALS - YouTube](https://img.youtube.com/vi/9UcLnYyB6bY/maxresdefault.jpg)

Much as frame gen is only recommended when you have a high enough frame rate to begin with, to prevent latency, Reflex Frame Warp is only recommended above 70 fps to keep optimal visual quality:

"We recommend using it at framerates above 70 fps to maintain optimal image quality, with an uncapped framerate to enable the highest latency savings."

The first version of Reflex, which we've had for a few years now, can be a big boon for latency, though it's also pretty game-dependent. It works by shortening the rendering pipeline, giving your GPU the data it needs to render a frame only when it needs it, not well in advance.

With Reflex 2 on top, the results could be impressive. And very helpful for competitive gamers who, like me, value snappiness above perfect visuals.

Nvidia says it will soon release the Reflex 2 SDK, meaning game devs will be able to start implementing it into their own games.

![A Razer Viper V4 Pro gaming mouse.](https://cdn.mos.cms.futurecdn.net/S5obif4g4UwStQhU9qXuHi-140-80.jpg)

**1. Best wireless:Razer Viper V4 Pro2. Best wired:Glorious Model O Eternal3. Best budget wireless:Mchose G3 V2 Pro4. Best competitive:Logitech G Pro X3 Superstrike5. Best lightweight:Corsair Sabre V2 Pro6. Best MMO:Corsair Scimitar Elite Wireless SE7. Best ambidextrous:Logitech G Pro 2 Lightspeed8. Best ergonomic:Keychron M59. Best battery lifeSteelSeries Rival Pro**
