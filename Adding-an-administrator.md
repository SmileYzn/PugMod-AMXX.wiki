### The admin.rc
The **admin.rc** is used to set admin privileges using AMX Mod X Flags.  
That can be found at `addons\amxmodx\configs\pug` folder, and have that format:

```
Admin  
{  
  "STEAM_X:X:XXXX"  "abcdefghijklmnopqrstuv"   
  "STEAM_X:X:XXXX"  "abcdefghijklmnopqrstuv"   
}
```

The first column is admin **SteamID**, the second is flags.  
For now, mod only support add admin using **SteamID**. If you plan to use other methods, you can tell to us.  

The admin flags are:

| Access Flag | Purpose |
| :---: | :--- |
| a | immunity (can't be kicked/baned/slayed/slaped and affected by other commmands) |
| b | reservation (can join on reserved slots) |
| c | amx_kick command |
| d | amx_ban and amx_unban commands |
| e | amx_slay and amx_slap commands |
| f | amx_map command |
| g | amx_cvar command (not all cvars will be available) |
| h | amx_cfg command |
| i | amx_chat and other chat commands |
| j | amx_vote and other vote commands |
| k | access to sv_password cvar (by amx_cvar command) |
| l | access to amx_rcon command and rcon_password cvar (by amx_cvar command) |
| m | custom level A (for additional plugins) |
| n | custom level B |
| o | custom level C |
| p | custom level D |
| q | custom level E |
| r | custom level F |
| s | custom level G |
| t | custom level H |
| u | menu access |
| z | user (no admin) |