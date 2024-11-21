# Note
**To change the changable settings about this origin, open the .jar or .zip file and there is a file named "For Server Admin". Open it with Text Editor and follow the instructions.**

**This origin is best to be used in Fabric 1.20.1**\
If I am to rank the "functionality" of this origin in different versions:
1. Fabric 1.20.1 ✩✩✩✩✩
>The Best Version for it, made & tested in this version
2. Fabric 1.20.2+ ✩✩✩✩
>Functionality depends on the official Origins Mod, ideally would be fully-functional after a few updates\
If it's not, we can only wait for the Origins Mod's updates
3. Fabric 1.19.4 ✩✩✩✩
>Lower Version while maintain all the powers' functionalities\
Ideally would be as functional as the above 2, it's just that I have never done enough test on this version
4. Fabric 1.19 - 1.19.3 ✩✩✩
>Legacy Damage Type, will affect the Extra Strike's effect only\
>Other powers ideally should stay the same
5. Fabric 1.18.2 ✩✩✩
>**No longer Maintained since V4.0.0**\
>Sacrificed Snow Detection & Get Fox item Powers\
>Other powers ideally should stay the same
6. Forge 1.20.1 ✩✩✩
>Tested & Optimised as requested, some powers will be broken\
>Fixed known broken power in V4.0.0 (Unable to hat fox / No death sound), not sure if there is anything else
7. Forge Lower Version ✩✩
>This Origin actually became playable after the recent Forge Origin update yay\
>Please install the LATEST Forge Origin Mod for your version\
>I havn't done much testing on these versions, but hopefully they are functional as intended
8. 1.21 ✩✩✩✩?
>There is a huge change in the Origins Mod, no backwards-compatibility\
>I did an integration for 1.21 already, but not fully tested\
>Might break in later version cuz Origins is still in Alpha when I did the integration\
>Also my CPU is constantly throttling when running with it, and even with Human Origin, I can get to 85+ DC. I think you might need some hardware power for 1.21+

## About the environments
Due to its complexity, and despite my continuous efforts to make it less performance-costing, this origin will still inevitably bring lag to a server, thus...\
If you don't feel lag at all, GOOD, that means my efforts have paid off ;). Or you got a really beefy server\
Else, if other players become completely unplayable because of the lag, whenever they get close to a Fox Origin player,\
consider removing this Origin.

This Origin is best to be played:
1. in Single Player
2. in Semi-Vanilla Server with not many mods
3. when Only 1 or 2 players are going to pick this Origin

## If you get incredibly laggy client-wise, not server-wise, in terms of Frame Dropping
If you are using 1.21+, this might be normal, cuz my Ryzen 9 CPU is also throttling hard, there is nothing we can do.\
Except waiting for optimization on Origins / Fabric end 

If you are using other versions, this is highly likely to be a mod conflict.\
Since this Origin uses many types of power, it is more prone to underlying conflicting issue.\
For these lags, you can proceed with the step 3 listed below.

## If you encountered any unexpected situations:
>1. Quit and re-enter the world
>2. If above fail, do a reset function that wipe any thing related to this origin from you 
>```
>/function thorigins:reset_all 
>```
>3. If still fail, run this origin seperately with only Origins and Pehkui, and reintroduce other mods / origins to locate the incompatibility
>4. Else, pm me on Discord or open an issue ticket, I'll get it checked asap

### If you encounter "Invalid Player Data" when entering the world after you chose this origin
> You can install a "**XXL Packets**" mod that increases the packet limit.\
> This could happen if you have too many mods that modify player data, or many origin layers(Classes, elements etc. Too many layers).\
> I've never encountered this, but this could be a potential solution. (Raised by ***Splat*** from Origin Discord)

## If you think this Origin is dealing an unusual amount of damage
**You can change the OP Level in the [Universal Settings] or [Fox Setting Book]**

---

# Now for the damage bonus system for the Active Skill [Pounce] and [Hunt]
This system can be swapped by adjusting [Universal Settings] or using [Fox Setting Book]

## Multiply System (Default)
In a Nut Shell: Max Possible Damage Dealt = (1 + 0.6875 * OP Level) * Initial Damage Dealt * Hunger Factor

### Detailed Calculation Step
>These are the key Damage Modifiers of this Origin 
>1. Active Skill [Pounce]: After pounce, when falling down, the damage dealt is increased by [25% * OP Level], damage received is increased by [25% * OP Level]
>2. Active Skill [Hunt]: Time that this skill is activated. Mid-day: increased by [6.25% * OP Level] / Mid-Night: increased by [12.5% * OP Level]
>3. Active Skill [Hunt] + Active Skill [Pounce]: Angle of the [Pounce] during [Hunt]. North-east: increased by [31.25% * OP Level] / South-west: increased by [15.625% * OP Level]
>4. Passive Skill [Fast-Paced]: Hunger Level of the player (From 105% to 40%)

>The 3 Active Skill Damage Modifier is "multiply_base", and the Passive Skill is "multiply_total".

### This is how to calculate the final damage dealt
>For example, assume a fox origin player with _**OP Level 4 (Default)**_, _**Full Hunger (105%)**_, Pounced (25% * 4 = 100%) during Hunt in Mid-Night (12.5% * 4 = 50%) facing the North-east Direction (31.25% * 4 = 125%)\
>The Total Damage modifier with Type "multiply_base" would be 100% + 50% + 125% = 275%\
>The final damage would be:\
>Final Damage Dealt = [(275% * Initial Damage Dealt) + Initial Damage Dealt] * 105%\
>Or in short, 375% * Initial Damage Dealt * 105%

>Let's try the maximum possible melee damage in Vanilla Minecraft:\
>Vanilla Human Origin with _Strength 2_, **_crit_** an entity with a _netherite axe_ with _sharpness 5_ would deal 26.568 Damage

>Then, use the above damage equation to calculate the maximum possible melee damage by this fox origin:\
>375% * 26.568 * 105% = 104.6115

>This means that, a well-prepared fox origin player can one-shot an Iron Golem (100 Health) by default (OP Level 4)

>And, if the player is hit while falling down, the damage they received is also multiplied by 200%.\
>This also means that, they can also be one-shot by an Iron Golem even with a full set of Plain Iron Armor

### Here is a Damage Output Data for quick reference:
| OP Level | Max Possible Damage Multiplier | Max Possible Damage with full hunger | Max Possible Damage with No Hunger
:--:|----|----|----
| 1 | 68.75 % | 47.0750 | 17.9334
| 2 | 137.50 % | 66.2940 | 25.2396
| 3 | 206.25 % | 85.4327 | 32.5458
| 4 | 275.00 % | 104.6115 | 39.8520
| 5 | 343.75 % | 123.7903 | 47.1582
>There is also the Extra strike that deal 3 damage (Affected by Hunger Multiplier), bypass armor, can be considered if the target has proper armor.

### If you have other mods installed, that would add weapon damage in some way, it would too be magnified by the Damage multiplier
You are suggested to tune down the OP Level by hand, or use a repeating command block if there will be multiple fox origin players.

This fox origin actually has a steep learning curve, the above damage can only be achieved if the player has played this origin for long enough. Do consider this while adjusting OP Level

## Addition Damage System (Newer, tamer)
In a Nutshell: Max Possible Damage Dealt = (3.75 * OP Level) **+** Initial Damage Dealt) * Hunger Factor

### Detailed Calculation Step
>These are the key Damage Modifiers of this Origin 
>1. Active Skill [Pounce]: Same triggering as above, but directly add [1 * OP Level] damage to your damage dealt, damage received is increased by [25% * OP Level] (No Change)
>2. Active Skill [Hunt]: Same triggering as above, Mid-day: directly add [0.5 * OP Level] / Mid-Night: directly add [1 * OP Level]
>3. Active Skill [Hunt] + Active Skill [Pounce]: Same triggering as above, North-east: directly add [1.75 * OP Level] / South-west: directly add [0.875 * OP Level]
>4. Passive Skill [Fast-Paced]: Hunger Level of the player (From 105% to 40%) (No Change)

>The 3 Active Skill Damage Modifier is "**addition**", and the Passive Skill is "multiply_total".

### This is how to calculate the final damage dealt
>For the same example, a fox origin player with _**OP Level 4 (Default)**_, _**Full Hunger (105%)**_, Pounced (1 * 4 = 4) during Hunt in Mid-Night (1 * 4 = 4) facing the North-east Direction (1.75 * 4 = 7)\
>The Total Damage modifier with Type "addition" would be 4 + 4 + 7 = 15\
>The final damage would be:\
>Final Damage Dealt = [(15 + Initial Damage Dealt] * 105%

### Apply Formula
>For the same maximum possible melee damage in Vanilla Minecraft, use the above damage equation to calculate the maximum possible melee damage by this fox origin:\
>(15 + 26.568) * 105% = 43.6464
>This is a 57.4% Decrease in comparing with the old system!

### Here is a Damage Output Data for quick reference:
| OP Level | Max Possible Damage Addition | Max Possible Damage with full hunger | Max Possible Damage with No Hunger
:--:|----|----|----
| 1 | 3.75 | 31.8339 | 12.1272
| 2 | 7.5 | 35.7714 | 13.6272
| 3 | 11.25 | 39.7089 | 15.1272
| 4 | 15 | 43.6464 | 16.6272
| 5 | 18.75 | 47.5839 | 18.1272

>But this doesn't mean it's always a nerf, rather, it still **BUFFs** your damage in some circumstances\
>For example, if the player only used Pounce and crit hit a mob with fist at full hunger, no other effects\
>Multiply system yields 1.5 * 200% * 1.05% = 3.15 Final Damage, but the Addition System yields (1.5 + 4) * 1.05% = 5.775 Final Damage!

### Observation:
The Multiply System simply scale the base damage, **your output is directly proportional to your input**\
The Addition System would greatly reduce the damage dealt under **EXTREME** occasions where a player pursues the max damage output\
But in more daily occasions, where the player just casually pounced and fist hit, with low base damage, this new system significantly increased the damage output

### Conclusion:
If you have factors that **Directly add to a player's base damage, even by a little**, from other mods\
You should consider using the Addition System

## If you are looking for even more precised OP Level Control
>The Resource of OP Level is fox/universal_settings_opness (Default 400, min 0, max 100000)\
>Translate into OP Level is (opness / 100)\
>You can use /resource set command to change the opness in precise manner\
>For example:\
>Setting opness to 0 will leave the player with only a 105% Hunger based damage modifier\
>While Setting opness to 100000 (OP Level 1000) will allow the player to one-shot nearly anything


# Some Useful Commands for Server Admins

## Fox Setting Book
```
/function thorigins:fox_setting
```

## Fix Bad Stuffs
**Dispose the nearest bugged sleepin fox:** 
```
/kill @e[tag=sleepin,type=fox,limit=1,sort=nearest,nbt={NoAI:1b,NoGravity:1b}]
```
**Dispose the nearest bugged hat fox:** 
```
/kill @e[tag=hatting,type=fox,limit=1,sort=nearest,nbt={NoAI:1b}]
```
**Remove all powers and reset Your Origins:** 
```
/function thorigins:reset_all
```

---

## Feel free to reach out to my Discord or open an issue ticket if you have any questions or suggestions :3