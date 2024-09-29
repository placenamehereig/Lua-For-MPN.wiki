# Callbacks
Callbacks are certain pieces of code that get called when an event happens. We have some types of callbacks in Lua for M:PN. 

## On Create
This is a special callback that triggers right when the script is loaded and created.

Example:
```lua
local myVar
function OnCreate()
   myVar = 69
end
```

## On Component Create
This is a special callback that triggers right when a component script is created

Example:
```lua
local myVar
function OnComponentCreate()
   someRandomVar = args["Something"]
end
```

## On Destroy
This is a special callback that triggers the moment a script is about to be destroyed (usually when the user disables it). Use this to run cleanup code if needed.

Example:
```lua
function OnDestroy()
   print("Mod is now disabled")
end
```

## Scene Loaded
This is a special type of callback that is triggered when a new scene is loaded.

**Note: This is called with a 0.5 delay to ensure all objects are loaded**

Example:
```lua
function OnSceneLoaded(sceneName)
   Notice(sceneName)
end
```
This will display the scene name when it loads on the notice tab (doesn't work on the main menu)

### Scene Loaded Awake
This is a variant of the Scene Loaded callback that is called the moment the scene is loaded without any delays.

Example:
```lua
function OnSceneLoadedAwake(sceneName)
   Notice(sceneName)
end
```


## On Update
This is a special callback that triggers every frame. This is where most of your logic will be.

Example:
```lua
function OnUpdate(deltaTime)
  if player ~= nil then
    if GetKeyDown(KeyCode.Semicolon) then
         KillCombatant(player)
      end
   end
end
```
This code will kill the player when they press the Semicolon key

## Event callbacks
All event callbacks are handled within the Callback function. Here's what that function should look like.
```lua
function Callback(type : string, arguments : any[])

end
```

**Note: Callback types are always in camel case!!!!! Ex. MainMenuButton becomes mainMenuButton, and Weapon becomes weapon.**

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
  * Object Name (what is the object name of the combatant): string
  * Old Name (what is the old StatCard short name they had): string
  * New Name (what is the new StatCard short name they have): string

* Room (when a combatant enters a room)
  * Combatant (the combatant itself): string
  * Room Name (what room did they enter): string

* MainMenuButton (called when one of the main menu buttons is pressed)
  * Button (the button that was pressed): string

* Pickup (called when an item is picked up)
  * Combatant (who picked the item up): string
  * Item (what they picked up): string

* Drop (called when an item is dropped)
  * Combatant (who dropped the item)
  * Item (what item did the combatant drop)

* Wear (called when a combatant wears an item)
  * Combatant (who wore the item)
  * Item (the item itself)