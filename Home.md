**Welcome to the Battleships wiki!**

**Game title: Battleship.**

Team members: Anuar Kopzhassarov (4325389), Temirlan Khaiyrmullin (100061382), Koo Han Ruey (100075121)

***

**Overview**

Battleship (also Battleships or Sea Battle[1]) is a guessing game for two players. The object is to sink the opponent's entire fleet without him sinking the player's fleet first. In this updated version, both the player and the computer get extra firepower from military aircraft and support weapons. There are even scenarios that start a player off in a pre-played game that he must resume (and overcome a bleak scenario). 

***

**Game flow**
![](wiki/image/image1.jpeg)

User Interface ![](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwi9g7rzhrHWAhVMNo8KHcq0DUwQjRwIBw&url=%2Furl%3Fsa%3Di%26rct%3Dj%26q%3D%26esrc%3Ds%26source%3Dimages%26cd%3D%26cad%3Drja%26uact%3D8%26ved%3D0ahUKEwi9g7rzhrHWAhVMNo8KHcq0DUwQjRwIBw%26url%3Dhttp%253A%252F%252Fblog.ubi.com%252Fbattleship-updates-classic-naval-combat-game-modern-consoles%252F%26psig%3DAFQjCNEJD8jiuXfEpaRDB64GSR3jWYRV-Q%26ust%3D1505903559346199&psig=AFQjCNEJD8jiuXfEpaRDB64GSR3jWYRV-Q&ust=1505903559346199)

1.The main menu of the game

![](wiki/image/img1.jpg)

2.In this section, you need to choose game mode

![](wiki/image/img2.jpg)

3.After arranging all your ships you can start the game
![](wiki/image/image.jpg)

***

**Gameplay**

The left squares draw ships. This is the player's fleet. The total number of ships is 10 pieces.
 
1 deck (1 cell size) - 4 pieces.
2-deck (2 cells in size) - 3 pieces.
3-deck (3 cells in size) - 2 pieces.
4-deck (4 cells in size) - 1 piece.

The rules for the location of ships are simple - it is impossible that the ships touch neither sides nor even corners. At least one cell between them must be required. To the edges of the field ships can be pressed. Yes, the ship is cells running in a row. There should be no bends.
 
The goal of this game is to destroy all enemy ships. The winner is the one who will make it first.

When all preparations are finished and the ships are set to start the battle.
Course of the game
The right of the first move is drawn by lot.
The first player makes a "shot" - he calls the coordinate of any cell, for example, D2 and puts in this cell on the opponent's field (in his leaf) a point.
The second player looks, whether there is in this cage its boat.
If there is no ship, he says "Missed" or "Past" and the right turn passes to him.
If in this cage there is a single-deck ship (from one cage), the player says "Kill" and marks a "padded ship" with a cross. The first player draws in the cage D2 enemy ship. (By the way, around it, you can immediately put dots, because next to the cells without ships and shoot them is not necessary).
And makes another "shot."
If "by", the move goes to the opponent, and if he got into the multi-decked ship, the opponent says "Wounded." Here, the first player needs to guess in which direction the cells of the ship are located and make the correct "shot." I did not guess - I lost my move. Guessed, you can shoot until the whole ship is "killed". Each player marks both his shots and the shots of the opponent.
The game ends when one of its members loses all the ships.

![](wiki/image/img5.png)

***

**Assets**

Images:
1. Images of different ship'e pieces
2. Map
3. Background Image
4. Button Icon
5. Graphical Content for Main Menu

Audio:
1. Background Music
2. Start& Finish& Win& Lose game sfx
3. Hit sfx & Miss sfx
4. Explosion's sfx
5. Button pressed sfx

***

**List all files description**

1. DeploymentController : This file use to handle deployment input and draw deployment. can get ship then mouse click.
2. DiscoveryController : this file use to handle discovery input.
3. EndingGameController : To handle end game input.
4. GameController : use to handle user input
5. GameLogic : Main
6. GameResources : to load and show font , images , sound and music.
7. GameState : use to load and save score.
8. MenuController : handle main menu input.
9. UtilityFunctions : this file use to draw the field, background and animation.
10. AIHardPlayer ：Artificial Intelligence player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship.
11. AIMediumPlayer ：is a type of AIPlayer where it will try and destroy a ship if it has found a ship
12. AIOption ：The different AI levels.
13. AIPlayer ：is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
14. AttackResult ：gives the result after a shot has been made.
15. BattleShipsGame ：controls a big part of the game. It will add the two players to the game and make sure that both 16 players ships are all deployed before starting the game.
16. Direction : the ship can be oriented.
17. ISeaGrid : defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
18. Player: has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.
19. ResultOfAttack： The result of an attack.
20. SeaGrid ：The SeaGrid is the grid upon which the ships are deployed.
21. SeaGridAdapter : allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
22. Ship: all the details about itself.example ,the ship name,size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
23. ShipName :The names of all of the ships in the gam
24. Tile ： knows its location on the grid, if it is a ship and if it has been shot before
25. TileView： The values that are visable for a given tile.

***

**List of functional issues discovered and documented**

1. src/DeploymentController.vb : Deploying a ship on a certain grid needs to be clicked 3 blocks above the said grid.
2. src/model/AIOption.vb : Selecting a different difficulty level makes no difference to the game-play.
3. src/model/AIMediumPlayer.vb : Doesn't work, AI difficulty stays the same as default after selecting.
4. src/model/AIHardPlayer.vb : Doesn't work, same as 3.
5. src/model/Direction.vb : Difficulty with changing ship directions while placing them, and sometimes cannot even change at all.