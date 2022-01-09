Are you looking to create a multiplayer map or campaign, which is more exciting than deathmatch?  
Add any NPC, unlock missing mechanics from singleplayer and more?  
Perhaps you'd like to have your levels hosted on a server, so you don't have to play them alone.

**We've got you covered.**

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
5. Extract all downloaded archives under "Black Mesa/bms".

#### II. Create an .edt file for your map.
This will let the mod know, that it's a co-op map.
* It's easiest to start with the provided [sample](../blob/master/data/srccoop/samples/new_multiplayer_map.edt). Save it as "Black mesa/bms/maps/**_your_map_name_**.edt".
* Edit "chapter" with the name you want your map to be displayed as. If you're making a multi-chapter campaign, you may also edit "campaign".
* You can keep adding to it during the development of your map, or leave it as is.

# Developing
#### Launching the map
SourceCoop requires running in multiplayer mode. To do this, open the console and execute following:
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

## Workshop vs server hosting (Important!)
### Workshop
The workshop support for servers in Black Mesa is limited. It is possible for the server to automatically download and update its workshop items. However, it can't force players to subscribe to them. They would, if at all, attempt to very slowly download the map directly from the server. This creates an issue if the player has previously downloaded a map from the server and it has been updated on the workshop in meantime. They would be unable to play.
There are 3 possible solutions to this:
* **Discouraged!**
~~Version your map with each workshop update. Your map will still be downloaded very slowly and any content you pack inside .vpk will be lost, since only .bsp is downloaded.~~
* Rely on the workshop kicker addon we include with SourceCoop. This detects players who are missing the map and kicks them even before they begin downloading it with a custom message that server operators can customize. This allows them to point to a collection they're running that the player has to manually subscribe to.
* Do not host your map on the Workshop. This brings us to the next section...

**Advantages**: download speed, saved server bandwidth, ease of use server side, and ability to pack custom content in .VPKs.

### Server hosting
Publish your map on any website, for example [Gamebanana](https://gamebanana.com/mods/cats/5991). Server operators can then easily download the map, manually update it and host it on their own fast-download server. You must version your map for all updates you publish. You can't pack custom content inside .vpk. You must pack it inside .bsp, since only it is downloaded to players.

**Advantages**: players automatically download the map and don't have to subscribe to workshop items before connecting.