The plugin arranges each feature in one of 2 categories - `Always on` or `COOP Mode`.

## Always On features
These are always enabled as long as the plugin is running. They consist of crash/non-interfering fixes.

* Fixed a crash on Pickup_ForcePlayerToDropThisObject


## COOP Mode features
These are enabled as long as `sourcecoop_enabled` convar is set to 1, and the current map is coop (e.g. maps that have an edt file).

#### Non-Togglable coop features
* Prop pickup
* Sprinting with viewmodel animations
* HEV sounds

#### Togglable coop features

These features can be toggled with a command. The syntax is `sourcecoop_ft <FEATURE> <1/0>`. A collection of these commands can simply be put in server.cfg to load every time.

> `ALLOW_FLASHLIGHT` Re-Enables flashlight  
> Default: ON

> `FIRSTPERSON_DEATHCAM` Re-Enables first person death camera  
> Default: ON

> `INSTANCE_ITEMS` Instances pickup items and weapons for each player. They don't respawn once picked up, until after the player has respawned.  
> Default: OFF, but enabled for Black Mesa campaign via EDT.

> `DISABLE_TELEFRAGGING` Prevents teleporting props and players from slaying other players.  
> Default: ON

> `NO_FRIENDLYFIRE` Prevents player-player friendly fire.  
> Default: ON

> `NOBLOCK` Prevents player-player collisions (Needs mp_teamplay 1 for smoothness)  
> Default: ON

#### Coop features editable by convars
* Respawn time -> `sourcecoop_respawntime`
* Forced team in teamplay -> `sourcecoop_team`