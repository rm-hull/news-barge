---
title: '''Wouldn''t have been possible with human hands'': OpenAI GPT-6.3 Astra is
  now playing vinyl records just by watching videos of the spinning grooves'
source_url: https://www.techradar.com/ai-platforms-assistants/chatgpt/openai-gpt-6-3-astras-latest-trick-is-playing-a-vinyl-record-just-by-scanning-a-video-of-the-grooves-as-the-lp-spins
source_site: TechRadar UK
source_slug: techradar-uk
description: No speakers for your record player? Just record the spinning LPs with
  your iPhone and GPT-6.3 Astra will take care of the rest.
image: https://cdn.mos.cms.futurecdn.net/8XDKKsaDK4M7ctdVUqvjtD-2000-80.jpg
published: '2026-12-26T00:00:00Z'
scraped_at: '2026-12-26T17:39:21Z'
categories:
- Technology & Software
people:
- Matt Beton
locations: []
organisations:
- AI
- Beton
- ChatGPT
- GPT-6.3 Astra
- OpenAI
- XDA Developers
---

![GPT-6.3 Astra playing a record](https://cdn.mos.cms.futurecdn.net/8XDKKsaDK4M7ctdVUqvjtD-1920-80.jpg)

* **Someone got GPT-6.3 Astra playing LPs from a video**
* **The sound quality is impressively high fidelity**
* **AI was responsible for the project's coding and math**

Since OpenAI launched its latest GPT-6.3 Astra model a few days ago, we've seen it put to use in a variety of impressive and scary ways — like putting shredded document fragments back together again. Now, a new record-playing trick has been showcased too.

As reported by XDA Developers, developer Matt Beton managed to get GPT-6.3 Astra in ChatGPT to play the music from a vinyl record by filming the spinning grooves with his iPhone and prompting the AI to analyze them.

"The phone's macro lens is used to repeatedly capture the surface of the record, and using only the pixels from these images we can reconstruct a recognizable sound," writes Beton in a blog post that explains the setup in detail.

Unlike some of the other capabilities we've seen from GPT-6.3 Astra, the setup isn't just a video and the ChatGPT app. What the AI model is doing in this instance is putting together the code and the math that can then produce the sounds.

## Capturing grooves, limiting noise

> 6.3-astra can play vinyl records with an iphone camera now btw [https://t.co/HPWw5gbHWQDecember](https://t.co/HPWw5gbHWQDecember) 21, 2026

Beton used an iPhone 17 Pro Max recording at 4K 60fps through the ultrawide camera to capture the raw footage. A minimum focal distance of 25mm, a shutter speed of 1/8000s, and ISO 100 were used to reduce motion blur and maximize the groove resolution.

From there, we have what the developer calls "some fiddly math" as well as "care with aligning record grooves across multiple images". Just giving the video to GPT-6.3 Astra doesn't work, but the AI built something that does.

The AI's code finds the position of each groove, and to stitch each pixel row into a continuous audio wave. A Fast Fourier Transform (FFT) technique, used in math to find underlying patterns, is also applied to limit extraneous noise as much as possible.

Sign up for breaking news, reviews, opinion, top tech deals, and more.

That leaves an end result that "almost certainly wouldn't have been possible with human hands", Beton says, and the project code is available if you want to try it yourself. The developer wants to improve the code even further, but it already works well.

![An Apple MacBook Air against a white background](https://cdn.mos.cms.futurecdn.net/LocVgRosBUWfJzDitFzhKR-140-80.png)

➡️ **Read our full guide to the best laptops1. Best overall:**Apple MacBook Air 13-inch M5** 2. Best budget:**Apple MacBook Neo** 3. Best Windows 11 laptop**Microsoft Surface Laptop 13-inch** 4. Best thin and light:**Lenovo Yoga Slim 9i** 5. Best Ultrabook**  
Asus Zenbook S 16
