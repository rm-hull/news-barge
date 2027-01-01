---
title: Nvidia app accused of rescanning and rewriting a single 5MB file 30,000 times
  — but why?
source_url: https://www.techradar.com/pro/nvidia-app-accused-of-rescanning-and-rewriting-a-single-5mb-file-30-000-times-but-why
source_site: TechRadar UK
source_slug: techradar-uk
description: One screenshot, 30,000 rewrites
image: https://cdn.mos.cms.futurecdn.net/Ce7599WiDBaX4KGnyA7S6B-1280-80.png
published: '2027-01-01T00:00:00Z'
scraped_at: '2027-01-01T06:40:41Z'
categories:
- Technology & Software
people:
- Krzysztof Bryk
- VideoCardz
locations: []
organisations:
- AMD Radeon
- GeForce
- Google
- JohnB1911
- Microsoft
- NVIDIA Corporation
- Notebookcheck
- Nvidia
- Reddit
- SSD
- SSDs
- TechRadar Pro
- Tom's Hardware
- jgnfi4
---

![NVIDIA hardware for running AI](https://cdn.mos.cms.futurecdn.net/Ce7599WiDBaX4KGnyA7S6B-1280-80.png)

* **The Nvidia app's overlay allegedly rewrites a 5.3MB index file about 30,000 times because it saves a faulty checksum after screenshots**
* **One PC clocked up nearly 7TB of these writes in seven weeks, but only an estimated 20% to 40% reached the SSD**
* **Another user flagged the same rebuilds on November 17, and no Nvidia staff had replied by December 29**

If you take screenshots with the Nvidia App and your PC's fans spin up every time Windows starts, the two may be connected.

A GeForce forum member called JohnB1911 says the app's overlay can rescan an entire capture library at startup, rewriting one 5.3MB index file about 30,000 times along the way.

Each rebuild generates around 157GB of application-level writes. Over seven weeks, that grew to 6,971GB on JohnB1911's PC, according to Tom's Hardware.

## A false alarm at startup that manages to recur 30,000 times

The file, UGCTracker.json, catalogs every capture and stores a checksum, a kind of fingerprint of the folder. If the folder no longer matches it at launch, the catalog gets rebuilt.

JohnB1911's tests suggest a screenshot often leaves the wrong fingerprint on file, because the overlay takes it before the folder has finished updating. Only four of the 41 HDR screenshots in one session came out clean.

Rather than saving the finished catalog once, the overlay reportedly rewrites it after each capture it processes. With about 27,000 captures, one rebuild took around 40 minutes.

The 30,000 count looks like an estimate, though, since 157GB divided by 5.3MB is about 29,600. The only direct measurement is a 10-minute trace equal to "roughly 3,900 full rewrites of the same file."

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

Google's Antigravity coding tool and an AMD Radeon utility have also been caught writing far too much to drives.

Windows parks file writes in memory and commits them to disk periodically, so many of those rewrites never reach the SSD. JohnB1911 estimated on Reddit that 20% to 40% did, or 1.4TB to 2.8TB by our math. That's under 0.5% of the 600 terabytes written (TBW) a typical 1TB drive is rated for, and under 1% for a budget model rated at 400TBW.

Tom's Hardware calls the bug "a real waste of processor resources and SSD writes, but not a drive killer." With SSD prices only just showing signs of easing, needless wear is still unwelcome.

## An earlier warning went unanswered about a bug not everyone can reproduce

On November 17 2026, five weeks before the situation became a mainstream story, a user called jgnfi4 described the same file being rebuilt at every startup in Nvidia's own feedback thread, saying it "happens since a recent NVIDIA App update." As of December 29, no Nvidia employee had replied to either user, and the current download was still the version JohnB1911 tested.

This is separate from November's GeForce driver bug, which needed a hotfix and then a second attempt, and from the background logs targeted by a third-party Telemetry Reducer tool.

The app has had other problems, too. It was slowing some games by around 15% in December 2024, when Nvidia said within days that it was "aware of a reported performance issue," and some users say it hasn't saved screenshots at all since September. By then, gamers were already losing patience with Nvidia's drivers.

JohnB1911 admits that "so far I've only tested one PC." VideoCardz spotted a second Redditor with mismatched checksums, but Notebookcheck "did not manage to reproduce the bug." Forum member Krzysztof Bryk says screenshots don't trigger it, blames other software touching the files, and told JohnB1911 "it's a you issue."

A 2025 scare over Windows 11 breaking SSDs ended with Microsoft saying it had "found no connection," though this report at least comes with log files and repeatable steps.

For those looking to reproduce and test for this bug, you need to take a screenshot with the Nvidia overlay, wait a few seconds, and open this file:

**%LOCALAPPDATA%\NVIDIA Corporation\NVIDIA Overlay\CxNative\_NVIDIA Overlay.log**

The two latest "CRC:" numbers should match, and if they don't, your PC has the problem. Repeat the test a few times, as they can match by luck.

If you're affected, try ending each session with a one-second recording, which seems to leave the right checksum behind. Keep the clip, because deleting files can bring the fault back. Turning off the overlay also works, but you lose screenshots, video capture, and performance stats, at least until Nvidia officially ships a fix for the problem.
