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
### 3. Live on three restarts (LO3)
The server executes 3 restarts before get live. That sorts team spawns automatically.  
That state executes when first half, second half and overtime half starts.

***
### 4. First Half
The match is live, when the numbers of rounds is reached, the server will jump to half time.
The number of rounds in first half will be always the numbers of total rounds divided by 2, example:
If **pug play rounds cvar** is 30, the number of rounds in first half will be 15.  
After this, the server will jump to half time state.

***
### 5. Half Time
Is executed when teams is close to switching sides.  
After teams switch sides, the pug will determine if has the minimum number of player required to continue match.  
If has less than required, the mod will wait the required enter in server to continue match.  
During Half Time, server can enable Warm-up rounds until players enter in game to continue match.
After this, the server will jump to next state.

***
### 6. Second Half
LO3 is executed and match is now live again, until some team reach needed score to end match.  
Or just play overtime if game has tied, also game can end tied, or also have a sudden death round to determine a winner.

***
### 7. Overtime
Overtime consists in rounds to determine a winner, until rounds difference is reached, game play some rounds before teams switch sides.  
When some team win more rounds than opposite, the match will end.

***
### 8. End
In this state the server is preparing the vote map session to advance to next map automatically.  
With this players can see what is their scores, or exit the server.

***
### 9. Voting Next Map
When server reach this state, will start a vote map to players choose what will be next map to play.  
The vote map begins only when the number of required players get reached to advanced to next map.