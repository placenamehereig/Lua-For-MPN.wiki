# Custom UI
Custom UI is UI controlled by Unity's base UI system and not Swain's UI system. This gives you a lot of control over how UI elements are placed and their properties.

A custom UI can be made by adding different UI elements together without any prior setup, unlike the Swain UI functions which require you to define the UI before adding anything.

## Custom Text
This is the bare bones of a custom UI. Text allows us to display information to the user. It's that simple.

You can use the function `AddCustomText` to add custom text to the screen. This function is really simple. There are 6 parameters, with only 3 being required.

Here are the parameters that are needed in order:
* Name (what will you reference the button by): string
* Text (The actual text being displayed): string
* Position (with a length of 2 specifying the x and y value): number[]

The parameters that aren't required are here:
* Color (Table is an RGBA value): number[]
* Font Size (The size of the font): number
* Font Name (as specified within your asset bundle that contains said font): string

**Note: Font size may offset text slightly, blame this on Unity UI, it can be a mess to deal with.**

Example Code:
```lua
function OnSceneLoaded(name)
    -- This is just good practice when dealing with custom UI.
    if Exists("testtxt") then
        Destroy("testtxt")
    end
end

function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            AddCustomText("testtxt", "Hello World!", {960, 540, 0}, {255, 0, 0}, 50, "")
        end
    end
end
```
End Result:

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/db58650b-b1f9-4c37-ad63-54deb8d6db8c)


## Custom Buttons
Now that we can add text, we might want the user to do something, this can be done using buttons.

You can use the function `AddCustomButton()` to add a custom button to the screen. The function takes lots of parameters, but only 4 are required.

The four parameters that are needed are (in order):
* Name (what will you reference the button by): string
* Text (The text the button displays): string
* Position (with a length of 2 specifying the x and y value): number[]
* Callback: Function

The parameters that are not required, and are used for customization are (in order, place these after defining required parameters):
* Font Name (as specified within your asset bundle that contains said font): string
* Background Sprite (as specified within your asset bundle that contains said sprite): string
* Colors (where each table inside of this table is an RGBA value, each table represents the state a button can be in, more info below): table[]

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

## Custom Images
You can also display images within the custom UI. I can only imagine what _amazing_ stuff you will make with this...

You can use the function `AddCustomImage` to add images to your UI. This is the simplest function out of everything else, only taking 4 parameters. 3 of which are required. Do keep in mind, that you need the image in your asset bundle, not as a .png outside of it.

Here are the required functions in order:
* Name (what will you reference the button by): string
* Image Name (the name of the image within your asset bundle): string
* Position (with a length of 2 specifying the x and y value): number[]

There is only one optional parameter, that being color. Its type is number[] and the table represents a RGBA value.

Example Code:
```lua
function OnSceneLoaded(name)
    -- This is just good practice when dealing with custom UI.
    if Exists("testimg") then
        Destroy("testimg")
    end
end


function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            AddCustomImage("testimg", "TextureTest", {960, 540, 0}, {255, 255, 255, 127})
        end
    end
end
```

End Result:

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/47e58640-2a2a-442f-a2f5-28c3313246a8)


## Changing UI fields in realtime
To change the UI fields in real-time, use the `ChangeCustomUIField` function.

This function allows you to change the fields of the UI in real time. It takes in 3 arguments, which are listed below:
* Name (name of UI object): string
* Property (name of the property, some can be specific to some elements): string
* Parameters (what should the property be set to): any[]

Some properties may only work on specific UI elements (see after example)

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
            --Create the button
            AddCustomButton("testbtn", "Press me", {960, 540, 0}, CustomButtonCallback, "", "TextureTest", {{255, 0, 255}})

            --Init important values that control the button
            originalPos = {960, 540, 0}
            table.insert(currentPos, originalPos[1])
            table.insert(currentPos, originalPos[2])
            table.insert(currentPos, originalPos[3])
        end
        if next(originalPos) ~= nil then
            --Calculate how much the button should move
            local amount = 0.25
            --ease the amount the closer it is to the cap
            if currentPos[2] > originalPos[2] + 2.5 then
                amount = 0.125
            elseif currentPos[2] < originalPos[2] - 2.5 then
                amount = 0.125
            else
                amount = 0.25
            end

            --Move the button
            if startOpposite then
                currentPos[2] = currentPos[2] - amount
            else
                currentPos[2] = currentPos[2] + amount
            end

            --Should we start reversing the movement of the button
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
These are fields that can be changed on all UI objects.
* Position (with a length of 2 to represent the x and y values): number[]
* Rotation (with a length of 2 to represent the x and y values): number[]
* Scale (with a length of 2 to represent the x and y values): number[]
* Color: table[] (where each table inside of this table is an RGB value, each table represents the state a button can be in, more info in Button Colors section)

### Text-based fields:
These are fields that work on all objects that contain some sort of text
* Text (the text the button displays): string
* Font (the name of the font the button is using as specified in your asset bundle): string

### Image fields:
There is only one field that only works on images: this is the image field. It is the name of your image inside of your assetbundle. It is a string.

## Parenting Objects
While the `SetParent()` and `GetParent()` functions work on non-UI objects, they are most useful for working with UI. They allow you to parent UI objects together and have their bounds changed depending on what they are parented to.

### Set Parent
To use the `SetParent` function, just put the name of the parent, and what object you want its child to be.

Example: `SetParent("test2", "test")`

In this case, test2 is the child, and test is the parent.

### Get Parent
To use the `GetParent()` function, just put in the name of the object you want to find the parent of. It should return a string with the parent's name.

Example: `local parentName = GetParent("test2")`