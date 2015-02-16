[SIZE=5]**A SkyBlock**[/SIZE]
![](http://dev.bukkit.org/media/images/77/296/A_Skyblock.png)

[SIZE=4]**Story**[/SIZE]
You find yourself marooned on an island in the sky with just a cow and a chest of strange items. Don't fall! [I]Moo![/I]

[SIZE=4]**Languages - just swap the locale.yml file:**[/SIZE]

* [SIZE=4]**[ATTACH=full]19548[/ATTACH] [ATTACH=full]19547[/ATTACH] English - **built-in[/SIZE]
* [SIZE=4]**[ATTACH=full]19549[/ATTACH] German - **just swap the locale.yml file with [this one here]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/locale-yml-in-german/'). [Credit - [Thomas]('http://dev.bukkit.org/profiles/ThoLav/')][/SIZE]
* [SIZE=4]**[ATTACH=full]19550[/ATTACH] Spanish - **[**l**ocale.yml file]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/locale-yml-in-spanish-es-es/') - [Credit - ElectricBump from the Limbocraft Network][/SIZE]
* [SIZE=4]**[ATTACH=full]19551[/ATTACH] Brazilian Portuguese - **[locale.yml file]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/brazilian-portuguese-locale-yml-file-pt-br/') - Credit - [ebaldino]('http://dev.bukkit.org/profiles/ebaldino/')[/SIZE]
* [SIZE=4]**[ATTACH=full]19552[/ATTACH] Polish - **[locale.yml]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/polish-locale-yml-pl-pl/') - Credit: [Akan0]('http://dev.bukkit.org/profiles/Akan0/')[/SIZE]
* [SIZE=4]**[ATTACH=full]19553[/ATTACH] Simplified Chinese - **[locale.yml]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/locale-yml-in-simplified-chinese-zh-cn/') - Credit: 千飞夏 Game ID：Miku_Snow [/SIZE]
* [SIZE=4]**[ATTACH=full]19554[/ATTACH] French - **[locale.yml]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/locale-yml-in-french-fr-fr/') - Credit: [elstringer]('http://dev.bukkit.org/profiles/elstringer/')[/SIZE]
* **[ATTACH=full]19555[/ATTACH] Korean** - [locale.yml]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/korean-locale-yml-ko-kr/') - Credit: [wolfwork]('http://dev.bukkit.org/profiles/wolfwork/')
* **[ATTACH=full]19556[/ATTACH] Turkish** - [locale file set]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/turkish-locale-files/'). Credit [lovegame52]('http://dev.bukkit.org/profiles/lovegame52/')

[SIZE=4]These files are created by volunteers and so may not be fully up to date. Please help provide corrections or updates on the linked pages!

**Features**[/SIZE]

* Turn-key skyblock - just install and you're done
* [uSkyblock converter can be found here.]('http://www.spigotmc.org/resources/uablockconverter.1256/') [IslandWorld converter here.]('http://www.spigotmc.org/resources/islandworld-to-askyblock-converter.1341/')
* Fun challenges to complete
* Highly customizable
* Minishop for players to buy items
* Customizable challenges
* Customizable biome shop
* Each player can place a Welcome Warp Sign on their island to enable other players to warp
* [Island level ranking system - based on block values]('http://dev.bukkit.org/bukkit-plugins/acidisland/pages/island-level-calculation/')
* Supports custom starter island schematics. [See here for HowTo.]('http://dev.bukkit.org/bukkit-plugins/acidisland/pages/schematics-how-to/') Or [here for a video tutorial]('http://youtu.be/IAurS45Uhy4').
* Initial chest items can be customized [See here for HowTo.]('http://dev.bukkit.org/bukkit-plugins/acidisland/pages/chest-items-how-to/')
* The Nether! Integrated in - portals link to islands. Nether spawn is protected.
* Offline players get team information on what their team mates did while they were away
* Based on my [AcidIsland plugin]('http://dev.bukkit.org/bukkit-plugins/acidisland/') - try that too if your players want another challenge!

[SIZE=5]**Set Up and Installation**[/SIZE]
[SIZE=4]**Required Plugins**[/SIZE]

* Vault -** [make sure you are running the latest version]('http://dev.bukkit.org/bukkit-plugins/vault/files/47-vault-1-4-1/')!**
* An economy of some kind, e.g. Essentials, etc. - if you have more than one world, run a multi-world economy like Miconomy or use MultiWorldMoney

[SIZE=4]**Recommended Plugins**[/SIZE]

* Essentials Spawn so you can set the spawn position
* MultiverseCore - so you can manage multiple worlds
* QuickShop or some kind of chest shop plugin to enable players to trade - which is a major point of this game
* MultiInv to manage inventories and keep them separate between worlds
* PermissionsEx to manage groups and permissions
* MultiWorldMoney to keep money separate among worlds
* [Greenhouses]('http://dev.bukkit.org/bukkit-plugins/greenhouses/') - enables players to build biome greenhouses for biome farming!

[SIZE=4]**Installation and Configuration**[/SIZE]
For upgrading, see release notes.
[LIST=1]
* Download the plugin (ASkyBlock.jar) and other mandatory plugins.
* Place into your plugins folder
* Restart your server - this will make the config.yml file
* Open the plugin/ASkyBlock folder.
* Open up config.yml and adjust how you like. You *must* set the island distance. I recommend setting it to 200 blocks.
* Start your server again
* The plugin will make a folder called ASkyBlock and two worlds ASkyBlock and ASkyBlock_nether.
* Permissions should be set by default, unless you use a permissions manager. In which case, [set up permissions]('http://dev.bukkit.org/bukkit-plugins/skyblock/pages/permissions/').
* Log in and type /island to start your island

(The next steps are optional)
[LIST=1]
* [Set up your Island Guard settings.]('http://dev.bukkit.org/bukkit-plugins/acidisland/pages/island-guard/')
* Check challenges.yml and change if you like.
* Use the new island-style nether (see config.yml)
* Set up your spawn if you'd like to use A Skyblock spawn. Go to a location quite far from other islands and type **/asadmin setspawn**. Then create an island spawn in that location. Use **/asadmin info** in that area to tell you where the spawn coordinates are.
* Install [Greenhouses]('http://dev.bukkit.org/bukkit-plugins/greenhouses/') - a sister-plugin that enables players to make biome greenhouses (glasshouses).
* Enter creative mode and build a nether portal on an island
* Go through it to the Nether
* In the nether, every player arrives at the same portal, so check that it is reasonably sane. Players will not be able to change around it so you may want to edit blocks, build bridges, etc.
* Set the Nether spawn protection radius in config.yml if required - Players cannot build or break blocks, dump lava, etc. in this area (default is probably okay)

[SIZE=4]**Admin Tips**[/SIZE]
Some recommendations to improve game play:

* Install a trading or chest shop plugin because going from one island to another is part of the fun!
* Consider allowing creeper explosions and Enderman griefing. Some of the best servers have this on and are hard, but fun.
* Note: A Skyblock has island protection options, including explosion prevention.
* Make a spawn. (Convert an island to a spawn point using /asadmin setspawn)

[SIZE=5]**Commands**[/SIZE]
[SIZE=4]**Player Commands**[/SIZE]
A Skyblock accepts the following commands that can be */island*, */as* or */is*:

* /island - generates a new island or teleports the player to their island, home location or the team island (Note this can also be set to open up the control panel GUI instead)
* /island go - teleports to the island
* /island help - shows help text
* /island cp or control panel - shows a GUI with useful commands so players do not have to type
* /island reset or restart - restarts an island. There is a cool down timer and limits on this so that players do not abuse it.
* /island level - ranks the island.
* /island level <player> - shows the island rank for another player
* /island top - shows the Top 10 islands by rank
* /island minishop or ms - displays a shop GUI with different items - admins can customize the contents and prices
* /island warps - Lists warps that are available via Welcome Warp Signs
* /island warp <name> - warps to a Welcome Warp Sign. The full name does not have to by typed in (just the first few letters)
* /island biomes - opens up the biomes GUI
* /island lock - locks/unlocks an island so visitors cannot enter it.

[SIZE=3]**Team-related Commands**[/SIZE]

* /island invite - Invite a player to join your team. You can only invite one person at a time.
* /island accept or reject - Accepts or rejects an invite. If a player has an island already and accepts, the island will be deleted.
* /island team - lists info on the team
* /island leave - leave the team - returns to spawn
* /island kick or remove <name> - only available for the island owner or leader - removes a team member. If the player is online, all their inventory will drop and they will be sent to spawn. If they are offline, they will get a message when they log in that they have been kicked.
* /island makeleader <name> - Transfers ownership to a team member. Can only be issued by the leader.

**[SIZE=4][B][SIZE=3]Coop Commands[/SIZE]**[/SIZE][/B]

* [FONT=Book Antiqua][SIZE=4]/island coop <player> - Give a player coop status (full access) to your island until you leave or expel them.[/SIZE][/FONT]
* [FONT=Book Antiqua][SIZE=4]/island expel <player> - Force a player from your island, and remove their coop status if they have it[/SIZE][/FONT]

**[SIZE=4]Challenges Commands[/SIZE]/asc**, **/c,** **/challenge**  or **/challenges** access challenge commands

* /challenge - Shows the GUI for challenges available to the player.
* /challenge complete or c - attempts to complete a challenge, or just click in the GUI

[SIZE=4]**Admin Commands**[/SIZE]
Access via **/asadmin** command:

[SIZE=3]**Console And Game Available Commands**[/SIZE]

* /is level <player> - forces a level calculation of a player's island - must be Op.
* /asadmin reload - reloads all the configuration files. Use this if you have edited the .yml files.
* /asadmin delete <player> - deletes a player's island. 100% permanent, no undo - *warning*
* /asadmin completechallenge <challengename> <player> - completes an individual challenge for a player
* /asadmin resetchallenge <challengename> <player> - resets a challenge for a player
* /asadmin resetallchallenges <player> - clears all challenges for a player
* /asadmin purge [TimeInDays] - *warning* very dangerous command. Will remove all old/unused islands where the player has not logged in for X number of days. Strongly recommend you back up the world first and run when no players are online.
* /asadmin info <player> - Displays a lot of info on a player, including their challenge completion status, their island bedrock location, etc.
* /asadmin topten - Regenerates the top ten list if it is out of sync - this runs through all player files and finds out the island levels from them. It will not recalculate island levels - this command should never need to be run. Recommend to run /is level <player> instead.
* /asadmin unregister <player> - removes the player from the island without deleting the island blocks

[SIZE=3]**Game-only command**[/SIZE]

* /asadmin register <player> - Registers the closest island to <player>. To use, go to an island and execute the command. You should never need this command.
* /asadmin setspawn - Converts the nearest island to a spawn point that has special rules and protections. Change spawn.yml to set them.
* /asadmin tp <player> - teleport to a player's island

[SIZE=4]**Permissions**
Regular players should typically be given the following:[/SIZE]

* [SIZE=4]
* askyblock.island.*


* askyblock.team.create


* askyblock.team.kick


* askyblock.team.makeleader


* askyblock.team.join
[/SIZE]

[SIZE=4]and if you want to use the control panel:[/SIZE]

* askyblock.island.controlpanel

[SIZE=4]**If island protection or commands are not working check your permissions before requesting help!**

Scroll down in the code box to see all permissions:[/SIZE]
[CODE]
permissions:
askyblock.*:
children:
askyblock.island.*:
children:
askyblock.island.create:
description: Let the player use the /island command
default: true
askyblock.island.info:
description: Let the player check their island level
default: true
askyblock.island.topten:
description: Let the player see the top ten list
default: true
askyblock.island.sethome:
description: Let the player set their island teleport point
default: true
askyblock.island.challenges:
description: Let the player use the /challenges command
default: true
askyblock.island.warp:
description: Let the player use /island warp to warp to a players island
default: true
askyblock.island.addwarp:
description: Let the player place a Welcome warp sign
default: true
askyblock.island.minishop:
description: Allows usage of the minishop
default: true
askyblock.island.controlpanel:
description: Allows usage of the island GUI
default: true
askyblock.island.biomes:
description: Allows biome changing
default: true
askyblock.island.lock:
description: Allows island locking
default: false
askyblock.island.expel:
description: Allows expelling of visitors
default: true
askyblock.team.*:
children:
askyblock.team.create:
description: Let a player invite other players to join a team
default: true
askyblock.team.kick:
description: Let a player kick other players
default: true
askyblock.team.makeleader:
description: Let a player make another player leader of the team
default: true
askyblock.team.join:
description: Let a player join another player's team
default: true
askyblock.team.vip:
description: Allows a bigger team size
default: false
askyblock.team.vip2:
description: Allows a bigger team size
default: false
askyblock.coop:
description: Allows player to use the coop command
default: false
askyblock.craft.*:
children:
askyblock.craft.enderchest:
description: Allow crafting and use of enderchests in askyblock
default: false
askyblock.mod.*:
children:
askyblock.mod.topten:
description: Let a moderator update the top ten list
default: op
askyblock.mod.info:
description: Let a moderator see info on a player
default: op
askyblock.mod.challenges:
description: Let a moderator access challenge commands
default: op
askyblock.mod.noburn:
description: Gives mod immunity to acid
default: false
askyblock.mod.clearreset:
description: Allow clearing of island reset limit
default: false
askyblock.mod.tp:
description: Allows teleport to an island
default: op
askyblock.mod.bypassprotect:
description: Allow moderator to bypass island protection
default: op
askyblock.mod.setbiome:
description: Allows setting player island biomes
default: op
askyblock.admin.*:
children:
askyblock.admin.reload:
description: Reload the config.yml
default: op
askyblock.admin.delete:
description: Let a player completely remove a player (including island)
default: op
askyblock.admin.deleteisland:
description: Let a player completely remove the island the player is on
default: op
askyblock.admin.register:
description: Let a player register the nearest island to another player.
default: op
askyblock.admin.unregister:
description: Removes a player from an island without deleting the island blocks.
default: op
askyblock.admin.purge:
description: Let a player purge old islands.
default: op
askyblock.admin.noburn:
description: Gives admin immunity to acid
default: false
askyblock.admin.setspawn:
description: Allows use of spawn tools
default: op
askyblock.admin.setrange:
description: Allows setting of island protection range
default: op
[/CODE]
[SIZE=4]**Welcome Warp Signs**[/SIZE]
Welcome Warp Signs are an easy way for players to make warps. Each player can generate only one warp. They create a warp by placing a sign with the first line [WELCOME] on it. If the warp creation is successful, that line will become green. If there is a problem, it will become red.

**[If you want Welcome Warp Signs for other worlds or just as a stand alone plugin - [download it here]('http://dev.bukkit.org/bukkit-plugins/welcome-warp-signs/')]**

Warps are listed under** /island warps **and are the player's name. Players can warp by typing /island warp <name of warp>.

To destroy or remove a warp, the player should destroy or remove the sign.

The other lines on the sign can say anything the player wants.

The safety of a warp is checked to a certain extent, but it's possible for players to create traps with warp signs. This may or may not be okay with the server admin, but can be interpreted as being part of the game.

**[SIZE=5]Developer API[/SIZE]
[Java docs are here]('http://tastybento.github.io/askyblock/').**

[SIZE=5]**To Do**[/SIZE]

* [See the list here and vote!]('http://dev.bukkit.org/bukkit-plugins/skyblock/tickets/?type=e')

[SIZE=5]**Stats Disclosure**[/SIZE]
This plugin utilizes a plugin metrics system, which means that the following information is collected and sent to mcstats.org:


* A unique identifier
* The server's version of Java
* Whether the server is in offline or online mode
* The plugin's version
* The server's version
* The OS version/name and architecture
* The core count for the CPU
* The number of players online
* The Metrics version

Visit mcstats.org if you would like to learn more about the stats collected. **Go into /plugins/PluginMetrics/config.yml to disable stat collecting if you wish.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)]('https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=TYZJLMPX4U42Y')**

[SIZE=5]**Problems or New Feature Ideas?**[/SIZE]
[Please check here]('http://dev.bukkit.org/bukkit-plugins/skyblock/tickets/') to see if this problem or idea is already posted. If not, [post a ticket here]('http://dev.bukkit.org/bukkit-plugins/skyblock/create-ticket/') so it can be tracked.