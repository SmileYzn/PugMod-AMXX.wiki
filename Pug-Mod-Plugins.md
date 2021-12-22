Pug Mod has some plugins that execute separated functions in server. That allow administrators to customize the Pug Mod Gameplay and it's functions.  
Or just create new plugins to help that users to manage the server.  
Also have the default plugins that control whole Pug Mod, that is the engine of Pug Mod!

Pug Mod have a complete API to help you to writing new plugins to include in final mod. The plugins are:

### PugAdmin  
This will search for admins in configuration fine [(admin.rc)](https://github.com/SmileYzn/PugMod/wiki/Adding-an-Administrator).  
Also allow administrator to execute some commands in server and players, like ban, kick, change map, send a server command or message in chat.

### PugConfig  
Execute configuration files in each state and when Pug Mod starts. That control the configuration files in Pug Mod.  

### PugCore  
The heath of Pug Mod. That controls the scores, events, organize teams and match in general.  Also provide some commands to users see what state is running, display the scores, display helper page, and other function of base gameplay.  

### PugFlood  
This is an anti-flood for server, that prevent players spam messages in chat, also prevent some commands flood.  

### PugMenus  
That plugin controls whole Pug Mod menus, like the Vote Map, Vote Teams, and some actions related to vote system to Pug Mod starts or change the map.  

### PugReady  
That control the ready system of Pug Mod. It determine when match have required players to start, continue or stop a match.    
It also displays who is ready to play, or just a timer that will wait for teams to be complete to continue or stop a match.

### PugStats  
This display the round stats, like damage done or received. A complete round summary in chat that players can use after death or round end. These commands can be used when freeze time is running to display the stats of last played round.  
Stats also change the game name in server list to display the scores of teams, and can store current match scores at scoreboard of players.  

### PugVote  
It is used to allow players to use **.vote** menu to vote for:    

* Kick a teammate player (Yes, only teammates can vote);
* Vote for a change map;
* Vote for pause current match (If match is live);
* Vote for cancel current match (The opposite team will be winner in case of this vote pass);  

### PugWarmup  
It's used to make the warm-up rounds to have infinite money, block grenades and shield from buy menu and commands.  
These items are allowed in a live match!   