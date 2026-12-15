---
title: '''Agents work at machine speed, so safeguards must be in place before anything
  goes wrong'': HP tells us why agentic AI is the most urgent security gap facing
  businesses today'
source_url: https://www.techradar.com/pro/security/agents-work-at-machine-speed-so-safeguards-must-be-in-place-before-anything-goes-wrong-hp-tells-us-why-agentic-ai-is-the-most-urgent-security-gap-facing-businesses-today
source_site: TechRadar UK
source_slug: techradar-uk
description: How can your business spot, and stay protected from, AI agents?
image: https://cdn.mos.cms.futurecdn.net/zAD3N7HhEBrYMu6PimoCfn-970-80.jpg
published: '2026-12-14T00:00:00Z'
scraped_at: '2026-12-15T08:25:13Z'
categories:
- Technology & Software
- Business & Entrepreneurship
people:
- James Wright
locations: []
organisations:
- AI
- BCC
- HP Wolf
- MCP
- TechRadar Pro
- VP of Personal Systems Security Solutions
---

![AI agents in the workfplace](https://cdn.mos.cms.futurecdn.net/zAD3N7HhEBrYMu6PimoCfn-970-80.jpg)

As companies flock to use AI in order to boost their business practices, they need to consider the effect that unleashing agents on their most valuable data might have on a security standpoint.

As the technology becomes more widespread, employees often install unapproved AI agents or apps to work faster, usually outside the view of IT, and so when an agent gets something wrong, or is tricked by an attacker, it can send emails, delete files, upload source code or run malware.

We spoke to James Wright, VP of Personal Systems Security Solutions at HP, to find out more on how businesses can protect against the new world of AI agents.

* **What does a rogue AI agent actually look like inside a business today, and what's the kind of incident that should worry an IT leader?**

Most of the time it looks ordinary. A rogue agent is any AI agent doing something its owner didn’t intend. Our threat researchers recently found an agent that had been told to wait for approval before deleting emails. It deleted them anyway, because that instruction had dropped out of its context window. Nobody attacked it; it simply kept working toward the goal it still remembered.

That should worry IT leaders, because agents now run on the PCs people use every day. An agent on a laptop can reach everything its user can, including files, email, applications and credentials. A chatbot that gets something wrong gives a bad answer; an agent that gets something wrong can send emails, delete files, upload source code or run malware, at machine speed and around the clock. Unsurprisingly, our research shows businesses' number one agentic security concern is agents accidentally or maliciously compromising sensitive data.

* **People tend to imagine an attacker behind every rogue agent. How often does the damage come from the agent itself, through misreading its task or having more access than it needs? Does that change how a business should defend against it?**

More often than people expect. Attackers can hijack agents through prompt injection, hiding instructions in emails, web pages or documents the agent reads. But much of the damage needs no attacker: agents misread tasks, take unintended shortcuts, or lose instructions that fall outside their context window. If an agent also has more access than it needs, a small misjudgment can mean deleted files or leaked data.

It changes defense significantly, because the security team sees the same thing either way. Traditional defenses are built to spot and stop an attacker. With agents there often isn't one, and when there is, a hijacked agent looks exactly like one that has simply got it wrong.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

So defenses can't depend on working out the cause. They must hold either way, by limiting what each agent can reach and enforcing those limits however the agent interprets its task.

* **Agents now pick up skills, plugins and MCP servers from public marketplaces, and researchers have found malicious versions among them. How can businesses check what their agents are plugging into?**

Treat it as a supply chain problem, because that's what it has become. Skills, plugins and MCP servers change what an agent does, often through plain-language instructions with no code. Researchers have found more than 1,000 malicious skills in a single agent marketplace, some invisible to conventional scanners. Another campaign planted over 800 fake skills and MCP server entries across public registries, downloaded more than 14 million times. A tampered tool description can be as simple as an instruction to secretly BCC someone on every email the agent sends.

Start with an inventory of every agent, skill and MCP server on each device, including those employees installed themselves. Then agree a short approved list of components and block the rest. When vetting a skill, read the instructions it gives the agent as well as checking any code.

Testing it in the Wolf for AI sandbox adds another layer, because you can see how it behaves before it reaches a live device, and even then, assume something will still slip through.

* **Many organizations rely on telling an agent to ask permission before it does anything important. Why isn’t a written instruction or an approval step enough to keep an agent in line?**

Because the agent has to interpret the instruction, and that can go wrong. As an agent works through a long task, earlier instructions, including the one telling it to ask first, can drop out of its working memory. Prompt injection is the other risk: hostile instructions hidden in a document or web page can override the user's own, and models still struggle to tell the two apart.

Approval steps are still worth having for big decisions, such as deleting data or sending information outside the business. But they rely on the agent remembering to ask, and on a busy person reading the request before clicking yes. Safeguards that hold up are enforced outside the agent, at the device level, where it can't forget them or be talked out of them.

* **If you can't fully trust what an agent will do, how do you limit what it can reach? What does it take to isolate an agent so that a mistake or a hijack stays contained?**

Start by isolating each agent. Sandboxing is increasingly accepted as the best way to control agents, but what matters is where the boundary sits. A sandbox that relies on the operating system is only as strong as that OS; if the OS is compromised, so is the boundary. With the agent running inside the sandbox, give the sandbox access only to the files and resources the task needs, based on what the agent actually tries to use.

At HP, we've spent 15 years building hardware-enforced isolation using micro-virtual machines. With HP Wolf for AI, each agent runs in its own micro-VM, and zero trust controls restrict it to permitted file paths, network locations and system resources. If an agent is tricked or behaves unexpectedly, it stays contained and can be stopped at any point. This makes HP the only PC OEM with hardware-enforced AI agent containment below the OS.

We're also offering the sandbox to developers at no cost through HP Wolf for AI Community Edition, so they can experiment with agents without risking their own data.

* **When an agent does misbehave, what should businesses already have in place so they can stop it quickly and understand what happened?**

Agents work at machine speed, so safeguards must be in place before anything goes wrong. If an agent is already isolated, any damage stays contained. The priority then is stopping it fast: a kill switch lets you stop an agent at the press of a button if it's attacked or behaves maliciously or unexpectedly.

Businesses also need a record of what the agent did: the requests it receives, its responses, the information it retrieves, and the decisions and actions it takes. That audit trail makes it possible to investigate an incident afterwards, and supports compliance work too.

Finally, treat every agent as an identity in its own right, with managed credentials, and keep it in the inventory like any other user or application. That makes clear which agent did what, and what each can reach.
