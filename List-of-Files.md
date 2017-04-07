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

* **AIMediumPlayer**

* **AIOption**

* **AIPlayer**

* **AttackResult**

* **BattleShipsGame**

* **Direction**

* **ISeaGrid**

* **Player**

* **ResultOfAttack**

* **SeaGrid**

* **SeaGridAdapter**

* **Ship**

* **ShipName**

* **Tile**

* **TileView**
