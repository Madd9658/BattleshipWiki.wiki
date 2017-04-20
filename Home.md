# 1)Team and Title Details
## Battleship
### Team 1:
### Madelin - 100075105
### Nicholas - 100067351
### Khaled - 100082095

***

# 2)Overview of the gameplay
Battleship is a two-player guessing game where each player will deploy their fleet against their opponents. This game is entirely based on luck and some logic and do not requires any experience in gaming to play it. Battleship will be made available to Windows only. The game will be based in a very war-like theme to provide some battleship 'feeling' to it, and of course, a challenging-like sound effects will be added to provide immersion along with sounds of explosion and so on.

***

# 3) Game screens and flow 
Initially when the user starts the game they will be able to see the options in the main menu like Start Game, View High Score , Help, About and quit option. If the user wants to start the game the user can click on the Select adventure button and start the game, in between if the user wants to quit the game they can press the “q” key button and then they can quit the game else if the user continues the game and achieves a new high score they will be recorded in the hall of fame automatically.
If a new user wants to know about the game they can use the about option from the main menu to know about the game. The help option in the menu will help the user to know how to play the game. This is how options are going to be linked from the main menu.


***

# 4) User Interface
Main Menu - In this part it will show it's title and background picture of the Battleship and also few selection such as start game button, exit game button and setting configuration button for the player to select. 

Game score - This will display the score once the player wins the game and the score will be displayed up in the end of the game. During the game a small section at the top left corner will show its current score during the game to let know how much has the player score during the game.

Start Game - Player will need to key in any desire username to identify itself when the player plays the game in the text box given. Start button will allow the player to proceed to play the game. An exit button will exit the player out of the game. 

End Game - once the game ends a scoreboard will appear with a list of players from the highest to the lowest with the rank the player is in and the total score that player has score throughout the game.

Exiting Game - game will be paused, a popup box will appear with a message given to confirm if the player wants to exit/forfeit the game.

***

# 5)Gameplay

The Battleship game starts off with 2 players, each with their own fleet of 5 different ships. Each player will place their own ships to the board(battlefield) with their own preference, meaning both of the team will likely have different position of their own ships. After the ships are set, the game starts and the ships from both team will be hidden from the opposite player's view, which means both player will not know where their opponents placed their ships. After that, the first player will then given the chance to bombard the enemy ships by marking the grid on the battlefield. If the first player hits a ship, he will then scores a point, if he misses, then he will not scores any point. After the first player is done, player 2 will then given the chance to bombard his opponents and the process repeats until one player chooses to quit the game or the entire opponents fleet is destroyed. Both players are not allowed to bombard the same position twice.

Other game mechanics includes:
* Playing specific sounds when a bombardment hits or miss.
* Display successful hits image such as explosion.
* Play error sound when a player tries to bombard the same position twice.
* Display win message when a player destroys the entire opponent's fleet.

***

# 6)Assets
Assets for battleship game(images and sound)
We need to include proper sound effects based on every image which will attract the users to play the game. The sounds will not be much of a higher quality but eligible enough to understand the situation according to the image that will appear. Here are the lists of specific sounds and images that we need to provide to the game.

Sound:
1) Background music
2) Win and Lose sound effects
3) Attacking sound effect
4) Game Play / Pause sound effect
5)  Error sound effect
7) Opponent getting hit sound effect

Images:
1) Main menu
2) Ships
3) Board 
4) Start/End screen
5) Background 
6) Score image


***

# List of all files and its descriptions

**High Score Controller**
***
It controls the display of high score and collects the high score for the player.

**Menu Controller**
***
It handles the drawing and the user interactions in the menus. It consists of main menu, game menu and settings menu.

**Utility Functions**
***
This function allows the user to draw and interact with the mouse.

**Game State**
***
It represents the current situation of the game, it is used to control the action and the view display to the player

**Game Resources**
***
This file helps to load the fonts, images, sound and different type of animations.

**Game Logic**
***
The file runs the game by initializing the graphics and sound

**Game Controller**
***
It is responsible for controlling the game, view current situation of the game and handle user input.

**End game controller**
***
Manages the interactions at the end of the game.

**Discovery Control**
***
Battle phase is handled by this function.

**Deployment Controller**
***
It controls the players actions.

**AI Hard player**
***
AIHardPlayer is a type of player, which will know directions of ships. When it finds 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If it is still not destroyed, then the AI knows it has hit multiple ships, then it will try to destroy all around the tiles that have been hit. 
 
**AI Medium player**
***
This AI will try to destroy a ship if it finds the ship.

**AI Option**
***
It has different AI levels

**AI Player**
***
This AI can randomly deploy ships and also has the ability to generate cordinates and shoot at tiles.

**Attack Result**
***
Provides result after a shot has been fired
Battle Ships game
It performs a huge task of the game. It adds 2 players in the game and makes sure both players ships are deployed before starting the game. It allows the player to shoot and swap turns between player and also checks if the players are destroyed.

**Direction**
***
Direction of the ship can be changed.

**I Sea Grid**
***
Allows each player to see and attack opponents grid

**Player**
***
It has its own player grid, is able to see the enemy grid, it also checks if all the ships are deployed and if all ships are destroyed.

**Result of Attack**
***
It shows the result of an attack, such as if the player is hit , destroyed or missed.

**Sea Grid**
***
The grid upon which the ships are destroyed.

**Sea Grid Adapter**
***
It allows change in a sea grid view. Whenever a ship is present, it changes the display into a sea tile instead of a ship tile

**Ship**
***
It shows the details of the ship such as ship name, size, location and the number of hits and also shows if its deployed or destroyed.
Ship Name
Shows name of the ships in the game

**Tile**
***
It knows the location on the grid, if it is a ship or if it has been shot before.


****
# Functional issues
The ships in the game are not aligned with cursor, the ship disappears when the when trying to alter the position in the grid. The ships must alter position aligned with the cursor in the grid. 
There is a issue with the reset button when trying to restart the game. The ships cannot fit the board due to technical issues. The button to adjust the position of the ship whether it is horizontal or vertical is also not working. By default the button to position the ships is vertical, once changing it to horizontal, the vertical button does not work anymore. High score is also not recorded after a match possibly cause by the unavailability key in player name so that the program could record the player's name.

***
# Resources not being used or required.
All the codes that are available, are enough and all the resources that is already available are important too. So there is no code or resources that are unimportant for the battleship game.

***
# Extension Ideas 
For this battle ship game we decided to add in few ideas in to improve the game features
- better theme sound
- background picture
- new user interface 

***

