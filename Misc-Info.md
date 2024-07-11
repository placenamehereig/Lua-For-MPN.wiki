# Misc Info
This page just includes small but useful tad bits of info that aren't major info to dedicate an entire page to.

This will grow overtime

## You can use serial numbers instead of the GameObject's name
When calling a function that requires you to pass a GameObject's name (like GetField, or KillCombatant), you can also pass in it's serial number.

Example:
```lua
KillCombatant("PSQUAD0") -- PSQUAD0 is the serial number for the first character in a player's squad
```