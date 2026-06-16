# Fox Sound Pack

ID: ["thorigins:fox/thsound"]

## Aesthetic Effects
## You can be interacted (**Right Clicked**) by another player:
(The following sequence is in a big If-Else List. From Top-Down condition checking in sequence)
### For all interactions
1. Trigger the 3s interaction cooldown (For **each** player)
2. Give interactor tag "foxie_trust" if not has
3. Mute the [**FEAR** effect](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#timidity) of the interacted for 8s :3

### 1. Feed
Interactor [right click] you **with Sweet Berries / Glow Berries**:
1. Play fox.eat sound
2. Give you foodpoints and saturation that equal to a berries to them
3. 20% Chance to apply a random positive effect (Same as the effects from Passive Skill Unique Taste)

### 2. Brush Fur
Interactor [right click] you **with brush**:
1. Play brushing sound (bypass 3s interaction cooldown but with a random CD)
2. 10% to drop a string to the interactor, can only be triggered once per 30s for the interacted
3. Play cat.purr sound

### 3. Belly Rub
Interactor [right click] you while **their eye distance to your hitbbox is <= 0.8 block** AND **they are sneaking**
1. Play wolf.whine and cat.purr sound
2. Send messages to both players

### 4. Hug
Interactor [right click] you while **their eye distance to your hitbbox is <= 0.8 block**
1. Play wolf.whine sound
2. Send messages to both players

### 5. Pet
Interactor [right click] you while **both of you are not looking at each other's head at the same time**:
1. Play cat.purr sound
2. Send messages to both players
3. Halve the timer for triggering the [Sleepin] Mode

### 6. Boop
Interactor [right click] you:
1. Play fox.ambient sound
2. Send messages to both players

## Fox Sonuds:
### Play Fox Sounds:
* Play fox.death when death
* Play fox.sleep when sleep (Available when [Sleepin Mode] is disabled)
* Play fox.hurt when hurt
* Play fox.eat when eat
* Play fox.aggro when eat disliked food ([nerfed food](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#unique-taste))
* Play fox.ambient when waking up

### When hit by a stick:
1. Play bonk sound
2. If bonked too much, become a xylophone, reset after 1.5s or looping through the whole score. Remain Crouching to hide fox.hurt sound

---

## Trivia
1. I have no idea whether these interactions even work, I got no one to test with lmao. Plz tell if they actually don't work
2. If your Foxtype is set to Fox pup, all Fox sounds played throughout this origin will have a higher pitch
3. The 3s interaction cooldown is bounded to the interactor. And the countdown is achieved by this hidden power. Meaning that, if you have 3 fox origin players nearby, you almost have no cooldown at all... (1s at most)

---

# ThTrackers

ID: ["thorigins:fox/thtrackers"]

## Functions:
1. Provide trackers and counters for **Passive Skill [Timidity](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#timidity)**
2. Keeps track whether your size has been modified by **Passive Skill [Smol](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#smol)**
3. Give you Tag "foxie" if you don't have
4. Other Backbone Functionalities

---

# Loadin

ID: ["thorigins:fox/loadin"]

## Functions:
Grant the Hidden Skills ThTrackers and Universal Settings upon entering the world, with power_source: thorigins_universal. To keep track of your records if you turn to other origins, and to provide support for the [[Expanded Fox Origins](https://github.com/ThDilos/ThDilos.Fox.Expanded)], not affecting game play

---

# Universal Settings

ID: ["thorigins:fox/universal_settings"]

## Functions:
Containing some toggle-able things you can change about this Origin\
And the OP-Level, which is used to increase or reduce the damage output. By default it's 4