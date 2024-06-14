# Defining what version of Lua for M:PN your mod uses
Lua for M:PN contains a basic version manager that notifies users when they install Lua mods that aren't compatible with the version they are using. For your mod to take advantage of this, you need to define the version your mod is using.

This is as simple as entering your info.txt file and adding a "LuaVersion" property, then setting its value to whatever version you're using.

Ex.
```
{
  "Name": "Lua Mod",
  "Description": "Cool lua mod",
  "LuaVersion": "0.6.6b"
}
```

P.S. If you're uploading to the workshop, upload your info.txt file along with your mod for the version manager to find the said version.