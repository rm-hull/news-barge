---
title: 'WoW: Forever has removed, bugged talents that can be accessed via chat commands,
  because they''re just tucked away 10,000 pixels off-screen'
source_url: https://www.pcgamer.com/games/world-of-warcraft/wow-forever-has-removed-bugged-talents-that-can-be-accessed-via-chat-commands-because-theyre-just-tucked-away-10-000-pixels-off-screen/
source_site: PC Gamer
source_slug: pcgamer
description: '"This is obviously not intended."'
image: https://cdn.mos.cms.futurecdn.net/M468cwcQutVSyhiQd5AcBA-1920-80.png
published: '2026-12-07T00:00:00Z'
scraped_at: '2026-12-07T13:09:29Z'
categories:
- Technology & Software
people:
- Dave the Dev
locations:
- Blizzard
- Jenga
- UI
organisations:
- Forever
- PC Gamer
- World of Warcraft
---

![A headless statue sits in the sun in WoW: Forever.](https://cdn.mos.cms.futurecdn.net/M468cwcQutVSyhiQd5AcBA-1920-80.png)

Sometimes I feel a little guilty airing some developer's dirty laundry—I am soothed by the fact that, well, I didn't find this one. This is all Dave the Dev on YouTube's doing. But World of Warcraft: Forever does presently have a bug that seems like a quick 'that'll do' band-aid fix that's been left to ferment.

As Dave the Dev explains (thanks, WoWHead), it turns out that Forever currently has several talents—that is, abilities unlocked through the game's talent tree—which are unlockable through API commands, which are what usually make things like addons or specific macros available:

"Some of the spells that were supposedly removed are actually still here and they're still hooked up—there's not a lot of 'em, but there's a couple that're kind of crazy," Dave explains. The examples he uses are Improved Serpent Sting, which was removed from Forever entirely, and Lightning reflexes.

This is possible because apparently Improved Serpent Sting is still there in the UI, it's just 10,000 pixels off screen: "You can put points in it, it goes to the server, it confirms it, and it shows up and it's affected in-game."

![please fix! (BUG) old talents purchasable on live - WoW Forever - YouTube](https://img.youtube.com/vi/AnMjXINqzNc/maxresdefault.jpg)

He then proceeds to prove it by using that API macro to purchase five ranks in Improved Serpent Sting and, surely enough, the talent points are spent, he's able to confirm it, and the tooltip for Serpent Sting has the increased 10% damage. A removed talent, all registered on the server.

Now, I don't have a window to peek into Blizzard development, but if I had to take an educated guess, this really does seem like a quick fix that slipped through the gaps somewhere. That or there's some spaghetti code architectural reason why removing Improved Serpent Sting would cause the whole of the hunter class to collapse like a Jenga tower.

It is also, unfortunately, very funny. Like discovering a loose piece of cereal you brushed under the sofa and forgot about for a month. "This is obviously not intended," says Dave the Dev, "I just wanted to put this out there so it gets a lot of visibility." Well, hey—your wish is my command.

Keep up to date with the most important stories and the best deals, as picked by the PC Gamer team.

![Best MMOsBest strategy gamesBest open world gamesBest survival gamesBest horror games]([https://cdn.mos.cms.futurecdn.net/UjCJY9gjRfatHZjCuGMrhR-200-80.jpg.webp](https://cdn.mos.cms.futurecdn.net/UjCJY9gjRfatHZjCuGMrhR-200-80.jpg.webp) "Best MMOsBest strategy gamesBest open world gamesBest survival gamesBest horror games")
