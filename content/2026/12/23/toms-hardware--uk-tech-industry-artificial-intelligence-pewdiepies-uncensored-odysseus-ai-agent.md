---
title: PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection
  flaw — RSS headlines and calendar invites can execute malicious commands, with no
  stable patch yet
source_url: https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet
source_site: Tom's Hardware
source_slug: toms-hardware
description: Endor Labs researcher Peyton Kennedy found that Odysseus, the self-hosted
  AI harness and workspace created by PewDiePie, is vulnerable to malicious prompt
  injection through RSS headlines and URLs, CalDAV invites and MCP calendar output,
  plus users' personal notes and tasks. The critical flaw is patched in the latest
  Odysseus developer build, but a stable release containing the patch is not available
  at this time.
image: https://cdn.mos.cms.futurecdn.net/DosZJDkT7vgDfMkcpvFzF7-1920-80.jpg
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:39:20Z'
categories:
- Technology & Software
- Hardware
people:
- Odysseus
- PewDiePie
- Peyton Kennedy
locations:
- AI
- Odysseus
organisations:
- Ajax
- CalDAV
- Claude Duet
- Endor Labs
- Endor Labs AI
- Google
- Grokbot
- Hermes
- MCP
- Meta Muse
- Odysseus
- OpenAI
- OpenClaw
- PewDiePie
- RSS
---

![PewDiePie next to a screenshot of an Odysseus session.](https://cdn.mos.cms.futurecdn.net/DosZJDkT7vgDfMkcpvFzF7-1920-80.jpg)

A codebase audit by Endor Labs revealed that Odysseus, the open-source AI agent created by PewDiePie, is vulnerable to malicious prompt injection through RSS, calendar invites, and users' personal notes. This is due to a flaw in the Odysseus harness, which struggles to understand "the difference between something it’s supposed to read and something it’s supposed to do." The prompt-injection vulnerability was resolved in the Odysseus 1.0.4-dev.s1 build, though a stable release containing the patch is not available at this time. Users should update to the patched dev build or immediately restrict Odysseus scheduled tasks, specifically shared document handling and check-ins that involve RSS, calendar, or MCP.

Malicious prompt injection is one of the greatest security concerns surrounding agentic AI. While Odysseus is far less popular than agents like OpenClaw, Hermes, Grokbot, Claude Duet, and Meta Muse, it still enjoys a large user base due to its viral May 2026 launch (which was preceded by PewDiePie's aggressive pivot to AI-focused content in 2025) and the agent's association with Ajax, an "uncensored" local model developed by PewDiePie for Odysseus. The Ajax model enjoyed a viral moment after PewDiePie brazenly announced that it was trained, in part, through distillation of OpenAI models. OpenAI believes that distillation is a violation of intellectual property and banned PewDiePie not once, but twice, for using ChatGPT output to train Ajax.

|  |  |  |
| --- | --- | --- |
| The trust boundary, as shared by Endor Labs |  |  |
| Source | Who controls the text | Reaches the prompt as |
| RSS via Miniflux | The author of any feed the victim follows, or anyone who gets a page into an aggregator feed | Entry title and URL |
| Calendar via CalDAV | Anyone who can send the victim an invite, including by email | Event summary and location |
| External MCP servers | Whoever controls the server or the data it returns | Up to 3,000 characters of stdout |
| Notes, tasks, task prompt | The user | Note text and the task’s own prompt |

The security flaws were discovered by Peyton Kennedy, a Senior Security Researcher at Endor Labs. Kennedy ran the Endor Labs AI SAST on Odysseus' codebase and initially found two flaws: users can accidentally give their assistant malicious instructions in personal notes and tasks, and attackers can run malicious JavaScript in a victim's browser by tricking them into opening a shared document through Odysseus' built-in editor.

A shared document exploit is unlikely to occur outside of collaborative workspaces, but the malicious notes flaw indicated that the Odysseus harness may conflate text with instructions when passing on commands to the AI loop. The Endor Labs engine proved this theory after checking how Odysseus handles other aspects of its check-in process. RSS feed titles and URLs, as well as CalDAV invites and MCP calendar output, are dumped verbatim into the prompts that Odysseus builds for connected AI models. If the title for this article contained instructions to install a file from a malicious source, for example, Odysseus instances that subscribe to the *Tom's Hardware* RSS feed would treat it as an instruction.  
Odysseus' maintainers acknowledge that the prompt injection threats uncovered by Endor Labs constitute a critical security threat. These flaws are resolved in Odysseus' 1.0.4-dev.s1 build, but the stable channel will not receive a patch until "after the project’s Harness V2 integration." Users should switch to the latest dev release or restrict Odysseus' check-in activity until a stable release containing the patch is available.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
