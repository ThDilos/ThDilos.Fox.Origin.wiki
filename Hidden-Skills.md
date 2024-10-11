# Fox Sound Pack

ID: ["thorigins:fox/thsound"]

## Aesthetic Effects
## You can be interacted by another player:
### 1. Boop
Interactor [right click] you:
1. Play fox.ambient sound
2. Send messages to bother players
3. Trigger the 3s interaction cooldown
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 2. Pet
**Interactor is Sneaking** + Interactor [right click] you:
1. Play cat.purr sound
2. Trigger the 3s interaction cooldown
3. Halve the timer for triggering the [Sleepin] Mode
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 3. Feed
**Interactor is Sneaking** + Interactor [right click] you **with Sweet Berries / Glow Berries**:
1. Play fox.eat sound
2. Trigger the 3s interaction cooldown
3. Give the fox origin player foodpoints and saturation that equal to a berries to them
4. 20% Chance to apply a random positive effect (Same as the effects from Passive Skill Unique Taste)
5. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 4. Open to more suggestions :3 hmu on discord
1. Must not collide with the above trigger
2. E.g. Interactor uses a [Brush] to [right click] you to xxx that carrying out xxx actions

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

---

# ThTrackers

ID: ["thorigins:fox/thtrackers"]

## Functions:
1. Provide trackers and counters for **Passive Skill [Timidity](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#timidity)**
2. Keeps track whether your size has been modified by **Passive Skill [Smol](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#smol)**
3. Give you Tag "foxie" if you don't have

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