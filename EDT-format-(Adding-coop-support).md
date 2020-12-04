## EDT format
The edt file format is inspired by Synergy, but is not compatible.
It allows to flexibly change/add/remove maps's entities as well as setup convars, equipment and checkpoints.
It uses Valve's keyvalues syntax and can inherit properties from parent configs.

### Features
* Checkpoint system
* Advanced entity editing system
* Conditional editing with the ability to read engine globals
* Delayed mapchange and delayed map start system
* Console commands/convars
* Support for various map intros

### Adding coop support
To enable coop mode on desired map, an edt file for it needs to be created first.
EDT files are searched at specific locations in this order:
1. sourcemod/data/srccoop/mapname.edt
2. maps/mapname.edt (This location can also be loaded from inside the bsp, therefore enabling embedded configs)

To be detailed..

### Tips
- Match entities by targetname and/or classname, use hammerid as last resort (although it is in many cases unavoidable)
- Put spawn points on the floor (in hammer place info_target for getting position, in game use cl_showpos 1). Players must touch spawn items on the first frame of first teleport, if there are any to pick up.
- Use correct base class for new configs, put repetitive properties in base class
- Use "flags" block for modifying spawnflags when you only want to toggle some flags

## Dumping map entities
The entity list for current map can be dumped to a file with `sc_dump`.