The Switch'n'Talk module merges two [Teamspeak 3](http://www.teamspeak.com/) Hotkeys into one:
Switch to some tab, activate Push-to-talk (or whisper)

# Setup:

All Switch'n'Talk actions, no matter if Hotkeys or [Plugin Commands](https://github.com/thorwe/CrossTalk/wiki/Plugin-Commands) need the same universal action on key release to return to the previous tab.
Therefor, let's start with that:

_Options-> Hotkeys-> Add ->_

1. **Set Hotkey with "On key up":**
**_Show Advanced Options -> Plugins -> Plugin Hotkey -> CrossTalk -> SnT Stop_**

2. Set same Hotkey with "On key down":
_Show Advanced Options -> Plugins -> Plugin Hotkey -> CrossTalk -> Next Tab and Talk Start_

For whispering, I've provided one often used variant, whispering to all channelcommander on all channels. Setup is equivalent to 2.

If you want to specify the target server and/or need a more specific whisper list, you have to use "Plugin Command" for the "On key down" action: [CrossTalk Plugin Commands](https://github.com/thorwe/CrossTalk/wiki/Plugin-Commands)

### An advanced example using Plugin Commands

`/ct`: Basic CrossTalk command

`TS3_NEXT_TAB_AND_WHISPER_START <GroupWhisperType> <GroupWhisperTargetMode>`

is the command for switching to the next tab, which takes two arguments:

1. `<GroupWhisperType>`: `CHANNELCOMMANDER` or `ALLCLIENTS`

2. `<GroupWhisperTargetMode>`: `ALL` `CURRENTCHANNEL` `ALLPARENTCHANNELS` `SUBCHANNELS` `PARENTCHANNEL` `CHANNELFAMILYANCESTORCHANNELFAMILY`

So, the equivalent for the provided Hotkey "Next Tab and Whisper all Channel Commanders" would be: `/ct TS3_NEXT_TAB_AND_WHISPER_START CHANNELCOMMANDER ALL`