# General configuration recommendations
- Setting convar __mp_teamplay__ to __1__ will provide lag-free noblock
- Setting convar __sv_always_run__ to __1__ will avoid glitchy sprinting weapon animations
# Workshop
Adding workshop content is relatively easy. Of course, you can't add everything. Each map has to be supported by SourceCoop or have support built-in.

* [Officially supported maps](https://steamcommunity.com/sharedfiles/filedetails/?id=2375865650)

### Guide
> On linux, first copy steamclient.so from steamcmd/linux32 to your server's bin folder. Backup in case.
1. Create subscribed_file_ids.txt under \<server\>/bms.
2. Add a workshop item id per line. It is part of the url when viewing the workshop.
3. Restart your server. You should see each item begin downloading or updating.

> For troubleshooting, Steam saves its own logs. If using [LinuxGSM](https://linuxgsm.com/servers/bmdmserver/), this would be under `/home/bmdmserver/.local/share/Steam/logs/workshop_log.txt`

Additional information about workshop in Black Mesa is [here](../Authoring-maps-for-SourceCoop#workshop-vs-server-hosting-important).
# Third party plugins
We recommend the following plugins to run alongside SourceCoop.
* [Crashed Map Recovery](https://forums.alliedmods.net/showthread.php?p=889196)
* [Connect Announce](https://forums.alliedmods.net/showthread.php?t=77306)
* [BM Spectator list](https://forums.alliedmods.net/showthread.php?p=2727987)