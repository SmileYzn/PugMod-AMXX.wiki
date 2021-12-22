### liblist.gam
The liblist.gam is responsible by enable metamod into Half-Life engine. This file is already done to use with server.  

### server.cfg  
Server.cfg is a file that is executed when server starts or change map.  
It contains a server variables to control the server settings for a smooth gameplay.  
There you can change the server name, server rcon, server password, rates and all basic settings to get the server ready for work.

### metamod
There is the metamod-p addon. This runs AMX Mod X and its modules into Half-Life engine.
It also have support to enable other metamod plugins than AMX Mod X. Feel free to enable other plugins that wont affect Pug Mod functionality.

### amxmodx
There is some folders that are used to get AMX Mod X work. Each folder is a part of AMX Mod X and Pug Mod plugins. There are:  
1. configs: Store the configuration files of AMX Mod X and Pug Mod plugins.  
1. data: Store the language files (To translate AMX Mod X and Pug Mod), and gamedata offsets for Half-Life Engine.  
1. dlls: These are core libraries of AMX Mod X.  
1. modules: This folders store modules that runs into AMX Mod X, only a library is required to run Pug Mod: ReAPI.  
1. plugins: That folder contains the AMX Mod X and Pug Mod plugin files (.amxx files).
1. scripting: There are PugMod Plugins source code. Users can compile, make their changes of this files.  