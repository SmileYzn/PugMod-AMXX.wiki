### 1. Warmup
WARMUP is a state that server is waiting for a couple of players in teams to start.   
In this state the match is not started yet, and players can play until server reach the number of players to start.  

* Ready system enabled: Players need to type **.ready** in chat to tell the server that he is ready to start
* Ready system by timer: Players enter in server, that when reach the minimum required, pug advances to next state after a specified time in cvars.

The rules of warmup are:
* Unlimited money
* Automatic respawn after player being killed
* Player is protected when spawn
* Map do not have objectives installed, like C4 or hostages
* No freezetimes
* No weapon drops
* No round time limit
* All talk enabled
* No grenades are allowed, just weapons

***
### 2. Picking Teams Session
When all players are ready the server starts a vote session for team assign methods that are:

* Captains Pick:  
The server choose two players to be captains of each team automatically: Terrorists and Counter-Terrorists.  
That players will spawn into their teams, and start picking players for each team until reach minimum players required to start.
If any captain left the server, the server will choose a new captain automatically to starting picking the players again.  
Finally, the server will jump to next state.

* Random Sorted
The players are set in each teams automatically, and server will jump to next state.

* None
The server will jump to next state without touch in teams sides.

* Skill Balanced
The server will set players in each team according their kills in warm-up rounds, balancing teams automatically.  
After this, server jump to next state.

* Swap Teams
The server will only swap teams sides and jump to next state.

* Knife Round
The server will start a Knife Round to determine the winner team that will pick the starting side TR or CT.  
After this, server will jump to next state.

***
### LO3

***
### First Half

***
### Half Time

***
### Second Half

***
### Overtime

***
### End

***
### Voting Next Map