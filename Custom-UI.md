# Custom UI
Custom UI is UI controlled by Unity's base UI system and not Swain's UI system. This gives you a lot of control over how UI elements are placed and their properties.

A custom UI can be made by adding different UI elements together without any prior setup, unlike the Swain UI functions which require you to define the UI before adding anything.

## Custom Buttons
Use the function `AddCustomButton()` to add a custom button to the screen. The function takes lots of parameters, but only 4 are required.

The four parameters that are needed are (in order):
* Name (what will you reference the button by): string
* Text (The text the button displays): string
* Position (with a length of 2 specifying the x and y value): number[]
* Callback: Function

The parameters that are not required, and are used for customization are (in order, place these after defining required parameters):
* Font Name (as specified within your asset bundle that contains said font): string
* Background Sprite (as specified within your asset bundle that contains said sprite): string
* Colors: table[] (where each table inside of this table is a RGB value, each table represents the state a button can be in, more info below)

Example Code:
```lua
function OnSceneLoaded(name)
    -- This is just good practice when dealing with custom UI.
    if Exists("testbtn") then
        Destroy("testbtn")
    end
end

function CustomButtonCallback(buttonName)
    KillCombatant(player)
end

function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            AddCustomButton("testbtn", "Press me", {960, 540, 0}, CustomButtonCallback, "", "TextureTest", {{255, 0, 255}})
        end
    end
end
```
End result:

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/73eb5935-8c1a-48c3-8690-c6911125f5df)


### Button Colors
A button can have 5 colors, each representing a state it is.

List of states a button can be in (in order of colors list):
* Normal (when nothing is interacting with the button)
* Highlighted (when the mouse is over the button)
* Pressed (when the button is pressed)
* Highlighted (when the button is in focus)
* Disabled (when the button is disabled)

## Changing UI fields in realtime
To change the UI fields in real time, use the `ChangeCustomUIField` function.

This function allows you to change the fields of the UI in real-time. It takes in 3 arguments, which are listed below:
* Name (name of UI object): string
* Property (name of the property, some can be specific to some elements): string
* Parameters (what should the property be set to): any[]

Example:
```lua
-- Cool animated button
local originalPos = {}
local currentPos = {}
local startOpposite = false
function OnSceneLoaded(name)
    originalPos = {}
    currentPos = {}
    startOpposite = false
    if Exists("testbtn") then
        Destroy("testbtn")
    end
end

function CustomButtonCallback(buttonName)
    KillCombatant(player)
end

function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            AddCustomButton("testbtn", "Press me", {960, 540, 0}, CustomButtonCallback, "", "TextureTest", {{255, 0, 255}})
            originalPos = {960, 540, 0}
            table.insert(currentPos, originalPos[1])
            table.insert(currentPos, originalPos[2])
            table.insert(currentPos, originalPos[3])
        end
        if next(originalPos) ~= nil then
            local amount = 0.25
            --ease the amount the closer it is to the cap
            if currentPos[2] > originalPos[2] + 2.5 then
                amount = 0.125
            elseif currentPos[2] < originalPos[2] - 2.5 then
                amount = 0.125
            else
                amount = 0.25
            end
            if startOpposite then
                currentPos[2] = currentPos[2] - amount
            else
                currentPos[2] = currentPos[2] + amount
            end
            if currentPos[2] > originalPos[2] + 5 then
                startOpposite = true
            end
            if currentPos[2] < originalPos[2] - 5 then
                startOpposite = false
            end
            ChangeCustomUIField("testbtn", "position", {currentPos})
        end
    end
end
```

### Global fields:
* Position (with a length of 2 to represent the x and y values): number[]
* Rotation (with a length of 2 to represent the x and y values): number[]
* Scale (with a length of 2 to represent the x and y values): number[]

### Button fields:
* Text (the text the button displays): string
* Font (the name of the font the button is using as specified in your asset bundle): string
* Color: table[] (where each table inside of this table is an RGB value, each table represents the state a button can be in, more info in Button Colors section)