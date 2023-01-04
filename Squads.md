##### Just want to look at the core squad commands? [Read the squads documentation here.](https://github.com/Ovikx/exalt-public/wiki/Squads-Commands)

Squads are a great way to team up with your friends and reap some great benefits. Here's a rough overview of what squads can do:
- Squad wars: Declare war on other squads and win/lose coins and squad rating
- Research: Each squad has a few research branches that you can upgrade as a team
- Gear upgrading: Squads provide the ability to upgrade your gear by a certain amount that is dictated by your squad's "Gear Upgrading" research level
    - You can upgrade your gear with `/upgrade-gear`; you can also view the upgrade costs with `/upgrade-costs`

## Getting started
### Creating a squad
First off, **you need to be at least level 15** to create a squad. If you haven't reached this level, try to get to level 15!
To create a squad, use `/squad create`. You can view your squad profile with `/squad profile`.

### Joining a squad
If you don't want to create a squad and **you are at least level 5**, you can simply join someone else's squad. To find a squad, use `/featured-squads`; this command displays the featured squads of the week, or you can use `/squad profile` on a squad you already know. There are a couple of ways you can join a squad:
1. `/squad join`: Use this command and input the squad's **join code** to join the squad.
    - The result of using this command can vary based on the squad's **join mode**. If the squad is **open to everyone**, then this command should have no problem. If the squad is **request only**, you will be put on the squad's waitlist and the squad officers will have to accept or reject you manually. If the squad is **invite only**, you can only join the squad if someone invites you with `/squad invite`.
2. `/squad invite`: Have someone use this command and you will be able to accept the invite and officially join the squad.

## Managing your squad as an owner/officer
As an owner, you have a lot of stuff to customize. We'll go over some of the stuff you can do in the following subsections.

### Appointing officers
To be frank, it's hard to run a squad by yourself. If you're a selective squad, you'd have to manage all join requests, wars, research, in-game advertising ([see "Featured squads"]()). This is where your Officers can help out. To appoint an officer, use `/squad promote`. 

Officers have certain permissions that you can view with `/squad officer-perms`. You can edit these permissions with `/squad change-officer-perms`.

To demote officers back to regular members, use `/squad demote`.

### Handling join requests
If you've set your join mode to **request only**, then join requests will be sent to `/squad requests view`. Here, you can view the squad's join requests. To accept an individual user, use `/squad requests accept`. To accept all users, use `/squad requests accept-all`. For rejecting join requests, use `/squad requests reject` and `/squad requests reject-all`.

### Upgrading research levels
Research levels provide you with ways to customize your squad and ways to upgrade features that your entire squad has access to, such as gear upgrading. Follow these steps to upgrade your research levels:

1. To view your squad's research levels, use `/squad research-levels`. You'll find that you have a few research branches to upgrade.
2. Next, use `/squad upgrade-research` and upgrade the research branch of your choice. 
3. If your squad didn't have enough coins to do the above command, then use `/squad deposit` to get some coins in your squad bank and try `/squad upgrade-research` again.

### Customizing the squad
Your squad has some basic settings you can view with `/squad settings`. Change these settings with `/squad change-settings`. Officers can change settings as well if they have `customize` permission. Note that some of these settings are restricted by the Customization research branch.

## War
Squads can declare war on other squads to get regular Coins and Squad Coins upon winning. Regular coins can help you upgrade your squad and Squad Coins can help your squad's members afford gear upgrades. 

Combatants in the war will have 5 attacks against random NPC-controlled members from the enemy squad. If the combatant wins the attack, they and their squad get one point. Whichever squad has the highest number of points by 24 hours wins the war. The loser gives up coins to the winner and the winner's members each get Squad Coins.

The rewards are based on the combat rating difference between the two squads. If a strong squad beats a weak squad (in terms of rating), then the strong squad's rewards will be small. However, if the weak squad somehow manages to beat the strong squad, the weak squad gets a ton of rewards. Can't afford to slip up as a strong squad! Slip up too much and your squad will go into huge debt.

Wars are also how your squad can increase its Rating. You can view the squad leaderboard with `/squad leaderboard`.

### Declaring war
Owners and officers (if they have the `war` permission) can declare war with `/squad war declare`. Note that your squad can only be in one war at a time and the target squad can't already be in a war.

### Fighting in the war
In order to win points, do `/fight` and set the `squad-war` option to `True`. This will automatically get a random member from the enemy squad to fight. You get 5 attacks. If you win, you win a point. If you lose, neither of you gains anything.

### Viewing war results
Wars last a day. War rewards are automatically distributed when the war ends. View your squad's war results with `/squad war history` to see how your squad performed, as well as the top performers in each squad.

## Featured squads
If you use `/featured-squads`, you'll see the featured squads of the week. In order to get a spot on the list, you have to bid for it. Submit a bid with `/squad bid submit` and use `/squad bid top` to view the top bids. If you want to update your bid, use `/squad bid submit`; it'll automatically update your bid instead of adding a new one. To remove your bid, use `/squad bid remove`.