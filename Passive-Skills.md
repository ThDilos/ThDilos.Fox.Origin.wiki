# Agility

ID: ["thorigins:fox/thswift"]

## Core Effects
1. While Sprinting, movement speed and jump height increased to 140%
2. If you sprint with empty hand, you get an additional 10% speed boost (Run on all 4)
3. Ignore fall damage if your fall distance < 24
4. By crouching when falling, reduce the fall damage you took by 80%

---

## Trivia
1. Jump boost I & II will raise the threshold of fall damage ignoring, at 48 blocks at Jumpboost I and 72 blocks at Jumpboost II
2. If jump boost is set to infinity duration, the above feature is gone. Because Origin can only detect duration up to 2147483647
3. If you chain your first and second pounce directly towards the sky, you can jump higher than 24 blocks, which would be lethal if you don't crouch
4. I muffled the annoying fall sound in a very broken way, you might still hear it occasionally...

---

# Foxiality

ID: ["thorigins:fox/thfoxiality"]

## Core Effects
1. Permanent Night Vision with strength 0.5
2. Damage against natural preys (Entities listed under "prey.json" tag) increased to 400%
3. Ignore Berry Bushes (Damage and Slowness)
4. Hold Jump to climb up powder snow
5. Anger Wolves in 18 block radius
6. Anger Polar bears in 16 blocks radius
7. Wolves and Polar bears do 2x damages to you
8. Foxes in 16 block radius will trust you
9. Receive a random item when waking up. (Items and their Chances is equal to the items foxes hold when spawn naturally)
10. Unable to fall asleep when:
>1. Not under shade (exposed to sky)
>2. There are fear factors nearby (From Passive Skill Timidity)
>3. When during Hunt Phase (From Active Skill Hunt)
11. Your damage against Merling and Avian origins increased to 115% (Manually give something tag "foxie_prey" will add that entity to this group)
12. Damage you receive from Blazeborn origins increased to 115% (Manually give something tag "foxie_predator" will add that entity to this group)
13. When empty hand, break shovel-specialised blocks at 1000% speed (with claws >:3)

---

## Trivia
1. Wolves and polar bears will not be angry at you if you are in creative mode. But you'll still be affected by Fear effect
2. I don't know how to stop entity from falling into powder snow, which foxes should be able to do. So you can climb them instead

---

# Fluffy

ID: ["thorigins:fox/thfluffy"]

## Core Effects
1. Received Fire and explosion damage increases to 150%
2. Invulnerable to freezing damage (Unless your upper body is in rain)
3. When in rain for 5s / in water for 0.2s trigger soaked effect
4. When in the snowfall for 5s / in powder snow for 0.5s trigger snowed effect

**Soaked Effect**:
Reduce Movement speed by 20% (Avoid by wearing armors with total water_protection level > 4)

**Snowed Effect**:
None, purely aesthetic

---

## Aesthetic Effects
### When Soaked, and not in water/under rain, and not moving: (Crouch to hide effects)
1. Shaking for around 1s
2. Spawn Splash Particles
3. Play wolf.shake sound
4. Remove Soaked effect

### When snowed, and not in powder snow/under snowfall: (Crouch to hide effects)
1. Shaking for around 1s
2. Spawn Snowflake Particles
3. Play wolf.shake sound
4. Remove Snowed effect

### If Soaked / snowed, while moving
Gives constant water or snow particles

---

## Trivia
This skill is highly aesthetic

---

# Smol

ID: ["thorigins:fox/thsmol"]

## Core Effects
1. Shrink to 70% of Normal Size
2. Max Health reduces by 2 hearts (4 Health)
3. Mob follow ranges reduces to 80% of normal ranges

---

# Unique Taste

ID: ["thorigins:fox/thfood"]

## Core Effects
1. Glow berries and Sweet berries will now provide 3 extra foodpoints and 7 extra saturations
2. Preys (Raw/cooked) (Chicken + Rabbit + Cod + Salmon + Tropical Fish) (a.k.a Small Creatures >:3) (Configurable in "regen_foods.json" tag) will now provide 2 extra foodpoints and 5 extra saturations
3. When consumed the above foods, apply regeneration 1 for 3s
4. Raw chicken and rotten flesh will not give you negative effects
5. When consumed Sweet berries / Glow berries:
>* 75%(Sweet berries) / 70%(Glow berries) chance nothing will happen
>* 20% chance that this berries is not consumed
>* 5%(Sweet berries) / 10%(Glow berries) chance to receive a random effect from this list for 30s or 1s(instant_health):
>>* Strength 1
>>* Absorption 1
>>* Haste 1
>>* Instant Health
>>* Speed 1
>>* Luck 1
>>* Resistance 1
>>* Saturation 1
>>* Regeneration 2
6. All other foods (Excluding modded foods, and foods defined in "fox_foods.json" tag) will only provide half as much foodpoints and saturation as before
7. Temporal Starving: If your food level reaches <= 5 (2.5 bar of hunger), you will enter a state of "starving"\
In this state, the nerfed foods will have different effects:
>1. Provide 75% of Original Food Points
>2. Provide NO Original Food's Saturation
>3. Give you Hunger 1 for 5 seconds
>4. Will not trigger the fox.aggro sound

---

# Fast Paced

ID: ["thorigins:fox/thhunger"]

## Core Effects
1. When foodlevel > 6, the base exhaustion speed increases to 150%
2. Attack speed increases to 125%
3. Foodlevel greatly affects the damage you deal:
>* When at max(==20), damage bonus by 5%
>* When at 7-9 icons(14-18), damage dealt reduces to 90%
>* When at 5-7 icons(10-14), damage dealt reduces to 80%
>* When at 3-5 icons(6-10), damage dealt reduces to 70%
>* When at 2-3 icons(4-6), damage dealt reduces to 60%
>* When at 1-2 icons(2-4), damage dealt reduces to 50%
>* When at lower (0-2), damage dealt reduces to 40%

---

## Trivia
The 3rd effect is considered the biggest nerf of this origin (by me). You'll have to constantly looking for food to not become too hungry to get foodpoint.

---

# Timidity

ID: ["thorigins:fox/thshy"]

## Core Effects
When meeting certain conditions, apply "Fear" effect **Every Tick**

**Fear Effect**:
1. Shaking for 5s (Aesthetic)
2. Speed 1 for 5s
3. Weakness 1 for 5s

**Fear conditions**
* 16 blocks near a Polar bear
* 18 blocks near a Wolf
* 16 blocks near a Villager
* 30 blocks near a Warden
* 50 blocks near a Wither
* 150 blocks near an Ender Dragon
* Spawn of Lightning
* Current Health is less than 3 hearts
* In the Nether / In the End
* 18 blocks near an entity with tag "foxiefear" but without tag "foxie_trust"
* 18 blocks near a Human / Enderian / Blazeborn / Shulk Origin Player without tag "foxie_trust"

[Right Click] a Tamed Wolf with empty hand to give it tag 'foxie_trust', this wolf will not be feared by player with this fox origin.
If you are hit by a wolf with that tag, the tag is removed

---

## Extra Mechanics
### Fear Conquerer
Conquer most fears in various ways:
>* Villager: Gain advancement Hero of The Village
>* Warden: Kill 3 Wardens
>* Wither: Kill 1 Wither
>* Ender Dragon: Kill 1 Ender Dragon
>* Lightning: Being struck by lightning 16 times
>* Low Health: Die 8 times
>* In the Nether: Stay in the Nether for 10 irl minutes. (Or equipping elytra / Have fire_resistance / Equipping Armors with Fire_protection level sum >=4)
>* In the End: Stay in the End for 10 irl minutes. (Or equipping elytra)

---

# Weak

ID: ["thorigins:fox/thweak"]

## Core Effects
1. Cannot use shield
2. Equipping armors that are heavier than iron armors will give you weakness 1 and slowness 2
3. Use up air twice as fast as normal when under water
4. [1.21+] Mace:
>1. Holding it will give you slowness 5
>2. Your damage with it is reduced by 82.5%
>3. You will have chance to receive 10 damages / receive 50 damages / drop your main and offhand items / nothing happen if you do >= 50 damages with the mace

---

## Trivia
1. All the effects of this power can be toggled On/Off in the Universal Setting file
2. You can One Shot a full health warden without the mace nerf (With optimal damage output conditions, discussed more in [For Server Admin](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/For-Server-Admins))