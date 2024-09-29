# Fields
Fields are values you can change or get using the `GetField()` and `ChangeField()` functions. Here is a list of every single property.

## Position
The position of an object

Type: number[] (length is 3 to represent x, y, and z)

Usability: Can be used in `GetField()` and `ChangeField()`

## Rotation
The rotation of an object

Type: number[] (length is 3 to represent x, y, and z)

Usability: Can be used in `GetField()` and `ChangeField()`

## Scale
The scale of an object

Type: number[] (length is 3 to represent x, y, and z)

Usability: Can be used in `GetField()` and `ChangeField()`

## Layer
The layer the object is on.

Type: string

Usability: Can be used in `GetField()` and `ChangeField()`

Useful values
* Default (nothing)
* Obstacle (Used for pathfinding)
* Terrian (Defines a piece of terrian)

## Active
The active (enabled) state of an object in the a scene

Type: boolean

Usability: Can be used in `GetField()` and `ChangeField()`

## UsesGravity
Should the object use gravity

Type: bool

Usability: Can be used in `GetField()` and `ChangeField()`. Rigidbody only field.

## Velocity
The current velocity of an object

Type: number[] (length is 3 to represent x, y, and z)

Usability: Can be used in `GetField()` and `ChangeField()`. Rigidbody only field.

## Corpus
The health of a combatant

Type: number

Usability: Can be used in `GetField()` and `ChangeField()`. Combatant only field.

## KillTarget
The name of the target that the combatant should kill

Type: string

Usability: Can be used in `GetField()` and `ChangeField()`. Combatant only field. May not work in certain cases

## Weapon
The current weapon a combatant is holding.

Type: string

Usability: Can be used in `GetField()` and `ChangeField()`. Combatant only field.

Extra parameters for `ChangeField()` (not optional):
* hand: number (left or right hand, 0/1)
* slot: number (left or right slot, 0/1)

Extra parameter for `GetField` (optional):
* hand: number (left or right hand, 0/1)

## Combatant
The current character the combatant is

Type: string

Usability: Can be used in `GetField()` and `ChangeField()`. Combatant only field.

## Attribute
A combatant's attribute

Type: string (name), number (value)

Usability: Can be used in `GetField()` and `ChangeField()`. Combatant only field.

Extra parameters for `ChangeField()`:
* value: number (the value of the attribute)

Ex. `ChangeField(player, "attribute", {"MoveSpeed", 5}))`
Ex 2. `Notice(tostring(GetField(player, "attribute, {"MoveSpeed"})))`

## MaxCorpus
The maximum amount of corpus the combatant can have

Type: number

Usability: Can only be used in `GetField()`. Combatant only field.

## MaxSpeed
The speed cap of a combatant

Type: number

Usability: Can only be used in `GetField()`. Combatant only field.

## Acceleration
How fast a combatant accelerates

Type: number

Usability: Can only be used in `GetField()`. Combatant only field.

## Deacceleration
How fast a combatant deaccelerates

Type: number

Usability: Can only be used in `GetField()`. Combatant only field.

## Squad
The current squad the combatant is in

Type: string

Usability: Can only be used in `GetField()`. Combatant only field.

## Origins
All of the origins the combatant is a part of

Type: string[]

Usability: Can only be used in `GetField()`. Combatant only field.

## Armor
The armor the combatant is wearing

Type: string

Extra parameters:
* slot: ArmorSlot

Usability: Can be only used in `GetField()`