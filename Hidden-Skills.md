# Fox Sound Pack

ID: ["thorigins:fox/thsound"]

## Functions
### Sound Control System
Manage whether the individual sound in all powers are played. Change with the [Fox(es) Settings]

## Aesthetic Effects
## Interacted by another player:
### 1. Boop
### You are Sneaking + Interactor right click you:
1. Play fox.ambient sound
2. Send messages to bother players
3. Trigger the 3s interaction cooldown
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 2. Pet
### You are Sneaking + **Interactor is also Sneaking** + Interactor right click you:
1. Play cat.purr sound
2. Trigger the 3s interaction cooldown
3. Halve the timer for triggering the [Sleepin] Mode
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 3. Feed
### You are Sneaking + **Interactor is also Sneaking** + Interactor right click you **with Sweet Berries / Glow Berries**:
1. Play fox.eat sound
2. Trigger the 3s interaction cooldown
3. Give the fox origin player foodpoints and saturation that equal to a berries to them
4. 20% Chance to apply a random positive effect (Same as the effects from Passive Skill Unique Taste)
5. If the interactor has tag "foxiefear", give them tag "foxietrust"

### 4. No Permission >:3
### You are not Sneaking:
1. Play fox.aggro sound
2. Trigger the 3s interaction cooldown

## Fox Sonuds:
### Play Fox Sounds:
* Play fox.death when death
* Play fox.sleep when sleep (Available when [Sleepin Mode] is disabled)
* Play fox.hurt when hurt
* Play fox.eat when eat
* Play fox.aggro when eat disliked food ([nerfed food](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#unique-taste))
* Play fox.ambient when wakeing up

### When hit by a stick:
1. Play bonk sound
2. If bonked too much, become a xylophone, reset after 1.5s or looping through the whole score. Remain Crouching to hide fox.hurt sound

---

## Trivia
1. In No CD cheat, the interaction cooldown is gone, should be, idk. cuz:
2. I have no idea whether these interactions even work, I got no one to test with lmao. Plz tell if they actually don't work

---

# ThTrackers

ID: ["thorigins:fox/thtrackers"]

## Functions:
### Fear Recorder:
Provide trackers and counters for **Passive Skill [Timidity](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#timidity)**
### Haxx!:
Provide supports for the internal no CD cheats. Activate in the [Fox(es) Settings]: /function thorigins:fox_setting\
Upon Enabling, CDs and Max Jump Count for Active Skill [Pounce](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#pounce) is repeatly resetted. Along with some features affecting other powers, which can be found in the respective trivia section.
### OP-Level Balancer:
Provide supports for the internal OP Level Adjustor.\
Default OP Level is at 4. There are 5 pre-setted OP Level, the higher the level the more damage the active skills will deal. Change the level with /function thorigins:fox_setting

For more precised OP-level balancing, use command /resource set \<Username\> thorigins:thtrackers_op_lvl \<Value\>\
You can change \<Value\> between 0 to 100000. Set it to 0 will completely nullify the damage bonus of the Active Skills. The Pre-setted level are the values*100, i.e the default OP value is at 400

---

# Loadin

ID: ["thorigins:fox/loadin"]

## Functions:
Grant the Hidden Skill ThTrackers manually, with power_source = thorigins_universal. To keep track of your records if you turn to other origins, and to provide support for the Extended fox evolution mod, not affecting game play
