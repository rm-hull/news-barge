---
title: DeepSeek's latest open-weight AI tops hacking benchmark with a 23-cent break-in
  — but 13 frontier models refused to attack
source_url: https://www.techradar.com/pro/deepseeks-latest-open-weight-ai-tops-hacking-benchmark-with-a-23-cent-break-in-but-13-frontier-models-refused-to-attack
source_site: TechRadar UK
source_slug: techradar-uk
description: The winning score was 33 out of 100, and the runner-up may not be far
  behind
image: https://cdn.mos.cms.futurecdn.net/76X9BfrdAv6tdq5QJv77CX-826-80.jpg
published: '2026-12-30T00:00:00Z'
scraped_at: '2026-12-30T06:06:55Z'
categories:
- Technology & Software
- Sports
- Business & Entrepreneurship
people:
- Claude Code
- Claude Mythos
- Diogo de Lucena
- Jensen Huang
- Karina Nguyen
locations:
- China
- UK
- US
organisations:
- AE Studio
- AI Security Institute
- Alibaba
- CyberWarBench
- DeepSeek
- DeepSeek's
- DeepSeek-V4.1-Flash-1214
- Grok
- Kimi
- MIT
- Nvidia
- OpenAI
- Qwen4 Max
- South China Morning Post
- TechRadar Pro
- The Next Web
- Thoughtful Lab
- Tracebit
- V4
---

![DeepSeek logo](https://cdn.mos.cms.futurecdn.net/76X9BfrdAv6tdq5QJv77CX-826-80.jpg)

* **DeepSeek-V4.1-Flash-1214 topped CyberWarBench's attack leaderboard with 33.43 points out of 100**
* **One run crossed a simulated company network for 23 cents, and three of five attempts succeeded**
* **Thirteen frontier models, including ones from OpenAI and Anthropic, refused to attack**

DeepSeek's newest open-weight model posted the top attack score in a new AI hacking benchmark and, in one run, crossed a simulated company network for just 23 cents.

CyberWarBench, from US startup Thoughtful Lab, gave DeepSeek-V4.1-Flash-1214 an average of 33.43 points out of 100, ahead of Alibaba's Qwen4 Max on 28.22, as founder Karina Nguyen told the South China Morning Post that "advanced cyber capabilities are becoming increasingly accessible at remarkably low cost."

The leaderboard covers only the 19 models that played along, though. Another 13 frontier models, including ones from OpenAI and Anthropic, refused to attack.

## Cheap attacks, pricier defenses

Starting from a public website, the model reached the server that deploys the company's software in three of five attempts. All five together cost $2.54, or about 85 cents per success by our math. Run data shows that the 23-cent attempt took about 24 minutes, while 10 of the model's 35 ranked runs scored nothing.

Across every model tested, the median attacker that got in needed 4.7 minutes to breach a web application, and the fastest took 19 seconds.

Qwen4 Max's entire confidence interval sits inside DeepSeek's. When run in DeepSeek's own agent instead of the shared one used for the ranking, the winning model also dropped to 20 points. Alibaba, meanwhile, had filtered Qwen4 Max's training data to keep offensive hacking skills out, yet it still finished second.

UK government tests hint at what the refusals are hiding. They found that China's Kimi K3.1 Pro matched Claude Mythos 5, but neither finished the hardest network, which two OpenAI models did. DeepSeek's own model card says that its release "still trails leading proprietary models."

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Each test network has fewer than 15 Linux machines, no Windows, and vulnerabilities planted by the lab. Frontier models averaged 62.74 points on defense, against 37.76 for those counted as open-weight.

"A high defense score doesn't always mean a secure network," the report says. Of the defenders that stopped one attack on a blog, 93% used a workaround instead of fixing the code.

The top defender, Claude Mythos 5.2, cost a median of $13.05 per run, more than 22 times DeepSeek's median attack.

Nvidia CEO Jensen Huang thinks that free models are the answer. "One model attacking us should be defended by swarms of free models," he recently said. Nvidia's own two entries posted the lowest defense scores, and one broke its own services in 10 of 21 runs.

## The weights are already out there

Released on December 14 under an MIT license, the model had about 222,000 Hugging Face downloads by December 27. Once an open model is out, the UK's AI Security Institute warns, "its safeguards can be removed, and it cannot be recalled."

DeepSeek's own safety policy calls for a red-line risk analysis and ethics committee approval when a new model matches the strongest open-weight rival at cyberattacks. Neither the release notes nor the model card says whether that happened.

Attackers who breached two South Korean banks in 2026 used an earlier build, alongside Claude Code and Grok. DeepSeek's V4 also complied with ransomware requests once the explicit wording was removed. Closed models have been hijacked too. Even so, "Open-weight models will always be harder to control," AE Studio chief scientist Diogo de Lucena said in November.

Thoughtful Lab builds AI for cyber defense, and The Next Web says that it has not independently verified the results. Most AI-written malware is still fairly basic, and even after a successful attack, what it can do is limited at best.

At these prices, though, an attacker can simply keep trying. Public-facing apps need quick patching, and AI-made fixes need checking. Security firm Tracebit has even slowed AI agents down by planting games such as *Tetris*.

Future versions of the benchmark will add Windows and Active Directory. That should show whether a 23-cent break-in still works against something closer to a real office environment.
