# Custom Cutscenes
## Introduction
Lua for M:PN allows you to create and trigger your cutscenes at runtime. It's a robust system that allows you to have finite, tightly nit control of your cutscenes as if you were the developers. Here's how to use them.

## Creating your first cutscene
To make our own cutscene, we must add it to the current scene. In order for us to do this, we can use the `AddCutscene()` function. It takes in 3 parameters. Here is the list of parameters in order.
* Name: string (What do we want to call this cutscene)
* Actor Serials: string[] (A list of combatants by serial number who will be in this cutscene)
* DialogAsNarration: bool (optional, defaults to true. Determines whether to display any dialog as a narration or a chatter)
* Unskippable: bool (optional, defaults to false, determines whether the player can skip the cutscene or not)
* DisableControls: DisableControlsList (optional, defaults to ActorsAndPlayer, determines what AI should be disabled during the cutscene).

This function will return a Cutscene class, which is a wrapper around the game's Cutscene_Instance class.

The great thing about this new system is that any of these arguments can be changed even after it was originally created. For example, if we decide we need to make the cutscene unskippable, we can just write `cutsceneVariable.Unskippable = true`

After our cutscene is created, we need to add steps that determine what will happen within the cutscene. We can instantiate the Step class by writing `local step = CutsceneStep()` in our code. From here, we can change whatever properties of the step we want. Here is a list of everything you can change within a step

* blurb: string (what should the actor say)
* camera: string (what camera should we use)
* startSound: string (what sound should play the moment the step is triggered)
* actorSerial: string (what actor should this step use)
* emote: string (what emote should the actor do)
* speakingTo: string (who should the actor be speaking too)
* moveOrderPermenant: bool (If the step has a waypoint, should the order to move to it still be in effect even after the cutscene is order
* focusOnSpeakerAmount: number (how much should the camera focus on the speaker)
* voice: VoiceTypes (what voice type should the combatant use)
* waypoint: string (what waypoint is this step using)
* action: StepActionTypes (what basic action should the step do)
* luaCallback: function (what lua function should be called when this step is over)
* callbackArgs: any[] (what arguments will the lua callback take in)
* timespan: float (how long should this step last for, -1 will make it last until the dialog from the actor is done)

Once we are done creating our step, we can add it to our cutscene using `cutsceneInstance.AddStep(myStep)`

You can also add cameras and waypoints to your cutscene using `cutsceneInstance.AddCamera() and cutsceneInstance.AddWaypoint()`

## Example Cutscene
```lua
function OnUpdate()
    if player ~= nil then
        if GetKeyDown(KeyCode.Semicolon) then
            local cutscene = AddCutscene("yap", {"PSQUAD0"})

            local playerPos = GetField(player, "position")

            --This is used so we can get the player to look at the camera
            cutscene.AddWaypoint("lookWaypoint", playerPos, {0, 0, 0})

            playerPos[1] = playerPos[1] + 9
            playerPos[2] = playerPos[2] + 2
            cutscene.AddCamera("testCam", playerPos, {0, -90, 0})

            local step = CutsceneStep()
            step.actorSerial = "PSQUAD0"
            step.blurb = "Wop, wop, wop, wop, wop, Dot, fuck 'em up Wop, wop, wop, wop, wop, I'ma do my stuff\nWhy you trollin' like a bitch? Ain't you tired? Tryna strike a chord and it's probably A-Minor"
            step.camera = "testCam"
            step.waypoint = "lookWaypoint"

            --Teleports the player to where the waypoint is.
            step.action = StepActionTypes.TeleportToMark

            step.timespan = -1

            cutscene.AddStep(step)

            RunAfter(1, function ()
                cutscene:Trigger()
            end)
        end
    end
end
```