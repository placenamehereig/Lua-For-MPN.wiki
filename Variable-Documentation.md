**Globals are read-only!!!! If you change them, nothing will happen!!!!!**

# player
The current player. **Note: This gets PlayerOne, in remote play and group play sessions, you will need to get the other players some other way**
Type: string

```lua
KillCombatant(player)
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

# this
**CAN ONLY BE USED ON LUA SCRIPTS THAT ARE COMPONENTS (attached to a madobj)**
The Lua script itself
Type: string

```lua
Notice(this)
```

# position
**CAN ONLY BE USED ON LUA SCRIPTS THAT ARE COMPONENTS (attached to a madobj)**

The position of the object the script is attached to
Type: number[] (length of 3 corresponding to a Vector3)

```lua
for i,v in ipairs(position) do
  Notice(v)
end
```

# rotation
**CAN ONLY BE USED ON LUA SCRIPTS THAT ARE COMPONENTS (attached to a madobj)**

The rotation of the object the script is attached to
Type: number[] (length of 3 corresponding to a Vector3)

```lua
for i,v in ipairs(rotation) do
  Notice(v)
end
```

# scale
**CAN ONLY BE USED ON LUA SCRIPTS THAT ARE COMPONENTS (attached to a madobj)**

The size of the object the script is attached to
Type: number[] (length of 3 corresponding to a Vector3)

```lua
for i,v in ipairs(scale) do
  Notice(v)
end
```

# args
**CAN ONLY BE USED ON LUA SCRIPTS THAT ARE COMPONENTS (attached to a madobj)**

The arguments passed into the LUAScript component on a MadObj
Type: string[]

```lua
Notice(args["CoolThing"])
```