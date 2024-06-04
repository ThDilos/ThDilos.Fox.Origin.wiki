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
1. Your attack damage increases to 300% 
2. Your reach increases to 115%
3. Damages you receive increases to 200%

During this period, you can **crouch** to temporarily nullify the 2 damage bonuses.\
Upon landing, or inside any walkable blocks(liquid, grasses, vines etc.), the above effects are gone.

This skill can only be used when food level > 0. i.e. Have at least 0.5 bar of hunger.

---

## Extra Mechanics
### Second Pounce:
0.5s after the first pounce, before the cooldown ends, you can use this skill again for a **second pounce**.\
The effects are exactly the same as the first pounce.\
However, the exhaustion applied is much higher, with the value of 5.\
And it will trigger the CD of the first pounce.

### Killing Streak:
If you kill a mob with the effect of pounce applied, while your second pounce CD is not ready,\
The Second pounce CD is refreshed instantly. Allowing you to quickly pounce among enermies.

### Hunting Pounce:
If you are in the hunting phase, from **Active Skill [Hunt]**, your pouncing attack will be guaranteed to trigger the **_extra strike_**.

### Magnetoreception:
If you are in the hunting period, and facing Northeast (y_rotation=-160.-135) or Southwest (y_rotation=-340..-315)\
Your next pounce in this direction will have additional effects of:
1. Your attack damage further increases by 25%(Northeast) or 15%(Southwest)
2. Your reach further increases by 20%

However, the second pounce will cancel out the Magnetoreception Effect **if you are not facing that same range of direction when you pounce**

---

## Aesthetic Effects
### When use First Pounce:
1. Spawn Snowflake Particles
2. Play Fox.sniff sound
3. Trigger Cooldown HUD

### When use Second Pounce:
1. Spawn Snowflake Particles
2. Play Fox.ambient sound
3. Trigger Cooldown HUD

### When strike a mob with pounce effects applied:
Play Fox.bite sound

### When receiving damages with pounce effects applied:
Play Fox.screech sound

### When facing the right direction to trigger/continue the Magnetoreception, crouching:
Show Magnet icons (1 icon for Southwest, 2 icons for Northeast)

### When Pounced with Magnetoreception Triggered:
A blue(Northeast) or less blue-ish(Southwest) screen overlay

---

## Trivia
1. Jump boost I & II effects will affect the strength of pouncing
2. You cannot use pounce to fly infinitely with elytra. You have to land to replenish the amount of pounces you can initiate
3. The 2 Cooldown HUDs have different meaning. The lightning-shaped HUD means you can use the pounce one more time, while the another HUD means you can't

---

# Foxify

ID: ["thorigins:fox/thfoxify"]\
**Key**: Sprinting (Default Ctrl) / SaveToolbarActivator (Default C)
**Activation**: Crouch and press [Sprinting key] / Aim at a fox and press [SaveToolbarActivator]

---

## Core Effects
### Fox Hat
Aim at a fox within 3 blocks, press [SaveToolbarActivator](Default C) to put it on your head, and
1. It will always look at your direction
2. It is invulnerable against fall damage
3. Press [SaveToolbarActivator](Default C) again to release it

### The [Sleepin] Mode
When you are not moving for 1 irl minute, or go to sleep, or crouching and press [Sprint](Default Ctrl):
Enter the [Sleepin] Mode:
1. Summon a invulnerable sleeping fox. Fox color depends on your foxtype. Change with /trigger foxtype
2. Become invisible
3. Press [Sprint](Default Ctrl) while crouching to quickly enter the [Sleepin Mode]
4. Press [Sprint](Default Ctrl) to align your fox to face in the same direction as you
5. Press [SaveToolbarActivator](Default C) to toggle the fox visibility in your screen
6. Base exhaustion speed is returned to normal

### Ride Player
Hold [SaveToolbarActivator](Default C) against a crouching player to mount on them

---

## Trivia
1. During [Sleepin Mode], your size is changed to the fox. You can sneak into 1-block hole with this feature
2. During [Sleepin Mode], the fox will follow your shake and invisibility from skill Hunt
3. Your first 3 entering of [Sleepin Mode] will activate a tutorial telling you the keybinds

---

# Hunt

ID: ["thorigins:fox/thhunt"]\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

---

## Core Effects
**Phase 1: Preparation**\
When activated, charge up a 2.5s timer. When Timer:
1. At 0.3s, you start to turn invisible, fully invisible at 1.25s
2. At 1.85s, you are able to see the locations of all mobs 50 blocks near you, via glowing that only you can see
3. At 2.5s, enter the **Hunt Phase**

**Phase 2: Hunt**\
For the next 5 seconds:
1. Your damage is increased to 125%(Not at Midnight) or 150%(at Midnight)
2. Every third melee attack(with damage > 1) will trigger an **_extra strike_** after 4 ticks

Effects of the extra strike:
1. Apply 3 damage (type: thorigins:foxie_bite, pass through armor, ignore invincible frame.)
2. Feed you 2 food points + 2 saturation point
3. Apply Weakness I and Nausea I effect for 5 seconds to the target mob
4. Extend the Hunt Phase by 1.5s

During these conditions, the timer of **Phase 1: Preparation** will be resetted:
1. No longer sneak
2. Use **Active Skill Pounce**
3. Fall distance > 2
4. Receive damage > 2
5. Melee hit another mob

If you are hit by anything during **Phase 2: Hunt**, the hunt phase will shrink by 0.5s

After the hunt phase end, or when the extra hit is triggered, reset the hit counter to 0

---

## Extra Mechanics
### Fear Blocker:
The effects from **Passive Skill Timidity** is blocked through out Phase 1 & 2

### Master of Hiding:
The wolves and polar bears will not be angered (from **Passive Skill Foxiality**) by your presence if you are invisible with this skill

### Environment Adapting:
Throughout Phase 1 & 2, the timer to adapt to the Nether and the End will run twice as fast. And:
1. Before the fear for the Nether/the End is conquered, the respective dimension is treated as not midnight (damage bonus of 25%)
2. After the fear for the Nether/the End is conquered, the respective dimension is treated as midnight (damage bonus of 50%)

---
## Aesthetic Effects
### During Phase 1:
Show bone-shaped Timer HUD

### Glowing effect from Phase 1:
1. Dangerous Mobs (Hostle mobs + Enderman + Wolf + Polar bear) will glow **_Red_**
2. Players will glow **_Blue_**
3. Foxes will glow **_Green_**
4. All other mobs will glow **_White_**

### During Phase 2:
1. Show blood-shaped timer HUD
2. A Red(Midnight) or less red-ish(Not midnight) screen overlay

### Before Extra Strike:
Bone icon HUD per hit.

### Extra Strike:
1. Dust_color_transition Particles (Red colored)
2. Play fox.eat sound
3. Play zombie.break_wooden_door sound
4. Sway main hand if not holding an item; Sway another hand if holding an item

---

## Trivia
1. If you are low in hunger, and there are no stable sources of food nearby, try to get food point with this Skill and Active Skill Pounce earlier. Otherwise, if you are very low in hunger, that your damage is not high enough to trigger the extra strike, your chance of surviving will become very slim.
2. You can still move around while being invisible, it's meant for you to find the optimal angle of attacking :3
3. If you have No CD cheats ON, your extra strike will be triggered every 4 ticks repeatly until the target dies. Sneak when striking to mercy them. Or do /tag @e[tag=death_by_foxie] remove death_by_foxie
4. The extra strike effect below 1.19.4 is delayed by 10 ticks instead of 4, as the bypasses cooldown can't be achieved by me.

---

# Mouth Pouch

ID: ["thorigins:fox/thstorage"]\
**Key**: Secondary skill key (Default Key does not exists, needs to be changed in the setting)\
**Cooldown**: None

---

## Core Effects
Open up a 5-slots mobile inventory that will keep the items when you die.
 