# Agility

ID: ["thorigins:fox/thswift"]

## Core Effects
1. While Sprinting, movement speed and jump height increased to 140%
2. If you sprint with empty hand, you get an additional 10% speed boost (Run on all 4)
3. Ignore fall damage if your fall distance < 24 (Fall Damage directly -20)
4. By crouching when falling, reduce the fall damage you took by 50%

If the Armor Restriction from Passive Skill [[Weak](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#weak)] is triggered, sprinting jump boost / speed boost is nullified

---

## Trivia
1. Jump boost I & II will raise the threshold of fall damage ignoring, at 48 blocks at Jumpboost I and 72 blocks at Jumpboost II
2. If jump boost is set to infinity duration, the above feature is gone. Because Origin can only detect duration up to 2147483647

---

# Foxiality

ID: ["thorigins:fox/thfoxiality"]

## Core Effects
1. Permanent Night Vision with strength 0.5, when OffHand not holding a light-emitting block with light level > 13
2. Damage against natural preys (Entities listed under "prey.json" tag) increased to 400%
3. Ignore Berry Bushes (Damage and Slowness)
4. Hold Jump to climb up powder snow
5. Receive a random item when waking up. (Items and their Chances is equal to the items foxes hold when spawn naturally)
6. Unable to fall asleep when:
>1. Not under shade (exposed to sky)
>2. There are fear factors nearby (From Passive Skill Timidity)
>3. When during Hunt Phase (From Active Skill Hunt)
>4. When 12 blocks near an armor stand
7. Your damage against Merling and Avian origins increased to 115% (Manually give something tag "foxie_prey" will add that entity to this group)
8. Damage you receive from Blazeborn origins increased to 115% (Manually give something tag "foxie_predator" will add that entity to this group)
9. When empty hand, break shovel-specialised blocks at 1000% speed (with claws >:3)
10. Grabby Paws:
>1. Every second tp pickupable items in a 2 blocks range to you
>2. Player pickup range is increased via `additional entity attributes`
>3. Entities killed using melee will have their drops tp to you directly
11. Foxes in 16 block radius will trust you
12. Anger Wolves and Polar bears in 18 block radius
13. Wolves and Polar bears (All entities defined in `thorigins:predator`) receives speed 2 and dolphin's grace 1 when chasing after you
14. Whenever a wolf, a polar bear, or any entity with tag "foxie_predator" hit you, and dealt >= 2.5 damages, you will be:
>1. After 4 ticks, receive an EXTRA STRIKE (Type: thorigins:predator_bite) [Bypass Invincible Frame, Armor, Enchantments, Resistance Potion Effects]
>2. This EXTRA STRIKE deals 3 damages
>3. Apply Weakness 3 and Nausea for 5s, Slowness 5 for 3s to you
>4. Makes you unable to use [Pounce](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Active-Skills#pounce) for 3s, nullifies the running speedboost / jumpboost effects from [Agility](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#agility)
>5. You are unable to Regenerate Naturally (When full hunger) for 3s
14. There is a way to nullify the EXTRA STRIKE, the factors are Number of Armor Pieces Equipped and Resistance Potion Amplitude
>1. It's hard to explain cuz I myself can't fully understand it.
>2. For a TL;DR, the more armor pieces you equipped (Out of the 4 slots), and the higher the amplitude of Resistance Potion effect you have on you, the more _likely_ you'll not trigger the EXTRA STRIKE
>3. And if you have Resistance 4 (Vanilla-ly from Turtle Master Potion), the chance is 100%, the EXTRA STRIKE will never be triggered
>4. Now, here is the technical explanation:
>
> Imagine you have an Integer variable "K" = 0, whenever the EXTRA STRIKE is about to be triggered, it is checked\
> If its value is ABOVE OR EQUAL TO 20, EXTRA STRIKE fails and will NOT be triggered\
> After every checking, its value is reset to 0
>
> For Armor Pieces, in every checking of K:\
> If you have a Helmet on, there is a 31.4% to increase K by 8\
> If you have a Chestplate on, there is a 31.4% to increase K by 15\
> If you have a Leggings on, there is a 31.4% to increase K by 10\
> If you have a Boots on, there is a 31.4% to increase K by 5
>
> The logic is, the more covered your body is, the less likely you'll get damaged from bites (In this case EXTRA STRIKE)
>
> Let's say you have a full set of armor on, regardless which material, as long as you can get K to above 20, you won't trigger EXTRA STRIKE\
> idk what the expected probability is, too lazy to calculate\
> But if you only have a helmet and boots, or a helmet and leggings, or other combinations with highest possible K < 20, the EXTRA STRIKE will always Trigger. Because you can't pass the condition checking of K >= 20
> 
> Then, for the Resistance Potion Effect:\
> If you have Resistance 1, K will increase by 5\
> If you have Resistance 2, K will increase by 7\
> If you have Resistance 3, K will increase by 12\
> If you have Resistance 4, K will increase by 20
> 
> So the Resistance Potion effect will make the condition checking easier to pass\
> And at Resistance 4, since K always satisfies the condition checking, EXTRA STRIKE will NEVER TRIGGER on you
> 
> And Yeah that's pretty much about it

---

## Trivia
1. Wolves and polar bears will not be angry at you if you are in creative mode.
2. When Switching a light-emitting block to your offhand, you'll see a blindness effect used to simulate the Light adaptation.
3. To compensate a Forge-side Origins Glitch, Sweet Berry Bushes have a very small chances to still damage you, in Both Fabric & Forge. Idk how that happens but you can think of it as "you are not 100% native minecraft fox so you are not 100% berries-proof " :3
4. For the EXTRA STRIKE from Wolf and Polar Bear to you, your difficulty setting will increase its amount (Unintentional, Minecraft did it not me), like if you are in Hard Difficulty, you'll receive more of this TRUE damage from wolves / polar bears. (Not sure if the attacker is Player with tag)
> Don't you think the 31.4% is a weirdly specific number?\
> Because in the first model, the armor pieces and Resistance effect have the same weight of increase K by 10, with the same chance\
> 31.4% is a very nice number, because [This is a very standard Binomial Problem]
> If you have all 4 armors equipped and resistance potion effect, the chance of you passing the check is (1 - Binomcdf(5, 0.314, 1)) = 50.03848972%!
> Very close to 50% and I like it a lot ;)

---

# Fluffy

ID: ["thorigins:fox/thfluffy"]

## Core Effects
1. Received Fire and explosion damage increases to 150%
2. Invulnerable to freezing damage (Unless your upper body is in rain)
3. When in rain for 5s / in water for 0.2s trigger soaked effect
4. When in the snowfall for 5s / in powder snow for 0.5s trigger snowed effect
5. If you haven't been in soaked / snowed effect for 5 irl minutes, the next `origins:fire` damage you take will set you on fire for 10 seconds
6. If you have been in soaked / snowed effect in the past 2.5 irl minutes:
>1. Fire damage received reduced by 75%
>2. Fire on you is extinguished
>3. Forward the timer by 10s

**Soaked Effect**:
Reduce Movement speed by 20% (Avoid by wearing armors with total water_protection level > 4)

**Snowed Effect**:
None, purely aesthetic

`origins:fire` includes damages from fire, stepping on magma blocks and more? (Not sure)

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
1. Shrink to 70% of Normal Size (or shorter since V4.1.2)
2. Max Health reduces by 2 hearts (4 Health)
3. Mob follow ranges reduces to 80% of normal ranges


## Trivia
Implementation wise, the shrunk size has nothing to do with this Passive Skill, instead it's achieved via Hidden Skill [ThTrackers] and another layer [Foxsize]. In order to provide choosable sizes and consistent size across evolutions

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
>>* Heal 2 Hearts
>>* Speed 1
>>* Luck 1
>>* Resistance 1
>>* Saturation 1
>>* Regeneration 2
6. All other foods (Excluding modded foods, and foods defined in "fox_foods.json" tag) will only provide half as much foodpoints and saturation as before

---

# Fast Paced

ID: ["thorigins:fox/thhunger"]

## Core Effects
1. When foodlevel > 6, the base exhaustion speed increases to 150%
2. Attack speed increases to 125%
3. Foodlevel greatly affects the damage you deal:\
`Final Damage Dealt = Base Damage * (0.4 + Current FoodLevel * 0.03025)` i.e.:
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
When meeting certain conditions, apply "Fear" effect

**Fear Effect**:
1. Shaking for 5s (Aesthetic)
2. Speed 1 for 5s
3. Weakness 1 for 5s

**Fear conditions**
* 18 blocks near a `thorigins:predator` (includes Wolf and Polar bear by default)
* 16 blocks near a Villager
* 30 blocks near a Warden
* 50 blocks near a Wither
* 150 blocks near an Ender Dragon
* Spawn of Lightning
* Current Health is less than 3 hearts
* In the Nether / In the End
* 18 blocks near an entity with tag "foxie_fear" but without tag "foxie_trust"
* 18 blocks near a Human / Enderian / Blazeborn / Shulk Origin Player without tag "foxie_trust"

[Right Click] a Tamed Wolf with empty hand to give it tag 'foxie_trust', this wolf will not be feared by player with this fox origin.
If you are hit by a wolf with that tag, the tag is removed

[Sneak] to highlight the entity scaring you in a 15 blocks range

---

## Extra Mechanics
### Fear Conquerer
Conquer most fears in various ways:
>* Villager: Gain advancement Hero of The Village
>* Warden: Kill 3 Wardens
>* Wither: Kill 1 Wither
>* Ender Dragon: Kill 1 Ender Dragon
>* Lightning: Being struck by lightning 16 times
>* Low Health: Die or trigger [Totem of Undying] 8 times
>* In the Nether: Stay in the Nether for 10 irl minutes. (Or Have fire_resistance / Equipping Armors with Fire_protection level sum >=4)
>* In the End: Stay in the End for 10 irl minutes. (Or equipping elytra)

---

# Weak

ID: ["thorigins:fox/thweak"]

## Core Effects
1. Cannot use shield
2. Equipping armors that make you having more than 15 armor points (full iron-set) will give you weakness 1 and slowness 2
3. Use up air twice as fast as normal when under water
4. [1.21+] Mace:
>1. Holding it will give you slowness 5
>2. Your damage with it is reduced by 50%
>3. You will have chance to trigger some special surprises >:3 all luck-based

## Trivia
For some reason you get a one-time-fall-damage-shield after using the mace. This is in fact not intended xwx

---

## Trivia
1. **All** the effects of this power can be toggled On/Off in the Universal Setting file and Fox Setting Book
2. Without the mace nerf, you can One Shot a full health warden (With optimal damage output conditions, discussed more in [For Server Admin](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/For-Server-Admins))