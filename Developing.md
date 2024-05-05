### Prerequisites
* The game's 'Dedicated server' installed (directly via Steam or SteamCMD).
* Recommended versions of Metamod:Source and Sourcemod installed.

## Setting up SourceCoop
* Grab the latest development build from Github Actions tab.
* Install it normally as you would a regular SourceCoop release (extract in the folder where gameinfo.txt is).
* This ensures you get all the required files in the correct places.

## Editing source code using Visual Studio Code (recommended)
* Install [VSCode](https://code.visualstudio.com/)
* Clone or fork SourceCoop and open it as a folder in VSCode
* Optionally add you server as a folder in your workspace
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

## Tips
The game you are compiling for is set via SRCCOOP_* defines. The default is SRCCOOP_BLACKMESA.

See scripting\include\srccoop.inc for how this is setup.

In VSCode you can edit the compiler arguments in your .code-workspace like so:
```
{
	"settings": {
		"sourcepawn.compilerArguments": [
			// "NO_DEBUG=1",
			"SRCCOOP_HL2DM=1",
			"-O2",
			"-v2"
		]
	}
}
```

***

Sourcemod docs: https://wiki.alliedmods.net/Category:SourceMod_Scripting  
Sourcemod API reference: https://sm.alliedmods.net/new-api/  
Additional resources: https://forums.alliedmods.net/showthread.php?t=321089  
Plugin AutoReload: https://forums.alliedmods.net/showthread.php?t=322045