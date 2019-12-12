## Week 3 - _September 25th, 2019_
Received design document from Matthew Durand. I read through the document multiple times. Now waiting for Sprites.
**Next** move is to meet Matthew in person to discuss the early phase of development.

## Week 4 - _October 3rd, 2019_
Met Matthew to discuss the menu layout and a few changes. I want to up the health from 1 to something like 5 to make it less punishing. I begin my research my game. I found a 4-part YouTube tutorial which seems to cover most of what I want to do. So I watch the four parts.
**Next**, I want to start making my game.

## Week 5
I start my development by following the first tutorial video. [Here it is](https://www.youtube.com/watch?v=5M7vX_z6B9I&t=22s). I add a placeholder background to be changed later. For my other sprites, I just use regular shapes like squares and circles. My first need is to get the character to move right to the center of the screen, which I do. Using Vector2, I'm able to transform my object to the center. I then program the arrow keys to move to player up and down but I only want to let them move within a certain range so I set ```maxY``` and ```minY``` values. 
**Next**, I want to get my obstacles to move.

## Week 6
I get my obstacles to move left. I get them to detect when they collide with the player using the ```isTrigger``` function. My next goal is to get the obstacle to decrease the health of the player on collision. This is done with a ```GetComponent``` method to interact with int values in a different class.

I then create a Spawnpoint, which spawns these obstacles every second or so. These obstacles get spawned in a straight line. They all decrease the health of the player. But I want to call the Spawnpoint at different places instead of just the one place. Spawnpoint 1 is at the top. Spawnpoint 2 is in the middle. And Spawnpoint 3 is on the bottom. 

I want 2 of the Spawnpoints to span obstacles at the same time. Either 1 & 2, 2 & 3 or 1 & 3. Each one one of these is an obstacle pattern. Spawnpoint 1 & 2 will be ObstaclePattern1. Spawnpoint 2 & 3 will be ObstaclePattern2. Spawnpoint 1 & 3 will be ObstaclePattern3. These 3 obstacle patterns are all packed as prefabs. The Spawnpoints are added to an array of size 3 in Spawner. This picks the obstacle patterns at random using the ```Random.Range``` function to pick a number from 1 to 3 and creates the obstacle pattern of that index.

[Here is the video I followed](https://www.youtube.com/watch?v=FVCW5189evI)

For visual stimulation, we need to exaggerate the impact of a player/obstacle collision. The first step I took, was adding a particle effect to my obstacle. This wouldn't be displaying all time. It only gets instantiated on the frame of a player/obstacle collision. I added some color and noise to the particle effects.

The next step is to add camera shake for on collision detection. I do this by creating a camera shake animation. This is done by moving the camera a few pixels to the left and then recenter. Then move it a few pixels to the right and recenter. This all takes place within a few milliseconds. 

Then, I add a scrolling background to my game. This gives the illusion of motion and better immersion. I do this by creating a sprite [here](https://sketch.io/sketchpad/). I ensure that both ends meet at the same Y level. This make it look like one continuous sprite as opposed to 2 cycling sprites. I set the values of ```StartX``` and ```EndX```. These values will be used to signify where the sprite starts and ends. When it goes off the screen it snaps back to the original place.

I begin making menus. I follow the tutorial [here](https://www.youtube.com/watch?v=zc8ac_qUXQY&feature=youtu.be) to make a main menu with buttons for **Play**, **Options** and **Quit** and got them all functioning. 