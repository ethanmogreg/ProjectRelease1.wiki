# Overview

Inari is a 2D hack-and-slash platformer created as a capstone project by students at Columbia College Chicago. This goes into my contributions for the first playable release of our project, as it was the project I had the biggest impact on so far in the class. I was involved in enemy behavior, hit-stun, checkpoints, determining metrics and level creation using tiles. 

# Enemies

[Enemy Follow AI](https://user-images.githubusercontent.com/72125709/197544146-6fec5e14-267b-4e11-9fa6-b6c5fd17f434.mp4)

Initially the game was designed to be a beat 'em up, so I wrote a script to replicate enemy behavior in that genre. The game I was basing it off the most is [Fight'N Rage](https://store.steampowered.com/app/674520/FightN_Rage/), I noticed enemies in the game generally stay still until the player goes within a certain distance of them, which they then follow the player. 

![enmiesstatyingstill](https://user-images.githubusercontent.com/72125709/197551730-ca6ad811-d993-4224-b29c-b47aa9008958.png)

Example of enemies in Fight'N Rage staying still before player comes within a certain range. 

The script makes enemies follow the player if they are within the "chase distance," they also have a stop distance so they stop at a certain point in front of the player so they don't push the player. They also freeze if they are hit by the player's attack which makes them stop for a default of 0.2 seconds, this allows for combos when the enemies are hit while frozen, which is an essential part of the genre.

[Enemy Hit-stun](https://user-images.githubusercontent.com/72125709/197553364-78745385-d4c7-4e6c-a707-9d9b75e6d6be.mp4)

We decided that we thought the game would be better fit as a 2D hack-and-slash platformer similar to [Dust: An Elysian Tail](https://store.steampowered.com/app/236090/Dust_An_Elysian_Tail/)





