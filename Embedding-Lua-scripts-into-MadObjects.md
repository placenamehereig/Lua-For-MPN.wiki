# Lua scripts on MadObjects
## Introduction
Since Lua for M:PN 0.8b, it's now possible to add your own scripts onto MadObjects. This allows for your MadObjs to have their own scripts that run in parallel to your main scripts. Here's how to set them up.

## Setup
Open your Mad Tools Unity project (If you don't know how to set that up, refer to [Swain's master document](https://docs.google.com/document/d/1f_RbQGE45CY8no6mFuVGTaOTF7XnaK7yq5tJXty_JSA/edit). In your content browser, go to the Code folder, and add a script called LUAScript. Inside of this file, add this
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class LUAScript : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    public string scriptPath = "";

    public string scriptRaw = "";

    public string modName = "";
}

```

Here's a more visual guide for those who need it:
![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/03b75d1c-e200-4ecb-97bd-fb0faa8ae5e8)

Code Folder

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/7b281fb2-4980-4a09-8c9c-a8d1505051ba)

Right-click on it and find "C# script"

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/a3b267e7-e5b0-4e84-854d-b4b6ef1d1cd8)

The name of it should be Lua Script

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/c1784c1a-8318-4429-b288-c38e8c17574d)

The script should look like this in your IDE/Text Editor

## Adding your scripts to MadObjs
In order for your MadObjs to have said scripts attached to them, all you need to do is drag the LUAScript C# script into the inspector panel that has your object in it (or just click the handy Add Component button). Just like how you would attach a MadObj script.

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/8c0625ec-faa0-4348-b2d8-20ec073a4e80)

There will be 3 values for you to input. Script path, script raw, and mod name.

Script path will be the path to whatever script that's in your mod.

Script raw is just a line of code you want to run, it probably won't be useful in most cases.

Mod Name is your mod's name as specified in your info.txt (or if you're uploading to the workshop, the name on its workshop page).

Example with the values filled out (Zed Survival Redux car):

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/bbfea5f9-c283-4563-ad4e-6ebd569db1b7)

**NOTE: MOD NAME IS REQUIRED TO BE FILLED OUT!!!!!!**

## Creating your lua script
It's mostly the same as a normal script EXCEPT for one thing. In your OnCreate script, you must add this line to your code or else everything will break.

```lua
function OnCreate()
    MarkComponentScript()
end
```

## One more thing
If you want a list of new global variables you have access to in component scripts, go to this [page](https://github.com/Twingamerdudes/Lua-For-MPN/wiki/Variable-Documentation) on the wiki and find the variables that say only a component script can use them.