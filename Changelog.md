All updates will be posted here. Versioning schema is YY.MM.PATCH_VERSION. For example, the first patch in March of 2020 would be 20.03.1.

## [22.12.0] - 2022-12-31
This is a smaller update with some balancing changes. Next update will be the largest one yet.

### New features
- Achievements! View your achievements in the Achievements page in your `/profile`
- Equip an achievement as your title on your `/profile` with `/change-setting profile-title`

### Balances
- `/start` now rewards 8 Weapon and Armor Crates instead of just 1 Weapon Crate
- Minimum defense on S class armor has been increased from 60 to 70
- Stuns don't overwrite existing stuns anymore
- Exalted mod drop chance has been reduced from 2% to 1% to match the current S class drop chance

### Fixes
- `/sell-all` has been refactored; much less prone to crashing now
- `/open-all-crates` now has an item cap of 1000 per category (weapons, armors, mods) to prevent the bot from crashing
- Navigating to the Skills page in `/profile` now works

## [22.11.0] - 2022-12-02
Some balancing changes in `/fight` and a new uber-rare class.

### New Features
- X CLASS GEAR: 0.001% chance to obtain from any crate
- User `/profile` lookup: Look up someone else's profile using the `user` option
- More lore excerpts
- Excluding exalted items from `/sell-all`
- Multiple inputs for `/unequip` and `/info inventory`

### Balances
- Additive referrals: The number of crates you and your referral get increases with the number of referrals you have
- Stun immunity in `/fight`: Combatants whose stuns just wore off get stun immunity for 1 turn
- Global enemy buff: Enemies' strengths now follow an exponential curve

## [22.10.0] - 2022-10-29
Focused on QOL changes this month.

### New features
- `/open-all-crates`: Pretty self-explanatory command lol
- Added a new sword move, `Duelist's Rite`! It increases the damage of you and your enemy
- Parry move for shield
- `/reset-biome`: Use whenever you have no idea which biome you're supposed to be fighting in
- `/auto-equip`: Automatically installs mods onto your weapon and armor!
- You can now switch between rankings using a dropdown in `/leaderboard`
- You can now equip multiple things at a time with `/equip` by separating your item IDs with spaces (ex: "abcd efgh ijkl")

### Balances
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

## [22.09.0] - 2022-10-01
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