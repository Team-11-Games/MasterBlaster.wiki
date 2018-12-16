# Week 11 (Final Week)

## Tatiana
For the final week Tatiana has been trying to fix the health bars and fixing the enemy AI. She has found that all the code that was done in C++ just isn't working and has tried hours to debug it but nothing. She then moved on to starting from scratch and do it in blueprints and in unreal. It works now but the takeDamage for the units still has a lot of bugs so in the perspective of the game, we are still working on it. Also, the enemyAI kept looping so Tatiana took care of that. There was never a point where Tatiana put that it shouldn't be doing something anymore which is the whole point of a behavioral tree. 

## Nic
For the final week Nic has been squashing bugs and fixing crashes with the game state. He found many areas where actors were holding on to pointers for other actors, which prevented Unreal from garbage collecting actors marked for destruction. Actors were unexpectedly getting stuck in a "Pending Kill" state because of these dangling references. After the clean-up, the game is now crash free. While he was at it, he refactored several areas of the game to make them more flexible and maintainable in preparation for some rapid iterations before the big demo.

He also made an in-game tutorial for new players that is pretty awesome. It's as simple UI flipbook that displays at the beginning of each match and can be dismissed at any point.  

Nic also took on finishing the enemy AI for Tatiana. He used the behavior tree he made last week to control the AI's actions, and quickly brought the AI into a workable state. He is ~~god's greatest gift to team 11~~ awesome.

# Week 10

## Tatiana
Tatiana worked on making the enemy shoot. After a few days, she asked Travis for help since he knows more about it. Then, Tatiana went to work more on the AI of the enemy. She used a behavior tree. With the complications of C++ and using blueprints, Tatiana has had a lot of learning to do. It's also hard to debug because any change of C++ code requires a build and compile on unreal which takes at least 5 minutes every time, so for any small change it is annoying. Now, Tatiana is very close to having the enemy move and shoot to desired locations. When she is done debugging, she wants to make the AI more sophisticated with moving behind the boxes or using health to calculate which movement it should make. First, she has to fix the health though so it's working properly. We have been pushing it to the side for the longest time but there is no slacking anymore.
![](https://github.com/Team-11-Games/MasterBlaster/blob/EnemyAI/Pictures/Week10/EnemyBT.JPG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/EnemyAI/Pictures/Week10/UnitServiceEnemyBT.JPG)

## Nic
This week Nic made Mr. Boom, the automated turret of extreme danger. Mr. Boom spawns into the map like regular enemies, but instead fires six low damage projectiles directly at the nearest player unit in range. The idea is to have a stationary enemy variant that causes chaos with multiple shots, but is less effective at straight up killing units. 

Nic also investigated the crashing issues and believes he has found the cause. God have mercy on his soul if he's right.
 
## Travis


# Week 9

## Tatiana
Tatiana is working on enemy AI. First, making sure that the enemy always shoots in the right direction and always shoots. There were some glitches with that for test day. Second, she will make sure that the enemy will not always make the shot to make the game more fun and have a more human-like enemy. Thirdly, she will make sure that the player can move and shoot, shoot, or just move when it's their turn if needed using their action points. This will be done over the next week and a half to have it ready for last minute bugs before Thanksgiving break. 
![](https://github.com/Team-11-Games/MasterBlaster/blob/EnemyAI/Pictures/Week9/BasicEnemy.JPG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/EnemyAI/Pictures/Week9/BasicEnemy2.JPG)

## Nic
For week 9, Nic has been continuing his quality of life improvements. This week he removed our placeholder unit sprites, and replaced them with properly animated stick characters. The new characters have both idle and run animations, and this animations play at the appropriate times. Nic noticed that these changes actually helped the player experience more than he thought they would. In our game, while a unit is moving it cannot run or shoot, and player commands to that unit are ignored. When the game didn't have animations, the line between that running state and idle state could be hard to see as the unit slowed to a stop. The animation states do a wonderful job of showing what state a unit was in. 
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/IMG_1260.JPG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/IMG_1261.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/IMG_1262.JPG)

## Travis
Travis has continued to improve the ricochet raycast. He has also started implementing a new shooting process using the keyboard instead of mouse, making it feel smoother. He is adding a bobbing effect to this raycast to add to the difficulty of hitting a perfect shot.

***

# Week 8
Our game showed up to the playtest in a state we were not happy with. We were missing some features we really wanted, had difficulties teaching our testers how to play, and experienced some bugs and crashes. 

## Tatiana
Tatiana was out most of the week and knows she will be working on it all of next week. She has to work on the enemy AI.

## Travis
Travis worked on a ricochet raycast, allowing the player to more easily see where the projectile will travel when fired.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/week_8.PNG)

## Nic
For his part, Nic spent this week on quality-of-life and stability improvements. 

### Stability
For the stability issues, Nic went bug hunting and cleaned up most offenders. After his crusade, he has been unable to reproduce any of the crashes experienced during the playtest.

### Quality of life
Nic noticed that players would often get confused when they switched their selected unit. The UI to indicate the selected unit was not sufficient to inform the player the switch happened. The player camera now snaps to the unit selected by the TAB key (the switch unit key). It makes it much clearer which unit you are commanding. Another issue Nic noticed with the camera system was the confusion generated by moving units. After a player moved their unit, it would sometimes move off-screen. After the unit moves off screen, there was a pretty good chance the player would get confused. Nic took a look at how XCOM 2 handled the camera during player commands, and he noticed that the camera would always follow soldiers as they moved across the map. Stealing that idea, our camera will now glide to and follow units while they run. The intended effect of this change is to better show players the effect of their commands.

***

# Week 7

## Tatiana
Leading up to play test day, Tatiana was in charge of making sure there were functioning enemies. This means Tatiana had to make sure the turn system was working correctly, enemies could shoot if in range, and try to fix the health bar. Tatiana had to learn how to work around using C++ and reading code her teammates wrote to be able to understand what she had to change and alter. With this said, she was able to get the correct enemies to shoot back when the players got close to her. However, there was something wrong with the vector math and Tatiana hadn't worked on that part, so she tried to fix it. Unfortunately, she couldn't in so little time.

## Travis
Leading up to the play test, Travis worked on unit damage, allowing the friendly and enemy units to take damage when hit by the projectile. Nic assisted him with killing the units.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/week_7.PNG)

## Nic
For the week leading up to the big play test, Nic worked on an amazing system for spawning elements into the game's tile maps at run-time. It's a huge step in keeping our game's system modular and modifiable. Every room we make for the level generation system is now a tile map with two layers, level geometry and spawns. The level geometry layer is a static layer that simply defines the shape of the room and static obstacles in it. The spawn layer is hidden in game, and marked with special elements of the tile set that signify what actor to spawn at that location in the level. The red E marks an enemy unit spawn point, and the box with a shield in it is where cover elements are placed. This system can be easily expanded to spawn more varied, dynamic actors into the level at run time.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/LevelGen.JPG)

***

# Week 6

## Travis
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/week_6.PNG)

## Nic
For week 6, Nic worked on tightening up the player controls. The player camera is now prohibited from panning outside of the level, through the level, or so far away from the level that nothing is visible anymore. He also added some more rooms to the level generation system, increased the unit movement range, and began work a new spawn system that will make it easier to insert actors into the generated levels, that he can hopefully explain better next week when it should be done.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/Week6.JPG)

## Tatiana
Tatiana spent most of this week setting up her laptop and making sure everything was working properly. Tatiana started looking into the enemy AI.

***

# Week 5

## Nic
This week Nic has been scrambling to get features in for our first playable demo. He hooked up the turn system with the rest of the game's systems to refresh player units action points and restrict player controls on the enemy turn. He also helped Travis get the projectile system into the game just in time for the demo, with 40 minutes to spare, because he's an Unreal Wizard.

## Tatiana
Tatiana realized that what she was seeing on her computer the last week was not the same thing her teammates were seeing on their screen. She is going to buy a new laptop or borrow one in the meantime since she believes it has something to do with her physical computer and not GitHub.

## Travis
This week, Travis continued working on the projectiles to make them match the paper drawing theme.

***

# Week 4

## Tatiana
Week 4 on working on the project, Tatiana did the turn system. There has been A LOT of computer problems with running the project on her laptop. Almost every time she pulls from GitHub, she has a building error. She thinks it's her computer and is trying to see if she could get another laptop for the remaining of the project. She tried to re-download unreal and visual studios, but the build and running issues are still there. It's weird because Nic and Travis don't have any problems and Tatiana is spending hours fixing this problems each week. Sometimes she has to ask Nic for help and they spend a few hours trying to come up with solutions. Tatiana is definitely going to have to do something about this because at this rate she will not be able to get anything done. Moreover, Tatiana went back to try to fix the health bar. She tried to check if she could see any visible errors in the health variables in the C++ code but could not see anything. She should have asked help beforehand and will learn from this mistake. She knows she needs to know how to test if variables are functioning properly. Furthermore, Tatiana also made the power point for the first playable presentation. For the future, she has to work on enemy AI, fixing the health bar and the pause menu, put some audio, and making a game over menu. She has a lot to do before test day in 2 weeks and needs to fix her computer problems.

![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week4/health.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week4/main_menu.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week4/pause.PNG)


## Nic
For week 4, Nic made all sorts of stuff. This week he made the Player Control System, The Unit Selection System, the Unit Movement System, and Basic Unit Spawning. He spent most of his time on the unit movement system.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week4/Week4Nic.png)

## Travis
Week 4, Travis worked extensively trying to direct the projectile along the raycast. He found great difficulty in creating the 2D direction in a 3D world. Luckily, Nic was able to assist him on the final angle. Travis also finished and linked the fire action to the player controls.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week4/Travis.PNG)

***

# Week 3

## Tatiana
Week 3 on working on the project, Tatiana finished the Main Menu with start and quit Game buttons. Tatiana also made a Pause Menu but it is not working. After trying out many potential solutions, she came to the conclusion that it has to do with the player controls still not implemented. We will have to wait and see if it's true. If not, she will go back and fix it. Testing has been the hardest challenge at this point for Tatiana. Likewise, she implemented a health bar for the players and she was able to connect it to each player. However, when she binds the variable to the progress bar, it doesn't change nor starts at a full 100%, which it definitely should.

## Nic
For week 3, Nic finished the second iteration of the level generator. In this version, the level generator accepts a library of rooms that are designed by hand, and places them in a random order such that each room fits with the next. It looks a little something like this: 
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/C9vLh9E%20-%20Imgur.jpg)


The code behind it is split across several functions to make editing less of a nightmare: 
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/NewPics/KhTNKce%20-%20Imgur.jpg)

With this system, rooms can be added and removed from the library easily.

As an added bonus, the level generator accepts a seed for the random number generator it uses (or seeds itself randomly if none is provided).

## Travis
Week 3, Travis researched raycasting and struggled with finding an easy solution. He decided to get the unit's location and the location of the mouse. With those, he could draw a line between them so that the player can direct their shot easily.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week3/Travis.PNG)

***

# Week 2

## Tatiana
Week 2 of working on the Project, Tatiana has been looking more into AI and seeing how to implement it into the project. Tatiana is also currently working on Game State/Game Mode and the Main Menu, which she hopes to finish by Friday and have most of the basic AI code done. She is having trouble with her visual studios and Unreal engine when opening the project up when cloning from Github. She is new to C++ so she will have to do some research and have to manage her time to have this done by this weekend. Hopefully next week will just be a week of debugging and doing quick fixes to the game.

## Nic
This weekend Nic finished his first iteration of the level generation system for Master Blaster. This first attempt tries to draw the entire map by placing each tile one at a time with random deviations. It's not going to accomplish what we want. Now we're taking things in a new direction by building the individuals rooms of the map by hand and stitching them together in a random order to get a more engaging playing field.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week2/Nic1.png)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week2/Nic2.png)

Week 2 of working on project, Travis has been researching the weapons and projectiles in 2D Unreal Games. Travis is currently working on the main Blaster class and attempting to link it to the BaseUnit class. He hopes to have this done by Tuesday. After completing the blaster, Travis will work on the main Laser projectile class, which he will link to the weapon. This will include determining the launch angle based on the Unit’s movement. Speaking of movement, Travis will be working with Nick to implement the Unit movement on the generated maps. Travis is getting more familiar with implementing C++ classes in an Unreal Project. Travis hopes to have the first fired shots by Thursday.
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week2/Week2PicTravis.PNG)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week2/Week2PicTravis2.PNG)

# Week 1
We met up on Monday after presenting our game proposal to talk about how we were going to make our first playable. We looked at all the things we wanted to have by our first playable from our game proposal and wrote down what each of us had to do based off our roles. We decided that the most important piece is the unit system, which includes hp, mobility, and location for player/enemy units. Thus, by Monday, Travis hopes to have that up and running. Tatiana will have some basic moves the enemy AI can do relevant to its location on the map. Nic will have the "Art" and some basic map generation. Again, we hope to have this all by Monday, where we will re-group and discuss any problems/recommendations and more tasks to bring us one step closer to our first playable.

Travis: Gameplay Programming/Audio
Tatiana: Enemy AI/ Decision Making/ Audio
Nic: Level Generation/ Unit Pathfinding/ "Art"

https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week1/1.jpg
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week1/2.jpg)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week1/3.jpg)
![](https://github.com/Team-11-Games/MasterBlaster/blob/master/Pictures/Week1/4.jpg)


# Game Proposal
Master Blaster is a game that uses concepts from X-Com and Steamworld Heist. It is a 2D turn-based strategy game. We will be using unreal as our engine.

We basically want the game to be like Steamworld Heist but with stick figures as the art, smarter enemies, and projectiles combat. We want everything to have a health bar and have randomly generated level generation.

Work Breakdown: Travis: Gameplay Programming/Audio Tatiana: Enemy AI/ Decision Making/ Audio Nic: Level Generation/ Unit Pathfinding/ "Art"

First Playable: We want to have a basic map generation, unit movement, projectile combat, and basic enemy AI for our first playable.

Final Playable: We want to have "advanced" map generation, weapon variety(each weapon has a certain power and different functions), enemyAI (the more advanced the better), basic connection between levels, and simple squad setup on the screen. Some things that we might add if time allows is unit abilities, such as items and perks, and as many weapon varieties as can.
