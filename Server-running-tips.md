## General configuration recommendations
#### bms/cfg/server.cfg
```
// provides lag-free noblock, shows teammates as friendly
// and puts an arrow above their head (srccoop handles team switching)
mp_teamplay 1

// set 1 if you hate your friends
mp_friendlyfire 0

// setting 1 disables sprinting
sv_always_run 0

// disables map timelimit
mp_timelimit 0

// prevents the match from ending when a player has a high enough score
mp_fraglimit 0

// changes maps in empty server
mp_mapcycle_empty_timeout_seconds 3600

// Uncomment to loop back to the first map after finishing a campaign
// Leave commented to use nextmap (mapcycle) instead
// sourcecoop_homemap "bm_c0a0a"

rcon_password "" // disable rcon
sv_tags "custom, coop, sourcecoop"
sv_cheats 0
sv_alltalk 1

```
#### bms/cfg/mapcycle.txt 
Add first map of each campaign to the mapcycle.  
E.g. for the official campaign: `bm_c0a0a`

## Workshop
Adding workshop content is relatively easy. Of course, you can't add everything. Each map has to be supported by SourceCoop or have support built-in.

* [Officially supported maps](https://steamcommunity.com/sharedfiles/filedetails/?id=2375865650)
* [[Additional information about workshop in Black Mesa|Authoring-maps-for-SourceCoop#workshop]]
### Workshop guide
- If using linux, first copy steamclient.so from steamcmd/linux32 to your server's bin folder. Backup in case.
1. Create `subscribed_file_ids.txt` under `<server>/bms`.
2. Add a workshop item id per line. It is part of the url when viewing the workshop. Unfurtunately, collections are not supported.
3. Restart your server. You should see each item begin downloading or updating.

> For troubleshooting, Steam saves its own logs. If using [LinuxGSM](https://linuxgsm.com/servers/bmdmserver/), this would be under `/home/bmdmserver/.local/share/Steam/logs/workshop_log.txt`

> Downloaded VPKs are saved in `<server>/bms/addons/content/<App Id>/<Workshop Id>/`

> Need to find the map name if not provided by the author? Try `maps *`  or use GCFScape to look inside the VPK.

> Workshop maps won't be available for menu voting until first map change or `sc_reload_maps` is issued (depending on your configuration). Additionally, any maps with embedded SourceCoop configs need to be launched manually once, in order to be cached.

## Third party plugins
We recommend the following plugins to run alongside SourceCoop.
* [Crashed Map Recovery](https://forums.alliedmods.net/showthread.php?p=889196)
* [Connect Announce](https://forums.alliedmods.net/showthread.php?t=77306)
* [[BM] Spectator list](https://forums.alliedmods.net/showthread.php?p=2727987)
* [[BMS] fix mp_timelimit](https://forums.alliedmods.net/showthread.php?t=305226)
* [ModelChooser](https://github.com/Alienmario/ModelChooser)
* [Player-Teleport (sm_goto, sm_bring)](https://forums.alliedmods.net/showthread.php?p=1042766)