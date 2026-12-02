---
title: A 19-year BitLocker PIN crack just became a 20-day job — but the attacker has
  an uphill task to get there
source_url: https://www.techradar.com/pro/security/a-19-year-bitlocker-pin-crack-just-became-a-20-day-job-but-the-attacker-has-an-uphill-task-to-get-there
source_site: TechRadar UK
source_slug: techradar-uk
description: Calculated worst cases fall from 19 years to 20 days
image: https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-2560-80.jpg
published: '2026-12-02T00:00:00Z'
scraped_at: '2026-12-02T15:04:54Z'
categories:
- Technology & Software
- Sports
people:
- Christian Werling
- Matti Finder
locations:
- Berlin
- The Hague
- YellowKey
organisations:
- AMD
- Beta
- BitLocker
- HMAC
- Hello
- Intel
- Microsoft
- PIN
- RPMC
- SPI
- TPM
- TechRadar Pro
- Technische Universität Berlin
- UEFI
- Winbond
---

![Cybersecurity ensures data protection on internet. Data encryption, firewall, encrypted network, VPN, secure access and authentication defend against malware, hacking, cyber crime and digital threat](https://cdn.mos.cms.futurecdn.net/UjSNcAZ5SebctebKAMQNVF-1920-80.jpg)

* **TU Berlin researchers reset firmware TPM lockout counters by rolling back the motherboard flash state, letting them brute-force Windows PINs on locked machines**
* **Calculated worst cases fall from 19 years to 20 days for a six-digit BitLocker PIN and from 69 days to 40 hours for a four-digit Hello PIN**
* **The attack needs physical access and custom hardware, and adding two digits to a PIN pushes the worst case back considerably**

Short PINs on Windows machines have always rested on a quiet assumption: the hardware will stop a thief from guessing forever, but new research from Technische Universität Berlin shows that, on a meaningful slice of modern PCs, that assumption can be undone with a soldering iron, a custom circuit board, and some patience.

The paper, *Hello Again: Exploiting Replay Protected Monotonic Counters to Brute-Force Windows Hello PINs*, was presented at ACM CCS 2026 in The Hague by Christian Werling, Matti Finder, and four colleagues, who showed how a firmware TPM can forget failed PIN attempts, cutting the worst-case time to brute-force a default six-digit BitLocker startup PIN from roughly 19 years to about 20 days, and a four-digit Windows Hello PIN from 69 days to 40 hours.

The finding has since gone viral, with one widely shared X post declaring that "19 years of BitLocker lockout just collapsed to 20 days." That matters because BitLocker and Windows Hello are the backbone of Windows device security, and the paper puts Hello on more than a billion Windows 11 machines.

## Two cracks and a problem here to stay

Microsoft's TPM documentation explains that Windows configures the TPM to lock after 32 failed authorization attempts and then forgive one failure every 10 minutes. That throttle is what makes a short numeric PIN defensible at all: working through a million six-digit combinations at one guess per 10 minutes takes about 19 years.

The catch is where the counter lives: Most modern x86 machines use a firmware TPM built into the processor, which has no secure storage of its own, so its state, failed-attempt counter included, is encrypted and written to the motherboard's SPI flash chip alongside the UEFI firmware. Encryption stops anyone from reading that state, but not from restoring an older copy.

To block such rollbacks, newer platforms use Replay Protected Monotonic Counters (RPMC), a JEDEC-standardized feature in which the flash chip keeps an authenticated counter that can only go up, thereby preventing a restore to an older state.

The researchers found two ways to break RPMC's promise. The first sits in Winbond's RPMC-capable flash, sold under the 25R and 74M markings. A brief crowbar voltage glitch makes the chip hand back the HMAC key it uses to sign counter values, after which an attacker can forge whatever counter the platform asks for. With tuned parameters, the extraction took around a second.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

On the Intel-based Framework Laptop 13 they tested, a single glitch was enough, because Intel's firmware feeds the chip the same constant value at every boot, so the leaked key never goes stale.

The second flaw is exclusively AMD's: The AMD Secure Processor never checks that an RPMC increment actually happened, so an interposer sitting between processor and flash can swallow the command and report success. That works with any RPMC flash, glitchable or not, and AMD now tracks it as CVE-2026-43613.

On AMD machines without RPMC-capable flash, things are simpler still: on two AMD desktops, an ordinary SPI programmer writing back an old copy of the flash contents was enough to reset the counter, with no custom hardware at all.

This is not the lab's first run-in with AMD's TPM either. Members of the same group were behind the faulTPM research in 2023, which used voltage fault injection to pull secrets straight out of an AMD fTPM.

On the other side of the spectrum, Intel's security announcement says the research "did not demonstrate a vulnerability in an Intel component," which is technically true, since the attack on its platform ran through Winbond's chip. Intel's security team classifies its reused key value as a weakness rather than a vulnerability, even though it is what turns one Winbond glitch into a permanent compromise.

Every route here requires the machine on the attacker's bench for anywhere from hours to weeks. That sounds like a comforting limitation until you remember what BitLocker is for. A stolen or seized laptop is exactly the scenario disk encryption exists to handle, and it is why organizations have long been told to switch on TPM+PIN, advice that was repeated after the YellowKey bypass surfaced in May and before Microsoft patched it in June 2026. That advice still stands, but the research changes how long the PIN needs to be.

Winbond, which first reported the glitching weakness in January 2025, says it is evaluating the issue, "possibly including a silicon revision," but has committed to neither a fix nor a date. That is some distance from the X post's claim that Winbond has no timeline because the fix demands new silicon. With Winbond accounting for more than a quarter of the NOR flash market, this is a large-scale vulnerability that could affect other devices in the future.

Microsoft rated the Hello report moderate severity, issued no CVE or bounty, and committed to raising its recommended minimum Hello PIN to six digits. A recent Windows 11 Experimental build makes six digits the default for personal-account Hello PINs, though users can still pick four, and the same build drops the old bans on predictable number sequences. A Beta build also lets standard users add a BitLocker preboot PIN on managed devices, a sign Microsoft still sees TPM+PIN as the answer. Neither change has been implemented in mainstream releases just yet.

The researchers' advice, posted on their project page on GitHub, is blunt: "increase your PIN length by at least two digits." That moves the worst case for BitLocker from 20 days to about six years, and for Hello from 40 hours to 168 days.

Administrators can enforce this through the BitLocker *Configure minimum PIN length for startup*policy, which accepts up to 20 digits, and can enable* Allow enhanced PINs for startup* so users can add letters and symbols, which dramatically enlarges the search space.

For now, until fixes land, the oldest advice in security still applies: don't let the laptop out of your sight.
