Hello there

If you're reading this, you're about to choose IncapMod by TH3 D34DL3$$ to be your incapacity Addon, and I'm glad to tell you how to use it

1. Basics
2. ConVars
3. Framework interfaces

1. Basics
	If you just like to download scripts from Internet without any idea about them, then, I have a good new for you: even when you could get any malware, you got my script, which is, actually, addon for game called Garry's Mod. It allows players on servers that has this addon installed, not die after their health is over, but rather go into “incapacitation” state, when player can't move (or can, see section 2 and 3), and only allowed to use few weapons out of all possible, slowly bleeding out. It also allows for other players to “rescue” player – remove player from “incapacitation” state by sacrificing some time and their fighting capacity for named amount of time. Addon works out of the box – you can just put “IncapMod” folder into “GarrysMod/garrysmod/addons” folder or subscribe to it on workshop in order for it to work. It also shouldn't cause conflicts with other addons, but I didn't test it with every single addons existing, so I can't tell

2. ConVars
	You can easily change settings of the addon using ConVars (console variables).  
Here's list of all ConVars and brief description of what they're doing:
	
**ConVar name**
Description
_Default value_

**incapmod_healthonincap**
Amount of health to be given to player when he's incapacitated
_500_

**incapmod_defaultmaxrescuedist**
Player needs to be closer to victim than this value to start rescuing them
_100_

**incapmod_rescuedmgresetthreshold**
Amount of damage player that is being rescued can take before rescue timer is reset
_0_

**incapmod_basebleedoutspeed**
Amount of health incapacitated players looses every interval
_5_

**incapmod_bleedinginterval**
Amount of time it takes to damage incapacitated player, in seconds
_1_

**incapmod_bleedingaccel**
Bleeding increases by 1 per each *valueofthisconvar* damage taken while being incapacitated. Damage from bleeding itself doesn't cause this. Negative values or zero disables this
_25_

**incapmod_rescuetime**
Amount of time it takes to rescue incapacitated player, in seconds
_5_

**incapmod_rescueteammatesonly**
Switch that determines if players can be rescued only by teammates
_1_

**incapmod_playerstandupsonspawn**
Amount of “Stand-Ups” player has when he spawns
_0_

**incapmod_maxspeedwhileincapped**
Limit of speed while player is incapacitated
_0_

**incapmod_canmovewhilerescued**
Switch that determines whether player can move while another player is rescuing them
_0_

**incapmod_healthportiontorestore**
The portion of max health that player restores when he's un-incapacitates
_0.3_

**incapmod_showdefaulthud**
Switch that determines if every player should have default IncapMod's HUD on
_1_

**incapmod_showdeathmarksthroughwalls**
Switch that determines if death skull above incapacitated players should be visible through walls. If incapmod_rescueteammatesonly
is set to 1, death skull will only be visible through walls for teammates
_0_

**incapmod_teamsindexeslist**
This is multiple indexes of teams separated by spaces that are included in list that is revoked or granted with ability of being incapacitated
_""_

**incapmod_teamssubtractivelist**
Switch that determines if teams from teamsindexeslist should be used to tell only teams which members should be incapacitated (1) or to tell that only teams which members should NOT be incapacitated (0)
_1_

**incapmod_weaponsnameslist**
This is multiple names of weapons' classes separated by spaces that are allowed or disallowed to be used while being incapacitated
_"weapon_pistol weapon_357"_

**incapmod_weaponssubtractivelist**
Switch that determines if weapons from weaponsnameslist should be used to tell only weapons that can be used while being incapacitated (1) or to tell that only weapons that can NOT be used while being incapacitated
_0_

**incapmod_defaulttimescanbeincapacitated**
Times player can be incapacitated before they die. If set to negative value, assumed to be infinite
_-1_

**incapmod_bleedingaccelerationmemory**
Switch that determines whether bleeding acceleration should NOT be reset when player is rescued
_1_

**incapmod_consolemessagesettings**
Set of bitflags that determine what debugging console messages will be printed to console. Only visible to server
_13_

**incapmod_cl_showdefaulthud**
Switch that determines if local player should have default IncapMod's HUD on. Only visible to client
_1_

(Yeah, I'm good at formatting documentations)

3. Framework Interfaces
	Even though addon is flexible whith ConVars, you can reach it's true power by using interfaces – combination of methods and hooks that you can use to retrieve or plug-in info to IncapMod. Function libraries are initialized at the top of the code file, and dimensions where they can be called (serverside, clientside, or both) is determined by file it's initialized in (sv_, cl_ and sh_  respectively). Hooks are listed at the bottom of the code file, and dimensions where they can be placed (serverside, clientside, or both) is determined by file it's listed in (sv_, cl_ and sh_ respectively). Go through source files to gather more info about it.

Sources:
Death skull icon: Game-icons.net (https://game-icons.net/1x1/sbed/death-skull.html#download);
Arrow texture: Game-icons.net (https://game-icons.net/1x1/delapouite/plain-arrow.html#download);
Flashing screen gradients: CSS Gradient (https://cssgradient.io/)