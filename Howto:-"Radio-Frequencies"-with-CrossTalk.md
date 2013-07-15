# (upcoming)
It's often requested to have several "frequencies" within one channel, so parties inside a larger formation can communicate independently, while global communication is still possible.  
While that's already doable without any plugins using separate channels and whisperlists, it apparently is conceived to be more convenient to have the former option.

### Status Quo
We're going to use channel groups for that, so let's say you've created channel groups "Flight Crew 1-5" already.

Now, you can switch channel groups (if permitted to do so) by right-clicking your avatar in the client and switching it for the channel you're in. But that sucks when in-game, having to tab out, getting distracted.

### Setting up
#### Switching channel groups
That's where the first CrossTalk plugin command comes into play:  
Go to the Clients Hotkey Options -> Add -> Advanced -> Plugins -> _Run Plugin Command_, enter  
`/ct SET_SELF_CHANNEL_GROUP "Our TS Server Name" "Flight Crew 1"`  
and set it to use let's say Alt-1.
Repeat for Flight Crew 2-5 with Alt-2 to 5.

Now let's add another one for being in no Flight Crew, using your usual channel group, e.g.  
`/ct SET_SELF_CHANNEL_GROUP "Our TS Server Name" Guest`

So far so good, now we're able to switch channel groups aka Flight Crews via hotkeys, great.
#### Whispering to your channel group
However, the client only allows us to hard-set target channel groups for whispers, so we'd need 5 Hotkeys to talk to those Flight Crews and always keep in mind the one we're actually in. That may be attractive for leaders, but for Crew members that ain't really beautiful.

Hence, meet the second CrossTalk Plugin Command:
`/ct TS3_SWITCH_TAB_AND_WHISPER_START "Our TS Server Name" CHANNEL_GROUP CURRENT`  
Set it for "On key down".  
Now add another keybind, this time go to Advanced -> Plugins -> _Plugin Hotkey_ -> crosstalk -> `SnT Stop`  
Set it for "On key up".

Now you can use this hotkey to whisper to everyone in the channel that is in the same channel group as you.