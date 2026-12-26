---
title: A new AI architecture cuts inference energy by over 96%
source_url: https://www.techradar.com/pro/our-brains-dont-need-data-centers-to-generate-language-so-whats-stopping-us-from-using-language-models-that-could-assist-you-all-day-on-a-single-battery-charge-experts-build-a-new-llm-which-uses-96-less-energy-could-this-be-the-silver-bullet-for-ai-power-issues
source_site: TechRadar UK
source_slug: techradar-uk
description: Cutting matrix multiplication slashed AI power use by 96%, yet the model
  still beat standard transformers on two key reasoning tests
image: https://cdn.mos.cms.futurecdn.net/bPQm59awCHzFiaTCAWU6HM-1920-80.jpg
published: '2026-12-26T00:00:00Z'
scraped_at: '2026-12-26T09:47:05Z'
categories:
- Technology & Software
people:
- Jason Eshraghian
locations:
- Santa Cruz
organisations:
- Electrical and Computer Engineering
- Intel
- MLGRU
- MatMul-free Linear Gated Recurrent Unit
- Nvidia
- TechRadar Pro
- University of California
---

![AI Brain](https://cdn.mos.cms.futurecdn.net/bPQm59awCHzFiaTCAWU6HM-1920-80.jpg)

* **Researchers develop a language model that uses over 96% less energy**
* **Removes calculations responsible for substantial processing demands**
* **Conventional LLMs can require billions of multiplication operations per generated token**

Artificial intelligence could become considerably less demanding on electricity if researchers succeed in developing language models requiring substantially fewer computing operations.

Engineers at the University of California, Santa Cruz, have developed an alternative architecture that consumes more than 96% less energy during inference.

The experimental system also achieves accuracy relatively close to conventional alternatives, potentially allowing advanced AI applications to operate on devices with limited battery capacity.

## Eliminates conventional calculations to reduce AI power consumption

The new architecture, called MatMul-free LM, changes how LLMs process information by removing a computational operation responsible for substantial processing requirements.

Conventional systems depend heavily on matrix multiplication, which requires processors to execute enormous numbers of mathematical operations whenever they generate additional text.

For a model containing 2.7 billion parameters, conventional processing can involve approximately 2.7 billion multiplication operations when producing a single token.

The researchers instead restricted numerical weights within their architecture to three possible values: -1, 0, and +1, representing subtraction, omission, and addition, respectively.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

This arrangement reduces computational requirements because processors can perform much of the necessary work through simpler mathematical operations.

They also replaced conventional attention mechanisms with another component called MatMul-free Linear Gated Recurrent Unit (MLGRU).

Rather than repeatedly examining relationships across previously processed information, this mechanism maintains an evolving record of earlier inputs.

It subsequently modifies that record whenever additional information arrives, reducing the calculations required during successive stages of language generation.

The researchers tested their architecture using Intel's Loihi 2, a specialized processor designed to reproduce certain characteristics associated with biological neural systems.

These processors differ from conventional GPUs, which currently handle substantial workloads involving AI applications.

Their experiments recorded an energy reduction exceeding 96% compared with similar transformer models running on GPUs, while also requiring less memory.

“Our brains don’t need data centers to generate language, so what’s stopping us from using language models that could assist you all day on a single battery charge?” said Jason Eshraghian, an Assistant Professor of Electrical and Computer Engineering and team lead.

“We broke language models’ dependence on matrix multiplication, allowing them to run on brain-inspired chips, where they used over 96% less energy than comparable transformers on GPUs.”

## Performance did not weaken

The researchers recorded an average accuracy of 49.9% across six benchmarks, slightly below the 50.7% achieved by conventional models.

Interestingly, the experimental model outperformed conventional alternatives in two individual tests, ARC-Challenge and OpenBookQA.

These results indicate that the reduction in electricity requirements did not produce an equivalent decline across the selected performance measurements.

However, the difference between the average scores does not establish that the experimental architecture can match conventional systems across every application.

The research could become particularly relevant as technology companies explore ways to deliver AI services without relying entirely upon centralized computing infrastructure.

Although inference requires fewer resources than initial model training, processing large volumes of simultaneous requests still consumes considerable electricity.

Consequently, Nvidia has reportedly considered converting more than 130 former telecommunications facilities into smaller computing installations for distributing AI services.

Some cannabis businesses facing declining revenues have also considered converting existing properties into facilities capable of accommodating computing equipment.

The researchers believe their architecture could eventually allow smartphones and wearable devices to handle more sophisticated language-processing tasks locally.
