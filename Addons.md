# Addons
Since not everyone may like all the extra functionality this project provides, or wants to do their own solution, we have split non-critical features to their separate plugins.

* Thirdperson
> Enables thirdperson via `!thirdperson` chat command, `thirdperson` command or coop menu. Beware that for this to work, it enables cheats on the client, but not the server, so it should be relatively safe for coop setting. Also has a enable cvar called `sourcecoop_thirdperson_enabled`.
* Scoring
> Gives players score for killing NPCs in the scoreboard and shows who killed who.
* SkipIntroVote
> As the name indicates, adds a `!skipintro` chat command that launches a vote for skipping the Inbound chapter.
* Killsounds
> Plays a confirmation sound after killing a NPC. Players can individually toggle this in coop menu.
* Difficulty
> Provides NPC difficulty scaling (damage dealt and damage received), convars:  
`sourcecoop_difficulty` Sets the difficulty - from 0 (base difficulty) and infinitely up.  
`sourcecoop_difficulty_auto` Toggles dynamically changing difficulty level based on number of players.  
`sourcecoop_difficulty_auto_min` When automatic difficulty is enabled, this is the difficulty at 1 player.  
`sourcecoop_difficulty_auto_max` When automatic difficulty is enabled, this is the difficulty at max players.  
`sourcecoop_difficulty_announce` Toggles announcing changes in difficulty.  
`sourcecoop_difficulty_ignoredmgto` List of classnames where player->npc damage is exempt from difficulty scaling. Separated by semicolon.  
`sourcecoop_difficulty_ignoredmgfrom` List of classnames where npc->player damage is exempt from difficulty scaling. Separated by semicolon.

# Third party addons
We recommend the following plugins to run alongside SourceCoop.
* [Crashed Map Recovery](https://forums.alliedmods.net/showthread.php?p=889196)
* [Connect Announce](https://forums.alliedmods.net/showthread.php?t=77306)
* [BM Spectator list](https://forums.alliedmods.net/showthread.php?p=2727987)