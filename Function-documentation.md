# AddBehavior
Adds a behavior to a combatant


```lua
function AddBehavior(combatant: string, behavior: BehaviorList)
```

---

# AddButton

Adds a button to a UI menu.


```lua
function AddButton(name: string, text: string, callback: function)
```

---

# AddComponent

Adds a component to a game object.

```lua
function AddComponent(objectName: string, componentName: string)
```

---

# AddCustomButton

Adds a button to a Unity UI canvas


```lua
function AddCustomButton(name: string, text: string, callback: function, fontName?: string, spriteName?: string, color?:table[])
```

---

# AddCustomImage

Creates a custom image object on the Unity UI


```lua
function AddCustomImage(name: string, textureName: string, position: number[], color?: number[])
```

---

# AddCutscene

Adds a cutscene to the scene


```lua
function AddCutscene(name: string, actorSerials: string[], dialogAsNarration?: boolean, unskippable?: boolean)
  -> Cutscene
```

---

# AddHelpMenu

Creates a press key popup at the bottom of the screen


```lua
function AddHelpMenu(name: string, descript: string, key: string, prompt?: string)
```

Example of what it looks like in-game:

![HelpMenuExample](https://github.com/user-attachments/assets/71fd0e6a-df11-41da-815d-82628e27f890)


---

# AddList

Adds a list to a UI menu.


```lua
function AddList(name: string, list: string[], callback: function)
```

---

# AddSelectedObjectToMMButton

Adds a selected object to a main menu button (selected objects are objects that appear when the button is pressed)


```lua
function AddSelectedObjectToMMButton(mainMenuButton: string, object: string)
```

---

# AddToSquad

Adds a combatant to a squad


```lua
function AddToSquad(combatant: string, squad: string)
```


---

# AddTrigger

Creates a new trigger object in the scene


```lua
function AddTrigger(name: string, position: number[], size: number[], onlyTriggedByPlayer?: boolean, triggerOnce?: boolean)
```

---

# Announce

Announces something.


```lua
function Announce(title: string, subtitle: string, type: AnnouncementTypes)
```

---

# AssignSerial

Assign an object a serial string.


```lua
function AssignSerial(objectName: string, serial: string)
```

---

# Callback

Basic callback function. It is called whenever a certain callback happens (ex. death, weapon)


```lua
function Callback(name: string, parameters: any[])
```


---

# ChangeBloom

Change the bloom settings.


```lua
function ChangeBloom(intensity?: number, threshold?: number, blurIterations?: number, quality?: BloomQuality)
```


---

# ChangeCustomUIField

Changes a field of a Unity UI object


```lua
function ChangeCustomUIField(name: string, field: string, values: any[])
```

---

# ChangeUIField

Change a field on a non-custom UI object


```lua
function ChangeUIField(name: string, field: string, values: any[])
```

---

# ChangeField

Changes a field of an object.


```lua
function ChangeField(objectName: string, field: string, values: any[])
```


---

# ChangeScene

Changes the current scene


```lua
function ChangeScene(sceneName: string)
```


---

# ClearSelectedObjectsOfMMButton

Clears a main menu button's selected objects (selected objects are objects that appear when the button is pressed)


```lua
function ClearSelectedObjectsOfMMButton(mainMenuButton: string)
```


---

# CloseUIMenu

Closes a UI menu.


```lua
function CloseUIMenu(name: string)
```


---

# CreateDirectory

Creates a directory at a path


```lua
function CreateDirectory(name: string, path: string)
```


---

# CreateEmpty

Creates an empty game object


```lua
function CreateEmpty(name: string, position: number[])
```


---

# CreateFile

Creates a file at a path


```lua
function CreateFile(name: string, path: string)
```


---

# CreateUIMenu

Creates a UI menu.


```lua
function CreateUIMenu(name: string, title: string, subheading?: string, pauseGame?: boolean)
```


---

# CustomCloudDataExists

Returns if the mod has saved any data to the cloud


```lua
function CustomCloudDataExists()
  -> boolean
```


---

# CutsceneStep

Creates an instance of the CutsceneStep class


```lua
function CutsceneStep()
  -> CutsceneStep
```


---

# DeleteCloudData

Deletes your lua data from the steam cloud


```lua
function DeleteCloudData()
```


---

# Destroy

Destroys an object


```lua
function Destroy(object: string)
```


---

# DisableAI

Disables AI on a combatant.


```lua
function DisableAI(objectName: string)
```


---

# DisableErrors

Disables error messages (ONLY USE WHEN YOU ARE PUBLISHING A MOD AND WHEN YOU ARE SURE THAT IT WORKS PROPERLY)


```lua
function DisableErrors()
```


---

# DisableSaving

Disables saving any game data (doesn't apply to lua saves)


```lua
function DisableSaving()
```


---

# DirectoryExists

Checks if a directory exists at a path


```lua
function DirectoryExists(path: string)
  -> boolean
```


---

# DropWeapon

Drops a weapon from a combatant at the specified slot and hand.


```lua
function DropWeapon(player: string, slot?: number, hand?: number)
```


---

# EditFieldInComponent

Edits a field in a component


```lua
function EditFieldInComponent(objectName: string, componentName: string, field: string, value: any) end
```


---

# Emote

Makes a combatant emote.


```lua
function Emote(combatant: string, emote: Emotes, direction?: number[])
```

---

# EnableAI

Enables AI on a combatant.


```lua
function EnableAI(objectName: string)
```


---

# EnableErrors

Enables error messages


```lua
function EnableErrors()
```

---

# EnableSaving

Enables saving game data (doesn't apply to lua saves)


```lua
function EnableSaving()
```


---

# EnterRoom

Makes a combatant enter a room


```lua
function EnterRoom(combatant: string, roomName: string)
```


---

# Exists

Checks if an object exists


```lua
function Exists(name: string) 
  -> boolean
```

---

# FileExists

Checks if a file exists at a path


```lua
function FileExists(path: string)
  -> boolean
```

---

# GetAlertStatus

Gets the alert status of a combatant.


```lua
function GetAlertStatus(combatant: string)
  -> AlertStatus
```


---

# GetAllCharacterStatcards

Gets all names of combatants in the game


```lua
function GetAllCharacterStatcards()
  -> string[]
```


---

# GetAllCombatantsInSquad

Gets all combatants in a squad


```lua
function GetAllCombatantsInSquad(squad: string)
  -> string[]
```


---

# GetAllEntrances

Gets all entrances in the scene.


```lua
function GetAllEntrances(onlyLocalRoomDoors?: boolean)
  -> string[]
```


---

# GetAllFilesFromDirectory

Gets all file paths in a directory


```lua
function GetAllFilesFromDirectory(directory: string)
  -> string[]
```


---

# GetAllMdObjs

Gets all Mad Objects in all mods enabled


```lua
function GetAllMadObjs()
  -> string[]
```


---

# GetAllWeaponStatcards

Gets all names of weapons in the game


```lua
function GetAllWeaponStatcards()
  -> string[]
```


---

# GetAutomatic

Gets if a weapon is automatic


```lua
function GetAutomatic(weapon: string)
  -> boolean
```


---

# GetBehaviors

Gets all behaviors of a combatant


```lua
function GetBehaviors(combatant: string)
  -> BehaviorList[]
```


---

# GetChild

Gets a child of a game object based on an index


```lua
function GetChild(objectName: string, index: number)
  -> string
```


---

# GetChildren

Gets the children of a game object


```lua
function GetChildren(objectName: string)
  -> string[]
```


---

# GetCombatants

Get all combatants in a scene. You can filter by the name of combatant (ex. Sanford), filter can be nil


```lua
function GetCombatants(filter?: string[])
  -> string[]
```


---

# GetComponentField

Gets the value of a field inside of a component


```lua
function GetComponentField(objectName: string, componentName: string, field: string)
  -> any
```


---

# GetFaction

Gets the faction of a combatant.


```lua
function GetFaction(objectName: string)
  -> Factions
```


---

# GetField

Gets a field of an object.


```lua
function GetField(objectName: string, field: string, parameters?: any[])
  -> any
```


---

# GetImprints

Gets a save file's total number of imprints


```lua
function GetImprints()
  -> number
```


---

# GetKey

Check if a key is held.


```lua
function GetKey(keyCode: KeyCode)
  -> boolean
```


---

# GetKeyDown

Check if a key is pressed.


```lua
function GetKeyDown(keyCode: KeyCode)
  -> boolean
```


---

# GetKeyUp

Check if a key is released.


```lua
function GetKeyUp(keyCode: KeyCode)
  -> boolean
```


---

# GetMouseButton

Check if a mouse button is held.


```lua
function GetMouseButton(mouseButton: MouseButtons)
  -> boolean
```


---

# GetMouseButtonDown

Check if a mouse button is pressed.


```lua
function GetMouseButtonDown(mouseButton: MouseButtons)
  -> boolean
```


---

# GetMouseButtonUp

Check if a mouse button is released.


```lua
function GetMouseButtonUp(mouseButton: MouseButtons)
  -> boolean
```

---


# GetObjectsInSphere

Gets all objects within a sphere's radius


```lua
function GetMouseButtonUp(position: number[] (interpreted as a Vector3), radius: number)
  -> string[]
```

---

# GetParent

Gets the parent of an object


```lua
function GetParent(name: string)
  -> string
```


---


# GetPrimaryColorTints

Gets the primary tints of a statcard


```lua
function GetPrimaryColorTints(combatant: string) 
  -> number[][]
```

---


# GetRandomCharacter

Gets a random character's name from the game


```lua
function GetRandomCharacter()
  -> string
```

---

# GetRandomWeapon

Gets a random weapon's name from the game


```lua
function GetRandomWeapon()
  -> string
```

---

# GetReticlePosition

Gets the position of the cursor (aiming reticle) in world space.


```lua
function GetReticlePosition()
  -> number[]
```


---


# GetROF

Gets the rate of fire of a weapon.


```lua
function GetROF(weapon: string)
  -> number
```


---

# GetSecondaryColorTints

Gets the secondary tints of a statcard


```lua
function GetSecondaryColorTints(combatant: string) 
  -> number[][]
```

---

# GetSquadLeader

Gets a squad's leader


```lua
function GetSquadLeader(squad: string) 
  -> string
```

---

# GetWeaponCategory

Returns a weapons category


```lua
function GetWeaponCategory(weapon: string)
  -> WeaponCategories
```

---

# GetWeaponDamageType

Gets a weapon's damage type


```lua
function GetWeaponDamageType(weapon: string)
  -> DamageType
```

---


# GetWheelWorldPose

Gets a wheel's world position (look, this was only made for the vehicle mod, it probably won't be useful to you)


```lua
function GetWheelWorldPose(objectName: string)
  -> number[]
```

---

# HasBehavior

Checks if a combatant has a behavior


```lua
function HasBehavior(combatant: string, behavior: BehaviorList)
  -> boolean
```

---

# HasSerial

Checks if an object has a certain serial


```lua
function HasSerial(objectName: string, serial: string)
  -> boolean
```

---

# IsCombatant

Checks if an object is a combatant


```lua
function IsCombatant(objectName: string)
  -> boolean
```


---

# IsDead

Checks if a combatant is dead


```lua
function IsDead(combatant: string)
  -> boolean
```


---

# IsNarratingLine

Checks if a line is being narrated.


```lua
function IsNarratingLine()
  -> boolean
```


---

# KillAudioSources

Destroys all audio sources.


```lua
function KillAudioSources()
```


---

# KillCombatant

Kills a combatant.


```lua
function KillCombatant(combatant: string)
```

---

# LoadCustomCloudData

Loads data from the steam cloud


```lua
function LoadCustomCloudData()
  -> any[]
```

---

# LoadWAV

Loads a WAV file into the internal AudioClips list from a path dynamically


```lua
function LoadWAV(fileName: string)
```

---

# MakeLeader

Makes a combatant the leader of the squad it's in.


```lua
function MakeLeader(combatant: string)
```

---

# MarkComponentScript

Marks a lua script as a component (part of a MadObj, can only be used in the OnCreate callback)


```lua
function MarkComponentScript()
```

---


# MoveCombatant

Moves a combatant to a position.


```lua
function MoveCombatant(objectName: string, position: number[])
```


---

# NarrateLine

Narrates a line using narration UI.


```lua
function NarrateLine(combatantName: string, line: string)
```


---

# Notice

Display a message in the notify UI.


```lua
function Notice(message: string)
```

---

# PlayAnimAsEmote

Plays an animation clip as an emote


```lua
function PlayAnimAsEmote(combatant: string, animName: string)
```


---

# PlayMusic

Plays a music file (loops).


```lua
function PlayMusic(filename: string, volume?: number)
```


---

# PlayMusicFMOD

Plays music from an FMOD bank


```lua
function PlayMusicFMOD(event: string, volume?: number)
```


---

# PlaySound

Plays a sound (does not loop).


```lua
function PlaySound(fileName: string, volume?: number)
```


---

# PlaySoundFMOD

Plays a sound via FMOD


```lua
function PlaySoundFMOD(name (what to reference it by): string, event: string, volume?: number)
```


---

# ReadFile

Reads a file at a path and returns the contents of it


```lua
function ReadFile(path: string)
  -> string
```


---

# Reload

Forces a combatant to reload their weapon.


```lua
function Reload(combatant: string)
```


---

# RegisterInteractiveCallback

Registers a function that will be called when an interactive is interacted with


```lua
function RegisterInteractiveCallback(interactive: string, callback: function)
```


---

# RemoveBehavior

Removes a behavior from a combatant


```lua
function RemoveComponent(combatant: string, behavior: BehaviorList)
```


---

# RemoveComponent

Remove a component from a game object


```lua
function RemoveComponent(objectName: string, componentName: string)
```


---

# RemoveFromSquad

Removes a combatant from a squad


```lua
function RemoveFromSquad(combatant: string)
```

---


# RemoveHelpMenu

Removes a press key popup from the screen


```lua
function RemoveHelpMenu(name: string)
```

---

# RemoveSelectedObjectFromMMButton

Removes a selected object from a main menu button (selected objects are objects that appear when the button is pressed)


```lua
function RemoveSelectedObjectFromMMButton(mainMenuButton: string, index: number)
```

---

# RemoveSerial

Removes a serial from an object


```lua
function RemoveSerial(objectName: string, serial: string)
```

---

# RemoveSubMenuOfMMButton

Removes the sub menu of a main menu button (can only be used on the main menu)


```lua
function RemoveSubMenuOfMMButton(mainMenuButton: string)
```


---

# Rename

Renames a game object


```lua
function Rename(objectName: string, newName: string)
```


---

# RunAfter

Runs a function after a certain amount of time.


```lua
function RunAfter(time: number, callback: function, parameters?: any[])
```


---

# RunFunction

Calls a function within another lua script


```lua
function RunFunction(luaScript: string, func: string, args: any[])
```


---

# SaveCustomCloudData

Saves data to the steam cloud


```lua
function SaveCustomCloudData(data: any[])
```


---

# SaveGame

Forces the game to save


```lua
function SaveGame()
```


---

# SetAlertStatus

Sets the alert status of a combatant.


```lua
function SetAlertStatus(combatant: string, status: AlertStatus)
```


---

# SetAutomatic

Sets if a weapon is automatic


```lua
function SetAutomatic(weapon: string, automatic: boolean)
```


---

# SetComponentEnable

Sets a component's enabled state


```lua
function SetComponentEnable(objectName: string, componentName: string, enable: boolean)
```


---

# SetEntranceLock

Locks or unlocks an entrance.


```lua
function SetEntranceLock(entrance: string, state: boolean)
```


---

# SetEntranceOpenState

Opens or closes an entrance.


```lua
function SetEntranceOpenState(entrance: string, state: boolean)
```


---

# SetFaction

Sets the faction of a combatant.


```lua
function SetFaction(objectName: string, faction: Factions)
```


---

# SetParent

Sets the parent of an object


```lua
function SetParent(name: string, parentName: string)
```


---

# SetPrimaryColorTints

Sets the primary color tints of a combatant (this resets the player global, so make sure that if you run any player code right after this, run it with a delay of 0.01)


```lua
function SetPrimaryColorTints(combatant: string, tints: number[][])
```


---

# SetROF

Sets the rate of fire of a weapon.


```lua
function SetROF(weapon: string, rof: number)
```


---

# SetSecondaryColorTints

Sets the secondary color tints of a combatant (this resets the player global, so make sure that if you run any player code right after this run it with a delay of 0.01)


```lua
function SetSecondaryColorTints(combatant: string, tints: number[][])
```


---

# SetTimeScale

Changes the rate at which time passes.


```lua
function SetTimeScale(scale: number)
```


---

# SortObjectDistance

Sorts a list of objects by distance to a certain object.


```lua
function SortObjectDistance(objectCompare: string, otherObjects: string[])
  -> string[]
```


---

# SpawnCombatant

Spawns a combatant at a position, and returns its name and squad name.


```lua
function SpawnCombatant(combatant: string, position: number[], faction?: Factions)
  -> string[]
```


---

# SpawnCombatantAtEntrance

Spawns a combatant at a random entrance (or a specified one), and returns its name and squad name.


```lua
function SpawnCombatantAtEntrance(combatant: string, faction?: Factions, entrance?: string)
  -> string[]
```


---

# SpawnMadObj

Spawns a Mad Object with a name, position, rotation, and scale.


```lua
function SpawnMadObj(name: string, madObjName: string, position: number[], rotation?: number[], scale?: number[])
```


---

# SpawnParticle

Spawns a particle effect at a position


```lua
function SpawnParticle(name: string, position: number[])
```


---

# SpawnWeapon

Spawns a weapon at a position.


```lua
function SpawnWeapon(weapon: string, position: number[])
```


---

# StopAllRunAfters

Stops all RunAfter functions


```lua
function StopAllRunAfters()
```

---

# StopCurrentCutscene

Stops the current cutscene running


```lua
function StopCurrentCutscene()
```

---

# StopSoundFMOD

Stops an FMOD sound


```lua
function StopSoundFMOD(name: string, stopMod: StopMode)
```

---

# ToggleToggleable

Toggles a toggleable object


```lua
function ToggleToggleable(toggleable: string, toggle: boolean)
```

---

# UnloadAllAudio

Removes all audio from the internal AudioClips list


```lua
function UnloadAllAudio()
```

---

# UpdateWorldChangedRecord

Changes the world changed record of your save file. BoolOp determines if it's removing or adding it). Returns true if successful


```lua
function UpdateWorldChangedRecord(thing: string, boolOp: BoolOps)
  -> boolean
```

---

# WriteToFile

Writes to a file at a path


```lua
function WriteToFile(path: string, text: string)
```

---