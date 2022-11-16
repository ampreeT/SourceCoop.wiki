### Prerequisites
* The game's 'Dedicated server' installed (directly via Steam or SteamCMD).
* Recommended versions of Metamod:Source and Sourcemod installed.

## Using Visual Studio Code (recommended)
* Install [VSCode](https://code.visualstudio.com/)
* Clone or fork SourceCoop and open it as a folder
* Manually copy `gamecontent_*` contents to your server's game root directory (where gameinfo.txt is located).
* Manually copy `configs`, `data`, and `gamedata` over to your Sourcemod directory.
* Install SourcePawn by Sarrus extension from the marketplace
* Edit the extension settings
  * Sourcepawn: Output Directory Path  
  _Example:_ `...\Black Mesa Dedicated Server\bms\addons\sourcemod\plugins/`
  * Sourcepawn: Sourcemod Home  
  _Example:_ `...\Black Mesa Dedicated Server\bms\addons\sourcemod\scripting\include`
  * Sourcepawn: Spcomp Path  
  _Example:_ `...\Black Mesa Dedicated Server\bms\addons\sourcemod\scripting\spcomp.exe`
* Right click srccoop.sp and set it as main.
* Happy developing!

***

Sourcemod docs: https://wiki.alliedmods.net/Category:SourceMod_Scripting  
Sourcemod API reference: https://sm.alliedmods.net/new-api/  
Additional resources: https://forums.alliedmods.net/showthread.php?t=321089  
Plugin AutoReload: https://forums.alliedmods.net/showthread.php?t=322045