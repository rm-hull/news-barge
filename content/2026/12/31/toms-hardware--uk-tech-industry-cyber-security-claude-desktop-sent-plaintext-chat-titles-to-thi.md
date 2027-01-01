---
title: Claude Desktop sent plaintext chat titles to third-party tracker Sift through
  a cloaked subdomain — telemetry included hardware details, timestamps, and chat
  URLs with zero exemptions for enterprise customers
source_url: https://www.tomshardware.com/uk/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers
source_site: Tom's Hardware
source_slug: toms-hardware
description: A researcher found that Claude Desktop shared chat titles, account IDs,
  and device fingerprints with third-party fraud-prevention firm Sift through a cloaked
  anthropic.com subdomain. Anthropic's frontend quietly blocked the title-sharing
  in a recent update, but the cloaked tracker has contributed to scrutiny over Anthropic's
  hidden telemetry and approach to user privacy.
image: https://cdn.mos.cms.futurecdn.net/zyXAyc2V5GoqBmRjfWRAxk-1920-80.jpg
published: '2026-12-31T00:00:00Z'
scraped_at: '2027-01-01T06:40:08Z'
categories:
- Technology & Software
- Hardware
- Business & Entrepreneurship
people:
- Claude Desktop
- David Bellamy
- Priyesh
locations:
- Claude
- GitHub
organisations:
- AI Research Scientist
- Anthropic
- CNAME
- Chinese AI
- Claude Desktop
- Google
- Priyesh
- Sift Science
- The Claude
- Umber Finch
---

![The Claude web page on a computer screen.](https://cdn.mos.cms.futurecdn.net/zyXAyc2V5GoqBmRjfWRAxk-1920-80.jpg)

David Bellamy, an AI Research Scientist, discovered that Claude Desktop on macOS sent private data, including plaintext chat titles, chat URLs, timestamped activity, device fingerprints, and user account IDs, to Sift (formerly Sift Science), a third-party fraud-prevention service. Anthropic lists Sift on its official subprocessor list, though the scope of user data shared with the company was previously unknown. Anthropic also failed to disclose that it routes user data to Sift through CNAME cloaking. The discovery comes as Anthropic faces "spyware" accusations for testing Umber Finch, an aggressive tracking component that tallied keypresses and scanned user hardware to detect resellers. Additional research found the Sift tracker in Claude Desktop for Windows, meaning that tracking was not limited to macOS, though Anthropic disabled chat title-sharing in a recent update.

Bellamy uncovered the cloaked tracker when digging through Claude Desktop's local cache on his Mac. He first shared his findings in an X post before providing evidence, as well as his process, on GitHub. A software developer named Priyesh verified Bellamy's findings in a full audit, uncovering additional information along the way: Sift cloaking is present on both Mac and Windows, and although enterprise customers are not exempt from the tracking, the tracker contains a carveout for users with an @anthropic.com employee login. Tracking also appears to be limited to the Claude Desktop app, as Priyesh couldn't find any instances in Claude Code CLI. For what it's worth, Anthropic's subprocessor page states that Sift assists fraud detection in "all products except Claude for Government."

> Absolutely insane…I did a full forensic audit of Claude Desktop & Claude Code on my Mac/Windows to check Sift Science ([https://t.co/Bn0AslhHOe](https://t.co/Bn0AslhHOe)) claims. • Sift cloaking is real (Desktop): [https://t.co/Bn0AslhHOe](https://t.co/Bn0AslhHOe) CNAMEs to [https://t.co/ZfZNbZaC7l](https://t.co/ZfZNbZaC7l) (X.509 cert literally says… pic.twitter.com/IOIZg6FY3lDecember 31, 2026

The developer's forensic audit also revealed that Anthropic quietly gated its Sift integration in December 2026 or earlier. Chat titles, as well as 41 query parameters (like user email addresses), are no longer shared with Sift. This change predates the Umber Finch controversy, meaning that it wasn't made in response to user criticism.

Anthropic has come under fire throughout 2026 for its attempts to curb fraud through hidden telemetry. In July, researchers accused Anthropic of using hidden code to detect whether users were affiliated with Chinese AI labs, which use stolen Claude accounts to train domestic models, such as DeepSeek, through distillation. The Umber Finch tracking component, discovered in December, collected user proxy and host data, user hardware identifiers, and keyboard and mouse actions in an attempt to "catch account farms and people who resell access to Claude," per an Anthropic employee. Anthropic has not commented on the newly discovered Sift CNAME cloaking arrangement.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
