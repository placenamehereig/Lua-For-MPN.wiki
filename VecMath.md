# VecMath
VecMath is a class that you can use to do basic Vector math. That's it, not too interesting.

## Add
Adds two vectors together.

```lua
function VecMath.Add(a: number[], b: number[])
  -> number[]
```

---

## Sub
Subtracts two vectors.

```lua
function VecMath.Sub(a: number[], b: number[])
  -> number[]
```

---

## Mul (vector * vector)
Multiplies two vectors together.

```lua
function VecMath.Mul(a: number[], b: number[])
  -> number[]
```

---

## Mul (scalar)
Multiplies a vector by a scalar.

```lua
function VecMath.Mul(a: number[], b: number)
  -> number[]
```

---

## Div
Divides two vectors.

```lua
function VecMath.Div(a: number[], b: number[])
  -> number[]
```

---

## Normalize
Normalizes a vector.

```lua
function VecMath.Normalize(a: number[])
  -> number[]
```

---

## Dot
Calculates the dot product of two vectors.

```lua
function VecMath.Dot(a: number[], b: number[])
  -> number[]
```

---

## left, right, up, down, forward, backward, negativeInfinity, positiveInfinity, and zero
All of these variables are equivalent forms to their Unity vector counterparts with the only difference being that they are number[] instead of Vector3.

More information [here](https://docs.unity3d.com/ScriptReference/Vector3.html) (look at static fields, ignore everything else).

```lua
local borningAhhVectorMath = VecMath.Mul({-1, 0, 1}, VecMath.right})
```