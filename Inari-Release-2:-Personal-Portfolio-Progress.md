# Overview

Inari is a 2D hack-and-slash platformer created as a capstone project by students at Columbia College Chicago. The repo can be found [here.](https://github.com/karenspriggs/INARI) The game is also playable on [Itch](https://bentocat.itch.io/inari)  This goes into my contributions for the first playable release of our project, as it was the project I had the biggest impact on so far in the class. I was involved in enemy behavior, hit-stun, checkpoints, determining metrics and level creation using tiles. 

## Enemies

### [Enemy Follow AI (video)](https://user-images.githubusercontent.com/72125709/197544146-6fec5e14-267b-4e11-9fa6-b6c5fd17f434.mp4)

Initially the game was designed to be a beat 'em up, so I wrote a script to replicate enemy behavior in that genre. The game I was basing it off the most is [Fight'N Rage](https://store.steampowered.com/app/674520/FightN_Rage/), I noticed enemies in the game generally stay still until the player goes within a certain distance of them, which they then follow the player. 

![enmiesstatyingstill](https://user-images.githubusercontent.com/72125709/197551730-ca6ad811-d993-4224-b29c-b47aa9008958.png)

Example of enemies in Fight'N Rage staying still before player comes within a certain range. 

The script makes enemies follow the player if they are within the "chase distance," they also have a stop distance so they stop at a certain point in front of the player so they don't push the player. They also freeze if they are hit by the player's attack which makes them stop for a default of 0.2 seconds, this allows for combos when the enemies are hit while frozen, which is an essential part of the genre.

### [Enemy Hit-stun (video)](https://user-images.githubusercontent.com/72125709/197553364-78745385-d4c7-4e6c-a707-9d9b75e6d6be.mp4)

We decided that we thought the game would be better fit as a 2D hack-and-slash platformer similar to [Dust: An Elysian Tail](https://store.steampowered.com/app/236090/Dust_An_Elysian_Tail/) than as a beat 'em up, which meant the enemies going to location of the player wouldn't work for grounded enemies, but adding rigidbody 2D and gravity to the enemies prevented them from following the player in the air. However, once we add flying enemies we will likely not add gravity to them, at the moment the player has no threats or obstacles by being in the air so having enemies that can challenge the player in the air will be a needed change. 

## Metrics and Level

I was responsible for creating the level of the playable demo of our game as well as figuring out the metrics. 

![inari height](https://user-images.githubusercontent.com/72125709/197557303-43e97dc9-846c-42f1-8d83-b19d2420b481.png)

Inari (the player character) is 3 tiles high and 1 tile wide, so Inari cannot go under 1 or 2 tiles high, however in the future we will likely have a slide or crawl that will allow the player to go under this height. 


### [Metrics test level (video)](https://user-images.githubusercontent.com/72125709/197559092-3788e079-69de-4687-ae8e-2b478e847de5.mp4)
Inari's standard jump is 4 tiles high, while a double-jump is 2 tiles high, so Inari can get up anywhere that is 6 tiles high without using a wall-jump. I felt that the double-jump should mostly be used for additional air-time rather than being used as a a second jump, so that way wall-jumps are more important for getting the player up to higher places. The dash is 12 tiles long which greatly helps with our goal for the game feeling fast-paced, and can be used as both an attack and helping Inari reach places that are otherwise unreachable with just a jump and double-jump. The white tiles in the video are tagged as ground while the black tiles are tagged as walls, originally the player could only wall-jump on tiles tagged as "walls" but this caused some problems so we no longer use the tiles this way and all of the tiles for our first playable level was tagged only as "Ground." 
 
###  [Checkpoints (video)](https://user-images.githubusercontent.com/72125709/197562934-f79b9742-c603-4796-8621-a1737d914d3a.mp4)
After having the metrics figured out and having killable enemies who also attack the player, we needed checkpoints for our level. I had it so the colliders for the checkpoints are turned off after the player comes in contact with them, so they will always transform to the most recent checkpoint they collided with, and cannot re-collide with a checkpoint or previous checkpoints. The checkpoint colliders for the first playable go up high enough to where they are unavoidable by the player. After implementing checkpoints I could then move on to create the playable level. 

![zoomedoutlevel](https://user-images.githubusercontent.com/72125709/197564272-8565adf9-9b72-4d9b-83e5-5df314676104.png)

This is what the full level looks like in the scene view. Unlike the tile testing level which was strictly for testing metrics, I wanted the demo to resemble how our first level(s) will end up looking like. Our idea for the first level was to have Inari running across rooftops of a Japanese village that was invaded by demons, I tried to make the first part of the demo level show how that might play. One thing that I wanted to include in the level but didn't are ramps, I decided not to include them since using dash on them sends the players flying which is not something we want to happen. But having ramps would help out with having verticality in the level that can be walked up rather than only jumped up. 


### [Level Part 1 (video)](https://user-images.githubusercontent.com/72125709/197566229-5e1a917f-cbd7-4fd9-b827-81c0f5a0dce7.mp4)

The first part of the level teaches the player the basic controls- first starting out with a simple 4-tile high jump, then a very low-risk enemy encounter where they experience combat for the first time. Next there is (what is supposed to be) a 7-tile tall house, which is just out of reach for a jump and wall-jump which is 6 tiles high, requiring the player to use their wall-jump to advance. This is where I set the first camera change as the camera shouldn't be so close up when there is platforming required, but strictly combat-focused areas are zoomed in. I realize that in the demo level, I should have included something that requires the dash to advance, as many players who play-tested quickly forgot the dash was in the game after using it once, even though it's something we want used very often, which is why I had it cost only 1 energy, while the player can recover 5 energy after killing an enemy. 

The player then has to fight some more Bakeneko enemies, and there are 2 platforms that are meant to be rooftops of a Japanese house. So while there are climbable "houses" in the level, there are also rooftops that act as platforms. These platforms are long which allows for less awkward combat with enemies than if they were on smaller platforms. I also avoided putting enemies near walls throughout the level as there is a glitch that sends the player through the tiles if they are hit by specifically the Kappa enemies, which was a situation I wanted to be avoided in the demo. 

The Kappa (the stronger enemy) is introduced after the player has encountered the bakeneko three times now, so the player is hopefully used to the already existing enemy. There is one Kappa below a rooftop and one above, so while it's introducing 2 Kappa's at once, the player still fights one at a time. Overall I wanted the level to have a good mix of platforming parts requiring a regular jump/double-jump while also having parts that require wall-jumps. I realize there are parts that come across as unintuitive to the player after play-testing, some players don't like wall-jumping on the same wall rather than having two walls they can use. There are also parts where the player can wall-jump, dash, then jump into wall-jump into double-jump (seen at 0:22 in the video), but I shouldn't have included things like that as they are not used to the controls as first-time players. 



### [Level Part 2 (video)](https://user-images.githubusercontent.com/72125709/197574980-51023456-185c-4a52-8e94-259cee59ef4d.mp4)

The player then has to climb what is meant to resemble a tall Japanese tower, though unfortunately it also looks like a Christmas tree. Originally there were enemies on the tower, but it kept creating the issue of the player being hit into the tiles where they can't escape from, so I decided to not include enemies on the tower after all. My overall hope with it was to add variety to the level and for the player to really have to use their wall-jumping and platforming to advance, having a section that's only that without any combat, I was mostly trying to think of different ways to use the one black tile. Next the player has to go down what is meant to be a well into an underground area. There is a border after the well if they try to keep going right, in the final game something like a large fire would likely be used to act as border. I wanted to have the underground part since I could then use tiles in various different ways compared to on the surface where everything was meant to be rooftops or houses of the village.

This part of the level is very "open" with lots of optional spots the player can go to rather than being linear, meant to replicate Dust's very open and non-linear level design, but in the future the levels will be more focused and linear as our game is not focused on exploration. There are what looks like death pits, but that's due to the camera not going as low as it should (something we figured out how to fix). The game doesn't have death pits since we want it to be more combat-focused rather than dying from failed jumps, so if the player does fall into any of the pits in the level they can simply jump out. Throughout the level there's more Bakeneko enemies than Kappa enemies who only appear occasionally, which is them being both intentionally and unintentionally stronger in the demo, as they do twice as much damage to the player than the Bakeneko, but also always attack before they die which is a glitch.


### [Level Part 3 (video)](https://user-images.githubusercontent.com/72125709/197584662-8ded2ad0-3c76-40c9-8d24-879fef256c34.mp4)

After the player leaves the underground area and has to wall-jump to the outside of the well, there is one last combat-focused area where the camera is zoomed in since I thought it would make sense to go from a platform-focused area into a combat-focused area. Having these zoomed in spots will be important for allowing the player to see the characters and art up closer. There are three checkpoints in the level: one after the second screen transition, one before the well and one in the middle of the underground area that are not shown in the videos but can be seen in the above screenshot of the level as the colliders that go up high. Overall the goal of the demo level was to provide players with the basic gameplay experience for a few minutes, and it is certainly lacking in polish compared to what we want the real levels to be like. But I think the demo level was important to learn from for what things we do or don't want to put in the final levels. 



