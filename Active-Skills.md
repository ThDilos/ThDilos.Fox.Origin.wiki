---

## Note: All the damage bonuses shown below are their values at OP Level 4 (Default)

---

# Pounce

ID: ["thorigins:fox/thdash"]\
**Key**: Primary skill key (Default G)\
**Cooldown**: 1.5s

---

## Core Effects
Apply 0.5 exhaustion. 
Adds velocity to forward and upward motions.
When falling down (fall_distance > 0.5):
1. Your attack damage increases to 200% 
2. Your reach increases to 115%
3. Damages you receive increases to 200%

During this period, you can **crouch** to temporarily nullify the 2 damage bonuses.\
Upon landing, or inside any movement-blocking/affecting blocks(liquid, ladders, vines etc.), the above effects are gone.

This skill can only be used when food level > 0. i.e. Have at least 0.5 bar of hunger.

If the Armor Restriction from Passive Skill [[Weak](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#weak)] is triggered, Pounce Strength is greatly reduced.

---

## Extra Mechanics
### Second Pounce:
0.5s after the first pounce, before the cooldown ends, you can use this skill again for a **second pounce**.\
The effects are exactly the same as the first pounce.\
However, the exhaustion applied is much higher, with the value of 5 (10x the first one's).\
And it will trigger the Cooldown again.
![Double Pounce](https://thdilos.top:20009/imageuwu/DoublePounce.gif)

### Killing Streak:
If you kill a mob with the effect of your **second pounce**, (i.e. your second pounce's CD is not ready)\
The Second pounce CD is refreshed instantly. Allowing you to quickly pounce among enemies.
![Killing Streak](https://github.com/user-attachments/assets/5bb8c633-08b2-497b-aa74-184e42cba7d3)


### Hunting Pounce:
1. If you are **in the hunting phase**, from **Active Skill [Hunt]**, your pouncing attack will be **guaranteed** to trigger the **_extra strike_**.
2. You can prolong the Hunt by pouncing at the last second, because your Hunt Won't end until you land.

### Magnetoreception:
If you are **in the hunting phase**, and **facing Northeast** (y_rotation=-160.-135) (2 Magnet Icons) or **Southwest** (y_rotation=-340..-315) (1 Magnet Icon)\
Your next **pounce** in this direction will have additional effects of:
1. Your attack damage further increases by 125% (Northeast) or 62.5% (Southwest)
2. Your reach further increases by 20%

Landing / initiate another pounce will end / refresh the Magnetoreception.

### Mousing:
If you pounced, and landed on a `#minecraft:snow` block while
1. Empty Handed
2. Looking Straight Down `x_rotation=70..90`

You will start the Mousing Sequence.

A total of 3 tries will be attempted, 2 ticks after landing, 1s each.\
Upon success, grant player 5 foodpoints, 3 saturation.

If player moved, or selected an item, subsequent attempts are aborted.

**Success Factor**\
Success Factor directly relates with how probable an attempt will be successful, from 10% at lowest (1) to 75% at highest (10)

Success Factor deciding Factors:
> Base: 1 (Will not be lower than 1)\
> After Pounce (Always triggers): +2\
> In Hunt: Daytime +1 | Midnight +2\
> Magnetoreception: SW +2 | NE +4

Thus, the highest attainable success factor is 1 + 2 + 2 + 4 = 9

Each mousing attempt (out of 3) will reduce success factor by 1.
E.g. 9 -> 8 -> 7 or 1 -> 1 -> 1 (Will never be lower than 1)

After a successful mousing attempt, there is an internal countdown of `30s`\
When this countdown is activated, success factor is locked at 1. So that you won't be getting many mouses during a short time

---

## Aesthetic Effects
### When use First Pounce:
1. Spawn Snowflake Particles
2. Play **Fox.sniff** sound
3. Trigger Cooldown HUD

### When use Second Pounce:
1. Spawn Snowflake Particles
2. Play **Fox.ambient** sound
3. Trigger Cooldown HUD

### When **dealing damage** with pounce effects applied:
Play **Fox.bite** sound

### When **receiving damages** with pounce effects applied:
Play **Fox.screech** sound

### When facing the correct directions to trigger the Magnetoreception, crouching:
Show Magnet icons (1 icon for Southwest, 2 icons for Northeast)

### When Pounced with Magnetoreception Triggered:
A blue(Northeast) or less blue-ish(Southwest) screen overlay

---

## Trivia
1. Jump boost I & II effects will affect the strength of pouncing (Highest at Jump boost II, no more...)
2. There is a Maximum Jump Limit of 2 Pounces before you land, to prevent flying infinitely with an Elytra
3. The 2 Cooldown HUDs for 1st and 2nd Pounces have different meaning. The lightning-shaped HUD means you can use the pounce one more time, while the another HUD means you can't.
4. For better Forge Origin experience, there is a coyote time of 5 ticks for you to **"leave ground after pouncing"**. Meaning that: if you pounce at ground and jump within 5 ticks then hit a mob (while falling > 0.5 block), the damage bonuses still apply.

---

# Foxify

ID: ["thorigins:fox/thfoxify"]\
**Key**: Sprinting (Default Ctrl) / SaveToolbarActivator (Default C)
**Activation**: Crouch and press [Sprinting key] / Aim at a fox and press [SaveToolbarActivator]

---

## Core Effects
### Fox Hat
Aim at a fox, crouch and [Right Click] to put it on your head, and
1. It will always look at your direction
2. It is invulnerable against fall damage
3. Press [Drop](Default Q) to release it

### Fox Controller
1. [Right-click] a fox with empty hand to drop the item it is holding
2. Aim at a fox and press [SaveToolbarActivator] (Default C) to force them to sit

### The [Sleepin] Mode
When you are not moving for 1 irl minute, or go to sleep, or **crouch and press [Sprint] (Default Ctrl)**:
Enter the [Sleepin] Mode:
1. Summon an invulnerable sleeping fox. Fox color / age depend on your foxtype value. Change with /trigger foxtype
2. You Become invisible
3. Base exhaustion speed is returned to normal

### In [Sleepin] Mode
1. Press [Sprint] (Default **Ctrl**) to align the fox's facing direction to your camera direction
2. Press [SaveToolbarActivator] (Default **C**) to toggle the fox's posture between Sleeping and Sitting
3. While the posture is sitting, the fox is always following your camera direction, similar to Fox Hat

### Ride Player
Hold [SaveToolbarActivator] (Default **C**) against a player to mount on them\
Slime, armor stand, bee can also be riden. Ridable Entity can be changed in \data\thorigins\tags\entity_types\ridable.json

If you are sneaking, press [SaveToolbarActivator] against a _trusted_ player will revoke the trust instead.

### If you are riding
1. Press [Sprint] (Default **Ctrl**) will immediately enter [Sleepin] Mode
2. Press [Swap Offhand Item] (Default **F**) to exit [Sleepin] Mode without dismounting

---

## Trivia
1. During [Sleepin Mode], your size is changed to the fox. You can sneak into 1-block hole with this feature
2. During [Sleepin Mode], the fox will follow your shake and invisibility from skill Hunt
3. The invisibility from [Sleepin Mode] makes you almost completely safe, as most hostile mobs won't target you, however,
4. Wolves and Polar bears can still anger at the Disguise Fox summoned, and
5. If the disguise fox is damaged by wolf or polar bear, you will be reflected 6 damages (3 heart)
6. There is **No Limit** to how many foxes you can put on your head, when you dismount them, order is LIFO (Stack Structure)

---

# Hunt

ID: ["thorigins:fox/thhunt"]\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

---

## Core Effects
**Phase 1: Preparation (2.5 Seconds)**\
When activated, charge up a 2.5s timer. When Timer:
1. At 0.3s, you start to turn invisible, fully invisible at 1.25s
2. At 1.85s, you are able to see the locations of all mobs 50 blocks near you, via glowing that only you can see
3. At 2.5s, enter the **Hunt Phase**
If you keep moving in this phase, the timer will run slower (at 50% speed)\
And if you unsneaked without reaching 2.5s, timer will get resetted immediately with no extra effects provided at all

**Phase 2: Hunt (5 Seconds)**\
For the next 5 seconds:
1. Your damage is increased to 125% (Not Midnight) or 150% (Midnight)
2. Every third **melee** attack(with damage > 1) will trigger an **_extra strike_** after 4 ticks

Effects of the extra strike:
1. Apply 2 damage (type: thorigins:foxie_bite, pass through armor, ignore enchantments / resistance, ignore invincible frame.)
2. Feed you 2 food points + 2 saturation point
3. Apply Weakness I and Nausea I effect for 3 & 5 seconds to the target mob
4. Extend the Hunt Phase by 1.5s

During these conditions, the timer of **Phase 1: Preparation** will be resetted:
1. No longer sneak
2. Use **Active Skill Pounce**
3. Fall distance > **2** (Jump to 1 block lower is fine :3)
4. Receive ANY damage
5. Melee hit another mob

If you are hit by anything during **Phase 2: Hunt**, the hunt phase will **shrink** by 0.5s

If you pounced at the last second, the Hunt phase will be extended until you land

---

## Extra Mechanics
### Fear Blocker:
The effects from **Passive Skill [Timidity]** is blocked through out Phase 1 & 2

### Master of Hiding:
The wolves and polar bears will not be angered (from **Passive Skill Foxiality**) by your presence if you are invisible with this skill\
Unless you get <= 2 blocks close to them

### Environment Adapting:
Throughout Phase 1 & 2, the timer to adapt to the Nether and the End will run twice as fast. And:
1. Before the fear for the Nether/the End is conquered, the respective dimension is treated as not midnight (damage bonus of 25%)
2. After the fear for the Nether/the End is conquered, the respective dimension is treated as midnight (damage bonus of 50%)

---
## Aesthetic Effects
### During Phase 1:
Show bone-shaped Timer HUD

### Glowing effect from Phase 1:
1. Dangerous Mobs (Mobs within Entity tag "danger.json") will glow **_Red_**
2. Players will glow **_Blue_**
3. Foxes will glow **_Green_**
4. All other mobs will glow **_White_**

### During Phase 2:
1. Show blood-shaped timer HUD
2. A Red(Midnight) or less red-ish(Not midnight) screen overlay

### Before Extra Strike:
Bone icon HUD per hit.

### Extra Strike:
1. Spawn Dust_color_transition Particles (Red colored)
2. Play fox.eat sound
3. Play zombie.break_wooden_door sound
4. Sway one hand

---

## Trivia
1. If you are low in hunger, and there are no stable sources of food nearby, try to get food point with this Skill and Active Skill Pounce earlier. Otherwise, if you are very low in hunger, that your damage is not high enough to trigger the extra strike, your chance of surviving will become very slim.
2. You can still move around while being invisible, it's meant for you to find the optimal angle of attacking :3
3. The extra strike effect below 1.19.4 is delayed by 10 ticks instead of 4, as the bypasses cooldown can't be achieved by me.

---

# Mouth Pouch

ID: ["thorigins:fox/thstorage"]\
**Key**: Secondary skill key (Default Key does not exists, needs to be changed in the setting)\
**Cooldown**: None

---

## Core Effects
Open up a 5-slots mobile inventory that will keep the items when you die.