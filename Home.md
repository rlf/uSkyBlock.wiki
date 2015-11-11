![uSkyblock-Revived](http://i.imgur.com/ayEiaCi.jpg|uSkyblock-revived)


### Welcome to uSkyBlock-Revived

After months of inactivity we're finaly back on track with updating uSkyblock. 
Unfortunatelly this will mostly without the former developer Talabrek. 
I would like to thank Talabrek for making this fantastic plugin and his blessing that we can continue this.

### What is uSkyblock

uSkyblock is a surviving game that transport you to a small island in mid-air. You need to try and survive with the minimum resources. <br>
You can with the few given items create a cobblestone generator which you can then use to expand your island. <br>
By doing the challenges (command /challenges or /c) you can earn Items, Money, XP and Special permissions. Some of these items you earn are needed to complete the next challenges. <br>
You can play alone or you can invite your friends to build together on your island. <br>
You can set a warp (/is warp [playername] to show off what you have done on your island. This can be turned on or off at the GUI.<br>
You can set your own biome (/is biome [biomename]).<br>

In Talabrek's version there were a lot of questions about the Chest and Ender_Chest in the GUI. This feature is now made optional and can be removed if needed. However I have made an example set (wich can be downloaded from our Wiki page [[3rd party plugins|The-use-of-3rd-party-plugins]]) to use to the full extent. 

![GUI](http://i.imgur.com/GZ01Pf6.png?2)    ![The Shop GIU](http://i.imgur.com/YJgXu7F.png?3)


### What are our plans

* We hope to update uSkyblock frequently to ensure that it will be compatible with the latest Craftbukkit/Spigot.
* Adding new features or recoding the older ones
* Making it more efficient
* And many more to come


### What's new

* We have updated to CraftBukkit/Spigot 1.8.<br>
Servers running CraftBukkit/Spigot 1.7.XX.  are still supported (only with the use of Vault v1.4.1), but there is limited help for it.
* The old default protection has been deleted and WorldGuard has been made the main protection.<br>
With WorldGuard we could set some default flag to insure a better protection.
* Added more challenges and custom challenges are now better supported.<br>
The challenge GUI has now pages to add more custom challenges.
* Island ranking system has now pages **/is top [number]**.
* An overhaul how the island are created and restarted which made it more robust.


### Installation

Just place the .jar in your plugins directory and (re)start the server. The skyblock world, config, and all other files are automatically generated.
 
Required for 1.8 server:
* Craftbukkit 1.8 or Spigot 1.8
* uSkyblock v2.3-XX

Required dependencies are:
* WorldEdit v6.xx (get it [here](http://dev.bukkit.org/bukkit-plugins/worldedit/files/61-world-edit-6-1-up-to-mc-1-8-7/))
* WorldGuard v6.xx (get it [here](http://dev.bukkit.org/bukkit-plugins/worldguard/files/46-world-guard-6-1/))
* Vault v1.5.x (get it [here](http://dev.bukkit.org/bukkit-plugins/vault/files/50-vault-1-5-3/))

Soft dependencies are:
* Multiverse-Core (get it [here](http://ci.onarandombox.com/job/Multiverse-Core/))
* Multiverse-NetherPortals (get it [here](http://ci.onarandombox.com/job/Multiverse-NetherPortals/))
* Chest Commands GUI (get it [here](http://dev.bukkit.org/bukkit-plugins/chest-commands/files/47-chest-commands-v3-0-8/))

***

Required for 1.7.9/10 server:
* craftbukkit 1.7.9/10 or Spigot 1.7.9/10
* uSkyblock v2.3-XX

Required dependencies are:
* WorldEdit v6.xx (get it [here](http://dev.bukkit.org/bukkit-plugins/worldedit/files/61-world-edit-6-1-up-to-mc-1-8-7/))
* WorldGuard v6.xx (get it [here](http://dev.bukkit.org/bukkit-plugins/worldguard/files/46-world-guard-6-1/))
* Vault v1.4.1 (get it [here](http://dev.bukkit.org/bukkit-plugins/vault/files/47-vault-1-4-1/))


Soft dependencies are the same as the 1.8 version.<br>
The use of older WorldEdit or WorldGuard (v5) will not be supported by us but still work with uSkyblock.

### How to post an issue

Posting an issue is for us a way to communicate with our users.<br>
All these issue's are taken seriously and checked over and over and then tested again. Due to all different kinds of environments this is a very consuming task for us and we like to ask you to include some information to make our work a bit easier.
To assess these issue's we need the following basic information to start with:
* server version (Craftbukkit/Spigot)
* uSkyblock version
* WorldEdit version
* WorldGuard version
* Vault
* Multiverse-Core

Optional: The startup log
* When posting log files we would recommend using [pastebin](http://pastebin.com/) (it's free) to keep the forums a bit clear from long posts.

To make everybody's life easier we added the command **/usb version** (from version v2.2-HF1) which will give you all the info we need to start with.<br>
Please do not use the words **"I use/got the latest version"** as this aint telling us anything.

### 3rd Party Supported Plugins

The following plugins make use of our API:

* [ScoreboeardStats](http://dev.bukkit.org/bukkit-plugins/scoreboardstats/) (update comming soon)
* [LeaderHeads](http://www.spigotmc.org/resources/leaderheads.2079/) (Premium plugin on Spigot)
* [DeluxeChat](http://www.spigotmc.org/resources/deluxechat.1277/) (Premium plugin on Spigot)
* [FeatherBoard](http://www.spigotmc.org/resources/featherboard.2691/) (Premium plugin on Spigot)

The following plugins are to enhance the uSkyblock Experience:

* [Chest Command GUI](http://dev.bukkit.org/bukkit-plugins/chest-commands/)
* [Scavenger](http://dev.bukkit.org/bukkit-plugins/scavenger/)
* [TitleManager](http://dev.bukkit.org/bukkit-plugins/titlemanager/)


### Metrics

This plugin utilizes Hidendra's plugin metrics system, which means that the following information is collected and sent to mcstats.org:
* A unique identifier
* The server's version of Java
* Whether the server is in offline or online mode
* The plugin's version
* The server's version
* The OS version/name and architecture
* The core count for the CPU
* The number of players online
* The Metrics version

![Metrics](http://i.mcstats.org/uSkyBlock/Global+Statistics.png)