Commands in uSkyBlock is divided into 3 main categories `/is` the main island-menu, `/c` completion of challenges and `/usb` which controls access to most admin-commands.

The first 2 will launch an inventory-based GUI, if invoked without arguments.

Common for all commands, when used without the UI, is tab-completion and the use of `/cmd help` for displaying additional help.

## `/is` or (`/island`, `/sb`, `/skyblock`)
This is the main command, which will show a UI if invoked without arguments.

If invoked with arguments (i.e. `/is ?`) the below screendump is shown.

**Note:** The permission-nodes are only shown to OPed users.
![/is help](images/is_page1.png)
![/is help 2](images/is_page2.png)

## `/usb` or (`/dev`)
![/usb](images/usb_page1.png)
![/usb ? 2](images/usb_page2.png)

## `/c` or (`/challenges`, `/challenge`)
Displays current challenges, and supports completion of challenges.

# Commands dumped with /usb doc
```
Command                                            | Description                                     | Permission          
--------------------------------------------------- | ------------------------------------------------ | ---------------------
/island|is                                         | general island command                          | usb.island.create   
/is accept|reject                                  | accept/reject an invitation.                    | usb.party.join      
/is ban|unban <player>                             | ban/unban a player from your island.            | usb.island.ban      
/is biome|b <biome>                                | change the biome of the island                  |                     
/is create|c                                       | create an island                                | usb.island.create   
/is home|h                                         | teleport to the island home                     | usb.island.sethome  
/is info [island]                                  | check your or anothers island info              | usb.island.info     
/is invite <oplayer>                               | invite a player to your island                  | usb.party.create    
/is kick|remove <player>                           | remove a member from your island.               | usb.party.kick      
/is leave                                          | leave your party                                | usb.party.join      
/is level [island]                                 | check your or anothers island level             | usb.island.level    
/is lock|unlock                                    | lock your island to non-party members.          | usb.lock            
/is log|l                                          | display log                                     | usb.island.create   
/is makeleader|transfer <member>                   | transfer leadership to another member           | usb.island.create   
/is party                                          | show party information                          | usb.island.create   
/is party info                                     | shows information about your party              |                     
/is party invites                                  | show pending invites                            |                     
/is party uninvite <player>                        | withdraw an invite                              |                     
/is restart|reset                                  | delete your island and start a new one.         |                     
/is sethome|tpset                                  | set the island-home                             | usb.island.sethome  
/is setwarp|warpset                                | set your island's warp location                 | usb.extra.addwarp   
/is spawn                                          | teleports you to the skyblock spawn             |                     
/is togglewarp|tw                                  | enable/disable warping to your island.          | usb.extra.addwarp   
/is top [page]                                     | display the top10 of islands                    | usb.island.topten   
/is trust|untrust [player]                         | trust/untrust a player to help on your island.  | usb.island.trust    
/is warp|w <island>                                | warp to another player's island                 | usb.island.warp     
---------------------------------------------------+-------------------------------------------------+---------------------
/islandtalk|istalk|it                              | talk to players on your island                  | usb.island.talk     
---------------------------------------------------+-------------------------------------------------+---------------------
/partytalk|ptalk|ptk                               | talk to your island party                       | usb.party.talk      
---------------------------------------------------+-------------------------------------------------+---------------------
/usb                                               | Ultimate SkyBlock Admin                         | usb.admin           
/usb challenge|ch <player>                         | Manage challenges for a player                  | usb.mod.challenges  
/usb ch <player> complete <challenge>              | completes the challenge for the player          |                     
/usb ch <player> reset <challenge>                 | resets the challenge for the player             |                     
/usb ch <player> resetall                          | resets all challenges for the player            |                     
/usb config|c                                      | open GUI for config                             | usb.admin.config    
/usb cooldown|cd                                   | Controls player-cooldowns                       | usb.admin.cooldown  
/usb cd clear|c <player> <command>                 | clears the cooldown on a command (* = all)      |                     
/usb cd list|l [player]                            | lists all the active cooldowns                  |                     
/usb cd restart|r <player>                         | restarts the cooldown on the command            |                     
/usb debug                                         | control debugging                               | usb.admin.debug     
/usb debug enable|disable                          | toggle debug-logging                            |                     
/usb debug flush                                   | flush current content of the logger to file.    |                     
/usb debug setlevel <level>                        | set debug-level                                 |                     
/usb doc [format]                                  | saves documentation of the commands to a file   | usb.admin.doc       
/usb fix-flatland [player]                         | tries to fix the the area of flatland.          | usb.admin.remove    
/usb flush                                         | flushes all caches to files                     | usb.admin.cache     
/usb goto <player>                                 | teleport to another players island              | usb.mod.goto        
/usb import <format>                               | imports players and islands from other formats  | usb.admin.import    
/usb info <player>                                 | show player-information                         | usb.admin.info      
/usb island                                        | manage islands                                  |                     
/usb island addmember|add <player> [island]        | adds the player to the island                   | usb.admin.addmember 
/usb island delete [leader]                        | delete the island (removes the blocks)          | usb.admin.delete    
/usb island ignore <player>                        | toggles the islands ignore status               | usb.admin.ignore    
/usb island info <player>                          | print out info about the island                 | usb.admin.info      
/usb island makeleader|transfer <leader> <oplayer> | transfer leadership to another player           | usb.admin.makeleader
/usb island protect <player>                       | protects the island                             | usb.mod.protect     
/usb island protectall                             | protects all islands (time consuming)           | usb.admin.protectall
/usb island purge [leader]                         | purges the island                               | usb.admin.purge     
/usb island register <player>                      | set a player's island to your location          | usb.admin.register  
/usb island remove <player>                        | removes the player from the island              | usb.admin.remove    
/usb island setbiome [leader] <biome>              | sets the biome of the island                    | usb.admin.setbiome  
/usb jobs|j                                        | controls async jobs                             | usb.admin.jobs      
/usb j stats|s                                     | show statistics                                 | usb.admin.jobs.stats
/usb lang|l <language>                             | changes the language of the plugin, and reloads | usb.admin.lang      
/usb orphan                                        | manage orphans                                  | usb.admin.orphan    
/usb orphan clear                                  | clear orphans                                   |                     
/usb orphan count                                  | count orphans                                   |                     
/usb orphan list                                   | list orphans                                    |                     
/usb perk                                          | shows perk-information                          | usb.admin.perk      
/usb perk list                                     | lists all perks                                 |                     
/usb perk player <player>                          | shows a specific players perks                  |                     
/usb purge <time-in-days>                          | purges all abandoned islands                    | usb.admin.purge     
/usb reload                                        | reload configuration from file.                 | usb.admin.reload    
/usb topten                                        | manually update the top 10 list                 | usb.mod.topten      
/usb version|v                                     | displays version information                    | usb.admin.version   
/usb wg                                            | various WorldGuard utilities                    | usb.admin.wg        
/usb wg load                                       | load the region chunks                          |                     
/usb wg refresh                                    | refreshes the chunks around the player          |                     
/usb wg unload                                     | load the region chunks                          |                     
```