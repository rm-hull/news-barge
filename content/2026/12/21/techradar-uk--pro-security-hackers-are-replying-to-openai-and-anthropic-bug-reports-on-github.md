---
title: Hackers are replying to OpenAI and Anthropic bug reports on GitHub with tailored
  fake fixes which trick users into running malware
source_url: https://www.techradar.com/pro/security/hackers-are-replying-to-openai-and-anthropic-bug-reports-on-github-with-tailored-fake-fixes-which-trick-users-into-running-malware
source_site: TechRadar UK
source_slug: techradar-uk
description: The fixes look plausible enough, and that's the danger
image: https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-2560-80.jpg
published: '2026-12-21T00:00:00Z'
scraped_at: '2026-12-21T22:34:34Z'
categories:
- Technology & Software
people:
- Claude Desktop
locations: []
organisations:
- Bambu Studio
- Claude Code
- Codex
- GitHub
- PowerShell
- TechRadar Pro
- UAC
- VirusTotal
---

![Cybersecurity ensures data protection on internet. Data encryption, firewall, encrypted network, VPN, secure access and authentication defend against malware, hacking, cyber crime and digital threat](https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-1920-80.jpg)

* **Hackers are posting fake fixes on GitHub bug reports to trick developers into installing malware**
* **Researchers found 50 malicious comments across 45 repositories, targeting popular developer tools**
* **At least one developer followed the instructions, while the malware’s ultimate purpose remains unknown**

Cybercriminals are targeting software developers when they’re at their most vulnerable - while looking for solutions to current problems.

Researchers are constantly discovering new vulnerabilities and bugs and reporting them on GitHub. Other researchers can then reply to these reports, sometimes reporting about experiencing the same or similar things, and sometimes offering solutions, mitigations, or workarounds.

But security researchers have now reported seeing comments on GitHub bug reports instructing readers to install malware, ClickFix style.

## A valiant effort

A security researcher speaking to *BleepingComputer* under the condition of anonymity, they found 45 repositories with reports about Codex, Claude Code, Bambu Studio, and v2rayN bugs. Under those reports there were 50 comments, from 36 different accounts, all instructing users to do pretty much the same thing: to open PowerShell and copy-paste a one-line command.

The comments seem to be AI-generated, because they all follow the same format: a user says they experienced the exact same thing, reference a few technical details from the original report, and claim to have solved it by running a PowerShell command that downloads and runs a script.

The attackers also seem to put serious effort into making their explanations technically convincing. For example, one comment under a Codex bug report blamed a Windows Computer Use issue on UAC virtualization and window enumeration, while another, posted under a Bambu Studio report, attributed a problem with mixed filaments to stale IDs in the application's local cache. In both of these cases, specific technical aspects of the reported problems were referenced, which made the fixes appear entirely credible.

The comments were posted in different languages, too, including English and Chinese, at least. Another “evidence” of AI abuse is the speed at which these comments are posted - sometimes within minutes of the original report.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

The PowerShell command does a fairly good job at hiding the malicious download address, it seems. Instead of displaying the full domain, they construct it from separate strings using PowerShell’s formatting operator. The fragments are divided across comments, so security filters and researchers looking for a domain in plain text cannot just find it. After being assembled, the command pulls and runs the content directly in memory, without saving the downloaded script as a file, which makes the instructions even less obvious.

We don’t know exactly how many people fell for the trick, but we can assume it was rather successful. It targets software developers as they do an entirely routine, everyday task - copy and run commands from documentation, forums, and community discussions. A comment offering a seemingly working fix under a legitimate bug report is less likely to raise suspicion compared to an unsolicited download link or an attachment received through email.

## Tricking at least one person

To make matters worse, most security vendors are yet to flag the domain from which the script is saved, as malicious. According to *BleepingComputer*, so far seven vendors have done that on VirusTotal, but more than 50 have not yet done it. Also, the script has not yet been fully labeled, but it seems to be a loader that drops additional malware. No one knows just what kind of malware it drops and what the end goal here is.

At least one developer seems to have fallen for the trick. The author of a bug report in Anthropic’s Claude Code repository, who was experiencing problems with task lists and progress indicators not appearing in Claude Desktop, appeared to have followed the instructions posted by the attackers.

"I'm now seeing task lists after running this and restarting Claude. Why does this work?" they wrote. Apparently, the fake fix instructed the developer to fully close and restart Claude Desktop after running the PowerShell command, which may explain why the problem appeared to have gone away. Anthropic later hid the malicious comments as abuse and locked the discussion.

![Best antivirus software header](https://cdn.mos.cms.futurecdn.net/HpHXmtXFPnuzaQ8m9xNW8j-140-80.png)
