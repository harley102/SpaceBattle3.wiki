DeploymentController.vb - Handles Players inputs during the deployment of the Game, Draws the screen during the deployment stage<br/>
DiscoveryController.vb - Controls inputs during the battle phase of the game, handles attack, draws attack<br/>
EndingGameController.vb - Handles end of the game, draws the screen at the end of the game<br/>
GameController.vb - Controls the game and displays current game state, contains player objects, initiates start game, defines end game, defines hit and miss animations, defines attack sequence, draws screen based off game state<br/>
GameLogic.vb - contains the main function and contains the main loop<br/>
GameResources.vb - Loading graphics, fonts and sounds<br />
GameState.vb - Enum of gamestates, and handles the states<br />
HighScoreController.vb - Handles loading and saving high-scores, affects positioning<br />
MenuController.vb - Controls menu data, positioning and drawing of the menu<br />
UtilityFunctions.vb - Defines cursor, defines field area for placing ships, animations, draws grid<br />
<br/>
**Model**<br/>
<br/>
AIHardPlayer.vb - Inherits from AIPlayer, contains target class, contains AIStates enum, contains functions that allow the Ai to target coorodinates<br/>
AIMediumPlayer.vb - Inherits from AIPlayer, contains simplified AIStates enum, contains functions that allow it to target and take shots<br/>
AIOption.vb - an enum of difficulty levels<br/>
AIPlayer.vb - Inherits from the player class, contains functions that allow it to target and take shots at tiles<br/>
AttackResult.vb - gives the result after an attack<br/>
BattleShipsGame.vb - Adds the two players into the game and make sure both players are deployed before starting the game, it allows players to shoot and swap turns, it also checks if players are destroyed<br/>
Direction.vb - an enum containing directions<br/>
ISeaGrid.vb - defines the readonly interface of the grid, allows each player to see their opponents grid<br/>
Player.vb - Handles the player class, an interface for all information relevant to the player instance<br />
ResultOfAttack.vb - Enum for damage states of ships<br />
SeaGrid.vb - Handles properties of the game grid, and allows adding ships<br />
SeaGridAdapter.vb - Responsible for hiding ships between players, ship visibility <br />
Ship.vb - Ship class, has all ship properties and facilitates interfacing with ship. <br />
ShipName.vb - Enum of all the ship names and their id's <br />
Tile.vb - All information about a tile instance, whether it has been shot, whether it is a ship<br />
TileView.vb - Interface for tiles, with the visible values<br />
