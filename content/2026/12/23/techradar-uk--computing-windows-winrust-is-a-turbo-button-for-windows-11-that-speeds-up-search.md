---
title: '''Your Windows, minus the bloat'': WinRust promises to massively speed up
  Windows 11 with 185x faster file searches and 87% lower RAM usage'
source_url: https://www.techradar.com/computing/windows/winrust-is-a-turbo-button-for-windows-11-that-speeds-up-search-by-185x-and-lowers-ram-use-by-87-percent-which-is-pretty-incredible-but-there-are-catches
source_site: TechRadar UK
source_slug: techradar-uk
description: Windows gets rusty in a very full-on way, and it makes a huge difference
  to performance levels — with some notable caveats.
image: https://cdn.mos.cms.futurecdn.net/MtvQeXXDrhKtUVcauqFecM-1600-80.png
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-23T20:37:55Z'
categories:
- Technology & Software
people:
- Harman
- Marcus Ash
locations:
- WinRust
organisations:
- File Explorer
- GitHub
- Microsoft
- Notepad
- Razer Blade
- WinRust
- Windows Design and Research
- Windows Insiders
---

![A woman at a table using a Windows laptop, opposite sits a man, neither show their face](https://cdn.mos.cms.futurecdn.net/MtvQeXXDrhKtUVcauqFecM-1600-80.png)

* **WinRust replaces the existing Windows shell with much more performant components**
* **The end result is much faster operations in many cases, and just an eighth of the RAM consumption of Windows 11**
* **While Microsoft is already improving the speed and RAM efficiency of Windows 11, this highlights the kind of boosts available in stripping the shell right back – though it's not quite as simple as that**

There have long been those who argue that Microsoft could make Windows 11 a *lot* faster – more so than the various speed boosts already seen in 2026 – and a new project that replaces the shell of the OS will be taken as proof of that in some quarters, albeit this isn't quite as straightforward as it might first seem.

At any rate, the 'WinRust' project (on GitHub) rebuilds the Windows shell – the top layer of the OS used for managing files, such as the desktop and search, and running apps – with an alternative take coded with the programming language Rust. It works for both Windows 11 and 10.

As Harman flagged on X, WinRust offers 185x faster file searches compared to Windows 11 and it uses just an eighth of the RAM (yes – that's 87.5% less memory than Microsoft's OS).

WinRust opens a folder in 60ms compared to 420ms for Windows 11, and can compress 5,000 files into a ZIP archive in less than a second versus 48 seconds for Microsoft's operating system. Harman observes: "Microsoft is NEVER going to live this down," adding that: "Rust is literally eating Windows from the inside out. 2027 is gonna be absolute chaos."

Of course, bear in mind that these speed tests are just one set of benchmarks taken on a single PC, as the developer acknowledges, and as with anything, the results could vary considerably based on your hardware and software configuration.

WinRust apparently offers the same graphical interface experience as the Windows 11 shell, revamping the taskbar, Task Manager, File Explorer, search, the Settings app, Registry editor, and providing core apps such as Notepad, Calculator and Media Player. Only native apps are included, with no web-based apps (which are the sluggish efforts in Windows 11, such as Outlook and the Weather app for example, or Clipchamp).

As the developer puts it, this is: "Your Windows, minus the bloat."

Sign up for breaking news, reviews, opinion, top tech deals, and more.

## Analysis: a lesson for Microsoft?

![WinRust Settings app](https://cdn.mos.cms.futurecdn.net/nkhfepvSHCmwF8VkcsstzF-1083-80.jpg)

What WinRust does is yank out the existing Windows shell and replace it with sleek and streamlined components that, in theory, achieve the same ends (give or take) while being way more performant.

It also runs some debloating measures, turning off various Windows telemetry and diagnostic processes, stripping out Copilot, Recall, ads in the Start menu, and the Edge browser where it lurks in the background of the OS. It strips out a bunch of apps too, and all of this is reversible (except for those app removals), the developer assures us: "Every value is saved before it changes and put back on uninstall. One button removes everything."

So, should you run off and install this? Well, no, I wouldn't recommend that. For starters, this is something that only tech-savvy enthusiasts would want to get involved with, and WinRust is still a work in progress (albeit publicly released). If you try and install it, WinRust will be flagged as malware by Windows, too – not because there's anything malicious about it, but due to it having an unsigned executable, and the tool messing with core bits of Microsoft's OS.

Anyone should be cautious around third-party software, as I always say when it comes to projects like this, and there's always the possibility that it could throw a spanner into the works of your Windows installation. In short, proceed at your own risk.

Those caveats aside, WinRust offers an eye-opening speed boost, and what it does is effectively underline how Microsoft could make Windows 11 better in this respect.

It is, of course, worth noting that Microsoft has already been doing this in 2026, and has more planned in the way of performance tuning for early next year. Microsoft's Marcus Ash, VP of Windows Design and Research, recently told us that: "In January [2027], Windows Insiders will get a first look at the next round of performance and memory improvements across the Windows shell." However, what streamlining projects like this clearly illustrate is just how much room for improvement there potentially is for boosting the speed of Windows 11.

That said, we should manage our expectations. Microsoft won't be removing telemetry, for example, that it considers important for security reasons, or diagnostics in terms of troubleshooting Windows 11 issues. And we should also realize that some of the stuff being stripped out by WinRust may (arguably) be important (or its removal might cause side-effects deep within the machinery of the OS that may not be initially apparent).

I really hope Microsoft is watching this development, though, and that WinRust prompts some further thought on Windows 11 performance tuning at the company. If so, by the end of next year, we might just have the responsive and slick desktop operating system that everyone using Windows 11 is crying out for.

![An Apple MacBook Air against a white background](https://cdn.mos.cms.futurecdn.net/LocVgRosBUWfJzDitFzhKR-140-80.png)

➡️ **Read our full guide to the best laptops1. Best overall:**Apple MacBook Air 13-inch M4** 2. Best budget:**Asus Chromebook CM14** 3. Best Windows 11 laptop**Microsoft Surface Laptop 13-inch** 4. Best gaming:**Razer Blade 16** 5. Best for pros**  
MacBook Pro 16-inch (M4 Pro)

*And of course, you can also follow TechRadar on* **YouTube** *and* **TikTok** *for news, reviews, unboxings in video form, and get regular updates from us on* **WhatsApp** *too.*
