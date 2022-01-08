#### I. Install SourceCoop in your game directory. 
This step guide is same as guide [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2200247356). The only difference is, you'll be using your game instead of a dedicated server.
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
This will let the mod know, that it's a coop map. It's easiest to start with the provided [sample](../blob/master/data/srccoop/samples/new_multiplayer_map.edt).
You can keep adding to it during the development of your map, or leave it as is.

#### III. Pack the .edt file to your .bsp file.
Once you are ready to publish the map, pack the .edt file in. We recommend Compile Pal, it's an amazing tool that can compile your map as a bonus, and much more. A quick start guide for Compile Pal could be found [here](https://github.com/ruarai/CompilePal/blob/master/Guides/QuickStart.md).
Below is a step guide for packing an .edt file to a .bsp file:
1. Click "ADD MAP" button and choose your map's .vmf.
2. Choose "Normal" preset at the preset selector column. You can use any other preset depending on your needs.
3. Click "ADD" button at the process selector and choose "PACK" by double-clicking it.
4. Now choose "PACK" at the process selector and click "Add" button at parameters box.
5. Choose "Include" by double-clicking it. This parameter will be added to "PACK" parameters box.
6. Click "..." button at "VALUE" column of "Include" parameter. Choose your .edt file. NOTE: Your .edt file should be under "Black Mesa\bms\maps". DO NOT put here your .vmf file or you will not get packed .bsp file.
7. Click "Compile" button at Compile Pal bottom right corner. After compilation is finished, you can find your packed .bsp file at "Black Mesa\bms\maps".

#### IV. Check that you done packing right
1. Remove or move the .edt file from "Black Mesa\bms\maps".
2. Start Black Mesa server (Multiplayer -> Host -> Launch) with any deathmatch map.
3. After server started, open console and write "map <your_map_name>".
If your map started in Source Coop mode, everything is fine. If your map started in Black Mesa deathmatch mode, then you might done something incorrect.