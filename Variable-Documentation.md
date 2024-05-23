**Globals are read-only!!!! If you change them, nothing will happen!!!!!**

# Player
The current player. **Note: This gets PlayerOne, in remote play and group play sessions, you will need to get the other players some other way**
Type: string

```lua
KillCombatant(player)
```
# deltaTime
The time since the last frame
Type: number

```lua
Notice(tostring(deltaTime))
```

# timeScale
The current rate at which time in-game passes
Type: number

```lua
Notice(tostring(timeScale))
```

# persistentDataPath
The persistent data path
Type: string

```lua
Notice(persistentDataPath)
```
