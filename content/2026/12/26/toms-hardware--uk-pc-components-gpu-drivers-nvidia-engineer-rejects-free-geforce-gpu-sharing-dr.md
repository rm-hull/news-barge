---
title: Nvidia engineer rejects free GeForce GPU-sharing driver for the Linux kernel,
  calls its developer’s email ‘nonsensical LLM word salad’ — Open-IOV dev alleges
  conflict of interest, is told to ‘stop harassing this project’
source_url: https://www.tomshardware.com/uk/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project
source_site: Tom's Hardware
source_slug: toms-hardware
description: Nova maintainer Alexandre Courbot rejects Open-IOV’s in-kernel GPU-sharing
  driver for GeForce cards, saying it belongs in user space.
image: https://cdn.mos.cms.futurecdn.net/tGCdojtNuwPvq8mpFLx6rG-2560-80.jpg
published: '2026-12-26T00:00:00Z'
scraped_at: '2026-12-26T17:38:56Z'
categories:
- Technology & Software
- Hardware
people:
- Alexandre Courbot
- Arthur Rasmusson
- Danilo Krummrich
- John Hubbard
- Linus Torvalds
- Shane Downing
- Silas Müller
- Tom
locations:
- Müller
- Nova
- Rust
organisations:
- AI
- Caraxes
- GPU
- GeForce
- Get Tom's Hardware
- Google News
- Linux
- Nova
- Nvidia
- Open-IOV
- Rasmusson
- Red Hat
- Shane Downing
- Tom’s Hardware
- University of Stuttgart
- VM
---

![Nvidia GeForce RTX 5090 Founders Edition graphics card tilted above green wave shapes on a black background](https://cdn.mos.cms.futurecdn.net/tGCdojtNuwPvq8mpFLx6rG-1920-80.jpg)

Alexandre Courbot, an Nvidia engineer who co-maintains Nova, the Linux kernel’s new open-source Nvidia graphics driver, declined a proposal on the mailing list to add Open-IOV to the kernel. Arthur Rasmusson’s driver lets multiple virtual machines (VMs) share one GeForce GPU, a licensed feature typically relegated to enterprise cards, for free. Courbot called Rasmusson’s email “nonsensical LLM word salad,” and the latter replied by saying there’s a conflict of interest for this paid feature; John Hubbard, also of Nvidia, chimed in to tell him to “stop harassing” the Nova project.

Recent Nvidia cards, from the RTX 20-series and up, hand housekeeping to a small processor inside the GPU, known as the GPU System Processor, or GSP. The Open-IOV driver gives each VM a fake GSP so that Nvidia’s standard driver runs in that VM without modification, and without the need to have a paid vGPU license. This works as an add-on that users can install themselves.

If the project ended up being accepted into the kernel, it would come with Linux and be maintained alongside it, rather than needing to be rebuilt with every update. Nova is also getting GPU sharing, but it relies on the traditional SR-IOV method, which is a hardware feature that allows one card to appear as many. As Rasmusson points out, retail GeForce cards lack this feature, so they would not be able to use it with Nova.

He did ask for feedback as early as Dec. 19, although no code had yet been submitted. The first “no” came within hours from Nova’s other maintainer, Danilo Krummrich of Red Hat, which maintains open-source enterprise software. He made it clear that Nova is the chosen route for the hardware and there is no room for duplicate efforts. Undismayed, Rasmusson came back four days later with a long email offering to rebuild the driver in Rust on top of Nova; this is the message Courbot called word salad.

Courbot’s technical objection is that faking the GSP inside the kernel means chasing Nvidia firmware interfaces, which are undocumented and variable, for a “forever-growing list of proprietary guest drivers,” a guest being a client VM run through the host. He says that work belongs in user space, meaning an ordinary program *outside* the kernel.

AI assistance is not banned here, as Linux creator Linus Torvalds has made clear this year, although a human must still answer for it. Rasmusson denies that his proposal is “LLM-generated noise.” He also disputes the “undocumented” claim, as Nvidia publishes the relevant GSP structures as open source. Nova already uses them. Meanwhile, Hubbard replied that the maintainers had been civil, but that the Nova project has no obligation to merge “the resulting dumpster fire.” Open-IOV, in his eyes, is merely an “AI-powered hobby.”

Courbot’s cited alternative is Caraxes, made by Silas Müller at the University of Stuttgart. It also fakes the GSP for unmodified drivers but does so as a normal program on the host, although Müller says it’s an “AI coded prototype.” He also says a solution mostly does not require kernel code, but that a kernel interface can do jobs user space can’t do well, such as safe memory mapping checks.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

Caraxes runs Windows 11 and Linux VMs, with performance close to full speed in heavy GPU computing in Müller’s tests, but not in games or smaller jobs, and only has results from a single RTX 2070. It also should only run with “at most one VM” for now because two can use up the card’s memory; Open-IOV reports four at once on newer cards.

|  |  |  |
| --- | --- | --- |
| Two ways to share a GeForce card between VMs |  |  |
| Header Cell - Column 0 | Open-IOV | Caraxes |
| Runs in | Linux kernel module | User-space program |
| Courbot’s view | Refused | Suggested route |
| Status | Version 1.0.9 | Research prototype |
| Developer-tested GPUs | RTX 2080 Super Max-Q, 3090, 4090, 5090, DGX Spark | RTX 2070 |
| VMs at once | Four tested | One advised for now |
| VM systems | Linux, Windows 10 | Linux, Windows 11 |

Open-IOV is still available and can be downloaded and installed, as before, with Version 1.0.9 arriving on Dec. 23. Rasmusson now reports live test results for the RTX 3090 and 5090 GPUs, which the project lacked before.

Updating and maintenance are on Rasmusson’s shoulders as, with the project outside of the kernel, it’s up to him to keep pace with kernel updates. He’s aware of the commitment, saying the project is here for “the multi-year haul,” which is just as well, as the VM feature is handy for enthusiasts who want separate VMs for work and play on existing RTX cards.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
