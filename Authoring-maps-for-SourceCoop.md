# Getting started
#### I. Install SourceCoop in your game directory. 
The steps are identical to a typical installation on a [server](https://steamcommunity.com/sharedfiles/filedetails/?id=2200247356). The only difference is, you'll be using your game instead.
1. Download build 1133 of Metamod:Source.
Direct Link:
[Windows](https://mms.alliedmods.net/mmsdrop/1.11/mmsource-1.11.0-git1133-windows.zip) | [Linux](https://mms.alliedmods.net/mmsdrop/1.11/mmsource-1.11.0-git1133-linux.tar.gz)
2. Download build 6608 of Sourcemod.
Direct Link:
[Windows](https://sm.alliedmods.net/smdrop/1.11/sourcemod-1.11.0-git6608-windows.zip) | [Linux](https://sm.alliedmods.net/smdrop/1.11/sourcemod-1.11.0-git6608-linux.tar.gz)
3. Download build detours15-sm110 of DHooks-detours.
[Direct Link](https://github.com/peace-maker/DHooks2/releases/download/v2.2.0-detours15/dhooks-2.2.0-detours15-sm110.zip)
4. Download [SourceCoop](https://github.com/ampreeT/SourceCoop/releases/latest)
5. Extract all downloaded archives under "Black Mesa\bms".

#### II. Create an .edt file for your map.
This will let the mod know, that it's a coop map.
* It's easiest to start with the provided [sample](../blob/master/data/srccoop/samples/new_multiplayer_map.edt).
* Save it as "Black mesa/bms/maps/**_your_map_name_**.edt".
* Edit "chapter" with the name you want your map to be displayed as. If you're making a multi-chapter campaign, you may also edit "campaign".
* You can keep adding to it during the development of your map, or leave it as is.

# Developing
#### Launching the map
SourceCoop requires running in multiplayer mode. To do this open the console and execute following:
* `disconnect` - will stop any background maps so we're allowed to change maxplayers
* `maxplayers 2` - tells the game to start maps in multiplayer mode
* `map <your_map_name>` - starts the map

You may also add `maxplayers 2` to your game configs, so you don't have to do this repeatedly.

# Publishing
#### III. Pack the .edt file to your .bsp file.
Once you are ready to publish the map, pack the .edt file in. We recommend [Compile Pal](https://github.com/ruarai/CompilePal), it's an amazing tool that can compile your map as a bonus, and much more.

Below is a guide for packing an .edt file to a .bsp file:
1. Click "ADD MAP" button and choose your map's .vmf.
2. Choose "Normal" preset at the preset selector column. You can use any other preset depending on your needs.
3. Click "ADD" button at the process selector and choose "PACK" by double-clicking it.
4. Now choose "PACK" at the process selector and click "Add" button at parameters box.
5. Choose "Include" by double-clicking it. This parameter will be added to "PACK" parameters box.
6. Click "..." button at "VALUE" column of "Include" parameter. Choose your .edt file. NOTE: Your .edt file should be under "Black Mesa\bms\maps". DO NOT put here your .vmf file or you will not get packed .bsp file.
7. Click "Compile" button at Compile Pal bottom right corner. After compilation is finished, you can find your packed .bsp file at "Black Mesa\bms\maps".

#### IV. Check that you've packed it right
Remove or move the .edt file from "Black Mesa\bms\maps" and start the map normally.

If your map has started and you see SourceCoop messages in chat or console, everything is fine. Otherwise, you might have done something incorrectly.