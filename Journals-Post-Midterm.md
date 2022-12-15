Disclaimer: Due to multiple setbacks in developing a pseudo 2D racer, it is from this point that the Kart Project shifts from the former to another genre entirely. From here you, the reader, will see the steps from where I start over from scratch to the first release of the game in the form of steps and stages, problems I've had in each phase, and how I overcame said problems. 

Each Stage lasts roughly a week.

Stage 1. Background and Character:

- After starting the project over, I was left with a blank slate. If I wanted to create a racing game, it would have to be from a top-down view, not the pseudo-3D view. I managed to find 2D race car models that fit the description, so I would use these as assets to represent the playable character and the opponent racers.
- The next step was to lay the foundation of the game, which was the road for the cars to race on. Rather than use an asset that was premade which would have taken more time, I decided to create my own via Adobe Illustrator and export a simple illustration of a 2-lane concrete road to the game's files. This one image serves a starting point, but I would need a lot more road assets if I were to create an entire track. For now, the current scene will serve as a training room of sorts, serving as a straight road with no obstacles for the player to learn the basics of the game.   

Stage 2. Movement:

- After creating the the important objects in the game, the next step was for me to code them into an environment that is playable in. Given that the player needs to control the player needs to be able to control the car, I created a C# script named carControl, in which I created a public float variable named carSpeed and a Vector3 simply called position. in the start sequence, I gave position the value of the position the car was currently placed using transport.position. In the Update function, I update the x axis of the postion value by giving it the current value of the Horizontal axis based on a left or right input [Input.GetAxis ("Horizontal")], and multiply it by carSpeed and deltaTime. This value is then given to vairable position.
This script allows the car to move left or right based on player input, and carSpeed allows me to change how fast the car can move in either direction.

- Since at the moment, I only have one Png of a road, I decided to use it to create an scrolling screen, to give the player the illusion of consistent acceleration. To do this, I recycled the image and replaced it with a quad. I used the road image and turned it into a texture which I then applied to the new quad. I created a C# script called trackMove, in which I created a public float variable named speed, and and a Vector2 called offset. In the update function, variable offset is given the value of [new Vector2 (0, Time.time, speed)]. With offset having this new value, the renderer is called in the following line to scroll the texture vertically by the value of offset. 
- GetComponent <Renderer> ().material.MainTextureOffset = offset; 
- This code allows me to scroll the road texture to show vertical movement of objects on screen indefinitely without having to be limited by space, and also gives me control of the speed at which the texture scrolls with variable speed. 

Stage 3: Restrictions and Enemies

- While giving the player control of the car worked as intended, I needed to restrict how far the car can travel to avoid moving the car too far offscreen. This was done simply by editing the carControl script and adding new public variable maxPos to represent the furthest left or right the player can move. I found that the furthest the car can go without leaving the screen was 1.91 units on either side. Using this I used the following code in the Update function to limit the movement of the player up to those locations. 
- Mathf.Clamp(position.x,-1.91f,1.91f)

- After perfecting the playable character into the game, the next step was for me to add the enemy racers for the player to avoid and win against. I made a script called opponentVehicle and attached it to another car with a different color palette. What I wanted the enemy to do was travel alongside the player racer, but also move steadily down from the top of the screen, to show the player overtaking and winning over the enemy car. To do this I simply made a public float named speed, and used in the the Update fuction to translate the car downwards based on the value of speed over time:
- transform.Translate (new Vector3 (0,1,0) * speed * Time.deltaTime)
- Since speed is a public float, I am able to change the speed in which the car falls from the top of the screen depending on how I want it.

Stage 4: More Enemies and Interactions

- One Enemy car is decidedly not enough to pose competition to the player, so naturally I wanted there to be many of them existing over time. The catch is that placing one by one and playing the scene does not affect the player too much, since they will disappear from screen view after the player passes them. The solution to this is to create an enemy spawner on the top of the screen that will continuously spit out enemy cars over the course of play time. This involved creating an emptyGameObject and attaching a script to it named enemySpawner. In this script, I create a public GameObject called cars to refer to the enemy cars it will be spawning, public float delayTime and float timer to refer to the amount of time in between car spawns, and maxPos to refer to the maximum position left, or right cars can be spawned so that they don't spawn offscreen. In the start function, the float timer is set to the value of delayTimer, marking the start of a countdown before spawning a car. 
- In the Update function, the timer is incrementally subtracted by deltaTime like sand in an hourglass. When timer hits 0, an if statement is activated which Instantiates an enemy car in a random Vector3 position in between the maxPos variable, which is set to 1.91 units. Once the new enemy car is instantiated, the timer is reset from 0 back to the value of delayTime, ending the statement and restarting the car spawning process. 
   
