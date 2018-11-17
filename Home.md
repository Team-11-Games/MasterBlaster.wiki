# Week 9

# Week 8
Travis worked on ricochet raycast, allowing the player to more easily see where the projectile will travel when fired.

# Week 7
Leading up to the play test, Travis worked on unit damage, allowing the friendly and enemy units to take damage when hit by the projectile. Nic assisted him with killing the units.

# Week 6
For the week leading up to the big play test, Nic worked on an amazing system for spawning enemies and cover elements into the game's tile maps at runtime. He is truly a wizard. 
Travis worked on a new way of displaying the raycast because the debug line did not look the best.

# Week 5
Tatiana realized that what she was seeing on her computer the last week was not the same thing her teammates were seeing on their screen. She is going to buy a new laptop or borrow one in the meantime since she believes it has something to do with her physical computer and not GitHub.

# Week 4
Week 4 on working on the project, Tatiana did the turn system. There has been A LOT of computer problems with running the project on her laptop. Almost every time she pulls from GitHub, she has a building error. She thinks it's her computer and is trying to see if she could get another laptop for the remaining of the project. She tried to re-download unreal and visual studios, but the build and running issues are still there. It's weird because Nic and Travis don't have any problems and Tatiana is spending hours fixing this problems each week. Sometimes she has to ask Nic for help and they spend a few hours trying to come up with solutions. Tatiana is definitely going to have to do something about this because at this rate she will not be able to get anything done. Moreover, Tatiana went back to try to fix the health bar. She tried to check if she could see any visible errors in the health variables in the C++ code but could not see anything. She should have asked help beforehand and will learn from this mistake. She knows she needs to know how to test if variables are functioning properly. Furthermore, Tatiana also made the power point for the first playable presentation. For the future, she has to work on enemy AI, fixing the health bar and the pause menu, put some audio, and making a game over menu. She has a lot to do before test day in 2 weeks and needs to fix her computer problems.

![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week4/health.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week4/main_menu.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week4/pause.PNG)

For week 4, Nic made all sorts of stuff. This week he made the Player Control System, The Unit Selection System, the Unit Movement System, and Basic Unit Spawning. He spent most of his time on the unit movement system.
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week4/Week4Nic.png)

Week 4, Travis worked extensively trying to direct the projectile along the raycast. He found great difficulty in creating the 2D direction in a 3D world. Luckily, Nic was able to assist him on the final angle. Travis also finished and linked the fire action to the player controls.
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week4/Travis.PNG)

# Week 3
Week 3 on working on the project, Tatiana finished the Main Menu with start and quit Game buttons. Tatiana also made a Pause Menu but it is not working. After trying out many potential solutions, she came to the conclusion that it has to do with the player controls still not implemented. We will have to wait and see if it's true. If not, she will go back and fix it. Testing has been the hardest challenge at this point for Tatiana. Likewise, she implemented a health bar for the players and she was able to connect it to each player. However, when she binds the variable to the progress bar, it doesn't change nor starts at a full 100%, which it definitely should.

For week 3, Nic finished the second iteration of the level generator. In this version, the level generator accepts a library of rooms that are designed by hand, and places them in a random order such that each room fits with the next. It looks a little something like this: 
![](https://imgur.com/a/jmqX8vM)


The code behind it is split across several functions to make editing less of a nightmare: 
![](https://imgur.com/a/ZuHozsE)

With this system, rooms can be added and removed from the library easily.

As an added bonus, the level generator accepts a seed for the random number generator it uses (or seeds itself randomly if none is provided).

Week 3, Travis researched raycasting and struggled with finding an easy solution. He decided to get the unit's location and the location of the mouse. With those, he could draw a line between them so that the player can direct their shot easily.
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week3/Travis.PNG)

# Week 2
Week 2 of working on the Project, Tatiana has been looking more into AI and seeing how to implement it into the project. Tatiana is also currently working on Game State/Game Mode and the Main Menu, which she hopes to finish by Friday and have most of the basic AI code done. She is having trouble with her visual studios and Unreal engine when opening the project up when cloning from Github. She is new to C++ so she will have to do some research and have to manage her time to have this done by this weekend. Hopefully next week will just be a week of debugging and doing quick fixes to the game.

This weekend Nic finished his first iteration of the level generation system for Master Blaster. This first attempt tries to draw the entire map by placing each tile one at a time with random deviations. It's not going to accomplish what we want. Now we're taking things in a new direction by building the individuals rooms of the map by hand and stitching them together in a random order to get a more engaging playing field.
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week2/Nic1.png)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week2/Nic2.png)

Week 2 of working on project, Travis has been researching the weapons and projectiles in 2D Unreal Games. Travis is currently working on the main Blaster class and attempting to link it to the BaseUnit class. He hopes to have this done by Tuesday. After completing the blaster, Travis will work on the main Laser projectile class, which he will link to the weapon. This will include determining the launch angle based on the Unit’s movement. Speaking of movement, Travis will be working with Nick to implement the Unit movement on the generated maps. Travis is getting more familiar with implementing C++ classes in an Unreal Project. Travis hopes to have the first fired shots by Thursday.
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week2/Week2PicTravis.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week2/Week2PicTravis2.PNG)

# Week 1
We met up on Monday after presenting our game proposal to talk about how we were going to make our first playable. We looked at all the things we wanted to have by our first playable from our game proposal and wrote down what each of us had to do based off our roles. We decided that the most important piece is the unit system, which includes hp, mobility, and location for player/enemy units. Thus, by Monday, Travis hopes to have that up and running. Tatiana will have some basic moves the enemy AI can do relevant to its location on the map. Nic will have the "Art" and some basic map generation. Again, we hope to have this all by Monday, where we will re-group and discuss any problems/recommendations and more tasks to bring us one step closer to our first playable.

Travis: Gameplay Programming/Audio
Tatiana: Enemy AI/ Decision Making/ Audio
Nic: Level Generation/ Unit Pathfinding/ "Art"

https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week1/1.jpg
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week1/2.jpg)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week1/3.jpg)
![](https://github.com/Team-11-Games/MasterBlaster/blob/MainMenuandGameStates/Pictures/Week1/4.jpg)


# Game Proposal
Master Blaster is a game that uses concepts from X-Com and Steamworld Heist. It is a 2D turn-based strategy game. We will be using unreal as our engine.

We basically want the game to be like Steamworld Heist but with stick figures as the art, smarter enemies, and projectiles combat. We want everything to have a health bar and have randomly generated level generation.

Work Breakdown: Travis: Gameplay Programming/Audio Tatiana: Enemy AI/ Decision Making/ Audio Nic: Level Generation/ Unit Pathfinding/ "Art"

First Playable: We want to have a basic map generation, unit movement, projectile combat, and basic enemy AI for our first playable.

Final Playable: We want to have "advanced" map generation, weapon variety(each weapon has a certain power and different functions), enemyAI (the more advanced the better), basic connection between levels, and simple squad setup on the screen. Some things that we might add if time allows is unit abilities, such as items and perks, and as many weapon varieties as can.
