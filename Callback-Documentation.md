# Callbacks
Callbacks are certain pieces of code that get called when an event happens. We have some types of callbacks in Lua for M:PN. 

All callbacks are handled within the Callback function. Here's what that function should look like.
```lua
function Callback(type : string, arguments : any[])

end
```

**Note: Callback types are always in lowercase!!!!!**

Here is a list of all possible callbacks and their arguments (in order):
* Weapon (when a weapon is fired)
  * Owner (who owns the weapon): string
  * Weapon Name (StatCard short name of the weapon): string

* Death (when someone dies)
  * Victim (who died): string
  * Killer (who killed them): string
  * Source (what was used to kill them): KillSource

* Trigger (when a lua trigger is hit)
  * Trigger Name (what was the trigger that was hit): string
  * Collider Name (who hit the trigger): string

* Morph (when a combatant morphs into another combatant)
  * Object Name (what is the object name of the combatant)
  * Old Name (what is the old StatCard short name they had)
  * New Name (what is the new StatCard short name they have)