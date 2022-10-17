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

-Since this is my start with the Unity program, I have much exploring to do. I still am not quite sure what my final project will be, and I am still generating ideas, but time with the program and other research should guide me in the right direction.


Week 3:

- This week had taken the time to take another look at concept that I'm very familiar with, which is the prevalence of often predatory lottery systems in modern competitive multiplayer games.

- This is a topic that I have written many researched papers on for my college classes, and I am fairly passionate about this topic because I have been personally affected by and vulnerable to the predatory monetization tactics in the videogames I play. The affect these games can have on the minds of children and young adults that make up the target audience of gaming companies, can set them up for a future with potential mental health and financial issues.  

- Games that fall directly into this category that have seen a rise in popularity are mobile free-to-play "Gacha" games, whose gameplay is centered around using in-game currency for a low chance to get a desired good, benefit, or cosmetic. Getting a specific winnable object takes either an extreme amount of luck (with win rates less than 1% in some cases), or an excessive amount of in-game currency, which is conveniently obtainable through in-app purchases. Gacha games on those who are devoted fans and those with weak constitutions who will spend hundreds and even thousands of dollars over the lifespan of the game in order to keep up or at the very least get the object they want.

- There are many studies that show that young players who spend a prolonged amount of time playing Gacha games are more likely to develop a game addiction, a spending addiction, or a gambling addiction compared to those who don't play these games. With the rise in popularity of games such as Mihoyo's "Genshin Impact" and Nintendo's "Fire Emblem Heroes" and "Mario Kart Tour", it is only certain that more people are going to get hooked into playing a rigged game.

- However, a recent and surprising change made to one gacha has caught my attention that has caused me to rethink my point of view of some of these game companies. Within the past week, Nintendo had announced that for it will replace the gacha system within one of its most popular mobile games "Mario Kart Tour" in an update in early October. In place of the luck-based system will be a shop in which you can use in-game currency to directly obtain a specific character or item (without having to gamble your life savings). This small change and trend in improvement in this gacha game situation comes as a welcome surprise to those like me who wish to see these game's predatory mechanics limited. I am very interested in what comes of this change and am hopeful that other games will follow a similar example.

- Reference https://www.gamesindustry.biz/nintendo-removing-mario-kart-tour-loot-boxes-in-october

- I am still beginning with unity and experimenting with creating a project from scratch which is very difficult for me, who has little experience with unity so far. It is still early in terms of the semester to be mastering Unity, but my ideas ought to be finalized for what game I should create in Unity. The above article's mention of the Mario Kart Franchise was no doubt a sign, because I have all but forgotten my childhood interest in karting games and creating hypothetical racetracks with the toys I had. I believe if I were going to make a videogame, it would be a 2D-Kart Racer.

Week 4: 

- Now that I know that I am going to build a 2D kart racing game as my final project, I have decided to look into the history of 2D kart racers in order to see what has worked in the past and what I can include in my own take of the genre.

- The history of the modern kart racer begins with the first arcade racing game to have combat, _Crashing Race_ made in 1976 by Taito. This arcade game specifically centered around the combat concept which challenged 2 players to knock out as many other racers as they can. Years later, racing games would implement more and more combative concepts into their games (projectiles, obstacles, and boosts). Such games included _Super Cars_ (1990), _Turbo Kart Racer_ (1991), and _Micro Machines_ (1991).

- However during this time Nintendo, which would later define the kart racer, entered the mix with their game _F-Zero_ (1982) which featured new hardware feature called Mode 7 which allowed for a 3D-like perspective when racing. The success of _F-Zero_ lead to their next development, which was to take this concept and create a 2 player game. However, the SNES could not handle the futuristic vehicles from the _F-Zero_ game, so simpler go-karts were used instead. In the early prototype, the only item (in terms of combative racing) was an oil can other racers would slip on. It would be later in development when Nintendo would decide to put Mario behind the wheel in this game, and what followed was a definitive kart racing game, _Super Mario Kart_ (1992).

- Among 2D Kart Racers, _Super Mario Kart_ would be remembered for its creative track design and unique settings which redefined what could be considered 
a racetrack. 

Sinister castles drenched in lava, 
Foreboding valleys with an audience of ghosts,
And most famously, a race that takes place on top of a rainbow amongst the night sky.

- Implemented with these racetracks were enjoyable and unique obstacles that integrated the setting with the gameplay to create an exciting experience. 

Bowser's Castle is gated by stone walls which prevents lava accidents but is littered with ramps over pools of lava as well as stone structures called "Thwomps" that can flatten racers.  

Ghost Valley is abandoned and deteriorated. Guardrails that were once there are broken and weak, leaving little to prevent racers from falling off the map if they are not careful. Not to mention that there are ramps and gaping holes on the track add to the fear of falling to your doom.

Rainbow Road is the penultimate racetrack of the game in both setting and game design. It is made completely out of narrow roads and sharp turns, with no guardrails to protect racers from falling to earth. Thwomps also make a return in this stage and rest on the most difficult parts of the map. The map also contains one of the riskiest shortcuts in the game in the form of a ramp, which can win or lose you the race. Overall a fitting difficulty to for the penultimate level of the game.

- In terms of how I want my 2D racing game to be, I will want to emulate in the footsteps of _Super Mario Kart_, in a combative perspective and a level design perspective. It will be my end goal to create a racer that can be remembered as being a unique take on the Mario Kart Formula.

Source: https://arstechnica.com/gaming/2016/01/much-more-than-mario-kart-the-history-of-kart-racers/

This week in Unity, I have tried to learn more about the genre of kart racing by viewing one of the Unity Tutorial Projects. I was pretty surprised to find that there was a tutorial specifically for 3-D Kart Racing, so I tried to follow it to see if I could learn something from 3-D that could translate to my 2-D project. I learned a little about driving physics and track design through the Unity tutorial. I also happened to find a YouTube video from Unity that helped me learn a little more about machine learning for CPUs. These could translate well into a 2-D environment, but I still had much to learn before I can make my project from scratch. Problems such as these can only be solved by experimenting with Unity more and looking a game development tutorials.

Week 5:

Source: https://www.youtube.com/watch?v=r7J-wiJGK1w&list=PLytjVIyAOStpcOGg6HIHhnnOZAdxkAr1U

Week 6:

http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter42_A_Rubber-Banding_System_for_Gameplay_and_Race_Management.pdf

https://codeincomplete.com/articles/javascript-racer-v1-straight/

Week 7: 

https://forum.unity.com/threads/hedgehog-arts-gpu-mode7-previously-hard-coded-mode7-effect.370509/
https://www.youtube.com/watch?v=ybLZyY655iY&t=5s
