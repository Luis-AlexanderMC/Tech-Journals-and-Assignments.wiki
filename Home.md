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

- This week in development, I found a Youtube playlist that claimed to be able to build a 2-D racing game from scratch in Unity. As this is my goal for my final project, I decided to review the playlist so that I may follow it, and then make my own changes to it based on my plan and turn it into my final product for the semester. Here's how it went:

- V1: This video was the starting video for the project, which started with the file creation and setting up the Unity UI for the most efficient use of tools. The Creator, "Charger Gamers" recommends an edited version of the 2 by 3 set up, which leaves just enough room for placing the kart models and creating a vertically long racetrack. He uses borrowed assets designed by a third party which he links in the description, but the link does not seem to work anymore and the assets unusable for now. The game he is creating seems to be from a birds-eye-view third person perspective, which I dislike, but follow anyway.

- V2: In this video, Charger Games teaches us how to create the racetrack for the first level of the game. He uses Inkscape to draw his own custom road tile complete with lane dividers. As an asset, he is able to keep the design of the road tile in "Assets" which he can then place on the scene along with the car.

- V3: In this video, Charger Games teaches us how to program the car to move along the previously created track. To do this he creates a new script in C# which looks a little something like this:

public class trackMove: Monobehavior 
{
public float speed;
Vector 2 offset;
void start () {}
void Update ()
 {
offset = new Vector2 (0, Time. Time * speed);
GetComponent<Renderer> ().material.MainTextureOffset = offset;
 }
}

- This creates the illusion that the track moves under the car to simulate the car moving.

- V4: In this video, Charger Games teaches us how to program the car to move when a key is pressed. To do this he creates another script in C#. Here it what it looks like:

public class carController: Monobehavior 
{
public float carSpeed;
Vector 3 position;
void start () 
 {
position = transform.position;
 }
void Update ()
 {
position.x += Input.GetAxis ("Horizontal") * carSpeed * Time.deltaTime;
transform.position = position;
 }
}

- Adding this script as a component allows the user to move the car left and right with the arrow keys.

- There is a lot more videos within the playlist that go more in depth into the trappings of creating a 2-D Kart racer, but I believe this is sufficient for reporting purposes. While I respect the direction Charger Games is taking when designing his game, the design of the game I feel does not allow me much creative power in terms of track design, which is why I have decided to not use this tutorial for my final project. I intend to follow an approach akin to pseudo 3-D pixel graphics similar to Super Mario Kart, which will allow me to create a more detailed background and setting I'm comfortable with. This is not to say that the playlist was useless to me. I was able to follow it on unity and create some basic scripts the way he had done it. The learning experience with scripts helps me better understand how I will eventually program this game.

- The problems that hinder my progress this week are the lack of free and usable assets I am able to use in my game. I believe I will have to find a tutorial in the future that helps me learn how to make my own character sprites and pixel assets.  

Source: https://www.youtube.com/watch?v=r7J-wiJGK1w&list=PLytjVIyAOStpcOGg6HIHhnnOZAdxkAr1U

Week 6:

- This week, I found a website that helps teach you how to build a 2-D racing game in javascript, with pseudo 3-D graphics aka Mode 7 graphics. It reviews several key concepts about building such a game which are as follows:

revise some trigonometry
revise basic 3d projection
build a game loop
load some sprite images
build some road geometry
render the background
render the road
render the car
enable keyboard support to drive the car

I will attempt to summarize each into small paragraphs and briefly explain the processes involved in each one.

- The trigonometry involved to create the 3-D illusion requires use of the laws of similar triangles:
h = camera height
d = distance from camera to screen
z = distance from camera to car
y = screen y coordinate

which we use to find this:
y = h*d/z

using the equation, we can revise where exactly the cameras need to be by translating world coordinates to cam coordinates, projecting those coordinates into a normalized plane, and scaling them in accordance with the physical screen. last but not least, we need to calculate the necessary distance between the normalized plane and the screen.

what is also required is a game loop, which the author explains in different articles, but I will show their example here: 

run: function(options) {

  Game.loadImages(options.images, function(images) {

    var update = options.update,    // method to update game logic is provided by caller
        render = options.render,    // method to render the game is provided by caller
        step   = options.step,      // fixed frame step (1/fps) is specified by caller
        now    = null,
        last   = Util.timestamp(),
        dt     = 0,
        gdt    = 0;

    function frame() {
      now = Util.timestamp();
      dt  = Math.min(1, (now - last) / 1000); // using requestAnimationFrame have to be able to handle large delta's caused when it 'hibernates' in a background or non-visible tab
      gdt = gdt + dt;
      while (gdt > step) {
        gdt = gdt - step;
        update(step);
      }
      render();
      last = now;
      requestAnimationFrame(frame);
    }
    frame(); // lets get this party started
  });
}

Also necessary are the sprite sheets of what is planned to go into the environment, which can be created using inkscape or borrowed by others. In addition, many game variables are necessary which are listed here:

var fps           = 60;                      // how many 'update' frames per second

var step          = 1/fps;                   // how long is each frame (in seconds)

var width         = 1024;                    // logical canvas width

var height        = 768;                     // logical canvas height

var segments      = [];                      // array of road segments

var canvas        = Dom.get('canvas');       // our canvas...

var ctx           = canvas.getContext('2d'); // ...and its drawing context

var background    = null;                    // our background image (loaded below)

var sprites       = null;                    // our spritesheet (loaded below)

var resolution    = null;                    // scaling factor to provide resolution independence (computed)

var roadWidth     = 2000;                    // actually half the roads width, easier math if the road spans from -roadWidth to +roadWidth

var segmentLength = 200;                     // length of a single segment

var rumbleLength  = 3;                       // number of segments per red/white rumble strip

var trackLength   = null;                    // z length of entire track (computed)

var lanes         = 3;                       // number of lanes

var fieldOfView   = 100;                     // angle (degrees) for field of view

var cameraHeight  = 1000;                    // z height of camera

var cameraDepth   = null;                    // z distance camera is from screen (computed)

var drawDistance  = 300;                     // number of segments to draw

var playerX       = 0;                       // player x offset from center of road (-1 to 1 to stay independent of roadWidth)

var playerZ       = null;                    // player relative z distance from camera (computed)

var fogDensity    = 5;                       // exponential fog density

var position      = 0;                       // current camera Z position (add playerZ to get player's absolute Z position)

var speed         = 0;                       // current speed

var maxSpeed      = segmentLength/step;      // top speed (ensure we can't move more than 1 segment in a single frame to make collision detection easier)

var accel         =  maxSpeed/5;             // acceleration rate - tuned until it 'felt' right

var breaking      = -maxSpeed;               // deceleration rate when braking

var decel         = -maxSpeed/5;             // 'natural' deceleration rate when neither accelerating, nor braking

var offRoadDecel  = -maxSpeed/2;             // off road deceleration is somewhere in between

var offRoadLimit  =  maxSpeed/4;             // limit when off road deceleration no longer applies (e.g. you can always go at least this speed even when off road)

I could go on and on about how much is necessary to create and render a working pseudo 3-D perspective in a racing videogame but I believe this gives you a gist of how much trigonometry and variables are necessary to code such a feature. It is definitely excruciatingly detailed to code but this does not exactly translate to the project I using as far as I know. Still, the article creates a clear picture of what information and math I have to take into consideration before creating a complex perspective such as this, which will shorten the process later when I start programming the final version of my game. 

- Due to complications with my computer over the past week (random crashing when using Adobe and Unity programs), I have been unable to experiment with my Unity projects :( 
- However, next week I should be able to work Unity again because I will use another computer to do it.

https://codeincomplete.com/articles/javascript-racer-v1-straight/

Week 7: 

https://forum.unity.com/threads/hedgehog-arts-gpu-mode7-previously-hard-coded-mode7-effect.370509/
https://www.youtube.com/watch?v=ybLZyY655iY&t=5s
