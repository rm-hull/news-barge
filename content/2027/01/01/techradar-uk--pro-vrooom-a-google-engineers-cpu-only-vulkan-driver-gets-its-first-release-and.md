---
title: VROOOM, a Google engineer's CPU-only Vulkan driver, gets its first release
  — and a warning label
source_url: https://www.techradar.com/pro/vrooom-a-google-engineers-cpu-only-vulkan-driver-gets-its-first-release-and-a-warning-label
source_site: TechRadar UK
source_slug: techradar-uk
description: It needs no graphics card and claims to outrun its rivals
image: https://cdn.mos.cms.futurecdn.net/DgMm96Hdb2z2TifD6qoc7N-1920-80.jpg
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T23:30:52Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- Dominik Behr
- Geoff Lang
locations:
- Lavapipe
- Quake 2
- SwiftShader
- US
organisations:
- Behr
- CPU
- Chrome
- Chromium
- GPU
- Google
- Khronos
- Lavapipe
- Mesa
- Phoronix
- Rust
- SwiftShader
- TechRadar Pro
- TechSpot
- VROOOM
- Vulkan
---

![Intel CPU](https://cdn.mos.cms.futurecdn.net/DgMm96Hdb2z2TifD6qoc7N-1920-80.jpg)

* **VROOOM, an open source driver that runs Vulkan graphics on the CPU alone, reached version 0.1.0 on December 27**
* **The developer's own tests put it at about 3x the speed of Google's older SwiftShader and 1.5x that of Mesa's Lavapipe**
* **A December 26 notice calls it experimental and personal, and says Google does not officially support it**

VROOOM, an open source driver which runs Vulkan graphics entirely on a computer's processor, has reached its first public release.

Version 0.1.0 is dated December 27 2026, five days after Phoronix spotted the project and three days after TechSpot reported that Google was building it.

The release follows some new fine print in tow: On December 26, lead developer and Google engineer Dominik Behr added a notice calling it "an experimental personal software Vulkan 1.4 driver" that Google does not officially support and that it is not meant as a security boundary in production, and that flaws in it will not earn bug bounty rewards.

## A graphics driver with no GPU as the CPU takes the driving seat

Games and other software use Vulkan to send work to a GPU. VROOOM accepts the same instructions but carries them out on the CPU. Its explainer shows how "a regular CPU pretends to be a fire-breathing Vulkan 1.4 GPU," and its design document says unmodified software should run on it under 64-bit Linux and Android.

One could argue that Mesa's Lavapipe and Google's own SwiftShader already do this job fairly well; VROOOM supports ray tracing as well, although the same extension ran Quake 2 at one frame per second on Mesa's CPU driver in 2024.

On December 23 2026, Behr reported 164.7 fps in an updated Quake III Arena engine at 1024 x 768 on 16 threads, against 144 fps for Lavapipe and 52 fps for SwiftShader. A day later, a 1080p run on 32 threads reached 206.3 fps, compared with Lavapipe's 137.6 fps, although a single thread managed only 11.1 fps. The processor in play, however, isn't named, and there are no independent benchmarks yet.

Skipping the GPU sounds appealing now that the RTX 5080 has doubled its US list price, but VROOOM's figures come from a 27-year-old engine. Its Android guide even suggests raising the system's hang timeouts a hundredfold to run the full interface on a software driver.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Browsers draw on the GPU for demanding content, so a CPU fallback helps on machines without one, and Google credits Rust with a sharp drop in memory-safety flaws. Chrome's trouble with SwiftShader had a different cause. Chromium's documentation calls it "a high security risk due to JIT-ed code running in Chromium's GPU process," and the automatic fallback was gone for all users of Chrome 141 and later by November 2025, according to a Chromium mailing list thread.

VROOOM also generates code on the fly, and its script for launching Chrome turns off the browser's GPU sandbox by default. Google's Geoff Lang wrote in the same thread in January 2026 that SwiftShader was already mostly unmaintained, but that "we would rather invest in ensuring lavapipe works well to support Linux software rasterization."

## Certification is still required here

Behr reported a run of the official conformance suite from Khronos, the group behind Vulkan, on December 23 with 961,119 passes and one expected mismatch, but VROOOM is not certified. A version number claiming conformance was withdrawn about two hours later because, in his words, "uncertified drivers must report 0.0.0.0 until a formal conformance submission has been approved."

Tessellation is missing, and compiling very large shaders takes a lot of memory. Version 0.2.0 aims to improve support for the layers that help Windows games run on Linux, and outsiders already account for a significant number of the project's 217 commits. For now, the default build is optimized for "trusted local workloads (games, benchmarks, CI)," and its clearest use is automated testing on servers that have no GPU.
