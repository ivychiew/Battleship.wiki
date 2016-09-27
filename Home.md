# Team and Title Details #
**Team members:**
*  Darren Wong Siew Ding 
*  Joseph Sim Wei Min
*  Sharon Lo Ying Ying
*  Vivien Chiew Chow Mann

**Game Title:** Battleship

---

# Overview of the gameplay #

Battleship is a type of the guessing game for two players. In this game, each player is given two square boards. At the start of the game, each player will be asked to put their ships on their own board according to their liking. The game will start after both players have done arranging their ships on the board. When the game starts, the players will be asked one-by-one to guess where their opponent has placed the ship by clicking on the grids on the board. The ship is completely destroyed when the player hits all part of the ship. The game will end when one of the player has no more ship available. The platform that will be used in this game is computer and the interface will be designed with colors and images such as ships and board. To make the game more interesting, the music of ocean sound will be played as the background music and different “Bomb!” sound will be played when the players successfully hit the opponent’s ship of missed the hit.


---

# Game screens and flow #

# intro/Splash screen
![splash](wiki/splashupdated.png)
This is the splash screens which also functions as a menu screen. After the players have entered their names, the next screen will be shown.

# Option screen
![option](wiki/option.png)
The players choose how to strategically place their battleships in the grid provided then proceed to the next screen.

# In-game screen
![ingame](wiki/startgame.png)
The players commence their battle until one of the players get all their battleships destroyed, then it is game over and will proceed to the next screen.

# Score 
![](wiki/endgamescore.png)
The winning player will get to have his or her score shown and the user will have the option to start the game all over again.


# User Interface #
* Menu screen
![splash](wiki/splashupdated.png)
In the menu screen, player can set their name and choose to start game. Next, the player will choose an option for playing against another player or to play against AI.

* In-Game screen
![option](wiki/option.png)
In the game, each player first need to place all five battleships onto the board.
![ingame](wiki/startgame.png)
After placing all the battleships, the players will take turns to select the tiles that they want to hit. If a battleship is hit, the 'hit battleship' sound effect will be played and the tile will be placed with a 'X' mark. If the player do not hit the battleship (hit water), the 'hit water' sound effect will be played and the tile will also be added with the 'X' mark. When a battleship is destroyed, the image of the battleship will turn into the image of destroyed battleship. Players will continue to attack each other until one of the player has sunk all the opponent's battleships.

* End game screen
![](wiki/endgamescore.png)
The end screen will be displayed when all the battleships of one of the player has been destroyed. The score/result of the player be shown simultaneously with the 'Victory' or 'Defeat' sound effect playing in the background. The player can also choose to restart the game.

---

# Gameplay #
Battleship is a guessing game between two players where the players will try to guess the location of five ships that the opponent has hidden on a grid. Players take turns calling out a row and column, attempting to name a square containing enemy ships.  
###Players# 
2 Players

###Contents#
Each player gets a board with two grids, five ships, and a bunch of hit and miss markers. 

###Goal#
To sink all of the opponent’s ships by correctly guessing their location. 

###Setup#
A player will be given a board with two girds, one of each type of ship and an amount of hit and miss marker points. The specifications of the ships and sizes include: 

* Aircraftcarrier – Size 5.
* Battleship – Size 4.
* Frigate – Size 3.
* Submarine – Size 3. 
* Minesweeper – Size 2. 

Each ship must be placed horizontally or vertically (not diagonally) across grid spaces, and cannot hang over the grid. Ships can touch each other, but can’t both be on the same place. 

Once it is determined who will go first, that person will pick a square at random, calling it by its reference of column reference, row number (C3 for example). This represents their firing a missile directly at that square. If the opposing player has any part of one of their ships positioned on this square they must call “hit” and mark on their battlefield (first grid) which part has been hit. 

Equally the attacking player will place an “X” on their blank grid (the mirror of their opponents field) to show a hit. In this instance the first player will now be allowed to make another guess. This continues until the attacking player misses.

As soon as the attacking player misses, whether it is the first or fifth guess, the tables are turned and the second player may now start making guesses in exactly the same way.

--- 

# Assets #
Images:
* Menu screen to start the game
* Image of the board
* Images of different battleships
  1. Aircraftcarrier
  2. Battleship
  3. Frigate
  4. Submarine
  5. Minesweeper
* Images of destroyed battleships
* Image of the tiles is hit
* End screen to display the result/score

Sound:
* Background music
* Hit battleship sound effect
* Hit water sound effect
* Sink sound effect
* Victory game sound effect
* Defeat sound effect

Others:
* Computer AI

--- 

List of all files and what they are for:
##\battleships##
![mainfile](wiki/battleshipsmain.png)
This file is the main game file containing several sub files which will be listed below. This file enables the game to be built and run. It also contains a contributors text document which contains the names of those who contributed towards the making of this game.

##\bin\Debug##
![debugfiles](wiki/battleshipsdebug.png)
*This file contains a collection of dynamic-link library (DLL) files which allows the program to share codes and data which enables developers to upgrade functionality without requiring recompilation. This file also contains the main battleships.pdb (program database file) that contains the debugging and project state information. The main battleships.exe file enables the operating system to load the DLL files and run the program.

##\battleships\bin\Debug\Resources##
![resourcesfile](wiki/battleshipsresources.png)
*This file contains all the resources required by the program to run. It contains the animations file for the splash screen and startup graphics, bundles file which loads the resources used by splash screen and also the fonts, sounds images used. The fonts file contains the fonts used by the game, the images file contains the images used by the game, the panels file load the board of the game and finally the sounds file contains the sounds effect used by the game. The highscores text document file contains the high score of the players of the game and the SwinGame icon file contains the logo used by the game.

##\battleships\lib##
![gamelibrary](wiki/battleshipslibrary.png)
*This file contains all the library files such as dynamic library (dylib) files which are loaded at runtime and the dynamic-link library (DLL) files which make up the swinGame library.

##\battleships\Resources##
*This file is an exact duplicate of the resources file found in \battleships\bin\debug\resources. It presumably functions the same as the other duplicate or it might have been a mistake did by the developer.

##\battleships\src##
![srcfiles](wiki/battleshipssrc.png)
*This file contains all the object-oriented C# programming files for the Battleship game.

##\battleships\tmp##
*This file is empty and presumably an abbreviation for “temporary”.

---

# Functional Issues of the Battleship program #
## Splash screen: ##
The “Setup” part of the game does not actually set the difficulty of the game. The difficulty of the game does not really show any differences even though the player chooses one of the option. For example, the size of the board is still the same for all type of the difficulty. Besides, when the player clicked on one of the option, the option is not highlighted. This make it hard for the player to know what is the current difficulty set for the game.

![](wiki/splashscreendifficulty.png)

## Option screen (positioning of battleships): ##
* The positioning function is not working properly. When the player clicked on the cell of the board, the boat is not placed according to the player’s choice, but moved randomly to other cells. 

* At the same phase, the “↑” and “→” buttons which is assumed to be used to move the ships are not working properly. Sometimes when the button is clicked, it tells the player there is an error by playing the “Error” sound effect and disable the “play” button. The current ship selected will also disappear from the board. When it is working, it does not move the ships accordingly.

![](wiki/optionscreen.png)
The screenshot above shows that the current selected ship disappeared after click the “↑” button.

*The two buttons “↑” and “→” which sets the placement orientation of the battleships works as it is supposed to but can only be properly accessed using the directional keypads. Only the “→” buttons can be clicked but to select the button “↑”, the directional key corresponding to the button needs to be pressed.
*The button that functions as a random battleship placement action may output the error sound sometimes. Speculatively, the battleships might have intersected each other before been re-positioned hence the error sound.
*The “play” button that functions as a start game action may disappear or disappear once licked. For example, after the player has placed their battleships and clicked the “play” button, it will output an error message “Ship can’t fit on the board” even though the ships are aligned properly on the board. This is shown in the picture below.

![BattleshipPositioningArrowError](wiki/darrensetup.png)
* The error indication is not always accurate. For example, the play button when placed might output a “Ship can’t fit on board” message, or when the set battleship’s orientation button “↑” and “→” will produce an error sound.


## Gameplay phase: ##
* The calculation for the “Shots” is not correct. By referring to the figure below, it was found that the number of shots is showing 36 instead of 35 (14 + 21 = 35). 

![](wiki/gameplaycalculation.png)

##Scoreboard phase: ##
* The Battleship game’s result screen will not show past users’ high scores. For example, after a player opened the game, won a place in the score board, and then exit the game, his or her score will not be shown  on the high scores board the next time another player started the game.  The two images below  shows that the player “FUK” achieved a score of 41 at the 7th place, Figure 2 shows that the next time another player opened the game, the player “DAR” achieved a score of 42, also winning the 7th place and technically a rank above the player “FUK”. However, the score for the player “FUK” is not shown on the scoreboard.
![resultscreenerror1](wiki/darrenresultscreen.png)

![resultscreenerror2](wiki/darrenresultscreen2.png)

---
# TODO, BUG, FIXME
## TODO
Below are the files which have missing comments/description:
### GameController.vb
Missing comment in “Sub New”, “Private Sub PlayerHitSequence” and “Private Sub PlayMissSequence”

### GameLogic.vb
Missing comment in “Public Sub Main”

### GameResource.vb
Missing comments for most parts: “Private Sub LoadFonts”, “Private Sub LoadImages”, “Private Sub LoadSounds”, “Private Sub LoadMusic”, “Private Sub ShowLoadingScreen”, “Private Sub PlaySwinGameIntro”, “Private Sub LoadImages”, “Private Sub ShowMessage”, “Private Sub EndLoadingScreen”…

### UltilityFunctions.vb
Missing comments for “Private Sub AddExplosion”, “Private Sub AddSplash”, “Private Sub AddAnimation”, “Private Sub UpdateAnimations”, “Private Sub DrawAnimations” and  “Private Sub DrawAnimationSequence”

### Model\AIHardPlayer.vb
Missing comment for “Friend Sub New” and “Public Sub New”. Missing parameter decsription in comment for “Private Sub RemoveShotsAround” and “Private Sub ProcessHit”

### Model\AIMediumPlayer.vb
Missing comment for “Public Sub New”

### Model\AIPlayer.vb
Missing comment for “Public Sub New”

### Model\BattleShipsGame.vb
Missing parameter description in comment for “Public Sub AddDeployedPlayer”

### Model\Player.vb
Missing comments for “Public Sub New”, “Public ReadOnly Property IsDestroyed”, “Public ReadOnly Property Hits”, “Public ReadOnly Property Score” and “Public Overridable Sub RandomizeDeployment”

### Model\Ship.vb
Missing comments for “Public ReadOnly Property Column”, “Public ReadOnly Property Direction”, “Public Sub New”, “Public Sub Hit” and “Public ReadOnly Property IsDestroyed”. Missing parameter description in comment for “Friend Sub Deployment”.

### Model\ShipName.vb
Missing comments for each of the ship name.

## FIXME
Below are the files which require fix:
### DeploymentController.vb
“Public Sub Deployment()”  contains code in comment form

### GameController.vb
 “Public Sub StartGame()” and “Private Sub EndGame()” contain code in comment form

### MenuController.vb
“Public Sub DrawMainMenu()”, “Public Sub DrawGameMenu()”, “Public Sub DrawSettings()” and “Private Sub DrawButtons()”  contain code in comment form

### UtilityFunction.vb
“Private Sub DrawCustomField” contains code in comment form

---
# Code Documentation Report
The list below shows how much of the files have been documented. The files which have not been completely documented are listed in the TODO list. In the TODO list, the parts that do not have documentation are included as well.
![](wiki/codedocumentationlist.png)

---
# Suggestions (improvements or new features that can be added into the game): #
* An instruction page should be created to tell the players how to play the game
* Button at the splash page should be bigger so that it will be more noticeable
* At the end of the game, the scores of the player and the AI should be shown and the winner the game should be displayed.
* The player should be able to enter more than 3 characters for their name for the score page.
* Change the background music of the game as it fits more for a horror game rather than a battleship game.
* I am not sure in what way exactly does the difficulty increases, so, board size that increases together with the difficulty can be implemented instead.
* Add tooltips to the buttons in the game to prompt the user of what the buttons does.

---
# Files that are not used and not needed 


## BattleShipsGame.vb 

The file includes options to include another player into the game, whilst when the game is executed, there are no signs or options to add another player into the game. Rather than displaying any valid options, the game only allows you to play against an AI. 

![](wiki/unusedcode.JPG)

The image above shows a snippet of code from BattheShipsGame.vb that was meant to be deployed as an option to add another human player. There was no available option shown in the welcome splash screen to enable a 2 player choice, thus the code is redundant and is not used within the application. 

## Not needed files 

* AIHardPLayer.vb 
* AIMediumPLayer.vb 
* AIOption.vb 

The files mentioned above are proven to not be needed within the game files even though there are given options for selective difficulty, it has been investigated that the difficult levels do not change and still feels like the same level on Easy Mode. 

* ShipName.vb

The file is not required as Ship.vb has already stored the names of the ship within the code. 

* ResultofAttack.vb 

There is another similar file that called AttackResult.vb that stores similar features.



