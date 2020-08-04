## How to install
- Install latest dev build of [metamod](https://www.sourcemm.net/downloads.php?branch=dev). (Tested with build 1130) - On linux you may have to delete metamod's 64bit files.
- Install latest dev build of [sourcemod](https://www.sourcemod.net/downloads.php?branch=dev). (Tested with build 6562)
- Install latest [DHooks with detour support](https://github.com/peace-maker/DHooks2/releases) extension.
- Download and copy folders from this repository into your sourcemod directory.

At this point you can jump in and play supported maps in coop.

Currently, almost all Earthbound levels are playable. Xen will be ported _SOON_.

### Server settings recommendations

Playing with mp_teamplay 1 is recommended as this allows lag-free noblock.

No extra configuration is required.

## Customizing
The following convars are available:
- sourcecoop_enabled - Sets if coop is enabled on coop maps
- sourcecoop_show_welcome_msg - Should the plugin greet players?
- sourcecoop_team - Sets which team to use in TDM mode. Valid values are [marines] or [scientist]. Setting anything else will not manage teams.
- sourcecoop_respawntime - Sets player respawn time in seconds. (This can only be used for making respawn times quicker, not longer)
- sourcecoop_start_wait_period - The max number of seconds to wait since first player spawned in to start the map. The timer is skipped when all players enter the game.
- sourcecoop_end_wait_period - The max number of seconds to wait since first player triggered a changelevel. The timer speed increases each time a new player finishes the level.
- sourcecoop_end_wait_factor - Controls how much the number of finished players increases the changelevel timer speed. 1.0 means full, 0 means none (timer will run full length).
- sourcecoop_debug - Sets debug logging options
