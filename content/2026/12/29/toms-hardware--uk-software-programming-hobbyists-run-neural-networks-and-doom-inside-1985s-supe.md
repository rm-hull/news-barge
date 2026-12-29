---
title: Hobbyists run neural networks and DOOM inside 1985's Super Mario Bros. game
  — controller-only memory exploit injects code right into NES RAM
source_url: https://www.tomshardware.com/uk/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram
source_site: Tom's Hardware
source_slug: toms-hardware
description: A tool-assisted speedrun uncovered a new arbitrary code execution method
  in 'Super Mario Bros.,' letting players inject 6502 instructions with controller
  inputs alone. Hobbyists are now using the exploit to run neural networks, miniature
  language models, and 'DOOM' in the 1985 classic.
image: https://cdn.mos.cms.futurecdn.net/y6X3ZFtxwtHm3ruUynixFM-1920-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T17:11:52Z'
categories:
- Technology & Software
- Hardware
people:
- Luigi
- Mario
- Mikola Lysenko
- MikolaLysenko
- William Echols
locations: []
organisations:
- ACE
- AI
- Anthropic
- Gemini
- Google
- NES
- Neon
- Super Mario Bros
---

![Screenshot of a language model running in Super Mario Bros.](https://cdn.mos.cms.futurecdn.net/y6X3ZFtxwtHm3ruUynixFM-1920-80.jpg)

On Christmas Day, software engineer Mikola Lysenko shared a 3,416-frame tool-assisted speedrun (TAS) of the original *Super Mario Bros.*that completed the game in 56.839 seconds by injecting 6502 instructions into RAM, modifying the game using only controller inputs. His technique, which leverages ratnes, a custom NES emulator built on Anthropic's Rattle programming language, provides a new method of arbitrary code execution (ACE) in the classic NES game. Hobbyists are now using the same technique to run* DOOM*and play clips of* You Can See Everything*inside* Super Mario Bros.* But a Ph.D. student named William Echols took things a step further, building a tiny neural network that can run inside the game and beat the first level autonomously.

The neural network isn't a chatbot. Instead, it's a super-lightweight quantized 4-input perceptron, effectively a simple artificial neuron that uses math to make yes-no decisions. Echols used Gemini 4 Neon to design a series of controller inputs that insert the neural net into the game after triggering ACE through a memory corruption exploit. Other recent examples of ACE in *Super Mario Bros.*exploit this memory corruption bug, which Mikola Lysenko uncovered while trying to mathematically prove the lower bound on* Mario* speedruns.

> Super Mario Bros can play itself using a neural network inserted with an arbitrary code execution bug.Inspired by @MikolaLysenko's speedrun, and made with Gemini 4 Neon. [https://t.co/xqjFFjetYv](https://t.co/xqjFFjetYv) pic.twitter.com/q9l19yXmQ5December 27, 2026

Echols even built a quantized GPT-style transformer that, when inserted into *Super Mario Bros.*, writes a paragraph about Mario, his brother Luigi, and various in-game obstacles. Its 32-token vocabulary is tiny, and it isn't interactive in any way, so it can't be classified as a chatbot. But it's a language model that runs in an emulated NES game and fits in the NES' 2,048-byte CPU RAM, so it's still very impressive to see.

Reactions from the gaming and speedrunning community are generally positive. Still, some enthusiasts argue that ACE techniques are more exciting when they're discovered without the help of AI. But the cat's out of the bag. Hobbyists will continue using AI to uncover new speedrunning methods, just as they've continued pumping out unofficial console-to-PC ports, Nintendo Switch homebrew, and bugfixes.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
