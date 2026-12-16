---
title: Is there a TV testing scandal brewing? TVs from multiple brands were found
  to have code referencing independent benchmarks — but some look worse than others
source_url: https://www.techradar.com/televisions/lg-tvs-may-use-custom-code-to-improve-results-of-independent-benchmarks-specific-code-was-found-in-tvs-software-and-it-appears-to-game-measurements-for-better-test-results
source_site: TechRadar UK
source_slug: techradar-uk
description: An in-depth investigation by RTINGS.com found code that strongly suggests
  some TVs are being tweaked to mislead reviewers
image: https://cdn.mos.cms.futurecdn.net/ewvTuBpLDSLtgVdqt5hgbg-2560-80.jpg
published: '2026-12-15T00:00:00Z'
scraped_at: '2026-12-16T05:54:33Z'
categories:
- Technology & Software
people: []
locations:
- Klein K-10A
- UK
organisations:
- Apple TV
- Hisense
- LG
- RTINGS
- S85H
- Samsung
- TCL
- VW
---

![LG C6 OLED TV with Klein K-10A colorimeter in front of white window pattern. Portrait Displays Calman software on laptop and Murideo Six G 8K metal test pattern generator also attached](https://cdn.mos.cms.futurecdn.net/ewvTuBpLDSLtgVdqt5hgbg-1920-80.jpg)

* **RTINGS.com identified code in TV software that appears to responds to its specific testing in some cases**
* **It could be used to make test results look better than real-world results**
* **LG and TCL haven't responded to questions about their TVs**

Imagine you're a TV manufacturer and a big-name website identifies a problem with one of your OLED TVs in a specific test. Do you (a) fix the problem, or (b) tweak the TV so it passes the test but doesn't solve the issue? According to RTINGS.com, LG appears to be doing the latter.

After being tipped off by a reader, RTINGS (pronounced "ratings", for those unsure) decompiled the code of multiple manufacturers' TVs and found specific references to its website in multiple firms' firmware.

Several of the references raised suspicion, so RTINGS dug deeper and contacted the appropriate manufacturers to find out what was going on.

Some, such as Samsung and Hisense, were open and helpful; so far LG and TCL have not responded. Here's what RTINGS found.

![We found something suspicious... - YouTube](https://img.youtube.com/vi/1Lka-hNXP74/maxresdefault.jpg)

## Is there an attempt to rig review test results?

RTINGS is known for its publication of very detailed graphs showing how TVs perform in multiple tests. And one of the tests it does is measuring judder.

Judder, a visibly inconsistent frame rate that makes motion look jerky, is particularly common if you're watching content originally made for anything lower than 30fps, such as 24fps movies (though this is less of an issue on 120Hz TVs) or 25fps UK shows, including the hit drama *Adolescence*, which RTINGS shows several times in their video.

I've experienced it myself: I had to change the output setting of my Apple TV because my TV doesn't cope well with 25fps. It's particularly apparent with long tracking shots that are supposed to be smooth.

Sign up for breaking news, reviews, opinion, top tech deals, and more.

Because TVs are sold globally, they typically support native refresh rates that are multiples of 30, including 60Hz and 120Hz. And that's a perfect match for TV shows with frame rates of 30fps or 60fps. But while 60Hz divided by 30 frames gives us a nice round number (and the frames can be timed properly), 60Hz divided by 25 frames doesn't go evenly. So if the TV doesn't adjust its timing properly for that slightly lower frame rate, the result is judder — uneven frame timing.

In the code it examined, RTINGS found references to its judder test in Samsung's S85H and LG's G6. Both TVs included adjustments that dealt with judder, but when RTINGS watched the aforementioned *Adolescence* it found that Samsung's TV fixed the on-screen judder. LG's TV didn't.

RTINGS dug deeper and found that the LG appeared to have been tuned to improve judder results with one very specific kind of content rather than 25fps more widely: RTINGS' custom judder test. When RTINGS adjusted its test very slightly, the fix stopped working.

![Screenshot of references to RTINGS in a TV&#039;s firmware](https://cdn.mos.cms.futurecdn.net/JazsWPEVY6XNYDhhvMDtbJ-1200-80.jpg)

RTINGS also found that LG's TV was carefully optimized for industry standard tests such as for white balance, noting that while the real-world results were "not dramatically different — they're still good, but it's not as good" it indicated that some TVs appear to be tuned in order to hit a benchmark that may not be representative of real-world performance.

RTINGS says that it gave LG all the details, but the firm declined to comment. It also had questions for TCL about how its TVs upsample standard definition content, but as yet hasn't had a response.

## Are we looking at a scandal?

We don't know. There's absolutely no reason to doubt what RTINGS have discovered — as with their testing, their video about this is very detailed and they show their working. There's clearly a big difference in how these TV firms appear to be dealing with shortcomings raised in reviews, and it doesn't look very good.

There's already a lot of anger on social media about this, with some posters comparing it to the VW emissions scandal known as "dieselgate" from the mid-2010s. VW was caught using software to cheat emissions testing: the emission controls were only switched on when the car was being tested; when it wasn't, you'd be driving around breaking the Clean Air Act with emissions of up to forty times the legal maximum.

That's an extreme example, of course: what was particularly egregious about VW's act was that it violated major laws designed to protect people's health. A shaky picture on a TV is hardly on the same scale, and optimizing for RTINGS' tests doesn't violate any laws.

But it's still important to know what's going on here, because the whole point of reviews is to give you the information you need before you spend what can be a considerable amount of money on a new TV. If a manufacturer's response to something in a review isn't to fix the problem but to try to fix future reviews, that's going to shake trust.

We've approached LG for comment, and will update this article if we hear back.
