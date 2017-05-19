* **DeploymentController**

The DeploymentController file controls the players actions during the setup/deployment stage of the game. This includes selecting of ship, deploying ship on the grid, being able to change orientation of ship, randomizing deployments of ship and ending the deployment.

* **DiscoveryController**

DiscoveryController file handles user input during the battle stage of the game. It attacks the grid location where the mouse is over by calculating grid row and column.

* **EndingGameController**

EndingGameController handles the end stage of the game. That is the Win or lose screen, and highscores screen after winning/losing a game.

* **GameController**

GameController is responsible for controlling the game, such as; managing user input, creating the game, selecting the AI difficulty and finally keeping track of the state of the game and being able to maintain that state.

* **GameLogic** **(NO DOCUMENTATION)**

The GameLogic file is responsible for instalising the Battlship Game Screen (800x600) and playing the SwinGame intro video and music.

* **Game Resources** **(NO DOCUMENTATION)**

Game Resources is responsible for loading all the game required resources. This includes all the sound files, music files, font types, background images, explosion images, deployment images and ship images. It is also responsible for playing the SwinGame introduction music and cutscreen.

* **GameState**

GameState represents the state the Battleship game is in. The states include, ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering and Quitting.

* **HighScoreController**

HighScoreController is responsible for collecting players' high score data and then displaying it. It is responsible for saving all high scores into a file and also reading all high scores from file and drawing it onto the game screen. Finally, it also sorts the high scores from lowest to highest. 

* **MenuController**

The MenuController is responsible for drawing the menu and interaction buttons in the menu for the game. This includes all the text like Settings, Score, Play, Quit, Easy, Medium and Hard. MenuController is also responsible for handling and processing user input throughout the main menu. 

* **UtilityFunctions** **(NO DOCUMENTATION)**

UtilityFunctions represents all the methods of utility in drawing and interacting with the mouse throughout the game. This consists of determining if mouse is in a rectangle, drawing the players battleship grid and ships, displaying message and playing sound and animation if mouse click is on boat or if a miss.

* **AIHardPlayer**

This class defines another type of AI player with hard difficulty. It has the following behaviours: It will know the direction of ship when it would have found and hit 2 files and will try to destroy the ship. If the ship is not destroyed it will shoot the other way. If ship still not destroyed AI will know it has hit multiple ships and will try to hit around the tiles to destroy the ships.

* **AIMediumPlayer**

This class defines another type of AI player with medium difficulty. It has the following behaviours: It will try and destroy a ship if it founds one.

* **AIOption**

It is an enumeration list of 3 options that are easy, medium and hard.

* **AIPlayer**

This class defines an AI player which have the following behaviours: it can randomly deploy ships, it can generate coordinates and shoot tiles.

* **AttackResult**

This class is responsible for giving the result after a shot has been made. For example displaying hit or miss.

* **BattleShipsGame**

This class is responsible for deploying the ships at the game screen and adding the players before the start of the game. 
Basically, it controls the real-time game processes, for example delegating attack notifications of the end of an attack by a player, deploys both players on the game screen, swapping shooting between players and to check if a player has been shot, exiting the game when all ships are destroyed etc. 

* **Direction**

It is an enumeration which enlists the options for the ships direction. The options are LeftRigt and UpDown.

* **ISeaGrid**

This is a read only interface of the grid. It controls the functioning of being able to see and attack the opponents grid.

* **Player**

This class creates a new player grid, it creates a new read only enemy grid, and it also creates a new instance of the class battleship game. Returns the game that the player is a part of.
Also this class add the ships name to the sea grid, deploys all the ships, check if all the ships are destroyed, allows the player to shoot and checks if the ships have been placed by the user, If not it will run do loop which will randomize the placement of the ships.


* **ResultOfAttack**

The ResultOfAttack is responsible for storing the result of an attack.

* **SeaGrid**

The SeaGrid represents the grid upon which the ships are deployed.

* **SeaGridAdapter**

The SeaGridAdapter is responsible for allowing for the change in a sea grid view. Whenever a ship is represented it changes the view into a sea tile instead of a ship tile.

* **Ship**

The Ship represents all the details about Ship in game. For example the ship name, size, number of hits that taken and the location. It is able to add ship tiles, clear the tile back to a sea tile, hits taken and if ships are deployed and destroyed.

* **ShipName**

The ShipName responsible for store names of all the ships in the game.

* **Tile**

The Tile is responsible for checking tile location on the grid, if it is a ship there and if it has been shot before during the game.

* **TileView**

The TileView is responsible for storing the values that are visable for a given tile.