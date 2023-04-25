# ChatBox V3

ChatBox V3 is the culmination of feedback and suggestions from the community. It provides an extensive featureset to let you customise the way the ChatBox looks in-game from any ChatBox-enabled module that's offered. Below is an explanation of how the different features work and some example setups. There are also ChatBox V3 configs in the chatbox-config forum channel on the Discord server.

While going through this guide do note that you can enable and run modules and then switch to the ChatBox screen to get a live preview in-game of what the ChatBox is doing.

## If you need help

If the explanation or examples don't make sense to you feel free to reach out on the [Discord Server](https://discord.gg/vj4brHyvT5) and I'll be more than happy to run you through how it all works so that you can achieve what you want.

# Quick Start

## Default Timeline
When starting the app from version 2023.423.0 onwards, you will be setup with the default Timeline. Any edits you make to the Timeline will then be saved. The default Timeline is aimed at trying to make ChatBox V3 behave the same as ChatBox V2 if no customisation was done to either systems.

## Simple Edits
You can make simple edits to any of the default clips by clicking on them and altering their formats.

# Docs

## Timeline
The Timeline is the main feature of ChatBox V3 as it allows you to customise when and how Clips interact with each other and the ChatBox in-game.

### Creating Clips
The Timeline has 6 layers, also known as priorities. Right clicking on a layer will give you the option to create a new Clip on that layer. The new Clip will fill the empty space between other clips, or between the bounds of the Timeline.

You can drag a Clip left and right on the layer, and right clicking on a Clip will give you the option to move the Clip up or down a layer, or delete it. Do note that you can only move a Clip up or down a layer if there is space (Improvements to the Timeline dragging system will come in the future)

### Timings
The Timeline lasts 60 seconds (Similar to V2's default settings), whereby every 60 seconds the Timeline will loop back to the start. Clips that are present on the timeline are snapped in intervals of 1 second.

## Clips
Clips are a way of managing the text of the ChatBox at a certain point in time, based on evaluation of associated modules' states and events.

For example, if I create a Clip on the top layer and tick the Media module, the Clip is now registered as following the states and events for the Media module.

### States and Events
Each state and event has a checkbox in the top right. This indicates whether you care about that state/event.

Using our example from earlier, if we only tick the Media - Playing state, and leave the Media - Paused state unticked, that means that for this Clip to be valid the Media module must be in the Playing state. If it is, the format is used and sent to the ChatBox. If the Media module is in the Paused state, the ChatBox is cleared as the Paused state is unticked (This is the same as Paused Behaviour from V2 being set to Empty).

Events take priority over states. If an event occurs, even if there is a valid state, the event will display for the time set by you.

If 2 events from the same module occur, then the latest event will replace the current event. However if 2 events from different modules occur, then they will queue.

### Multi-module Clips
All Clips are allowed to have multiple modules associated with them. This is what allows for multiple module variables to be put into the same Clip.

When multiple modules are associated with a Clip, states are compounded together to give you ultimate control over what to show in the Clip no matter what state any of the associated modules are in.

For example, if we tick the Media and Clock module, the only states that will occur are:
- Media - Playing & Clock
- Media - Paused & Clock

This is because Clock only has a single default state.

However, if any module you have ticked in the "Select Modules" are is disabled in the module listing screen, the states that contain that module will be filtered out by the "Show relevant states only" button. Unticking this will show you all the generated states however it's recommended to keep this ticked as it shows you how the Clip will behave when it's running based on the enabled modules in the listing screen.

### Validation
As mentioned earlier, Clips are evalulated for their validity at the Timeline's current time. The following steps are done to evaluate a clip:
- Is the Clip Enabled?
- Is the Clip covering the Timeline's current time?
- Is there currently a triggered event that is ticked **OR** are all the modules that are associated with a clip in a state that is ticked?

If a Clip is deemed invalid then the ChatBox will check the next priority down for a valid Clip. If no valid Clips are found, the ChatBox will be cleared.

This evalulation step is done based on the ChatBox Time Span setting in the settings screen. VRC's default is every 1.5 seconds.

## Example Setups

### Media - Now Playing Event
In this example, you can see that the Media - Now Playing format will only be put into the ChatBox if the Now Playing event occurs, and will be shown for 5 seconds. The Media Clip covers the entire Timeline to allow this event to be triggered any time.
![Image](https://user-images.githubusercontent.com/29819296/234063323-3832004f-b193-4950-bd9b-925fb3fe8bd8.png)

### Multiple Clips
In this example, there are 4 Clips. As the AFK state only occurs when VRC's isAFK animator parameter is set to true, this means that as long as you aren't AFK the unticked Not AFK state is used and so the "AFK" Clip is marked as invalid. This then goes down the priority list into the "Media Event" Clip (see above for how that's setup). If the Media - Now Playing event isn't occuring, the "Media Event" Clip is also marked as invalid. That means that the "Clock" and "Weather" Clips are the only ones left and will show for 9 seconds each one after the other before the ChatBox is then cleared for the remaining 42 seconds (Remembering that if either the Media - Now Playing event occurs or I go AFK then the ChatBox shows them as they are higher priorities)
![Image2](https://user-images.githubusercontent.com/29819296/234063433-6ca6bf38-01da-4de6-8f34-2f9882073ff6.png)