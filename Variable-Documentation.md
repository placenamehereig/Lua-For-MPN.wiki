**Globals are read-only!!!! If you change them, nothing will happen!!!!!**

# Player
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

# Left, Right, Up, Down, Forward, Backward, NegativeInfinity, PositiveInfinity
All of these variables are equivalent forms to their Unity vector counterparts with the only difference being that they are number[] instead of Vector3.

More information [here](https://docs.unity3d.com/ScriptReference/Vector3.html) (look at static fields, ignore everything else)

```lua
local borningAhhVectorMath = VecMath.Mul({-1, 0, 1}, Right})
```