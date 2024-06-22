# Note
**This origin is best to be used in Fabric 1.20.1**\
If I am to rank the "functionality" of this origin in different versions:
1. Fabric 1.20.1 ✩✩✩✩✩
>The Best Version for it, made & tested in this version
2. Fabric 1.20.2+ ✩✩✩✩
>Functionality depends on the official Origins Mod, ideally would be fully-functional after a few updates\
If it's not, we can only wait for the Origins Mod's updates
3. Fabric 1.19.4 ✩✩✩✩
>Lower Version while maintain all the powers' functionalities\
Ideally would be as functional as the above 2, it's just that I have never done enough test on this version
4. Fabric 1.19 - 1.19.3 ✩✩✩
>Legacy Damage Type, will affect the Extra Strike's effect only\
>Other powers ideally should stay the same
5. Fabric 1.18.2 ✩✩✩
>Sacrificed Snow Detection & Get Fox item Powers\
>Other power ideally should stay the same
6. Forge 1.20.1 ✩✩
>Tested & Optimised as requested, some powers will be broken\
>Currently Known completely broken / unfunctional powers:
>>1. Death Sound not triggering (Maybe Fixable)
>>2. Fox Hat is not visible to you, but is visible to other players (UnFixable)
>>3. No CD cheat's effect goes completely the opposite (UnFixable)
7. Forge Lower Version ✩✩
>This Origin actually became playable after the recent Forge Origin update yay\
>Please install the LATEST Forge Origin Mod for your version\
>I havn't done much testing on these versions, but hopefully they are functional as intended

## If you encountered any unexpected situations:
>1. Quit and re-enter the world
>2. If above fail, do a reset function that wipe any thing related to this origin from you 
>```
>/function thorigins:reset_all 
>```
>3. If still fail, run this origin seperately with only Origins and Pehkui, and reintroduce other mods / origins to locate the incompatibility

### If you encounter "Invalid Player Data" when entering the world after you chose this origin
> You can install a "**XXL Packets**" mod that increases the packet limit.\
> This could happen if you have too many mods that modify player data, or many origin layers(Classes, elements etc. Too many layers).\
> I've never encountered this, but this could be a potential solution. (Raised by ***Splat*** from Origin Discord)

# Some Useful Commands for Server Admins

## Fix Bad Stuffs
**Dispose the nearest bugged sleepin fox:** 
```
/kill @e[tag=sleepin,type=fox,limit=1,sort=nearest,nbt={NoAI:1b,NoGravity:1b}]
```
**Dispose the nearest bugged hat fox:** 
```
/kill @e[tag=hatting,type=fox,limit=1,sort=nearest,nbt={NoAI:1b}]
```
**Remove all powers and reset Your Origins:** 
```
/function thorigins:reset_all
```
---

## Utilities

**Get the Fox Setting Book:**
```
/function thorigins:fox_setting
```