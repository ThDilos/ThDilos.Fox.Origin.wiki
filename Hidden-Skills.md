# Fox Sound Pack

ID: ["thorigins:thsound"]

## Functions
### Sound Control System
Manage whether the individual sound in all powers are played. Change with the [Fox(es) Settings]

### Fox Hat
Aim at a fox within 3 blocks, press [SaveToolbarActivator](Default C) to put it on your head, and
1. It will always look at your direction
2. It is invulnerable against fall damage
3. Press [SaveToolbarActivator](Default C) again to release it

## Aesthetic Effects
### When Right-clicked with empty hand, while you are crouching, by another player:
1. Play fox.ambient sound
2. Send messages to bother players
3. Trigger the 3s interaction cooldown

### When Right-clicked with empty hand, while you are crouching, by another player who is also crouching:
1. Play cat.purr sound
2. Trigger the 3s interaction cooldown
3. Halve the timer for triggering the [Sleepin] Mode

### When interaction on the above 2 senario, but you are not crouching:
1. Play fox.aggro sound
2. Trigger the 3s interaction cooldown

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

### When you are not moving for 1 irl minute, or go to sleep, or press [Sprint](Default Ctrl):
Enter the [Sleepin] Mode

### The [Sleepin] Mode:
1. Summon a invulnerable sleeping fox. Fox color depends on your foxtype. Change with /trigger foxtype
2. Become invisible
3. Press [Sprint](Default Ctrl) to quickly enter the [Sleepin Mode]
4. Press [Sprint](Default Ctrl) to align your fox to face in the same direction as you
5. Press [SaveToolbarActivator](Default C) to toggle the fox visibility in your screen
6. Base exhaustion speed is returned to normal

---

## Trivia
1. In No CD cheat, the interaction cooldown is gone, should be, idk. cuz:
2. I have no idea whether these interactions even work, I got no one to test with lmao. Plz tell if they actually don't work
3. During [Sleepin Mode], your size is changed to the fox. You can sneak into 1-block hole with this feature
4. During [Sleepin Mode], the fox will follow your shake and invisibility from skill Hunt
5. Your first 3 entering of [Sleepin Mode] will activate a tutorial telling you the keybinds

---

# ThTrackers

ID: ["thorigins:thtrackers"]

## Functions:
### Fear Recorder:
Provide trackers and counters for **Passive Skill [Timidity](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#timidity)**
### Haxx!:
Provide supports for the internal no CD cheats. Activate in the [Fox(es) Settings]: /function thorigins:fox_setting\
Upon Enabling, CDs and Max Jump Count for Active Skill [Pounce](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#pounce) is repeatly resetted. Along with some features affecting other powers, which can be found in the respective trivia section.
### OP-Level Balancer:
Provide supports for the internal OP Level Adjustor.\
Default OP Level is at 4. There are 5 pre-setted OP Level, the higher the level the more damage the active skills will deal. Change the level with /function thorigins:change_op_lvl

For more precised OP-level balancing, use command /resource set \<Username\> thorigins:thtrackers_op_lvl \<Value\>\
You can change \<Value\> between 0 to 100000. Set it to 0 will completely nullify the damage bonus of the Active Skills. The Pre-setted level are the values*100, i.e the default OP value is at 400

---

# Loadin

ID: ["thorigins:loadin"]

## Functions:
Grant the Hidden Skill ThTrackers manually, with power_source = thorigins_universal. To keep track of your records if you turn to other origins, and to provide support for the Extended mod, not affecting game play
