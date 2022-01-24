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

## General information
### Structure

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

### Regex
By putting a value between forward slashes, you can create a regex match. This uses sourcemod's internal regex extension, that is PCRE.
This is supported in most properties that match some value.

**Examples:**
| Regex | Description |
|-------|-------------|
| "/^(suit\|weapons\|ammo)$/" | Matches the values "suit", "weapon" or "ammo" |
| "/^snds_conveyors/" | Matches all values starting with "snds_conveyors" |
| "/.*/" | Matches all possible values |

Go to [regex101.com](https://regex101.com/) to test and build your regexes.

### Conditions
Conditions allow to selectively parse sub-elements by testing the given condition against known states.
The #else block is optional.

**Basic - all conditions must be true:**
```
#if
{
	"condition1" "expected value"
	"condition2" "expected value"
	...
	
	#then
	{
		...
	}
	#else
	{
		...
	}
}
```
**At least 1 condition must be true:**
```
#if
{
	#any
	{
		"condition1" "expected value"
		"condition2" "expected value"
	}
	#then
	{
		...
	}
	#else
	{
		...
	}
}
```
**Mixing and nesting is possible - either condition 1 or both 2 and 3 must be true:**
```
#if
{
	#any
	{
		"condition1" "value"
		#all
		{
			"condition2" "value"
			"condition3" "value"
		}
	}
	#then
	{
		...
	}
	#else
	{
		...
	}
}
```

**Conditions:**
| Condition | Description |
|-----------|-------------|
| globalstate | Tests whether the given engine global state is currently active |
| prevmap | Tests for the name of previous map |
| os | Tests the server operating system - `linux` or `windows`

To negate the condition, add `!` in front of it.

When a condition is not found, the "define" list is searched. If the condition is not even found in defines, the result will be false.

## Sections
### Config

| Property | Plugin | Type | Description | Repeatable | Regex |
|----------|--------|------|-------------|:----------:|:-----:|
| campaign | voting | str | The campaing, used as first category for map voting. |
| chapter | voting | str | The chapter, used as second category for map voting.|
| nextmap | core | str | Tells the mod which trigger_changelevel entities are allowed by comparing their map name with this value. Depending on the transitions in the map, can be specified to prevent players from backtracking. | ✔️ | ✔️
| intro_type | core | str |  Used together with delayed entity outputs. `"freeze"` freezes players in place until everyone connects or the startup timer runs out, `"none"` - players walk around freely and `"fade"` - same as freeze but fades from black.
| voting_skip_to | voting | str | If this is an intro map, set the map a successful skip vote will change to. |
| voting_skip_autostart | voting | bool | If this is an intro map, whether to start a skip vote automatically. |
| allow_server_download | workshop manager | bool | `1` to use direct server download for workshop maps. Not recommended - see "Authoring maps for SourceCoop". |

### Config➡️Features

Sets up enabled plugin [features](Features-&-Configuration) for the map. Usually defaulted in base configs.

**Example - disable first person death camera:**
```
"features"
{
	"FIRSTPERSON_DEATHCAM" "0"
}
```

### Config➡️Define

Sets up defines, which consist of a name and value (like convars). Usually setup in base configs and overridden in map config to simplify the configuration between the two.
For example, the base config can do a specific action, only if the define is set to 1. The map config can override the define to 0 to prevent the action.

**Example - base/pizza_base.edt:**
```
"define"
{
	"all_is_pizza" "1"
}
"entity_base_pizza"
{
	#if
	{
		"all_is_pizza" "1"
	}
	#then
	{
		"modify"
		{
			"model" "/.*/"
			"set"
			{
				"model" "models/props_junk/interdimensional_pizza.mdl"
			}
		}
	}
}
```

**melon_map.edt:**
```
"define"
{
	"all_is_pizza" "0"
}
```

### Config➡️Console
Lets you setup server console variables (convars) for the map. They are loaded before any server configs and will be reverted to their default value after the map ends.

**Example - enable item spawn effects:**
```
"console"
{
	"sv_mp_spawneffect_item" "1"
}
```

### Config➡️Equipment
Sets up the state and items players spawn with.

**Example - Spawn with crowbar, mp5, 70 hp and 15 suit:**
```
"equipment"
{
	"item" "item_weapon_crowbar"
	"item" "item_weapon_mp5"
	"item" "item_suit"
	"health" "70"
	"armor" "15"
}
```

**Example - Import equipment from the map:**
```
"equipment"
{
	"lookup"
	{
		"targetname" "items_at_start"
	}
}
```

### Config➡️Entity
### Config➡️Checkpoint