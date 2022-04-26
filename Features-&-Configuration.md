The plugin's features are arranged in one of 2 categories - `COOP Mode` and `Always on`.

## COOP Mode features
These are only enabled on coop maps (e.g. maps that have an edt file).

* Re-Enabled prop pickup
* Re-Enabled sprinting
* Re-Enabled physics for pickup items/weapons
* Prevented a crash caused by round restarts
* Blocked multiplayer announcer VO
* Automatic reset of global states when map change is triggered externally
* Snark nests can only explode once
* Fixed and enhanced changelevel triggers

#### Togglable coop features

These features can additionally be toggled with a command. The syntax is `sourcecoop_ft <FEATURE> <1/0>`. A collection of these commands can simply be put in server.cfg, which will load on each mapchange and override the map's defaults. Included map scripts already come pre-configured, so this configuration is optional.

> `FIRSTPERSON_DEATHCAM` Re-Enables first person death camera.  

> `HEV_SOUNDS` Re-Enables HEV sounds  

> `INSTANCE_ITEMS` Instances pickup items and weapons for each player. They disappear once picked up, and 'respawn' along with the player.  

> `INSTANCE_ITEMS_NORESET` If enabled, won't 'respawn' picked up items after death.  

> `KEEP_EQUIPMENT` Makes players spawn with previously picked up equipment (suit, weapons). Global for all players.  

> `STRIP_DEFAULT_EQUIPMENT`  

> `STRIP_DEFAULT_EQUIPMENT_KEEPSUIT`  

> `DISABLE_CANISTER_DROPS` Disables the drops when players die in multiplayer

> `NO_TELEFRAGGING` Prevents teleporting props and players from slaying other players.  

> `NOBLOCK` Prevents player-player collisions. (Needs mp_teamplay 1 for smoothness)  

> `SHOW_WELCOME_MESSAGE` Shows players a greeting message with basic plugin info.  

> `AUTODETECT_MAP_END` Detects singleplayer map endings based on point_clientcommand entity and changes the map. At first, checks if sourcecoop_homemap is set (see below), then checks if nextmap is set. If none are set, does nothing.  

> `CHANGELEVEL_FX` Show visual effects (spawn particles) at level change locations.

> `TRANSFER_PLAYER_STATE` Enables player persistence through level changes. Currently, players will carry over their equipment, hp and suit charge
for the first spawn point (checkpoint) in the map. Afterwards, the default map equipment is used.

#### Configuration convars
These can be modified in server.cfg as well.
> `sourcecoop_respawntime` Sets player respawn time in seconds. This can only be used for making respawn times quicker, not longer. Set to 0 to use the game's default.  
> Default: 2.0

> `sourcecoop_team` Sets which team to use in TDM mode. Valid values are "marines" or "scientist". Any other values will assume the server will handle it (not recommended).  
> Default: scientist

> `sourcecoop_disable_teamselect` Whether to skip the team select screen and spawn in instantly.  
> Default: 1

> `sourcecoop_start_wait_period` The max number of seconds to wait since first player spawned in to start the map. The timer is skipped when all players enter the game.  
> Default: 15.0

> `sourcecoop_end_wait_period` The max number of seconds to wait since first player triggered a changelevel. The timer speed increases each time a new player finishes the level.  
> Default: 60.0

> `sourcecoop_end_wait_factor` Controls how much the number of finished players increases the changelevel timer speed. 1.0 means full, 0 means none (timer will run full length).  
> Default: 1.0

> `sourcecoop_end_wait_display_mode` Sets which method to show countdown. 0 is panel, 1 is hud text.  
> Default: 0

> `sourcecoop_homemap` The map to return to after finishing a campaign/map.  
> Default:

> `sourcecoop_debug` Sets debug logging options    
> Default: 0

## Always On features & fixes
These are always enabled as long as the plugin is running and consist mainly of crash-fixes and game functionality patches.

* Re-Enabled flashlight, so it can be toggled with mp_flashlight convar
* Scripted scenes now filter for all players
* Fixed a crash on Pickup_ForcePlayerToDropThisObject
* Fixed scientists NPC crash when seeing a non-friendly
* Fixed NPCs not being able to shoot with anything but the shotgun
* Fixed friendly NPCs not triggering 'player ally only' triggers
* Fixed UpdateEnemyMemory input when targeting a player
* ~~Fixed NPCs not pushing players away from their scripted path, resulting in stuckage~~
* Fixed Gargantua 'ChasePlayer' input
* Fixed Gargantua performance issues
* Fixed Ichtyosair NPC crash
* Fixed Sniper NPC server and client crash
* Fixed XenTurret NPC crash
* Multiplayer support for point_teleport
* Multiplayer support for point_viewcontrol
* Multiplayer support for player_speedmod
* Multiplayer support for point_clientcommand
* Fixed env_credits
* Fixed env_introcredits
* Prevented ai_script_conditions crash
* Fixed ai_goal_* entities
* Fixed func_rotating entity's "Bad SetLocalAngles" error

# Addons
Since not everyone may enjoy all the extra functionality this project provides, or wants to use their own solution, we have split extra functionality to their separate plugins.

* Thirdperson
> Enables thirdperson via `!thirdperson` chat command, `thirdperson` command or coop menu. Beware that for this to work, it enables cheats on the client, but not the server, so it should be relatively safe for coop setting. It also has a enable convar called `sourcecoop_thirdperson_enabled`.  
> **As of BM 1.5, using thirdperson glitches some weapon animations due to prediction, thus it's no longer recommended to use.**

* Scoring
> Gives players score for killing NPCs in the scoreboard and shows who killed who.  
> Scoring display can be individually toggled in coop menu, which is saved in cookies. The default can be set by convar `sourcecoop_killfeed_default`.

* Voting
> As the name indicates, provides specific voting functionality via coop menu and chat commands - `/skipintro`, `/changemap`, `/restartmap`. The vote map list is automatically built from available .edt config files. The list can be manually reloaded with `sc_reload_maps` or can be set to reload on mapchange with `sourcecoop_voting_autoreload 1` (this however prolongs mapchanges due to file scanning)

* Killsounds
> Plays a confirmation sound after killing a NPC.  
> Killsounds can be individually toggled in coop menu, which is saved in cookies. The default can be set by convar `sourcecoop_ks_default`.

* Difficulty
> Provides NPC difficulty scaling (damage dealt and damage received), convars:  
`sourcecoop_difficulty` Sets the difficulty - from 0 (base difficulty) and up.  
`sourcecoop_difficulty_auto` Sets automatic difficulty mode. -1 disables. 0 balances difficulty between min and max convars. Values above 0 set the difficulty increment per player, ignoring the min and max cvars.  
`sourcecoop_difficulty_auto_min` When automatic difficulty mode is set to 0, this is the difficulty at 1 player.  
`sourcecoop_difficulty_auto_max` When automatic difficulty mode is set to 0, this is the difficulty at max players.  
`sourcecoop_difficulty_announce` Toggles announcing changes in difficulty.  
`sourcecoop_difficulty_ignoredmgto` List of classnames where player->npc damage is exempt from difficulty scaling. Separated by semicolon.  
`sourcecoop_difficulty_ignoredmgfrom` List of classnames where npc->player damage is exempt from difficulty scaling. Separated by semicolon.

* Workshop manager
> Kicks players who are missing workshop maps with a custom message. Can be disabled per map in edt. Overrides net_maxfilesize.  
`sourcecoop_workshop_message` The message to display to players missing workshop maps.  
Supported placeholders: {BSPNAME}