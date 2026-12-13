---
title: Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned
  Nvidia B300 GPUs — disguised 'B30Z' cluster packs 3x the chips DeepSeek used for
  V3
source_url: https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3
source_site: Tom's Hardware
source_slug: toms-hardware
description: Deleted lines in GitHub posts say Baidu trained ERNIE-5.5-Omni-Flash
  on 768 nodes of Nvidia B300-class B30Z GPUs.
image: https://cdn.mos.cms.futurecdn.net/HyjkjW3DdAhTdeC82Qiz7Q-2062-80.jpg
published: '2026-12-13T00:00:00Z'
scraped_at: '2026-12-13T21:23:31Z'
categories:
- Technology & Software
- Hardware
people:
- Jensen
- Pavan
- Shane Downing
- Steve
- Tom
locations:
- China
- GitHub
- Japan
- Johor
- Malaysia
- Taiwan
- U.S
organisations:
- Alibaba
- Alice Haung
- B300s
- B30Z
- B30Zs
- Baidu
- Blackwell Ultra
- China Telecom
- DeepSeek
- ERNIE
- Get Tom's Hardware
- GitHub
- Google News
- Kimi chatbot
- Moonshot AI
- NY Times
- Nvidia
- OpenAI
- PaddlePaddle
- Shane Downing
- Tom’s Hardware
---

![Nvidia DGX B300 server chassis with a gold front panel on a black background](https://cdn.mos.cms.futurecdn.net/HyjkjW3DdAhTdeC82Qiz7Q-1920-80.jpg)

Baidu appears to have trained one of its ERNIE models, its family of AI models and chatbots, on an estimated 6,144 banned Nvidia B300 GPUs. The B300 is Nvidia’s Blackwell Ultra flagship, and the U.S. currently bars the company from selling it to China, with smuggling being a primary concern in the AI race. The use of the “B30Z” GPUs came out by accident when a developer working on PaddlePaddle, Baidu’s AI software framework, revealed the training run hardware in public GitHub bugreport posts, then curiously deleted those lines minutes later, as noticed by OpenAI researcher Pavan.

> Is China using 6,000 illegal Nvidia B300s to train ERNIE 5.5?!I found a series of edited github PRs/issues that have tons of info on baidu's training setup that I don't think was meant to be public.An engineer from Baidu published a GitHub bug report that said “768 节点 B30Z” (768 B30Z nodes) ...and then a few minutes later, that line was scrubbed from GitHub pic.twitter.com/F5wwSRMcr3December 11, 2026

B30Z isn’t a name Nvidia uses, but Chinese companies often run restricted chips under their own labels. For example, Alibaba lists B300s as “L20D” in public code, according to research blog *Promontory Labs*, and B30Z is another such alias used by Baidu. There are additional hints: one of the lines deleted also tagged it “SM 10.3,” a version number an Nvidia GPU reports to indicate its compute features, and Nvidia only gives that one to the B300 and its sibling GB300. Baidu’s documentation also puts B30Z at 275GB of memory per chip, close to the B300’s 288GB, ruling out the China-specific B30A, which reportedly has less.  
The deleted line puts the server count at 768, and at eight GPUs per node, the total comes out to three times the 2,048 Nvidia H800s DeepSeek, a Chinese AI model maker, used to train its V3 model. What’s not known from the leaked details is where these GPUs are actually located, important because the restrictions are in part geographical. However, Blackwell chips have been found in mainland China belonging to more than a dozen Chinese companies, so this would not be an isolated incident. Researchers say it’s possible to link banned chips to specific models with statistical analysis, but in this case there is a direct record.

![Diagram showing two deleted GitHub lines, Nvidia&#039;s compute capability list and Baidu&#039;s cloud docs pointing to about 6,144 B300-class GPUs](https://cdn.mos.cms.futurecdn.net/6bhgVsPKR246XUt2NUMJ6U-1200-80.png)

Current U.S. export controls bar Nvidia from selling data-center Blackwell chips, the B300 included, to China, and the only legal way a Chinese company gets to use B300 time is by renting servers abroad. Alternatively, smuggling is an option, and it is happening: black-market B300 racks have reached $2.8 million, and Taiwan indicted people earlier this year for attempting to route 64 B300 servers through Japan to China. Also, in October it was reported that B300s ended up inside state-owned China Telecom’s network. Nvidia has said that chip smuggling is just “a drop in the bucket,” but that is difficult to quantify under these conditions.

Even if the revealed GPUs are B300s, it’s not proof of wrongdoing due to the renting loophole — Alibaba has been running GB300s serving Moonshot AI’s Kimi chatbot in a data center in Johor, Malaysia — although last month the U.S. moved to restrict even that type of access. The chips in question were training Baidu’s ERNIE-5.5-Omni-Flash model, a sibling of the ERNIE 5.5 Flash model Baidu released in November, and that is certainly the type of activity the restrictions are targeting.

The posts that inadvertently provided the evidence in two community code repositories are no longer public, so screenshots are now the main record. B30Zs still appear in Baidu’s code, though, as a change submitted to PaddlePaddle’s main repository still reports its tests passing on that hardware. This incident now suffers from a bit of the “Streisand effect” as the changes have only increased scrutiny while tensions over AI continue to rise between the U.S. and China.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.

* I could of swore Jensen said this didn't happen. His chips don't get smuggled. Until he did... after being busted by the NY times and awkwardly testistified to lawmakers. For those in the know who watch Steve at GN... he did a piece on it LONG before the NY Times dropped the Alice Haung bomb along with the smuggling charges.  
  I can't see this biting him and Nvidia in the arse atm. Or wait sorry I meant I can. Reply
