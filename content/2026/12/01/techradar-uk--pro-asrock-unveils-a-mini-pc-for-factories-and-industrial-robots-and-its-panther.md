---
title: ASRock unveils a mini PC for factories and industrial robots — and its Panther
  Lake-powered machine even comes with two robot arms
source_url: https://www.techradar.com/pro/asrock-unveils-a-mini-pc-for-factories-and-industrial-robots-and-its-panther-lake-powered-machine-even-comes-with-two-robot-arms
source_site: TechRadar UK
source_slug: techradar-uk
description: One arm is a human-operated leader used to teach the follower
image: https://cdn.mos.cms.futurecdn.net/hBcwc6i5uwxXjRBqmn5jkQ-1920-80.jpg
published: '2026-12-01T00:00:00Z'
scraped_at: '2026-12-01T16:02:27Z'
categories:
- Technology & Software
people:
- Back2Gaming
locations:
- Panther Lake
organisations:
- AAEON
- ASRock Industrial
- AiRoboStarter
- CES
- CEXD-INTRBL
- CNX Software
- GPU
- Intel
- NPU
- NUC
- Newegg
- Nvidia
- ServeTheHome
- TechCrunch
- TechRadar Pro
- The Robot Studio
- iGPU
---

![The ASRock RBK-100 Robotics-in-a-box solution](https://cdn.mos.cms.futurecdn.net/hBcwc6i5uwxXjRBqmn5jkQ-1920-80.jpg)

* **ASRock Industrial's RBK-100 bundles its NUC BOX-358H mini PC with a depth camera, two SO-101 arms, and training software**
* **One arm is a human-operated leader used to teach the follower, which is the one that actually does the work**
* **Pricing and availability are unannounced, and the kit targets labs and classrooms rather than factory floors**

ASRock Industrial has launched the RBK-100 Robotics-in-a-Box, a development kit that pairs one of its Panther Lake mini PCs with a depth camera, a set of six-axis robot arms, and preinstalled software for teaching those arms new tasks.

The company says it developed the kit in collaboration with Intel and is pitching it to researchers, educators, and developers who want to experiment with physical AI without spending weeks on system integration.

The arms aren't quite what they first appear to be, however, and the memory matters more than it would in an ordinary mini PC, because the training workloads ASRock is promoting rely on it heavily.

## A familiar mini PC in a new box?

The compute side of the kit is the NUC BOX-358H, which is not exactly a new machine. It has been listed at Newegg since April 13, and ServeTheHome's review found its integrated graphics close to a discrete GeForce RTX 4050. Inside is Intel's Core Ultra X7 358H, a 16-core chip from the Core Ultra Series 3 family that Intel launched at CES 2026.

According to CNX Software's spec breakdown, the 358H combines four performance cores, eight efficiency cores, and four low-power efficiency cores, plus a 12-core Arc B390 GPU rated at 122 TOPS and a 50 TOPS NPU, for 180 platform TOPS total.

The component that matters here is the Arc B390 iGPU; TechRadar's hands-on with the new chips singled it out as the real story of Panther Lake, and in ASRock's own walkthrough, both training and inference run on it rather than on the NPU, highlighting its importance. The kit ships with either 32GB or 64GB of DDR5-5600 memory and a 512GB PCIe Gen4 SSD, with the 64GB "Advanced" tier unlocking extra software.

## Two arms, but only one does the work

ASRock's product page lists a "6-DOF Robotic Arm Set (Leader and Follower)," and the kit's AiRoboStarter user manual identifies them as an SO101 Leader and an SO101 Follower. That points to the open SO-101 design from Hugging Face and The Robot Studio, an arm TechCrunch reported could be had for around $100 when it launched in 2025

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The two arms play very different roles. The follower carries a gripper and performs the tasks, while the leader has a finger ring in place of a gripper and works as a puppet-style controller. A person moves the leader, the follower mirrors it, and those recorded demonstrations become training data. So "two robot arms" is accurate, but one of them is effectively an input device.

Rounding out the hardware, the manual lists an overhead Aurora930 RGB-D camera providing depth, infrared, and color streams, plus a small wrist camera mounted near the follower's gripper.

ASRock's datasheet adds a four-port USB hub, mounting hardware, six soft play cubes to practice on, and Debian 13 as the operating system.

The most revealing material is not in the press release but in ASRock's manual, which documents a complete training run. The walkthrough records 30 demonstrations, discards two, and keeps 28, each lasting roughly 10 to 20 seconds. This amounts to somewhere between five and nine minutes of human demonstration in total.

Pi0.5, a far larger vision-language-action model, takes considerably more time. The manual estimates around 36 hours of training for the same dataset, says the job uses nearly all available system memory, and warns that "Pi0.5 training may make the system unresponsive." It advises avoiding other work while training runs and singles out the 32GB version as needing particular care.

That makes memory a genuine constraint rather than a spec-sheet number. The iGPU shares system RAM, and the manual's training screen reports 29GB of it available as VRAM. Back2Gaming pointed out that the kit's DDR5-5600 modules sit below the DDR5-7200 the chassis supports, which matters for a GPU that draws all of its bandwidth from those modules. ASRock has not explained the choice, and memory is no small line item after a year of sharp DDR5 price rises.

Despite ASRock Industrial's broader focus on factory automation, the RBK-100 is a desk-bound learning tool. The datasheet lists pick-and-place experimentation, physical AI research, and robotics education as its target applications. The NUC BOX-358H manual specifies an operating range of 0 to 40°C for the fan-cooled chassis, and the arms are an open design popular with hobbyists practicing on soft play cubes.

ASRock has not published pricing or availability yet. The product page still carries a "Preliminary" label and offers only a quote request.

ASRock's value proposition is key here: AAEON's CEXD-INTRBL uses the same Core Ultra X7 358H and was listed at $3,200 in April, demonstrated driving a leader-and-follower arm pair, though no arms appear in its specifications. Nvidia's Jetson AGX Thor developer kit remains the default brain for many physical AI projects. Meanwhile, SO-101 arms are inexpensive, and anyone with a capable mini PC and some patience could assemble a similar setup from open-source parts.

What ASRock is really selling is the time saved on integration, validation, and support. For a university lab or a small team new to robot learning, that could well be worth paying for. Whether it is depends on a price ASRock has yet to share.
