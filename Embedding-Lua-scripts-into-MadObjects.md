# Lua scripts on MadObjects
## Introduction
Since Lua for M:PN 0.8b, it's now possible to add your own scripts onto MadObjects. This allows for your MadObjs to have their own scripts that run in parallel to your main scripts. Here's how to set them up.

## Setup
Open your Mad Tools Unity project (If you don't know how to set that up, refer to [Swain's master document](https://docs.google.com/document/d/1f_RbQGE45CY8no6mFuVGTaOTF7XnaK7yq5tJXty_JSA/edit). In your content browser, go to the Code folder, and add a script called LUAScript. Inside of this file, add this
```cs
using System;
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

    public ArgsDict arguments;
}

[Serializable]
public class ArgsDict
{
    [SerializeField]
    ArgsDictItem[] items;
    
    public Dictionary<string, object> ToDictionary()
    {
        Dictionary<string, object> dict = new Dictionary<string, object>();
        foreach (ArgsDictItem item in this.items)
        {
            float newVal;
            int newVal2;
            double newVal3;
            bool newVal4;
            if (float.TryParse(item.value, out newVal))
            {
                dict[item.name] = newVal;
            }
            else if (int.TryParse(item.value, out newVal2))
            {
                dict[item.name] = newVal2;
            }
            else if (double.TryParse(item.value, out newVal3))
            {
                dict[item.name] = newVal3;
            }
            else if (bool.TryParse(item.value, out newVal4))
            {
                dict[item.name] = newVal4;
            }
            else
            {
                dict[item.name] = item.value;
            }
        }
        return dict;
    }
}
[Serializable]
public class ArgsDictItem
{
    public string name;
    public string value;
}

```

Here's a more visual guide for those who need it:
![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/03b75d1c-e200-4ecb-97bd-fb0faa8ae5e8)

Code Folder

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/7b281fb2-4980-4a09-8c9c-a8d1505051ba)

Right-click on it and find "C# script"

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/a3b267e7-e5b0-4e84-854d-b4b6ef1d1cd8)

The name of it should be Lua Script

![image](https://github.com/user-attachments/assets/073286be-1dc3-42eb-b140-2e0804b25dd2)

The script should look like this in your IDE/Text Editor

## Adding your scripts to MadObjs
In order for your MadObjs to have said scripts attached to them, all you need to do is drag the LUAScript C# script into the inspector panel that has your object in it (or just click the handy Add Component button). Just like how you would attach a MadObj script.

![image](https://github.com/Twingamerdudes/Lua-For-MPN/assets/81382687/8c0625ec-faa0-4348-b2d8-20ec073a4e80)

There will be 4 values for you to input— script path, script raw, mod name, and arguments.

* Script path: The path to whatever script is in your mod.
* Script raw: A single line of code you want to run, it probably won't be useful in most cases.
* Mod Name: Your mod's name as specified in your info.txt (or if you're uploading to the workshop, the name on its workshop page).
* Arguments: A dictionary that is filled with values you want to pass into your Lua script

Example with the values filled out (Lua vehicle example car):

![image](https://github.com/user-attachments/assets/afecd3cf-4249-4b7d-b1e7-5c6b3584c10f)

**NOTE: MOD NAME IS REQUIRED TO BE FILLED OUT!!!!!!**

## Creating your lua script
It's mostly the same as a normal script EXCEPT for one thing. In your OnCreate script, you must add this line to your code or else everything will break.

```lua
function OnCreate()
    MarkComponentScript()
end
```

You also gain access to another function called `OnComponentCreate` which is called whenever your MadObj spawns. You can use this to initialize your object and to get arguments you might've passed on from the Unity editor

```lua
local SomeVariable = nil
function OnComponentCreate()
   SomeVariable = args["SomethingFromUnity"]
end
```

## One more thing
If you want a list of new global variables you have access to in component scripts, go to this [page](https://github.com/Twingamerdudes/Lua-For-MPN/wiki/Variable-Documentation) on the wiki and find the variables that say only a component script can use them.