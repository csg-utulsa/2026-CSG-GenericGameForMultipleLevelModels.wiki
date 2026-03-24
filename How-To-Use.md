# Overview
This level bootstrapping tool is a simple 2-window process. One window is used for importing your terrain/level object, the other populates it with simple game objects.


# Part 1 (Terrain Creator)
The first tool can be found by going to the top bar in the unity editor and following `Window>Quick Start> Level Terrain Creator`
This will bring up the Terrain Creator

<img width="801" height="415" alt="image" src="https://github.com/user-attachments/assets/3bd0712a-e4cb-4094-b689-5fdc445ff1cd" />

From here select either your Level Object file, or your Terrain Data asset if you have it.

This will show you the path to where that asset is located and give you a button to quick select the asset in your Project view if you need to find it.

There is also an option to generate a Asset Spawn Point for the Bootstrapper in part 2. ( _This will create an empty game object for you to move in the scene_ )

When ready, click `Import Into Scene` and your level will be imported with a navmesh generated on it.
<img width="1050" height="502" alt="image" src="https://github.com/user-attachments/assets/cc216464-0e88-428b-8e32-c0fefd16db59" />


# Part 2 (Bootstrapper)
The Level Bootstrapper is your portal to populate your level with gameplay assets. This not only generates the core assets required to play the game, but also additional things to give your level life.

<img width="947" height="430" alt="image" src="https://github.com/user-attachments/assets/5135dd3e-462a-4c86-8226-fe4bfbc8bd05" />

Your asset categories include
* Core assets (things the game needs to run)
* Level Portals (Teleport to a new scene)
* Pickups (Weapons and Items)
* Enemies (Both static and Patrolling)

When selecting options, you will get drop downs to specify how many items you want
<img width="946" height="159" alt="image" src="https://github.com/user-attachments/assets/62393d18-75d9-4734-a576-2ced4d583b3e" />

When you have your desired choices, click `Create Selected Choices`

# Part 3 Cleanup
If you have additional things you would like to add, you can keep moving the spawn point around and clicking `Create Selected Choices` in the Level Bootstrapper window. If you are done adding things, feel free to delete the spawn point.

Position enemies in the desired spots. Each enemy type behaves differently.

Static enemies will stay in place unless the player gets too close, or nearby enemies call for help.

<img width="377" height="289" alt="image" src="https://github.com/user-attachments/assets/cca8ea39-ac3e-46a4-b214-cafd61071a76" />

Patrolling Enemies will spawn with a matching `"EnemyName"patrolPath` game object. This is the path that the enemy will patrol along.

<img width="778" height="450" alt="image" src="https://github.com/user-attachments/assets/ef50e120-d6a2-4c22-acfe-b4dedc15e9d1" />

Items can just be placed on the ground as required.

# Finished
Now your level is ready to go. Click play and see how it flows!

<img width="913" height="512" alt="image" src="https://github.com/user-attachments/assets/bba8df5c-1ba5-447a-8b79-667c1ebccaab" />
