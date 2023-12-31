# Pounce
**Skill Type**: Active Skill\
**Key**: Primary skill key (Default G)\
**Cooldown**: 1.5s

---

## Note: All the damage bonuses shown below are their values at OP Level 4 (Default)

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

### Hunt Pounce:
If you are in the hunting period, with **Active Skill [Hunt]**, your pouncing attack will be guaranteed to trigger the **_extra strike_**.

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

### When facing the right direction to trigger/continue the Magnetoreception, during the Hunt period:
Show Magnet icons (1 icon for Southwest, 2 icons for Northeast)

### When Pounced with Magnetoreception Triggered:
A blue(Northeast) or less blue-ish(Southwest) screen overlay

---

## Trivia
1. Jump boost I & II effects will affect the strength of pouncing. 
2. You cannot use pounce to fly infinitely with elytra. You have to land to replenish the amount of pounces you can initiate.
3. The 2 Cooldown HUDs have different meaning. The lightning-shaped HUD means you can use the pounce one more time, while the another HUD means you can't.