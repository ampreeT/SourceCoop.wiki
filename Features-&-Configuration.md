The plugin's features are arranged in one of 2 categories - `COOP Mode` and `Always on`.

## COOP Mode features
These are only enabled on coop maps (e.g. maps that have an edt file) and as long as `sourcecoop_enabled` convar is set to 1.

* Re-Enabled prop pickup
* Re-Enabled sprinting with viewmodel animations
* Re-Enabled physics for pickup items/weapons
* Prevented a crash caused by round restarts
* Blocked multiplayer announcer VO
* Automatic reset of global states when map change is triggered externally
* Snark nests can only explode once
* Fixed and enhanced changelevel triggers
* Disabled player spawned canister drops
* Disabled default multiplayer spawn equipment

#### Togglable coop features

These features can additionally be toggled with a command. The syntax is `sourcecoop_ft <FEATURE> <1/0>`. A collection of these commands can simply be put in server.cfg to load on each mapchange.

> `ALLOW_FLASHLIGHT` Re-Enables flashlight.  
> Default: ON

> `FIRSTPERSON_DEATHCAM` Re-Enables first person death camera.  
> Default: ON

> `HEV_SOUNDS` Re-Enables HEV sounds  
> Default: ON

> `INSTANCE_ITEMS` Instances pickup items and weapons for each player. They disappear once picked up, and 'respawn' along with the player.  
> Default: OFF, but enabled for Black Mesa campaign via EDT.

> `NO_TELEFRAGGING` Prevents teleporting props and players from slaying other players.  
> Default: ON

> `NO_FRIENDLYFIRE` Prevents player-player friendly fire.  
> Default: ON

> `NOBLOCK` Prevents player-player collisions. (Needs mp_teamplay 1 for smoothness)  
> Default: ON

> `SHOW_WELCOME_MESSAGE` Shows players a greeting message with basic plugin info.  
> Default: ON

#### Convar based coop features
These can be modified in server.cfg as well.
> `sourcecoop_respawntime` Set player respawn time in seconds. (Cannot be used to extend respawn time).  
> Default: 2.0

> `sourcecoop_team` Sets which team to use in TDM mode. Valid values are "marines" or "scientist". Any other values will assume the server will handle it (not recommended).  
> Default: scientist

> `sourcecoop_start_wait_period` The max number of seconds to wait since first player spawned in to start the map. The timer is skipped when all players enter the game.  
> Default: 15.0

> `sourcecoop_end_wait_period` The max number of seconds to wait since first player triggered a changelevel. The timer speed increases each time a new player finishes the level.  
> Default: 60.0

> `sourcecoop_end_wait_factor` Controls how much the number of finished players increases the changelevel timer speed. 1.0 means full, 0 means none (timer will run full length).  
> Default: 1.0

## Always On features & fixes
These are always enabled as long as the plugin is running. They consist mainly of crashfixes and game functionality patches.

* Scripted scenes now filter for all players
* Fixed a crash on Pickup_ForcePlayerToDropThisObject
* Fixed scientists NPC crash when seeing a non-friendly
* Fixed NPCs not being able to shoot with anything but the shotgun
* Fixed friendly NPCs not triggering 'player ally only' triggers
* Fixed UpdateEnemyMemory input when targeting a player
* Fixed NPCs not pushing players away from their scripted path, resulting in stuckage
* Fixed Gargantua NPC 'ChasePlayer' input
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

## Addon features
Addons and their configuration are described in the [addons page](https://github.com/ampreeT/SourceCoop/wiki/Addons).