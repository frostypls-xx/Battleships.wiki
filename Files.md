DEPLOYMENTCONTROLLER.VB  
The DeploymentController controls the player’s actions during the deployment phase.
 	
DICOVERYCONTROLLER  
The battle phase is handled by the DiscoveryController. 
	
ENDINGGAMECONTROLLER.VB  
The EndingGameController is responsible for managing the interactions at the end of a game.
 	
GAMECONTROLLER.VB  
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game. 
	
GAMELOGIC.VB  
Opens the graphic window and plays music
	
GAMERESOURCES.VB  
Loads the games resources
	
GAMESTATE.VB  
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player. 
	
HIGHSCORECONTROLLER.VB  
Controls displaying and collecting high score 
data. 
	
MENUCONTROLLER.VB  
The menu controller handles the drawing and user interaction from the menus in the game. These include the main menu, game
menu and the settings menu. 
	
UTILITYFUCNTIONS.VB  
This includes a number of utility methods for drawing and interacting with the Mouse. 
	
AIMEDIUMPLAYER.VB  
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship 
	
 AIOPTIONS 
 The different AI levels. 
	
AIPLAYER  
The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles 
	
ATTACKRESULT.VB  
AttackResult gives the result after a shot has been made. 
	
BATTLESHIPSGAME.VB  
The BattleShipsGame controls a big part of the game. It will add the two players
to the game and make sure that both players ships are all deployed before starting the game.
It also allows players to shoot and swap turns between player. It will also check if players 
 are destroyed. 
	
DIRECTION.VB  
The direction that the ship can be orientated
	
ISEAGRID.VB  
The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid. 
	
PLAYER.VB  
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach. 
	
RESULTOFATTACK.VB  
The result of an attack. 
	
SEAGRID.VB  
The SeaGrid is the grid upon which the ships are deployed. 
	
SEAGRIDADAPTER.VB  
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 
		
SHIP.VB  
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed. 
	
SHIPNAME.VB  
The names of all of the ships in the game
	
TILE.VB  
Tile knows its location on the grid, if it is a ship 
and if it has been shot before 
	
TILEVIEW.VB  
The values that are visable for a given tile. 
	
AIPLAYERHARD.VB  
IHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship
 is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit. 	

