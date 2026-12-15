---
title: China's DeepSeek trained its newest AI on Huawei’s Ascend 950DT alongside Nvidia
  GPUs — claims the V4.1 Flash model now writes Ascend kernels that run about 3.57x
  faster than its predecessor
source_url: https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor
source_site: Tom's Hardware
source_slug: toms-hardware
description: DeepSeek says V4.1-Flash-1214 was jointly trained on Nvidia and Huawei
  Ascend 950DT GPUs and adds computer use at the same price.
image: https://cdn.mos.cms.futurecdn.net/qRodGfme633bmQPxBV3nzi-1920-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-15T11:59:10Z'
categories:
- Technology & Software
- Hardware
people:
- Chubby
- Claude Code
- Claude Opus
- DeepSeek
- Shane Downing
- Tom
locations:
- China
- DeepSeek Harness
- US
organisations:
- AI
- Ascend
- Blackwell
- CUDA
- Cursor
- DeepSeek Harness
- Get Tom's Hardware
- Google News
- Huawei
- MIT
- Nvidia GPUs
- Nvidia-Ascend
- Shane Downing
- Tom’s Hardware
- Tsinghua University
---

![DeepSeek’s blue whale logo on a smartphone screen](https://cdn.mos.cms.futurecdn.net/qRodGfme633bmQPxBV3nzi-1920-80.jpg)

DeepSeek, a Chinese AI research company, has updated its V4.1 Flash model, which it says was trained jointly on Nvidia GPUs and Huawei’s Ascend 950DT accelerators. In DeepSeek’s own test, the new version writes kernels for the Ascend chip with about a 3.57x speedup over the previous version, and it can now operate a computer by itself. It’s already live in the company’s chat app, website, and API, under the same name and price, so users don’t have to change anything.

The Ascend 950DT is Huawei’s accelerator for decode — generating an answer — and for training. Its top version has 144GB of high-bandwidth memory, half the 288GB on Nvidia’s GB300, and 4 TB/s of memory bandwidth. Its 2 PFLOPS of FP4 compute is only 13% of the GB300’s peak dense FP4 figure. DeepSeek’s use of it for training matters because Nvidia’s Blackwell chips, including the GB300, are not permitted for sale in China. As a result, Chinese labs have to rely on older Nvidia chips, Nvidia hardware abroad, or domestic chips like the 950DT.

DeepSeek didn’t say how much training ran on each chip type, which Nvidia GPUs it used, or even which stage of training ran on the Ascend. The update, which DeepSeek calls 1214, is the same mixture-of-experts model it launched in September, at 552 billion parameters by the company’s count, and it runs only part of itself for each word. DeepSeek previously trained its V3 model on 2,048 Nvidia H800s.

An accelerator kernel is a small, often hand-tuned program that runs a piece of a model’s math on a particular chip. Nvidia has years of these built up around CUDA, its software platform, while a newer chip like the 950DT has far fewer, so more have to be written. DeepSeek says the updated model is stronger at the skills it needs for its own training, which include “kernel development and framework design.”

To measure that, DeepSeek built an internal test, Internal-Ascend-Kernel-Bench, which evaluates how well a model writes complex kernels for the accelerator. The new version passed 65.3% of its tasks on the first try, against 50.0% for the October version, 1017, and 6.7% for the larger V4-Pro. DeepSeek’s chart also shows a 3.57x speedup over the October version, likely a measure of how fast the kernels each model wrote ran, averaged across tasks as a geometric mean. That’s a potential narrowing of the software gap against CUDA, and it suggests the model can be tuned for the very chip it was trained on.

![DeepSeek bar chart: its V4.1-Flash-1214 model passes 65.3% of an internal Ascend 950DT kernel-writing test, up from 50.0% for the previous version and 6.7% for V4-Pro](https://cdn.mos.cms.futurecdn.net/rjTSiUsNFzsjPG7KV5GMw3-1200-80.png)

The company also said it’s “building towards recursive self-improvement,” or RSI, which is when a model helps build what it uses to train so that each version can improve the next. That line drew attention on X, where the AI news account Chubby wrote that DeepSeek is “now officially working on recursive self-improvement.”

> DeepSeek is now officially working on recursive self-improvement.They have even developed two internal benchmarks to measure how well their models can contribute to their own training.This includes optimizing training infrastructure, writing more efficient kernels for Huawei's AI chips and identifying performance bottlenecks in large-scale compute clusters.On their internal kernel benchmark, DeepSeek went from 6.7% with V4 Pro to 65.3% with today's V4.1 Flash release. So a very significant jump.I dont expect US frontier to slow down anytime soon when China is going all in on RSI.December 14, 2026

On public benchmarks, the new model beats the older version on all five that DeepSeek lists, with a large jump in Terminal-Bench 4.1, which tests how well agents complete tasks in a command-line terminal: the score went from 39.2 to 61.1. In THU-ResearchMath, a set of 65 undisclosed research-level math problems from Tsinghua University, the leap was even wider, from 42.7 to 65.7.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSeek-reported benchmarks for V4.1 Flash 1214 and rivals; \* marks OSWorld’s offline subset |  |  |  |  |  |  |
| Benchmark | V4.1 Flash 1214 | V4.1 Flash 1017 | MiniMax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 |
| Terminal-Bench 4.1 | 61.1 | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | 13.1 | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 83.3\*| 74.9\* | 80.0 | 79.6 | 75.5\*| 87.2\* |
| THU-ResearchMath | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 |

Against rivals, though, SWE-sweep, a coding-agent test, is the only benchmark where the model beats all four, scoring 13.1, ahead of GPT-6.2 Sol’s 11.6 and Claude Opus 5.5’s 10.1. It’s still a big step over the old version, and the company says the model is on par with open-source models “several times its size.”

The update also adds computer use: the model looks at the screen in an application window and decides where to click, what to type, or when to scroll. The agent app carries out each action, then sends the result back for the next step. DeepSeek says it can run in the background on even long, multi-step tasks, once it’s given permissions and clear instructions.

It works in DeepSeek’s own agent app, DeepSeek Harness, as well as in Codex and OpenCode. Claude Code and Cursor can use it through a Model Context Protocol server, a standard way to connect tools to AI apps. In DeepSeek Harness, the option is off by default under Plugins, presumably for safety. It runs on macOS 14 or later and Windows 11 x64. Popular frontier models already have this capability.

The price is unchanged, at $0.30 per million uncached input tokens and $1.20 per million output at peak, with off-peak rates half that, which makes trying the model out more convenient. The weights are also public on Hugging Face under the MIT license so that it can be run and tested independently, at least on the public benchmarks. What’s left to watch is what users and outside testers get out of the model, and whether DeepSeek says more about the Nvidia-Ascend training split.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
