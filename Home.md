Welcome to the Tech-Journals-v2 wiki!

Luis-Alexander Cornejo's Journal Entries for TECH 190

Week 2:

What I learned from current game development:
- During the first week of the course I have researched a single topic that has been on my mind since the beginning of the fall semester which is the increased implementation of roll-back net-code into online games. 

- Roll-back net-code describes an alternative method of resolving online gameplay issues induced by online lag. 

- For online competitive games such as fighters and shooters, the net-code that was typically used was delayed-based net-code, which set a seconds long delay between a player's input (button press) and the resulting action from the input to the game (what the button does) between all players in a game.
 
- Though this allowed for consistent online gameplay between all players, it meant that they had to adapt between solo/local gameplay's immediate input timings and online gameplay's delayed button timings which can be difficult to adjust to.

- Roll-back net-code attempts to solve this issue by instead allowing inputs to be faster between all players, simulating solo/local gameplay timings. The network constantly takes snapshots every second to create an accurate scenario consistent to each players screen (What an individual player is shown on-screen is the immediate actions from their inputs) and predict the next screen using a pre-programed list of potential follow-up actions than can happen seconds afterward to account for inputs from another player. Because it is just a prediction, the system makes an educated guess within the list, and this predicted scenario is what is shown to the player on-screen. 

- If the following scenario is predicted correctly according to all other player inputs, the scenario proceeds as is and the cycle starts over again. If the scenario is anything different than what is predicted, it is quickly updated accordingly to display the scenario consistent to the result of all inputs made by all players (When all players inputs are registered by the game, the screen takes a second to correct itself to show what actually happened between all players, creating a brief "roll-back" effect all players experience). After the scenario has been corrected, the cycle starts over again.

- Because the cycle happens every second, roll-back net-code achieves consistent online latency while minimizing the delay between player input and game response in an online match, which is a considerable improvement in gameplay. Though not a new idea, many of the newest titles of shooters and fighters have switched over from delay-based net-code over to roll-back net-code due to growth in demand and is predicted to be the new norm for online games of its kind.

Reference: https://www.svg.com/956399/what-is-rollback-netcode-and-why-is-it-important-for-online-fighting-games/

What I learned from using Unity for the first time:
- Having used the Unity for the first time, I started experimenting with the project tutorials, which mainly included experimenting with the 2D platformer template, from which I was able to modify the characteristics of the objects within the game. This included the playable character, the collectable items, and the enemies.  


Week 3:

This week had taken the time to research the 