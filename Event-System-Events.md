# Event System Events
Lua has its own action within the new event system called `RunLua`. To use it, make it an action in your event. It takes in two parameters, String1 and String2. String1 is the name of the function in your lua file you want to call, and String2 is the parameters you can pass into it. It supports all of the parameters as the official RunDynamicMethod action. For more information on that action, take a look [here](https://docs.google.com/spreadsheets/d/1RYN4OIM1cvu2E422TRfWfcJJNmy1YE1pJWEYw8dGEs4/edit?gid=0#gid=0&range=A322)

Example of what your event should look like:
```json
{
  "Event": [
    {
      "Filename": "MyEvent_LuaEvent",
      "Root": "0_Event",
      "Actions": [
        {
          "Type": "RunLua",
          "String1": "MyBasicEvent",
          "String2": "5,'test'"
        }
      ]
    }
  ]
}
```

In your Lua code, make a function with the same name and parameters that take in those you put in your event card.

Example:
```lua
function MyBasicEvent(intparam, stringparam)
    Notice(tostring(intparam))
    Notice(stringparam)
end
```

When that event is run in your custom map, the lua code will be called.

For more info on custom events, refer to the game's [modding documentation](https://docs.google.com/document/d/1aLz0hngXuPbw2UbXwU6yontyCwL7mzKk789GHfMTzJM/edit?tab=t.0)