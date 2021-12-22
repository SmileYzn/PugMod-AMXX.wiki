### admin.rc  
That file stores admin steam id, you can see how you can configure here: [Adding An Administrator](https://github.com/SmileYzn/PugMod/wiki/Adding-an-Administrator)  

### pugmod.rc
This file stores all console variables of pug, that is executed when server starts or after change map.  
Some other variables can be placed here and will executed before Pug Mod runs the first state.  

### maps.rc  
This file store a map list in server to be used in votes and other actions that evolves the maps.  
Do not worry if any map listed here is not installed in HLDS server, the mod just skip from using in lists.  

### warmup.rc  
This configuration file is executed when Pug Mod starts Warm-Up rounds.  
Some settings are related with ReHLDS / ReGameDLL_CS to control the server, with automatic spawn on death and other things.  

### start.rc  
Is executed when Pug Mod is about to run a vote session like choose teams, or at end to change the map.  

### esl.rc  
Is executed in First Half and Second Half of match, using ESL game rules.  
It is used to set console variables to enable freeze time, disable all talk, change round time and other settings used during a live match.  

### esl-ot.rc  
Used when a live match reachs the Overtime states.  
This settings differs a bit of ESL settings, that set start money to 10000 (10K) instead of 800 from esl.rc.  

### end.rc  
Is executed when a match ends (Right after a match ends).  
Is used to control the PUG and server to prepare the server for next vote map.  
