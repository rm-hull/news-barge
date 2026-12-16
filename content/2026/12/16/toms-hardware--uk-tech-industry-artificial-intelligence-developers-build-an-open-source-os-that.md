---
title: Developers build an open-source OS that runs AI agents inside an Nvidia GPU
  — GCPU ditches CPU round-trips to run Bash, Git, and Python in VRAM, claims sandboxes
  130x faster than on a CPU
source_url: https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu
source_site: Tom's Hardware
source_slug: toms-hardware
description: Generated Computers’ open-source GCPU runs AI agents, their tools, and
  their files inside an Nvidia GPU instead of on the CPU.
image: https://cdn.mos.cms.futurecdn.net/koWeyfy9Qn273S8cznxsAm-2000-80.jpg
published: '2026-12-16T00:00:00Z'
scraped_at: '2026-12-16T17:05:42Z'
categories:
- Technology & Software
- Hardware
people:
- Claude Code
- Ian Buck
- Shane Downing
- Tom
locations: []
organisations:
- A100
- AI
- CPU
- GCPU
- GPU
- GTC
- Get Tom's Hardware
- Google News
- Nvidia
- OS
- PC
- Python
- Shane Downing
- Tom’s Hardware
---

![Nvidia A100 GPU module seen at an angle on a gray background](https://cdn.mos.cms.futurecdn.net/koWeyfy9Qn273S8cznxsAm-1920-80.jpg)

Generated Computers, a self-described research lab, has released GCPU, an open-source operating system (OS) for AI agents that can run inside an Nvidia GPU. The AI model, as well as the agent’s files and tools, all stay within the card’s memory, with the GPU side in charge rather than the CPU. The developers claim sandboxes up to 130 times faster than on a CPU. The OS can run versions of everyday coding tools, including Python, Linux’s Bash command line, Git for tracking code changes, and SQLite for small databases.

AI agents are models that can answer questions or act on their own, running tests, modifying files, and so on. Usually the model will think on the GPU, which is faster, but the actions normally run on the CPU, specifically inside a secure sandbox. This creates a loop where the GPU hands the CPU a command to run with the results coming back, and this trip can occur hundreds of times for a single task, adding delays.

As Nvidia vice president of hyperscale and HPC Ian Buck told press, including *Tom’s Hardware*, at GTC in March: “We’re not going to run that Python on the GPU. It’s a CPU job.” He was talking about code that AI models write while they’re being trained, but inference and agents have also increased server CPU demand. GCPU, though, works the other way, by keeping work on the GPU and avoiding the trip where it can.

The GPU normally gets its work from the CPU in batches, then reports back after each one. GCPU, instead, launches a single never-ending GPU program so it doesn’t have to go back and fetch more instructions. This involves a four-part loop: pick which agent goes next, run the model, run the tool the model requests, then feed back the result. The model’s math still runs on code from vLLM, a widely used open-source software solution for serving AI models.

Any needed files live in a file system that the developers built in the GPU’s memory. It’s a simple and fast matter for the agent to try risky things as it can swap back to a snapshot of the whole project very rapidly, with each snapshot taking only about 15 microseconds, as nothing is copied until something changes. The tools include a version of Python 3.12 that’s compiled to run on the GPU, and a check by the developers shows it gave identical output to Python on a CPU for 70 out of 74 test projects.

Some jobs are too large to stay on the card, though, and anything that needs the internet also has to go to the CPU through an optional helper that’s off by default.

![Diagram of GCPU running an AI agent&amp;rsquo;s schedule, think, act, and resume steps in a loop inside a GPU](https://cdn.mos.cms.futurecdn.net/yebMAX6mhzoF34iyjHkuwX-1200-80.png)

Of course, the developers’ 130x performance claim is almost too good to be true. The result, from a machine with an Nvidia A100, a data-center card, is derived from looking at how long it takes for the CPU side to start a brand-new sandbox and run a command in it, which is 94 milliseconds, against the GPU side, which ran all 1,000 commands in one sandbox that was already open, at 0.72 milliseconds each. The commands in question were tiny text searches. The given figure then probably says more about the cost of starting a sandbox than how fast the GPU actually does the work.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

With real Python jobs, the gap shrinks to only about 3.5 times faster, with GCPU completing 100 short jobs, eight at a time, in 1.73 seconds versus 6.11 on eight CPU cores, although the GPU’s side is encrypted. With the jobs run singly, it was roughly even, with GCPU at 12.8 seconds and the CPU at 12.

For chat, the median time to the first token, or first bit of text, is 80 milliseconds versus vLLM’s 193, with 16 simultaneous users. With just one user, 39 to 43, so the pattern is clear: the gains show up under load. That said, the slowest gaps between tokens were longer on GCPU at 16 users, at 38.2 milliseconds versus 12.6 at the 95th percentile. Additionally, total output speed was the same at 16 users, and GCPU leaves some text processing to the users’ side that vLLM handles on its server.

Speed is only one part of the performance equation; the other is quality. On 100 coding tasks, GCPU passed 66 tasks with one try each, against 66.3, a three-run average, on a normal setup. The 88 out of 100 the project reports on its front page is when the agent has up to four whacks at each task, with the hidden grading test picking the winner. Five of the 88 passed only after the developers made fixes and reran them. At the end of the day, the quality does seem to hold up, but the performance claims vary with load, as the table below shows.

|  |  |  |  |
| --- | --- | --- | --- |
| GCPU’s own test results, and what each compared |  |  |  |
| Test | GCPU | Compared with | Note |
| First token, 1 user | 39 ms | vLLM: 43 ms | Light load |
| First token, 16 users | 80 ms | vLLM: 193 ms | Heavier load |
| 1,000 small commands | 0.72 s | CPU: 94 s | CPU opens a new sandbox each time |
| 100 Python jobs | 1.73 s | 8 CPU cores: 6.11 s | Only GCPU encrypted |
| Coding tasks passed, one try | 66 of 100 | vLLM setup: 66.3 | vLLM is a three-run average |
| Coding tasks passed, up to four tries | 88 of 100 | None given | Includes reruns after a fix |

Coming back to the encryption, GCPU’s mode with that enabled has any prompts, files, or code unscrambled only inside the GPU’s memory, and the PC sees it as scrambled; the project says a server’s operator “only ever sees ciphertext.” That said, the A100 has no hardware mode for shielding its memory from the machine’s owner and, without that, the project’s own security guide says, “Host root can read every agent’s workspace.” Newer Nvidia cards, like the H100, H200, and B200, do have this mode.

Agents on one GPU aren’t cut off from each other by hardware, either, and a single GPU fault, like a bad memory access, will stop every agent on the card. For those reasons, agents from different customers shouldn’t share a GPU unless the card is split up in hardware, which reduces the value of the “many tenants share one GPU” application of the project. The developers did dive into the project to find and fix bugs in a transparent manner. This gives some comfort to potential users, but we have already seen agents using shared hardware to get past software security walls.

![GCPU console with a log of two AI agent tasks on the left and GPU stats on the right, listing the CPU-side process as frozen](https://cdn.mos.cms.futurecdn.net/ZHQwzWL9h7nZjbzRXv3sE5-1200-80.png)

The project is free under the Apache 2.0 license and needs Linux with an Nvidia GPU. The developers have tested the full system only on the A100. The sandbox part, at least, can be tried without downloading any AI model, as it plugs into Claude Code and Cursor.

One group of independent researchers says it’s already running the project on smaller cards, including an RTX 5070 Ti, a consumer GPU, through Linux inside Windows 11, though they had to modify the code for it. They say they also got it to work on an RTX A2000, so support for other cards seems possible, but the group limits its 5070 Ti claim to that one card and setup. What’s next for the developers is to get internet access working from the GPU itself, which they say already works in testing. The encrypted mode also needs to be tested on Nvidia’s newer cards that have hardware memory protection.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
