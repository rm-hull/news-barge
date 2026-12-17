---
title: Free vibe coded project brings GPU enhancement and 10x frame generation to
  movies and videos on PC — MPC-HC and separate browser extension work on HD, FHD,
  and even UHD
source_url: https://www.tomshardware.com/uk/software/video-editing-graphic-design/free-vibe-coded-project-brings-gpu-enhancement-and-10x-frame-generation-to-movies-and-videos-on-pc-mpc-hc-and-separate-browser-extension-work-on-hd-fhd-and-even-uhd
source_site: Tom's Hardware
source_slug: toms-hardware
description: The free utility adds CUDA-based frame interpolation alongside NVIDIA's
  Video Effects SDK for both local and browser playback.
image: https://cdn.mos.cms.futurecdn.net/asar3d4W6fewYXJbbSkyBn-1920-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T19:42:32Z'
categories:
- Technology & Software
- Hardware
- Film & TV
people:
- Claude
- Zak Killian
locations: []
organisations:
- CUDA
- ChatGPT
- EVR Custom Presenter
- FHD81
- GPU
- Get Tom's Hardware
- GitHub
- Google
- HDR
- HotHardware
- LAV Video
- MPC Video Renderer
- MPC-HC
- Media Enhancement
- NVIDIA
- PC
- SVP Team
- SmoothVideo Project
- The Tech Report
- Tom's Hardware
- Zak
- madVR
---

![A screenshot of a browser displaying a video while the Media Enhancement extension UI popout is shown.](https://cdn.mos.cms.futurecdn.net/asar3d4W6fewYXJbbSkyBn-1920-80.jpg)

Anyone who has spent time watching anime or older movies on a high-refresh-rate display has probably wondered what it would look like with a few hundred extra frames per second. Media Enhancement, a new project from developer FHD81 (with development led by ChatGPT), aims to make that possible on PCs. The software adds video enhancement and frame generation up to 10x to the popular Media Player Classic Home Cinema alongside a separate browser extension for Firefox and Chromium-based browsers.

Strictly speaking, this isn't completely novel; back in the halcyon days of Windows Vista, I was using the SmoothVideo Project to accomplish the same thing entirely in software. Media Enhancement is a modern take on the same principle that makes use of GPU acceleration to smoothly upscale the resolution and multiply the frame rate of HD, FHD, and even UHD video, if you've got the hardware for it.

![A screenshot of MPC-HC showing the film Big Buck Bunny.](https://cdn.mos.cms.futurecdn.net/L7FmKHaFYyopLneuZjMT5A-924-80.jpg)

*Big Buck Bunny*. This player is also supported by Media Enhancement. (Image credit: SmoothVideo Project/SVP Team)

The MPC-HC implementation operates as a processing filter between LAV Video and the video renderer, leaving the renderer itself in control of final presentation. It has been tested with MPC Video Renderer, madVR, and MPC-HC's EVR Custom Presenter. Existing output settings and HDR handling remain available, while native Direct3D 11 decoding keeps video frames on the GPU throughout the process, eliminating the usual trip through system memory between decoding and display.

Frame generation is arguably the most interesting feature of the package. Media Enhancement offers multipliers ranging from 2× to 10×, with the higher 7× to 10× settings requiring a 240Hz or faster display. The software can also automatically match the output frame rate to the display's refresh rate. A 24 FPS film, for example, can be interpolated to 120 FPS on a 120Hz monitor.

That probably sounds familiar to PC gamers, but this isn't the same as NVIDIA's DLSS Frame Generation. Media Enhancement uses NVIDIA's Video Effects SDK for its standard Video Frame Generation implementation, rather than integrating DLSS or attempting to unlock its gaming-specific frame-generation technology. It also offers an experimental, independently developed CUDA motion-interpolation mode that works differently.

![A screenshot of the Media Enhancement converter tool for applying offline upscaling and frame interpolation effects to videos.](https://cdn.mos.cms.futurecdn.net/x8PHLp2TwENJNVGTToYYmJ-1200-80.jpg)

This experimental CUDA implementation potentially extends frame interpolation to older RTX 20 and 30 series GPUs, although the developer has yet to validate the feature on physical cards from those generations. Unlike the SDK-based implementation, CUDA motion is currently limited to 2× interpolation and SDR video. It estimates motion between decoded frames and synthesizes an intermediate image on the GPU, falling back to original pixels where motion estimation becomes unreliable. Notably, SmoothVideo Project supported a 4x multiplier back in 2009, and it's still around today, also offering NVIDIA hardware acceleration for its frame interpolation.

Frame generation isn't the only trick up Media Enhancement's sleeve, though. It also incorporates NVIDIA Video Super Resolution for upscaling video to the display's resolution, along with film-grain removal and sharpening. The latter attempts to enhance fine detail without introducing the bright halos commonly associated with conventional sharpening filters. Users can choose to let the software determine appropriate settings automatically or configure individual effects themselves.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![A comparison of Media Enhancement&#039;s results when upscaling a 720p video to 4K UHD output, versus a simple bicubic upscale.](https://cdn.mos.cms.futurecdn.net/cNnKUZZU6U3KnhswXMzxZY-1200-80.jpg)

If you're not an MPC-HC user, Media Enhancement also provides separate browser extensions for Firefox and Chromium-based browsers, including Chrome, Edge, and Brave. This implementation uses WebGPU rather than the MPC-HC filter pipeline, allowing it to perform upscaling and frame generation on compatible graphics hardware without requiring an NVIDIA GPU.

The browser version supports many of the same frame-rate multipliers, although protected video, HDR content, and local video files are among its limitations. Also, interlaced video that LAV Video does not deinterlace is left to the renderer's existing deinterlacing process, while very small or very large video streams won't be enhanced. HDR content also bypasses Media Enhancement when its Enhance HDR video setting is disabled.

If you're keen to try it out, Media Enhancement is available as a free download from GitHub. The MPC-HC implementation requires Windows 10 or 11 and an NVIDIA RTX graphics card, while the browser extension simply requires a browser with WebGPU support (and a compatible GPU). Note that, despite being on GitHub, the project is closed-source, and its Windows installer is not currently code-signed. Also, the application appears to be almost entirely vibe-coded by ChatGPT, Claude, and OpenAI Codex, so as always, *caveat usor*.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

![Zak Killian](https://cdn.mos.cms.futurecdn.net/yonJziSpjzVFahKcUonJvi-140-80.jpg)

Zak is a freelance contributor to Tom's Hardware with decades of PC benchmarking experience who has also written for HotHardware and The Tech Report. A modern-day Renaissance man, he may not be an expert on anything, but he knows just a little about nearly everything.
