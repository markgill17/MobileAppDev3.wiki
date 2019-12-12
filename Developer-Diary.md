## Week 3 - _September 25th, 2019_
Received design document from Matthew Durand. I read through the document multiple times. Now waiting for Sprites.
**Next** move is to meet Matthew in person to discuss the early phase of development.

## Week 4 - _October 3rd, 2019_
Met Matthew to discuss the menu layout and a few changes. I want to up the health from 1 to something like 5 to make it less punishing. I begin my research my game. I found a 4-part YouTube tutorial which seems to cover most of what I want to do. So I watch the four parts.
**Next**, I want to start making my game.

## Week 5 - _October 10th, 2019_
I start my development by following the first tutorial video. [Here it is](https://www.youtube.com/watch?v=5M7vX_z6B9I&t=22s). I add a placeholder background to be changed later. For my other sprites, I just use regular shapes like squares and circles. My first need is to get the character to move right to the center of the screen, which I do. Using Vector2, I'm able to transform my object to the center. I then program the arrow keys to move to player up and down but I only want to let them move within a certain range so I set ```maxY``` and ```minY``` values. 
**Next**, I want to get my obstacles to move.

## Week 6 - _October 13th, 2019_
I get my obstacles to move left. I get them to detect when they collide with the player using the ```isTrigger``` function. My next goal is to get the obstacle to decrease the health of the player on collision. This is done with a ```GetComponent``` method to interact with int values in a different class.

I then create a Spawnpoint, which spawns these obstacles every second or so. These obstacles get spawned in a straight line. They all decrease the health of the player. But I want to call the Spawnpoint at different places instead of just the one place. Spawnpoint 1 is at the top. Spawnpoint 2 is in the middle. And Spawnpoint 3 is on the bottom. 

## Week 7 - _October 20th, 2019_

I want 2 of the Spawnpoints to span obstacles at the same time. Either 1 & 2, 2 & 3 or 1 & 3. Each one one of these is an obstacle pattern. Spawnpoint 1 & 2 will be ObstaclePattern1. Spawnpoint 2 & 3 will be ObstaclePattern2. Spawnpoint 1 & 3 will be ObstaclePattern3. These 3 obstacle patterns are all packed as prefabs. The Spawnpoints are added to an array of size 3 in Spawner. This picks the obstacle patterns at random using the ```Random.Range``` function to pick a number from 1 to 3 and creates the obstacle pattern of that index.

[Here is the video I followed](https://www.youtube.com/watch?v=FVCW5189evI)

## Week 9 - _November 8th, 2019_

I begin making menus. I follow the tutorial [here](https://www.youtube.com/watch?v=zc8ac_qUXQY&feature=youtu.be) to make a main menu with buttons for **Play**, **Options** and **Quit** and got them all functioning. 

## Prototype showcase - _November 15th, 2019_
I met with my lecturer and designer to do a prototype showcase. We were all happy with the progress.

## Week 10

For visual stimulation, we need to exaggerate the impact of a player/obstacle collision. The first step I took, was adding a particle effect to my obstacle. This wouldn't be displaying all time. It only gets instantiated on the frame of a player/obstacle collision. I added some color and noise to the particle effects.

The next step is to add camera shake for on collision detection. I do this by creating a camera shake animation. This is done by moving the camera a few pixels to the left and then recenter. Then move it a few pixels to the right and recenter. This all takes place within a few milliseconds. 

Then, I add a scrolling background to my game. This gives the illusion of motion and better immersion. I do this by creating a sprite [here](https://sketch.io/sketchpad/). I ensure that both ends meet at the same Y level. This make it look like one continuous sprite as opposed to 2 cycling sprites. I set the values of ```StartX``` and ```EndX```. These values will be used to signify where the sprite starts and ends. When it goes off the screen it snaps back to the original place.

This makes the game look a lot nicer. I add the scrolling background to the top too. This gives the feeling of being in an asteroid belt. I add another layer of scrolling background on the top and bottom. I put it behind the original layer, make it darker and set it to scroll at a slower speed. This gives the illusion of depth of field.

[Here is the video I followed](https://www.youtube.com/watch?v=WYpmTtz8_1k)

I then begin making a score manager. I have a collider behind the player that detects when an obstacle passes it. This meant to increment the score for every obstacle that doesn't hit the player, hits the score manager. 
**Issue**: the score tracker is not accurate. It seems to return back to 0 at will. I made sure not to have any code that resets the counter.
**Issue Resolution**: I met with Matthew and we both agreed that incrementing the score for every frame is a suitable workaround.

## Week 11

**Issue**: The hierarchy gets congesting with objects as the game goes on due to all the obstacle spawning.
**Issue resolution**: I use the destroyer class to set a lifetime on the obstacles of 5 seconds or so. This means they don't go on forever when they don't collide with anything. The destroys the game object after 5 seconds. I also put a lifetime on the Spanwers which is much shorter as they only need a single frame to do their job. So I set their lifetime to 1-2 seconds.

Now, I want to display my health as text in the top-left corner. I start by making a text object in the Player script. I then use a ```health.ToString()``` to make it accessible. I then go back to Unity and make a UI object to the desired size and style. I then drag this UI into the ```healthDisplay```  slot in the Player script on Player.

I want to display my score as text in the top-middle section. I start by making a text object in the Player script. I then use a ```score.ToString()``` to make it accessible. I then go back to Unity and make a UI object to the desired size and style. I then drag this UI into the ```scoreDisplay```  slot in the Player script on Player.

I want to display my speed as text in the top-right section. I start by making a text object in the Spawner script. I want to display speed as a counter-act to the time between spawns. As the the time between spawns goes down, the overall speed and intensity of the game is increased. I then use a ```speed.ToString()``` to make it accessible. I then go back to Unity and make a UI object to the desired size and style. I then drag this UI into the ```speedDisplay```  slot in the Spawner script on Spawner.

I then make a game over UI. I create a canvas that displays the final score and and QUIT button that returns you to the main menu. When health hits 0, the canvas is activated. **Issue**: Score keeps going up even when game is over. **Issue Resolution**: I use an if/else with boolean values to stop the counter. I drag the ```gameOverUI``` into the Player slot.

I then make a pause UI. I create a canvas that displays the a RESUME button and and QUIT button that returns you to the main menu. When Esc is pressed, the canvas is activated and pauses game. **Issue**: Score keeps going up even when game is paused. **Issue Resolution**: I use an if/else with boolean values to stop the counter. I drag the ```pauseMenuUI``` into the Player slot.

[Here is the video I follwed](https://www.youtube.com/watch?v=ft-uk8xGOTs&t=42s)

## Week 12

I then make a tutorial level. The tutorial level moves at a slower pace and the player cannot die in it. You can use the Esc button to skip the tutorial. 

## Conclusion
My developer and I feel the game is at an acceptable level. I feel my designer was very open and helpful. I was happy with the design document and sprites. The major stumbling block was the score system. First, it wouldn't register collisions on the score manager. And then secondly, it wouldn't stop going up when the game was paused or over. Another blockage was outputing the score on the canvas. This was because I could not implement a display method on a packaged prefab.

If I was to take this game further, I would add a scoreboard, I would add coins and I would add some sort of a daily rewards system. 

 
