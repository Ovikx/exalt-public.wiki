All updates will be posted here. Versioning schema is YY.MM.PATCH_VERSION. For example, the first patch in March of 2020 would be 20.03.1.

# [23.06.1] - 2023-06-04
Potential `/scrapyard steal` (hard mode) fix among some new additions/changes

### New features
- Two new achievements: one for 200 scrapyard drops and another one for 100 hard mode `/scrapyard steal`'s
- `/cooldowns`: Displays your command cooldowns

### Changes
- `/scrapyard steal`'s cooldown resets once you do a `/scrapyard drop`

### Fixes
- We're experimenting with a potential fix for the bot crashing while performing the initial calculations for `/scrapyard steal`; that said, it might still crash. If it does, let me know ASAP
- Fixed move upgrades not displaying properly in the `/scrapyard` commands

# [23.06.0] - 2023-06-03
Scrapyard is here!

### New features
- The Scrapyard: a way for users to drop items for other users to pick up later (it's basically a better and cooler `/sell`)
    - `/scrapyard drop`: Drop an item with an optional message attached into the Scrapyard and get another user's item or coins (squad coins too if you drop an S-class item)
    - `/scrapyard steal`: OR steal an item after completing a puzzle minigame (it's kind of difficult and dope, trust me)
    - `/scrapyard view`: See what's in the Scrapyard
- `/clear-commands`: Use this to clear all of your active commands if they bug out on you

### Changes
- Equipped items in `/inventory` now have a green check mark next to them
- +5% to Fire Up's attack bonus for all classes (except X, which received +10%)
- Added Scrapyard steals/drops to `/profile` stats and `/leaderboard`

### Fixes
- Removed some unintentional markdown (there might be more, let me know if you find any)

# [23.05.0] - 2023-05-15
Regular update

### New features
- `/squad disband`: Deletes your squad
- `exclude-equipped` option for `/inventory`: Hides your equipped items from the list
- 1.5x coin/XP bonus on weekends

### Changes
- Equipped move limit has been increased from 3 moves to 4 moves because I lost a wager
- Your squad name now appears in your `/profile`
- You can no longer gain rating from `/fight` if the rating difference between you and the enemy exceeds 100
- Prices for `/merchant` weapons and armor now correlate with their stats (better stats = higher price)
- The excerpt system has been removed completely; the new, better excerpt collection system will release later

# [23.04.1] - 2023-04-23
Small update

### Changes
- Fortress balance: if the damage of the attack you're blocking exceeds a certain threshold (which is defined by the strength of your shield), then the block will fail
- Added more helpful error messages for `/equip`
- Inventory cap: I refuse to let you guys blow up my database, so there is now an inventory cap of 10,000 items
- Active message count shouldn't be high anymore

# [23.04.0] - 2023-04-07
A few fixes with some crucial changes

### New features
- An "sell everything but X and S class" choice for `/sell-all`'s `class` option

### Changes
- Scaling rewards for Biome 10! Coins & XP rewards now scale with the enemy's rating
- Vote reward has been uncapped! Go hams
- Exalted mods no longer appear in the Selzen Merchant's shop (it was too OP)
- Squad names must be alphanumeric now

### Fixes
- Added daily notifications setting to `/settings` embed
- Daily notifications shouldn't spam you anymore
- Fixed move names being assigned incorrectly in the Selzen Merchant's shop

# [23.03.3] - 2023-03-18
Another hotfix

### Fixes
- Fixed a critical bug where squad war fights wouldn't work if the enemy isn't in the support server

# [23.03.2] - 2023-03-17
Hotfix

### Fixes
- `/leaderboard` now shows your correct ranking if you aren't in the top 10
- Daily notifications shouldn't go wild and send you 5 messages in the span of 2 hours anymore

# [23.03.1] - 2023-03-14
Probably the biggest refactor done on this bot to date. Bot should be able to perform well at scale now. There might be some bugs here and there that I haven't found myself, so please report any issues you find!

### Fixes
- Fixed the bot being really slow for some crucial commands

### What exactly changed?
I rewrote all of the code that creates, reads, updates, and deletes user inventory items (weapons, armors, mods). Why? Well, a single person (bowl of fruit) opened 800k coins worth of crates which subsequently increased the bot's response time from ~2 seconds to several minutes for commands such as `/profile` and `/fight`. This exposed an incredibly weak area in the bot's database system. Thanks to that person, the bot's database system got a long-needed redesign.

The slowdown came from how I stored users' gear information in the database–weapons, armors, and mods were put in arrays inside the users' documents (think of a document as a save file). When a user obtained a gear, it would be added to the appropriate array in the user's document. Why was this a problem? Massive arrays are actually [pretty discouraged by the database developers](https://www.mongodb.com/developer/products/mongodb/schema-design-anti-pattern-massive-arrays/). Using them came with some massive performance overhead that I needed to obliterate. So I set out to implement the system recommended by the database developers', which was to put everyone's gear in a single collection (it stores documents) and add references to the owner in each item. This system is much cleaner as it doesn't bloat the collection holding other user data (stats, settings, etc.). It's also more performant since querying documents is faster than objects in arrays.

The main challenge came from implementing the new design while keeping everything the same and not breaking anything. Most of the bot is reliant on user gear. After all, that's the point of the game. Thankfully, TypeScript came in clutch with its handy transpiler. Any obvious issues that needed fixing were diagnosed right on the spot. Had I been using a language that doesn't check types at compile time, this refactor would've taken 5 days instead of 5 hours. It was still a really stressful 5 hours, though. I had to change A LOT of code:  
![img](https://media.discordapp.net/attachments/1076312943580426240/1085395483528269834/image.png?width=736&height=93)

Moral of the story: plan ahead  
That's the end of my mini dev-log


# [23.03.0] - 2023-03-13
Weekly merchant, supercharged attacks, and a bunch of other random things

### New features
- Selzen Merchant: Use the `/merchant` subcommand group to buy some A and S class items from him! His items change once a week.
- Supercharged attacks: If your energy is above 100, then your attack get a damage bonus depending on your extra energy (see https://github.com/Ovikx/exalt-public/wiki/Getting-Started#supercharged-attacks to read more about it)
- `/daily` notifications: You can opt into `/daily` notifications with `/change-setting`
- You can now use `/info inventory` on someone else's gear

### Fixes
- Fixed a bug where you could attack even when stunned with some good timing (thanks Solution for finding the bug)

### Other changes
- Removed the coin achievements
- Added some vote achievements
- Added a new level achievement
- Added squad wiki page link to the `/squad create` response message
- If you're sorting weapons/armor by class in `/inventory`, then they will automatically be sorted by damage within their respective classes
- Added some more S-class weapon names
- Refactored squad coins; you can bring your squad coins across squads now
- `/daily` crate cap has been removed; you now get +1 crate for each week after the 4th week 
- `/daily` has milestones now! You get a huge bonus every 50 days of keeping up your streak
- Damage randomness in `/fight` has been slightly reduced
- `War Ties` stat has been added to `/squad profile` (note that this stat doesn't account for wars that happened before this update)
- Added a timeout message for `/fight`


### What's next?
Of course, I'll continue working on stuff in the todo list, but I'm currently planning on doing a complete revamp on how lore excerpts work. I'm thinking of 3 different narratives (we'll call them "echoes" (it sounds cool)) that you can progress through. Think of them as branches of stories. Instead of getting a random excerpt that makes no sense, you'll get the next excerpt from one of the narratives. Here's the kicker: each excerpt lets you fight a boss related to it.

# [23.02.1] - 2023-02-15
Hotfix

### Fixes
- Fixed critical bug where 3000+ Rating would eventually become `NaN`

# [23.02.0] - 2023-02-15
Long-needed balancing changes

### Changes
- Shield move `Shockwave`'s damage has been reduced by 10 across all classes
- Sword move `Takedown`'s damage has been increased by 5 across all classes

# [23.01.1] - 2023-01-22
VOTE REWARDS!!

### New features
- `/vote` rewards and streaks: Works a lot like `/daily` except you can vote on multiple websites, multiple times a day, and it rewards coins instead of crates
- `/squad bank pardon`: If your squad is in debt and has a rating of 0, you can pardon your squad's debt entirely

### Changes
- `/squad deposit` and `/squad withdraw` have been moved to the subcommand group `/squad bank` (example: `/squad bank deposit`)
- Weapon/armor crate drop chance in `/fight` has been increased from 5% to 25%
- Vote streaks are now visible on `/leaderboard`
- `/fight` and `/squad profile` will now let you know if your squad is at war
- Migrated bot back to [Eris](https://github.com/abalabahaha/eris) due to disappointing performance from [Oceanic.js](https://github.com/OceanicJS/Oceanic)
- Added a component interaction cache to make component interaction responses faster

### Fixes
- `/buy-crate` no longer errors when leaving # of crates unspecified
- `/squad change-setting join-code` is now properly restricted by customization level
- Fixed a bug where stalemate wars never end

# [23.01.0] - 2023-01-04
Massive update—squads. Since this is a large update, there might be some bugs here and there. If you find one, report it in the [Discord server](https://discord.com/invite/X5AEQt9qaK).

### New features
- Squads! You can now team up with other players, wage war against other squads, and win coins from their banks. This new addition is pretty big, so the [squads guide](https://github.com/Ovikx/exalt-public/wiki/Squads) is here to help you out.
- Gear upgrading: Upgrade your gear using squad coins
    - Each gear can only be upgraded once

### Changes
- Improved the onboarding experience
    - Added footers to `/profile`
    - Added more footer tips to `/fight`
    - Added more sections in `/help`
- Added uptime information in `/bot-info` (this breaks sometimes, don't know why yet)
- Lot of backend work
    - Migrated the bot from [Eris](https://github.com/abalabahaha/eris) to [Oceanic.js](https://github.com/OceanicJS/Oceanic)
        - Bot should still function the same as before
    - A bunch of other changes that you don't need to care about

### Fixes
- Event listeners on `/fight` will automatically be killed after 20 minutes, so there should be less crashing
    - Because of this, your endless `/fight` will be interrupted after 20 minutes. If this happens, just do `/fight` again; you didn't lose Rating from the interrupted fight.
- Most commands now acknowledge the application command immediately; less "application didn't respond" errors

# [22.12.0] - 2022-12-31
This is a smaller update with some balancing changes. Next update will be the largest one yet.

### New features
- Achievements! View your achievements in the Achievements page in your `/profile`
- Equip an achievement as your title on your `/profile` with `/change-setting profile-title`

### Changes
- `/start` now rewards 8 Weapon and Armor Crates instead of just 1 Weapon Crate
- Minimum defense on S class armor has been increased from 60 to 70
- Stuns don't overwrite existing stuns anymore
- Exalted mod drop chance has been reduced from 2% to 1% to match the current S class drop chance

### Fixes
- `/sell-all` has been refactored; much less prone to crashing now
- `/open-all-crates` now has an item cap of 1000 per category (weapons, armors, mods) to prevent the bot from crashing
- Navigating to the Skills page in `/profile` now works

# [22.11.0] - 2022-12-02
Some balancing changes in `/fight` and a new uber-rare class.

### New Features
- X CLASS GEAR: 0.001% chance to obtain from any crate
- User `/profile` lookup: Look up someone else's profile using the `user` option
- More lore excerpts
- Excluding exalted items from `/sell-all`
- Multiple inputs for `/unequip` and `/info inventory`

### Changes
- Additive referrals: The number of crates you and your referral get increases with the number of referrals you have
- Stun immunity in `/fight`: Combatants whose stuns just wore off get stun immunity for 1 turn
- Global enemy buff: Enemies' strengths now follow an exponential curve

# [22.10.0] - 2022-10-29
Focused on QOL changes this month.

### New features
- `/open-all-crates`: Pretty self-explanatory command lol
- Added a new sword move, `Duelist's Rite`! It increases the damage of you and your enemy
- Parry move for shield
- `/reset-biome`: Use whenever you have no idea which biome you're supposed to be fighting in
- `/auto-equip`: Automatically installs mods onto your weapon and armor!
- You can now switch between rankings using a dropdown in `/leaderboard`
- You can now equip multiple things at a time with `/equip` by separating your item IDs with spaces (ex: "abcd efgh ijkl")

### Changes
- `/daily`'s cooldown was reduced from 24 hours to 20 hours
- Gun's `Flash Shot`'s cooldown was reduced
- Armor damage resistances are now less chaotic
- All enemies were buffed
- Retreating rebalances: You won't lose rating only if you are on your first turn AND you are in at least your second fight
- S-class chances were reduced from 2% to 1% and B-class chances were increased from 25% to 26%
- Minimum S-class damage was increased from 60 to 70

### Fixes
- Removed the possibility of your rating going negative in `/fight`
- Added ID information to `/info inventory` embed
- Added footer tip to `/inventory type:Excerpts`
- Enemy ratings should now behave when your rating is above 1000

# [22.09.0] - 2022-10-01
A bunch of new features.

### New features
- Marketplace querying: You can now search for specific types of items using the options for `/marketplace listings`
- Lore excerpt collection: You can collect little excerpts of lore by fighting enemies. They drop randomly. You can view the title names in your `/inventory` and read their content using `/read-excerpt`.
- Rewards for being in the support server: By being in the support server, you get 1.5x more coins and XP!
- Most used command: Check the most used commands with `/most-used`
- Sell all command: Sell specific types of items with `/sell-all`
- Minigame: Added a Risk-style PvP minigame `/minigame` (name pending)
- PVP FIGHT!!: `/fight` now has a user option that lets you challenge another user to a fight. There are no stakes, but feel free to make your own :P
- Daily reward command: Daily streaks, baby. The longer you keep up your streak, the more crates you get from your daily reward. Claim your daily streak with `/daily`. `/leaderboard` also now tracks the highest daily streaks.