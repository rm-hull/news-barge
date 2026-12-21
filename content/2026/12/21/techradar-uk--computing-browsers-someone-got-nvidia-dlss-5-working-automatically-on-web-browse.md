---
title: '''Finally, someone tried this'': Nvidia exec is impressed by game dev who
  got DLSS 5 working automatically on web browser games'
source_url: https://www.techradar.com/computing/browsers/someone-got-nvidia-dlss-5-working-automatically-on-web-browser-games-and-it-looks-seriously-impressive
source_site: TechRadar UK
source_slug: techradar-uk
description: Is this the future for 3D web browser games? It might just be...
image: https://cdn.mos.cms.futurecdn.net/6rLn9bm594drr7izET26mG-1920-80.jpg
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:35:32Z'
categories:
- Technology & Software
- Video Gaming
people:
- Edward Liu
- Pavel
- VideoCardz
locations:
- MegaBrowser
organisations:
- Applied Deep Learning Research
- DLSS
- GitHub
- MegaBrowser
- Nvidia
- PTB
---

![A young teenager is playing a browser game and looking happy](https://cdn.mos.cms.futurecdn.net/6rLn9bm594drr7izET26mG-1920-80.jpg)

* **A developer made their own custom browser that automatically applies DLSS 5 to web games running in the browser**
* **It's still early days for this project, which is in alpha and allows for "automatic neural rendering on WebGPU and WebGL 3D scenes"**
* **There are other caveats attached, but still, this points the way to some potentially very smart future developments for browser games**

A game developer has got Nvidia DLSS 5 working in a custom web browser so that it's automatically applied to any game running in said browser.

This is the work of PTB Games ('Pavel') on X, a self-confessed 'vibe games dev' who boasts that their 'MegaBrowser' allows for running "automatic neural rendering [DLSS 5] on WebGPU and WebGL 3D scenes".

VideoCardz spotted that Edward Liu, who is Director of Applied Deep Learning Research at Nvidia – and one of the key staff behind the development of DLSS – highlighted the achievement, posting: "Finally, someone tried this."

The third-party web browser is built on the Magma runtime, and is still in testing. The alpha version has just been released for Windows (with a RAM footprint that's a third of the size of Google Chrome), but it looks impressive (and also includes hardware ray tracing support, the dev boasts).

Others are trying similar experiments in Chromium, and indeed Pavel was working with Chromium (the engine that powers Chrome, and other browsers like Edge) to begin with, before finding that their own custom browser was a preferable route to success.

The plan appears to be not just to have DLSS 5 available in MegaBrowser, but eventually also frame generation (for speeding up frame rates).

## Analysis: custom caveats

![MegaBrowser running a 3D game](https://cdn.mos.cms.futurecdn.net/wQExnHvLUHDP2kbkpdV3sE-1033-80.jpg)

The key here is that because DLSS 5 is implemented at the browser level, games don't need to be written to support it. Any 3D web game run in the browser will get a DLSS 5 makeover – but there must be some catches, right?

Sign up for breaking news, reviews, opinion, top tech deals, and more.

Yes, and obviously the first caveat is that this project leverages a custom browser (the usual advice on any third-party software applies here – use at your own risk), and it's still in relatively early testing anyway.

On top of that, while MegaBrowser isn't treading on Nvidia's toes in terms of development tools – as VideoCardz pointed out, the DLSS 5 rendering libraries are publicly available via RTX Remix as of a recent update – there is a sticking point, Namely that the developer can't package this custom browser with Nvidia's neural rendering model weights, so that's something the user may need to obtain themselves depending on factors discussed on the GitHub page for MegaBrowser.

At any rate, this is a project for enthusiasts and coders, so I wouldn't worry too much about the intricacies of how it runs. What's really interesting for the average gamer is how this points the way to DLSS 5 working for pepping up the visuals of browser games.

![A Gigabyte Radeon RX 9070 XT against a white background](https://cdn.mos.cms.futurecdn.net/nCFeiTKUhU5cyvw73KANDk-140-80.png)
