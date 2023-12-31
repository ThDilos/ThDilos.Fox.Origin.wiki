**Skill Type**: Active Skill\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

---

## Note: All the damage bonuses shown below are their values at OP Level 4 (Default)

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

---

## Trivia
1. If you are low in hunger, and there are no stable sources of food nearby, try to get food point with this Skill and Active Skill Pounce earlier. Otherwise, if you are very low in hunger, that your damage is not high enough to trigger the extra strike, your chance of surviving will become very slim.
2. You can still move around while being invisible, it's meant for you to find the optimal angle of attacking :3

