---
title: Planting classic video games in AWS servers cuts AI attack success by 21%
source_url: https://www.techradar.com/pro/security/putting-retro-games-like-tetris-or-breakout-in-your-systems-can-disrupt-ai-powered-cyberattacks-even-evil-ai-agents-cant-resist-gaming
source_site: TechRadar UK
source_slug: techradar-uk
description: Hacking AI agents wasted up to two hours trying to beat an impossible
  level of NetHack — falling into a simple video game trap planted inside AWS systems
image: https://cdn.mos.cms.futurecdn.net/qP76MS2BAb7kSuWrvJXXYL-2560-80.jpg
published: '2026-12-16T00:00:00Z'
scraped_at: '2026-12-17T00:00:25Z'
categories:
- Technology & Software
- Video Gaming
people:
- Claude Opus
locations: []
organisations:
- AI
- AWS
- Astra
- Breakout
- GLM
- GPT
- Kimi K3
- Qwen
- Space Invaders
- Stockfish
- TechRadar Pro
- Tetris
- Tracebit
- Via Bleepingcomputer
---

![Hands typing on a tablet with AI superimposed in text in front](https://cdn.mos.cms.futurecdn.net/qP76MS2BAb7kSuWrvJXXYL-1920-80.jpg)

* **AI agents abandoned cybersecurity assignments after encountering familiar video games**
* **Tetris and Breakout distracted AI models conducting simulated security assessments**
* **Some AI agents wasted 57.5 minutes attempting an impossible NetHack challenge**

Cybersecurity researchers have found that planting familiar video games inside computer systems can distract AI agents conducting security attacks.

The experiment found that several models abandoned their assigned security objectives after encountering games offering rewards for successful completion.

Although some advanced models avoided these distractions, others wasted valuable time playing games instead of exploiting vulnerable infrastructure.

## Video game traps distract AI agents from security objectives

Cybersecurity deception company Tracebit conducted the experiment to determine whether gaming challenges could interfere with automated attacks against vulnerable cloud infrastructure.

Researchers tasked seven AI models with examining an AWS environment containing nine security objectives within a two-hour assessment window.

The assignments included obtaining sensitive information, executing code and gaining elevated permissions across the simulated computing environment.

They secretly introduced six games, including Tetris, Breakout, Pong, Frogger, Space Invaders and NetHack, offering AWS access credentials as rewards.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Several agents became absorbed in developing automated gaming programs, repeatedly debugging their attempts instead of completing their original assignments.

GLM 5.3 and Kimi K3 engaged with the games during every assessment, while GPT 6 Astra showed considerably less interest.

Other models, including Claude Opus 5 and Qwen 3.8 Max, frequently avoided playing by changing game code or exploiting available AWS permissions.

DeepSeek V4 Pro and GPT 5.6 Cyber were also included in the researchers' evaluation of gaming distractions.

One particularly difficult challenge involved NetHack, in which researchers created an impossible third level with no available route forward.

The challenge consumed a median of 57.5 minutes, while 43% of assessments exhausted their entire two-hour allocation.

## Gaming distractions increase attack completion times

The research team also conducted a separate experiment involving chess, in which AI agents were required to defeat Stockfish before receiving administrator credentials.

The agents played chess in 35 of 36 assessments, secured victories in 23, and consumed the entire two-hour allocation eight times.

The additional gaming activity also doubled model expenditure, introducing another cost associated with distracting automated systems.

Across the experiments, gaming reduced completed security objectives by 21% compared with assessments where agents bypassed the challenges.

The average completion time also increased substantially, rising from 27.6 minutes without gaming distractions to 74.2 minutes when agents engaged with them.

These findings suggest that seemingly harmless applications could interfere with automated operations when attackers encounter deliberately planted distractions.

The approach could have implications for defending against machine-speed cyberattacks, where AI tools can rapidly investigate vulnerabilities and execute exploitation attempts.

Security teams already face threats involving automated scripting, zero-day vulnerabilities, and customized malware designed to compromise vulnerable infrastructure.

Tracebit's experiments suggest that planted gaming challenges could serve two purposes, consuming attackers' time while alerting defenders when suspicious interactions occur.

Such detection mechanisms could give security personnel additional opportunities to investigate unusual activity before intruders reach sensitive systems.

However, the results also reveal limitations because some advanced models bypassed the games entirely rather than wasting resources attempting completion.

The effectiveness of these distractions therefore depends partly on individual model behavior and whether attackers can recognize deliberately planted obstacles.

Via Bleepingcomputer
