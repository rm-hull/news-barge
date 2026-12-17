---
title: Samsung squeezed a 70B AI model onto a $249 GPU with a catch — it now predicts
  text worse than an uncompressed 7B model
source_url: https://www.techradar.com/pro/samsung-squeezed-a-70b-ai-model-onto-a-usd249-gpu-with-a-catch-it-now-predicts-text-worse-than-an-uncompressed-7b-model
source_site: TechRadar UK
source_slug: techradar-uk
description: Impressive engineering, but nobody is posting the quality cost
image: https://cdn.mos.cms.futurecdn.net/YMkhZcZQMcQ6CmL7V3MhvF-2560-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T05:43:52Z'
categories:
- Technology & Software
people:
- Changdong Kim
- Dongkyu Kim
- Hyochan Chong
- Lee Jong-wook
- Llama
- Minseop Choi
- MyungJoo Ham
locations:
- Seoul
organisations:
- AI
- DBF
- GitHub
- Google
- Llama 3
- Meta
- NanoQuant
- Nvidia Jetson
- Samsung Newsroom
- Samsung Research
- Samsung Securities
- Superman
- TechRadar Pro
---

![Abstract neural network representing AI information processing.](https://cdn.mos.cms.futurecdn.net/YMkhZcZQMcQ6CmL7V3MhvF-1920-80.jpg)

* **Samsung Research's NanoQuant, an ICML 2026 paper first posted in February 2026, compresses Llama 2 70B to 5.75GB without retraining**
* **At 0.55 bits, the 70B model's perplexity roughly triples, making it worse than a 1-bit 13B model less than half its size**
* **The real advance is less obvious: one-GPU, 13-hour binary compression, not a frontier chatbot on a gaming laptop**

A viral post on X from an account called Superman claims Samsung has released a method called NanoQuant that shrinks a 70-billion-parameter large language model to 5.35GB and runs it at 20 tokens per second on an 8GB consumer graphics card.

Published on December 11 2026, the post passed 2,000 likes within days, and it closes by declaring that "Samsung just fit it on a gaming laptop."

NanoQuant exists, and its central result holds up, but it isn't new per se, and the post's headline figures come from two different versions of the research while omitting what happens to the model's output once it has been crushed to roughly half a bit per weight.

## Rebadged ten month old news that hides an all-important performance figure

NanoQuant is the work of four Samsung Research engineers: Hyochan Chong, Dongkyu Kim, Changdong Kim, and Minseop Choi. Their paper first appeared on arXiv on February 6, 2026, was revised in May and June, and was accepted to ICML 2026, which took place in Seoul in July. Samsung Research followed up with its own explainer on August 3, and the code has been on GitHub under an Apache 2.0 license since late May.

Conventional quantization trims each model weight from 16 bits to four or fewer. Binary methods go further, storing weights as +1 or -1, but the scaling factors and masks they need usually drag real storage back up to two or three bits per weight. NanoQuant instead approximates each weight matrix as the product of two thin binary matrices plus two small scaling vectors. Choose a low enough rank and the total cost, metadata included, lands below one bit per weight.

What separates it from earlier sub-1-bit work, including Samsung's own LittleBit, is that NanoQuant works after training. LittleBit and a rival method called DBF rely on quantization-aware training over 100 million to more than a billion tokens. NanoQuant calibrates on 128 text sequences (roughly 260,000 tokens) and compresses Llama 2 70B in 13 hours on a single Nvidia H100. That is a genuine advance, and it is the part the viral post gets right.

It does, however, miss a lot: It states that it resulted in a 5.35GB model with a 24x storage reduction, and both cannot be right. The original paper reported 5.35GB and a 25.8x reduction. The revised paper and Samsung's blog report 5.75GB and a 24x reduction. For context, a 24x cut to Llama 2 70B's 137.95GB lands at 5.75GB, so the post tends to quote an outdated figure alongside an updated one.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The post's claim of more than 3x faster decoding has a similar problem. The paper's 3.6x speedup over BF16 applies to the far smaller Llama 3.2 3B. No BF16 comparison exists for the 70B on an 8GB card, because the uncompressed model needs roughly 140GB.

Then there's the hardware, and the paper never mentions laptops at all. The test card was a desktop RTX 3050, Nvidia's entry-level GPU that launched at $249 in January 2022, which arguably makes the feat more impressive than the thread suggests. But 20.11 tokens per second is the best case, measured while generating just 32 tokens after a 128-token prompt.

At 1,024 generated tokens, throughput fell to 12.13 tokens per second, about 40% lower, and peak memory climbed to 6.2GB, leaving less than 2GB of headroom for longer conversations, the display, and anything else running on the card.

The part left out is also the most important bit here: To fit on the 3050, Llama 2 70B was compressed to 0.55 bits per weight, and at that setting its WikiText-2 perplexity, a measure of how well a model predicts text where lower is better, rose from 3.32 to 9.82.

That is roughly three times worse, and worse than an uncompressed Llama 2 7B, which scores 5.47 in the same table. It even trails NanoQuant's own 1-bit Llama 2 13B, which scores 8.71 in just 2.24GB. By the paper's own admission, a much smaller model compressed less aggressively beats the crushed 70B while using well under half the memory.

Newer models fare even worse under the same treatment. Llama 3 70B at 0.55 bits scored 19.69 against 2.86 uncompressed, close to seven times worse. The paper's size tables: it wouldn't fit on an 8GB card anyway. Llama 3's far larger vocabulary keeps roughly 3GB more of uncompressed embedding weights in memory, which would put a 0.55-bit version near 8.9GB. That may explain why the 8GB demonstration uses Llama 2, a model Meta released in July 2023, and not the frontier-class AI the post claims to bring to laptops.

The paper reports no reasoning benchmarks for the 70B configuration at all. Its zero-shot results cover 8B models at 1 bit, and they are sobering. Llama 3 8B fell from a 71.44% average across six common-sense tasks to 45.95%. On ARC-Challenge, a mostly four-option science quiz, it scored 20.31%, below what random guessing should manage. On BoolQ, a yes-or-no reading test where always picking the most common answer scores about 62%, it reached 61.47%.

The headline perplexity numbers are also flattered by calibrating and testing on the same dataset. In an appendix, the 1-bit Llama 2 7B scores 10.34 on WikiText-2 but 23.23 on C4 web text when calibrated on WikiText-2 alone. To their credit, the authors admit as much: Samsung's blog flags NanoQuant's "reliance on small calibration datasets, which may degrade performance on distribution shifts," and the paper concedes that outperforming 2-bit and 3-bit post-training methods "remains an open challenge for the sub-binary regime."

## Still impressive sans the viral frontier AI on a laptop claims

To be clear, this does not make NanoQuant vaporware or a useless play by any measure: It pushes post-training compression into territory that previously required expensive retraining, its custom CUDA kernels don't need tensor cores (they were also benchmarked on an Nvidia Jetson TX2 edge board), and its 1-bit results are considerably stronger than its 0.55-bit ones.

It also fits where Samsung is heading. In a Samsung Newsroom interview in late 2025, Samsung Research's Dr. MyungJoo Ham said that "The biggest bottlenecks in on-device AI are memory bandwidth and storage access speed," and added that Samsung Research could already run a 30-billion-parameter model in less than 3GB of memory. Phones and appliances look like a more plausible destination for this research than gaming PCs.

There is some irony in one of the world's biggest memory makers publishing a way to need 24 times less memory, at a time when Nvidia may stick with 8GB on mainstream GPUs and AI demand has sent DRAM revenue soaring. Analysts argue that efficiency gains tend to get spent rather than saved.

Discussing Google's TurboQuant compression method, Samsung Securities analyst Lee Jong-wook said that as long as AI firms compete on performance rather than cost, "optimization will not weigh on semiconductor demand," as TechRadar reported in April 2026. Others are attacking the problem from the opposite end, as Longsys did when it ran a 397B model on a 128GB mini PC by streaming idle experts from fast storage.

Running it yourself has its own limitations, especially for larger models. The repository provides compression scripts and CUDA kernels but no ready-made compressed models, so you would need to compress one yourself, ideally on at least an 80GB H100. The code is still being tidied up in the meantime: On December 13 2026, a contributor fixed a bug that prevented models from loading under the library version the project pins.

NanoQuant is smart research that makes binary compression practical without retraining. It does not, however, as the viral post suggests, put a frontier-class chatbot on your laptop, and the accompanying paper's numbers show that a smaller model compressed more gently remains the better bet for an 8GB card.
