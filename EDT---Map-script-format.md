## EDT format
Our edt file format takes some inspiration from Synergy, however, has been built from the ground up specifically for the needs of this project.
It allows to configure a map with co-op related settings as well as do some significant modifications to it.
It uses Valve's keyvalues syntax which can inherit properties from parent configs.

### Features
* Checkpoint system
* Equipment system
* Advanced entity editing system
* Conditions (if-then-else)
* Regex matching
* Delayed mapchange and delayed map start support
* Support for various map intros
* Setup convars, plugin features and more

### Adding coop support
To enable coop mode on desired map, an edt file for it needs to be created first.
EDT files are searched at specific locations in this order:
1. sourcemod/data/srccoop/mapname.edt
2. maps/mapname.edt (This location can also be loaded from inside the bsp, therefore enabling embedded configs)

> If you're adding a new edt, it's recommended to start with the included samples.

### Tips
- Match entities by targetname and/or classname, use hammerid as last resort (although it is in many cases unavoidable)
- Put spawn points on the floor. Most point entities in hammer won't show correct origin, this can be circumvented by placing a info_target. To get your position in-game, use cl_showpos 1.
- Use correct base for new configs and put repetitive functionality in a upper base config
- Use "flags" block for modifying spawnflags when you only want to toggle some flags

### Dumping map entities
The entity list for current map can be dumped to a file with `sc_dump`.

# Full documentation

## Structure
```
#base "..."

"config"
{
	"param1" "value"
	"param2" "another value"
	// ..etc.. (this is a comment)
	
	"features"
	{}
	"define"
	{}	
	"console"
	{}
	"equipment"
	{}
	"entity"
	{}
	"checkpoint"
	{}
}
```
* #base optionally specifies the parent config to inherit values from. The path is relative to the current file. Think of it as copying elements from the parent to this file, with this file taking precedence if property names clash. Multiple levels of nesting are allowed.
* config is the root element and is required. It can contain properties and other sub-elements.
* elements inside config are optional
## Regex
..

## Conditions
..

## Config

| Property | Plugin | Type | Description | Repeatable | Regex |
|----------|--------|------|-------------|:----------:|:-----:|
| campaign | voting | str | The campaing, used as first category for map voting. |
| chapter | voting | str | The chapter, used as second category for map voting.|
| nextmap | core | str | Tells the mod which trigger_changelevel entities are allowed by comparing their map name with this value. Depending on the transitions in the map, can be specified to prevent players from backtracking. | ✔️ | ✔️
| intro_type | core | str |  Used together with delayed entity outputs. `"freeze"` freezes players in place until everyone connects or the startup timer runs out, `"none"` - players walk around freely and `"fade"` - same as freeze but fades from black.
| voting_skip_to | voting | str | If this is an intro map, set the map a successful skip vote will change to. |
| voting_skip_autostart | voting | bool | If this is an intro map, whether to start a skip vote automatically. |
| allow_server_download | workshop manager | bool | `1` to use direct server download for workshop maps. Not recommended - see "Authoring maps for SourceCoop". |

## Config➡️Features
## Config➡️Defines
## Config➡️Console
## Config➡️Equipment
## Config➡️Entity
## Config➡️Checkpoint