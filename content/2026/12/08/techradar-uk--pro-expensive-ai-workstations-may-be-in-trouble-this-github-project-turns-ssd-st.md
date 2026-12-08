---
title: Rust-powered project sees 64GB MacBook runs a 180B AI model
source_url: https://www.techradar.com/pro/expensive-ai-workstations-may-be-in-trouble-this-github-project-turns-ssd-storage-into-a-secret-weapon-for-running-massive-models-on-cheap-devices
source_site: TechRadar UK
source_slug: techradar-uk
description: Magnitude uses NVMe SSD storage to help ordinary computers run massive
  AI models locally, reducing dependence on expensive graphics cards.
image: https://cdn.mos.cms.futurecdn.net/ncdg4t4emn3xnp4JyNNG4g-1920-80.png
published: '2026-12-08T00:00:00Z'
scraped_at: '2026-12-08T18:11:04Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people: []
locations:
- Rust
organisations:
- AI
- AMD
- Apple Silicon
- Claude Code
- Cline
- GPU
- Magnitude
- NVIDIA
- OpenCode
- SSD
- TechRadar Pro
---

![Magnitude uses NVMe storage to overcome limited graphics memory.](https://cdn.mos.cms.futurecdn.net/ncdg4t4emn3xnp4JyNNG4g-1920-80.png)

* **A 64GB MacBook reportedly runs a massive 180B AI model locally.**
* **Magnitude uses NVMe storage to overcome limited graphics memory.**
* **Expensive graphics cards may no longer be essential for massive AI models.**

Running massive AI models locally has traditionally required expensive graphics cards, with powerful workstations sometimes costing a fortune.

An experimental open-source project called Magnitude is challenging that requirement by using NVMe SSD storage to help computers run models exceeding their available graphics memory.

Written in Rust, the software reportedly allows a MacBook with 64GB of unified memory to run a 180-billion-parameter model at approximately 56 tokens per second.

## Magnitude uses SSD storage instead of loading entire AI models into graphics memory

The software takes advantage of how certain large AI models operate, particularly those that activate only selected parts of their networks when generating responses.

Instead of loading every component into GPU memory, Magnitude keeps frequently needed data readily available and stores less frequently used data on an NVMe drive.

This is possible because large AI models do not use all their components at once when generating responses.

According to Magnitude, only about 5% of a model's components are activated for each token, while the remaining parts stay inactive until needed.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Rather than forcing the entire model into the computer's graphics memory, Magnitude keeps frequently used components there and stores the rest in RAM and SSD storage.

This frees up valuable graphics memory while allowing the software to retrieve other components whenever the AI needs them.

Magnitude uses this characteristic to avoid filling expensive graphics memory with information that the GPU does not immediately need.

While the graphics processor handles its current calculations, Magnitude predicts which components will be required next and retrieves them from the SSD.

This allows the software to prepare upcoming information while processing continues, rather than waiting until the GPU requests every component.

The project also uses direct storage access to retrieve model information without relying on conventional operating-system swapping.

Its read-only approach avoids rewriting stored model weights during normal operation.

Magnitude supports Apple Silicon, NVIDIA, AMD, and Intel hardware, including computers that operate without dedicated graphics cards.

Users can access the software through a desktop application, command-line interface, or Docker, depending on their preferred installation method.

## Running massive AI models locally without expensive graphics cards

One particularly interesting feature is its ability to assess computer performance before users download enormous AI models.

Magnitude automatically benchmarks available hardware and estimates how quickly compatible models can run on the machine.

The software also connects with popular AI coding assistants, including Claude Code, Codex, OpenCode, and Cline.

Users can establish these connections through a simplified interface without manually entering numerous commands.

A reported demonstration involving a 64GB MacBook and a 180-billion-parameter model illustrates the potential hardware savings.

At approximately 56 tokens per second, the reported performance suggests that large language models could become accessible without the need to purchase workstation-class graphics hardware.

However, Magnitude does not physically transform an SSD into VRAM. Instead, it uses the drive as additional storage for model components that cannot fit in graphics memory, retrieving them when processing requires them.

The project is available under the Apache 2.0 license, making its software free and open source.

Its approach could make running large AI models locally less dependent on expensive graphics processors, particularly for computers equipped with fast NVMe storage.
