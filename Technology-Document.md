#Technology Document#

##UML##

###Scene manager###
![Scene Manager UML](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Tech%20Document/SceneManagerUML.png?raw=true)

##Code Style##

###1.Classes###

The first letter of the name of a class is an uppercase. Some classes may have a prefix before the name, so it can give some information about what kind of class it is, in that case, the prefix doesn't go with an uppercase, but after it, at the beginning of the original name, it will do so.

_Example:_
* Class Weapon , and then, class wpnLongSword. 
* At this example, it will be a Polymorphism being applied: there are lots of different types of weapons, so there's an original class "Weapon" and then, every weapon inherits from this class, so each weapon class will have the "wpn-" prefix showing that it's a weapon, an because it's a prefix it doesn't begin with uppercase until it begins the weapon's name, that in this case is "LongSword".

**Established class prefixes**

* **_j1-_** : the class is a base module of the game engine. _Example_ : j1Render, j1Audio, j1SceneManager,...
* **_sn-_** : the class is a scene. _Example_ : snIntro, snDungeon1, snOutdoor1,...


###2.Methods and Functions###

The beginning of the function's name goes in uppercase. If this name is composed by more than one word, these will be all togheter without any separation between them, and the beginning of each word goes in uppercase.

_Example:_
* void BestFunctionOfTheGame();
* As it's seen, the function name is "Best function of the game", an because it'ss composed by more than one word, these all go together being separated only by the first letter of each word that goes in uppercase.

###3.Attributes and variables###

The name of a variable will always be written in lowercase, and if it composed by more than one word, these will be separated by a low bar "_".

_Example:_
* bool example_of_variable;
* As it's seen, the variable's name is "example of variable" and because it's composed by more than one word, these go separated by a low bar, and  they are always in lowercase.

###4.Declaration of variables###

When there's a group of variables of a class being declared, they have to be aligned.

_Example:_

Wrong:

     int variable1;
     double variable2;
     char variable3;

Right:

     int        variable1;
     double     variable2;
     char       variable3;

###5.Organization of functions###

If there are lots of code lines dispersed inside a function's definition, so it looks chaotic, divide and regroup these code lines, in new methods accodring to it's functionality. This way, we can have a more clear and organized code, an get an easy way to navigate through the code, knwoing where to find anything easily.

_Example:_

* We are creating all the scene in one single method called Start(), and we have the code in that method all messy, so we divide this code in smaller methods, for example, those lines of code that create the building go in one single method called CreateBuilding(), and this method replaces those lines of code at the Start() method. 


###6.Comentaries###

There are these kinds of comentaries:

* Normal comentaries that are along all the code, wich make a short definition of what a function does, or remark the functionality of a block of code. These comentaries stay when the code is finished.

* //NOTE : these comentaries are put before a function that still has to be finishied, or to advised or give indications to the other programmers. These comentaries have to disappear when the code is finished, but not in a urgent way.

* //WARNING : these comentaries indicates that there's something that has to be changed urgently. It can be something that has been used temporaly but is not good for the final code, something that creates a big bug, or a memory leak,... These comentaries have to disappear when the code is finished, and what they indicate have to be changed urgently.

##Target Hardware##

PC that satisfies the next minimum requirements or better:

* *OS:* Windows XP
* *CPU:* 1.3 GHz Pentium® IV
* *GPU:* 128 MB PCIe NVIDIA GeForce FX 5500
* *Memory:* 256 MB of RAM
* *Storage:* 1 GB of avaliable space

(these are the requirements of the orignal Diablo II, but, as we are going to do a lot lesser version of it, these requirements will go down, then, this data will be updated)

##Performance budgets##

(_Now in development_)

##Branching policy##

We will do use of the branching system, but under certain conditions:

* We won't use the branches with the purpose of modifying code apart from the master branch, because this would cause problems when merging. Maybe we use this system for an exception case where someone wants to try to code something that can be very risky, but unless it's totally necessary, we will just use the master branch for programming.

* To avoid any problem that can be caused due to code conflits when syncing, be sure to sync before modifying anyting, this way we can avoid lots of conflicts.

* We will use the branches for other purposes relative to this repository, for example, a branch for the wiki images (because these can only be used at the wiki if they are uploaded on internet), or for the repository page. Any other purpose that is apart from programming can have a branch, because there won't be need to merge anything, is just to have some thing that doesn't form part of the code at the repository.

* **The prototyping rule has been abolished due to bad efficiency, and too many uses of prototyping instead of adding simples features to the normal code**

##Version list##

Releases of each version of the game


(_Now in development_)

###Version 0.1###
*19/03/16*

* A map with a very simple concept with grass and rocks, including walkability tiles.
* A player shown as a debug tile and movement with WASD (only 4 directions).
* A camera that follows the player.
* A simple User Interface Intro.
* Music on main menu and in-game.

###Version 0.2###
*28/03/16*

* In-game Menu and HUD, but not 100% functional.
* Camera culling implemented. 
* Resource and life on debug mode.
* Lineal movement for character

###Version 0.3###
*2/04/16*

* Pathfinding movement for character.
* Character moving with functional idle/walking/running animation.
* Entity manager implemented with one enemy (not totally functional though)
* Cursor
* Outdoor and dungeon maps concept.


###Version 0.4###
*7/04/16*

* Character stats working (life, mana, attack stat & defense stat totally functional)
* Enemy pathfinding
* Skill Menu (Inside HUD)
* Layered painting
* Maps finished and transitions between them (portals)

###Version 0.5###
*13/04/16*

* Character attack implemented.
* Character attack and damage animation.
* Simple NPCs (VERY OPTIONAL)
* New enemy
* Pickable gold (VERY OPTIONAL)

###Version 0.6###
*04/05/16*

* Sound enemies.
* Sound player hit damage.
* Sound player attack.
* Cursor animation.
* Change Mana for Blood.
* Fix Hp bar.
* Fix player run.
* Open Skill Tree.
* Portals.
* Outdoor and Dungeon Map.
* Updated HUD.

###Version 0.7###
*09/05/16*

* Ranged attack.
* New items.
* New inventory.
* Skill tree.
* Character stats.

###Version 0.8###
*12/05/16*

* Add Graphical User interface Skills. 
* Fix Bug busting.
* UI minor fixes.
* Map dungeon.
* Map outdoor.
* Life bar scalation.
* Particle system fix.
* Add new types of enemies.
* Add random respawn.
* Add random enemies.


###Version 0.9###
*13/05/16*

* Two new dungeon maps.
* Random spawn for player and enemies.
* New enemies.
* New bosses.
* Skill system implemented.
* Customizable stats.
* New items.
* New Minimap.

###Version 1.0###
*30/05/16*

* Three possible stages (player has to play two of them to win the game):
* 2 Dungeons.
* 1 Outdoor.
* Fully functional skills.
* Improve skills if upgraded more than once (from level 1 to level 5).
* Spells with particles.
* Item sprites.
* Drop sprite.
* Inventory sprite.
* Save & Load.
* Game balancing.
* Feedback.
* When player is able to upgrade a skill.
* When an item can’t be picked.
* Reprogrammable keys.

##Build delivery method##

* The build delivery method is done manually by the Code responsible when the group decides if we are ready to build 
the project, so anyone touches the code until it's done.