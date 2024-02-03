# Swain UI
Swain made his own UI system for M:PN. Lua for M:PN has functions that can be used to work with this system to build your very own UIs.

*Note: If you want to use Unity's UI system (which is more powerful), go to [here](https://github.com/Twingamerdudes/Lua-For-MPN/wiki/Custom-UI)

To create a UI, just run the function `CreateUIMenu()`.

This function has 2 required parameters, here are them (in order):
* Name (the name you will reference this UI by): string
* Title (the title displayed on the UI): string

The function also has 2 other optional parameters, which are listed below (in order, fill them out after filling in all required parameters)
* Subheading (The subheading displayed under the title): string
* Pause Game (If the UI should pause the game): bool

## Addding Buttons
After you create your menu, you can add buttons to it using the `AddButton` function.

This function allows you to make custom buttons. Here are all of the arguments (required) for it:
* Menu (the menu you want to add the button to): string
* Button Text (what text will be displayed on the button): string
* Callback: function

**Note: Callback functions must return a boolean value, which determines wether the UI should close after it's been pressed or not**


Example:
```lua
function OnSceneLoaded(name)

end

function ButtonCallback()
    Notice("Button pressed!")
    return true
end

function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            CreateUIMenu("menu", "Yooo")
            AddButton("menu", "Press me!", ButtonCallback)
        end
    end
end
```

## List Buttons
You can also add list buttons, which are special types of buttons that allow stuff to be selected.

To make one, just use the `AddList()` function

It also contains 3 parameters (required), here are the parameters listed:
* Menu (the menu you want to add the button to): string
* Items (what items are in this list): string[]
* Callback (takes in the selected item string and toggle bool as parameter): function

**Note: Toggle will always be true, it is a fragment for the multi-select system, I literally only included it incase swain was to polish that system up in the near future**

Example:
```lua
local selectedItem = ""
function OnSceneLoaded(name)
    
end


function ListButtonCallback(target, toggle)
    selectedItem = target
end

function ButtonCallback()
    Notice(selectedItem)
    selectedItem = ""
    return true
end

function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            CreateUIMenu("menu", "Yooo")
            AddButton("menu", "Press me!", ButtonCallback)
            AddList("menu", {"item 1", "item 2"}, ListButtonCallback)
        end
    end
end
```