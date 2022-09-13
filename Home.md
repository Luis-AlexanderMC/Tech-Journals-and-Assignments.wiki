Welcome to the Tech-Journals-v2 wiki!

Luis-Alexander Cornejo's Journal Entries for TECH 190

Week 2:

What I learned from current game development:
- During the first week of the course I have researched a single topic that has been on my mind since the beginning of the fall semester which is the increased implementation of roll-back net-code into online games. 

- Roll-back net-code describes an alternative method of resolving online gameplay issues induced by online lag. 

- For online competitive games such as fighters and shooters, the net-code that was typically used was delayed-based net-code, which set a seconds long delay between a player's input (button press) and the resulting action from the input to the game (what the button does) between all players in a game.
 
- Though this allowed for consistent online gameplay between all players, it meant that they had to adapt between solo/local gameplay's immediate input timings and online gameplay's delayed button timings which can be difficult to adjust to.

- Roll-back net-code attempts to solve this issue by instead allowing inputs to be faster between all players, simulating solo/local gameplay timings. The network constantly takes snapshots every second to create an accurate scenario consistent to each players screen and predict the next screen using a pre-programed list of potential follow-up actions than can happen seconds afterward. Because it is just a prediction, the system makes an educated guess within the list, and the predicted scenario is what is shown to the player. (What an individual player is shown on-screen is the immediate actions from their inputs, but it may take longer for other player inputs to show up on that same screen).

- This scenario is quickly updated when all player inputs have been registered to display the scenario consistent to the result of all inputs made by all players (When all players inputs are registered by the game, the screen quickly corrects itself to show what actually happened between all players, creating a roll-back effect for all players). 


What I learned from using Unity for the first time:
- Having used the Unity for the first time, I started experimenting with the project tutorials, which mainly included experimenting with the 2D platformer template, from which I was able to modify the characteristics of the objects within the game. This included the playable character, the collectable items, and the enemies.  
- 


Problems and questions that have occurred and their potential solutions

