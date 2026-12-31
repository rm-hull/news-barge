---
title: A malicious webpage can now tell which YouTube video you're watching
source_url: https://www.techradar.com/pro/a-malicious-web-page-can-spy-on-your-gpu-to-see-what-youtube-music-video-your-browser-is-playing-and-what-other-websites-youre-visiting-too
source_site: TechRadar UK
source_slug: techradar-uk
description: A new browser attack can identify the website you're visiting with 95%
  accuracy in just five seconds.
image: https://cdn.mos.cms.futurecdn.net/gqcnvTaWX8TaWF4LSNsEMj-970-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2026-12-31T21:22:01Z'
categories:
- Technology & Software
people: []
locations:
- Chrome
organisations:
- Apple
- GPU
- GPUScope
- Google
- Max Planck Institute for Security and Privacy
- Mozilla
- Nvidia
- Ruhr University Bochum
- TechRadar Pro
- ThinkPad
- Via Techspot
- YouTube
---

![boss coworker spying on worker screen pc](https://cdn.mos.cms.futurecdn.net/gqcnvTaWX8TaWF4LSNsEMj-970-80.jpg)

* **Malicious webpages can identify YouTube videos through shared GPU activity**
* **Researchers uncover a new way to spy on browser activity**
* **GPUScope identifies YouTube videos with 94% accuracy during testing**

Researchers have uncovered a browser-based attack which allows malicious websites to identify videos playing elsewhere and determine which other pages visitors access.

The technique, called GPUScope, exploits shared graphics processing resources to monitor activity across browser tabs without directly accessing their contents.

The research team from Ruhr University Bochum and the Max Planck Institute for Security and Privacy tested the technique across four computers.

## Shared GPU resources expose browsing activity

GPUScope works by measuring how quickly a graphics processor completes small tasks repeatedly submitted by a malicious webpage.

When another browser tab plays a video or displays a website, its graphics processing demands compete for the same hardware resources.

Those competing activities affect processing times, creating measurable differences that researchers used to identify specific websites and videos.

The team trained a machine learning model to associate these timing variations with previously observed browsing activities, allowing the attack to recognize familiar content.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

During testing, GPUScope identified the correct YouTube video in 94% of attempts on a ThinkPad laptop when examining 50 popular music videos.

Each identification attempt required approximately 30 seconds of measurements, while accuracy declined to 63% on a desktop using Nvidia's older GeForce GT 710 graphics card.

Website identification produced different results, with the same GeForce GT 710 achieving almost 95% accuracy when distinguishing between 100 websites.

Unlike video recognition, which required approximately 30 seconds, identifying an active website took only five seconds during the researchers' experiments.

The attack does not capture screen images or directly read browser information, instead relying on differences in GPU processing performance.

## Private browsing does not prevent cross-browser surveillance

GPUScope can operate across Chrome, Firefox, and Safari, meaning switching browsers does not necessarily prevent information leakage.

Researchers found that a malicious page running in Firefox could identify activity occurring in Chrome with almost 86% accuracy.

This means opening sensitive websites in separate browser windows or private browsing sessions does not automatically prevent the technique from recognizing activity elsewhere.

However, the attack has important limitations, particularly because its machine learning model must first receive training using a comparable graphics processor.

It can recognize only websites and videos included in its training data, meaning unfamiliar content may produce inaccurate identification results.

Additional browser activity also reduces reliability, with six simultaneously open tabs lowering website recognition accuracy to between 31% and 70%.

GPUScope's researchers described their work as the first browser-based hardware attack capable of reliably identifying video content alongside visited websites.

Their findings follow another investigation published in May, when researchers showed that browsing activity could be inferred through measurements of solid-state drive activity.

Google, Mozilla and Apple have acknowledged the GPU-related security issue, although none has prioritized releasing a specific correction for the technique.

The researchers recommend restricting the amount of GPU processing individual browser pages can request, reducing opportunities for malicious websites to monitor shared hardware activity.

Until browser developers introduce additional protections, closing suspicious webpages remains a practical precaution because GPUScope requires its own browser tab to remain active.

Via Techspot
