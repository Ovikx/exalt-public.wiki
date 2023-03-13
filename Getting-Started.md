Welcome to Exalt! The point of this Discord game is to fight enemies and get stronger by collecting more powerful gear and upgrades. You'll find that the bot offers a lot of features for gameplay, so we hope to help you get acquainted with the bot's basic features here in this guide. As always, [join the Discord server](https://discord.com/invite/X5AEQt9qaK) if you need any help or just want to chill out with the rest of the community.

**TL;DR** — Just use `/start` and then `/fight`; you might want to read the rest if you want to get a grasp on what you're doing, though!

## Starting the game
**Follow these steps to get started right away:**
1. To get started with the game, you need to choose your starter weapon! Use `/start` and select your weapon of choice.
    - Each weapon has its specialties, but don't worry too much about your starter weapon since you're given more free stuff when you complete the command. It's very easy to switch between weapon types.
2. Use `/fight` to start fighting some enemies with your gear!
    - To attack an enemy, hit one of the blue buttons at the bottom of the message. Those are your **moves**. Once the enemy has made their move, you can attack again. If you don't have enough **energy**, then press the `Pass` button.
3. **(Optional)** Use `/profile` to view your profile! It contains important information such as your weapon, armor, and career stats. Keep this commmand close to you!

Keep going to the next short section to make yourself more ✨powerful✨!

## Super basic customization

1. Open all of your **crates** with `/open-all-crates`! You've been given some as a starter pack of sorts. If you want a specific weapon type, you can specify which weapon you want in the `weapon-type` option.
    - There are 5 types of item classes: C, B, A, S, and X, all ranked from least to greatest in terms of power and rarity. Hopefully you got at least a B class! If not, you'll definitely get one or better soon.
    - If you want to buy more crates using Coins, see `/crate-shop`.
2. You just got some new gear from opening those crates, so view your inventory with `/inventory`.
    - To view the information about a specific item, use `/info inventory` and input the item's 4-character ID.
3. Once you've found a weapon you want to equip, equip it with `/equip`! This command requires the 4 character-ID of your weapon. For example, if I want to equip a weapon in my inventory that has the ID of `fhnc`, I would type `fhnc` into the `item-ids` option.
4. Use `/auto-equip`! This automatically equips your new **mods** onto your gear.

Don't worry if you don't quite understand what's going on yet; we'll explain it in the next section.

## How fighting works

Hopefully you've already acquainted yourself with the fighting system by using the `/fight` command. As you saw, you fight enemies by using **moves** that spend your **energy**. 

There are 3 main components that make up your character in `/fight`:
1. **Weapon**
2. **Armor**
3. **Mods**

We will explain each of these components in detail in the next sections. Also, you can obtain each of these items by opening crates. You can view the crate shop with `/crate-shop`.

### Weapons
Weapons are what you use to deal damage to your enemy. Pretty obvious, right? Each weapon has a `Damage` stat and a `Slot count` stat. As you guessed, the `Damage` stat determines how much damage your weapon can deal to the enemy. `Slot count` determines how many mods can fit onto your weapon, but we'll explain that system later. There are 3 weapon types:
- **Sword:** Low energy cost, medium damage attacks, deals Slash damage
- **Shield:** Medium energy cost, medium damage attacks with status effects, deals Blunt damage
- **Gun:** High energy cost, high damage, deals Pierce damage

### Armor
Armor? What does that do? It protects you, of course! Each armor has a `Defense` and a `Slot count` stat, similar to a weapon. `Defense` determines how much damage is negated from your opponent's attacks. `Slot count` determines how many mods can be installed, just like weapons. 

In the **Weapons** section, we mentioned Slash, Blunt, and Pierce damage. Each armor has a certain amount of resistance to each of these damage types. For example, an armor can be pretty strong against Slash and Blunt damage, but really weak against Pierce damage. This makes the armor weak against guns in general.


### Mods
Mods are what make your weapons and armor powerful! Without mods, your weapons and armor are stuck at their base stats. Mods are installed directly onto your weapons and armor, separately. In fact, the move you use to defeat enemies in `/fight` is actually a mod!

In the **Weapons** and **Armor** sections, we mentioned the `Slot count` stat. This stat determines how many mods can be installed onto the gear. Each mod has a `Slot cost`, that determines how many slots the mod occupies.

There are 4 types of mods:
1. Moves
2. Move upgrades
3. Plain mods
4. Exalted mods

That's kind of a lot of mod types to explain in a beginner tutorial, so we'll only explain Moves here. As we've mentioned before, the move you use in `/fight` is just a mod installed on your weapon. Moves are what make their respective weapons special. Each one has its own damage, energy cost, and damage types. 

You can use `/equip` to install mods onto your weapons and armor. There's also `/auto-equip`, which will automatically equip mods onto your weapon and armor.

### Supercharged Attacks
If your energy is above 100, your attacks can do much more damage. For each "extra" energy you have, a 1% damage bonus gets added. If you're really curious and want to calculate the exact damage, use the following math:

$\newcommand{\floor}[1]{\lfloor #1 \rfloor}$
$\text{Let } d \text{ be the original damage}\\$
$\text{Let } e \text{ be your current energy}\\$
$\text{Supercharged damage} = \floor{d \cdot (\frac{\text{max}(0, e-100)}{100} + 1)}$

### Advanced stuff
If you want to learn more, check out the [advanced guides on the Home page](https://github.com/Ovikx/exalt-public/wiki#advanced).