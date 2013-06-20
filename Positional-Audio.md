The Positional Audio module enables you to hear clients from the position they are in a supported game.

## Setup

To process positional audio streams, CrossTalk uses the build-in Teamspeak 3D Positioning functionality.
You need to enable that in your playback profile yourself, since unfortunately this isn't available to the plugin API currently.

Positional Information is communicated over the Teamspeak server. You may run into trouble with harsher server flood settings.

## Supported Games/Environments

CrossTalk gets the positional information by implementing compatibility to the official Mumble 3D Positioning convention. This way, developers catch two with one, and for the user it means it's completely save to use - as (potentially) opposed to the unofficial reading of memory.

The list of _currently supported_ games is as follows:

* Counter-Strike Source
* Day of Defeat: Source
* ezquake
* Guild Wars 2 _(confirmed)_
* Half Life 2: Deathmatch
* ioquake3
* [Minecraft Mod](http://www.minecraftforum.net/topic/217587-152-mod-mumblelink-ml-smp-lan-mumble-realism-directional-voip/)
* Regnum-Online
* Revenge Of The Cats: Ethernet
* Sauerbraten
* Team Fortress 2
* Warsow

It's currently **not** planned to implement any support that doesn't use the official convention. Hopefully this'll entice developers to implement it. Finally, while I figure a broader application of a single convention benefits everyone, I think it's only fair when Mumble maintains an edge on individual implementations. There's still a way to add games oneself via the approach the [Minecraft Mod](http://www.minecraftforum.net/topic/217587-152-mod-mumblelink-ml-smp-lan-mumble-realism-directional-voip/) chose, which also enables you to provide to both Mumble and Teamspeak with a single mod.