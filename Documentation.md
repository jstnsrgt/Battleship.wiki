Errors in comments

DeploymentController.vb
Line77:      ''' <summary>
    ///The user has clicked somewhere on the screen, check if its is a deployment and deploy
/// the current ship if that is the case.
/// </summary>
DiscoveryController.vb
Line25:
///<summary>
/// Attack the location that the mouse if over.
/// </summary>
Line41:
/// <summary>
/// Returns the computer player.
/// </summary>
/// <value>the computer player</value>
/// <returns>the conputer player</returns>
Line45:
    /// <summary>
    ///raws the game during the attack phase.
   /// </summary>s
MenuController.vb
///<summary>
// /The menu controller handles the drawing and user interactions
///from the menus in the game. These include the main menu, game
/// menu and the settings m,enu.
///</summary>
AllHardPlayer.vb
Line193:
'Source is nnothing if the ship was originally hit in
                ' the middle. This then searched forward, rather than
                ' backward through the list of targets\
AllMediumPlayer.vb
Line80
''' <param name="result">the result og the last shot (should be hit)</param>

Important comments in case of comments getting erased after conversion
DeploymentController.vb
Line3
/// <summary>
///The DeploymentController controls the players actions
/// during the deployment phase.
/// </summary>
Line32
/// <summary>
/// Handles user input for the Deployment phase of the game.
/// </summary>
/// <remarks>
/// Involves selecting the ships, deloying ships, changing the direction
/// of the ships to add, randomising deployment, end then ending
/// deployment
/// </remarks>
Line77
/// <summary>
/// The user has clicked somewhere on the screen, check if its is a deployment and deploy
/// the current ship if that is the case.
/// </summary>
/// <remarks>
/// If the click is in the grid it deploys to the selected location
/// with the indicated direction
/// </remarks>
Line108
/// <summary>
/// Draws the deployment screen showing the field and the ships
/// that the player can deploy.
/// </summary>
Line155
/// <summary>
/// Gets the ship that the mouse is currently over in the selection panel.
/// </summary>
/// <returns>The ship selected or none</returns>
DiscoveryController.vb
Line3
///<summary>
///The battle phase is handled by the DiscoveryController.
/// </summary>
Line8
/// <summary>
/// Handles input during the discovery phase of the game.
///<summary>
/// <remarks>
/// Escape opens the game menu. Clicking the mouse will
/// attack a location.
/// </remarks>
Line25
/// <summary>
/// Attack the location that the mouse if over.
/// </summary>
Line45
///<summary>
/// Draws the game during the attack phase.
/// </summary>

EndingGameController.vb
Line3
///<summary>
///The EndingGameController is responsible for managing the interactions at the end
///of a game.
/// </summary>
Line10
/// <summary>
/// Draw the end of the game screen, shows the win/lose state
/// </summary>
Line24
/// <summary>
/// Handle the input during the end of the game. Any interaction
/// will result in it reading in the highsSwinGame.
/// </summary>
GameControllers.vb
Line3
///<summary>
///The GameController is responsible for controlling the game,
/// managing user input, and displaying the current state of the
/// game.
/// </summary>
Line18
/// <summary>
/// Returns the current state of the game, indicating which screen is
/// currently being used
/// </summary>
/// <value>The current state</value>
/// <returns>The current state</returns>
Line30
   /// <summary>
   /// Returns the human player.
   /// </summary>
    /// <value>the human player</value>
    /// <returns>the human player</returns>
Line40
/// <summary>
/// Returns the computer player.
/// </summary>
/// <value>the computer player</value>
/// <returns>the computer player</returns>
Line60
/// <summary>
/// Starts a new game.
/// </summary>
/// <remarks>
/// Creates an AI player based upon the _aiSetting.
Line91
   /// <summary>
   /// Stops listening to the old game once a new game is started
   /// </summary>
Line101
/// <summary>
/// Listens to the game grids for any changes and redraws the screen
/// when the grids change
/// </summary>
/// <param name="sender">the grid that changed</param>
/// <param name="args">not used</param>
Line132
   /// <summary>
/// Listens for attacks to be completed.
/// </summary>
/// <param name="sender">the game</param>
/// <param name="result">the result of the attack</param>
/// <remarks>
/// Displays a message, plays sound and redraws the screen
/// </remarks>
Line179
/// <summary>
/// Completes the deployment phase of the game and
/// switches to the battle mode (Discovering state)
/// </summary>
/// <remarks>
/// This adds the players to the game before switching
/// state.
/// </remarks>
Line221
/// <summary>
/// Checks the results of the attack and switches to
/// Ending the Game if the result was game over.
/// </summary>
   /// <param name="result">the result of the last
/// attack</param>
/// <remarks>Gets the AI to attack if the result switched
/// to the AI player.</remarks>
Line238
/// <summary>
/// Handles the user SwinGame.
/// </summary>
/// <remarks>
/// Reads key and mouse input and converts these into
/// actions for the game to perform. The actions
/// performed depend upon the state of the game.
/// </remarks>
Line270
/// <summary>
/// Draws the current state of the game to the screen.
/// </summary>
/// <remarks>
/// What is drawn depends upon the state of the game.
/// </remarks>
Line300
/// <summary>
/// Move the game to a new state. The current state is maintained
   /// so that it can be returned to.
/// </summary>
/// <param name="state">the new game state</param>

EndingGameController.vb
Line 3
///' <summary>

///The EndingGameController is responsible for managing the interactions at the end

/// of a game.

/// </summary>
Line 10
/// <summary>

///Draw the end of the game screen, shows the win/lose state

///</summary>
Line 24
///<summary>

///Handle the input during the end of the game. Any interaction

///will result in it reading in the highsSwinGame.

///</summary>
GameController.vb
Line3
///<summary>

///The GameController is responsible for controlling the game,

///managing user input, and displaying the current state of the

/// game.

/// </summary>
Line18


///<summary>

///Returns the current state of the game, indicating which screen is

/// currently being used

///</summary>

///<value>The current state</value>

///<returns>The current state</returns>


Line 30
///<summary>

/// Returns the human player.

///</summary>

///<value>the human player</value>

///<returns>the human player</returns>
Line 41
/// <summary>

///Returns the computer player.

/// </summary>

///<value>the computer player</value>

/// <returns>the conputer player</returns>
Line 60
/// <summary>

/// Starts a new game.

///</summary>

/// <remarks>

///Creates an AI player based upon the _aiSetting.

///</remarks>
Line 90


///<summary>

///Stops listening to the old game once a new game is started

///</summary>
Line 101
///<summary>

///Listens to the game grids for any changes and redraws the screen

/// when the grids change

///</summary>

///<param name="sender">the grid that changed</param>

/// <param name="args">not used</param>
Line 132
/// <summary>

/// Listens for attacks to be completed.

///</summary>

///<param name="sender">the game</param>

///<param name="result">the result of the attack</param>

///<remarks>

/// Displays a message, plays sound and redraws the screen

/// </remarks>
Line 179
/// <summary>

/// Completes the deployment phase of the game and

///switches to the battle mode (Discovering state)

///</summary>

///<remarks>

/// This adds the players to the game before switching

///state.

/// </remarks>
Line 195
/// <summary>

///Gets the player to attack the indicated row and column.

///</summary>

///<param name="row">the row to attack</param>

/// <param name="col">the column to attack</param>

///<remarks>

///Checks the attack result once the attack is complete

///</remarks>
Line 209
/// <summary>

///Gets the AI to attack.

///</summary>

///<remarks>

///Checks the attack result once the attack is complete.

///</remarks>
Line 221


///<summary>

///Checks the results of the attack and switches to

/// Ending the Game if the result was game over.

///</summary>

///<param name="result">the result of the last

///attack</param>

///<remarks>Gets the AI to attack if the result switched

///to the AI player.</remarks>
Line 238


///<summary>

///Handles the user SwinGame.

///</summary>

///<remarks>

/// Reads key and mouse input and converts these into

/// actions for the game to perform. The actions

///performed depend upon the state of the game.
/// </remarks>
Line 301
///<summary>

///Move the game to a new state. The current state is maintained

///so that it can be returned to.

///</summary>

///<param name="state">the new game state</param>

Line 311
///<summary>

///End the current state and add in the new state.

/// </summary>

/// <param name="newState">the new state of the game</param>
Line 320


/// <summary>

/// Ends the current state, returning to the prior state

/// </summary>
Line 327
///<summary>

///Sets the difficulty for the next level of the game.

///</summary>

///<param name="setting">the new difficulty level</param>
GameLogic.vb
Line 3
'Opens a new Graphics Window
Line 6
'Load Resources
Line 11


'Game Loop
Line 19
'Free Resources and Close Audio, to end the program.

GameResources.vb
Line 14
'Backgrounds
Line 19
'Deployment
Line 26
‘Ships
Line 33
‘Explosions
Line 53
///<summary>

/// Gets a Font Loaded in the Resources

///</summary>

///<param name="font">Name of Font</param>

///<returns>The Font Loaded with this Name</returns>

Line 63
///<summary>

/// Gets an Image loaded in the Resources

///</summary>

///<param name="image">Name of image</param>

///<returns>The image loaded with this name</returns>

Line 73


/// <summary>

/// Gets an sound loaded in the Resources

///</summary>

///<param name="sound">Name of sound</param>

///<returns>The sound with this name</returns>

Line 83


/// <summary>

/// Gets an sound loaded in the Resources

///</summary>

///<param name="sound">Name of sound</param>

///<returns>The sound with this name</returns>

Line 105
/// <summary>

///The Resources Class stores all of the Games Media Resources, such as Images, Fonts

///Sounds, Music.

///</summary>

GameState.vb







Line 1
/// <summary>

///The GameStates represent the state of the Battleships game play.

///This is used to control the actions and view displayed to

/// the player.

///</summary>

Line 8
///<summary>

/// The player is viewing the main menu.

///</summary>

Line 13
/// <summary>

/// The player is viewing the game menu

///</summary>

Line 18
/// <summary>

/// The player is looking at the high scores

///</summary>
Line 23
///<summary>

///The player is altering the game settings

///</summary>
Line 28
/// <summary>

/// Players are deploying their ships

///</summary>
Line 33


///<summary>

///Players are attempting to locate each others ships

///</summary>
Line 38
///<summary>

/// One player has won, showing the victory screen

///</summary>
Line 43
/// <summary>

///The player has quit. Show ending credits and terminate the game

///</summary>
HighScoreController.vb
Line 4
///<summary>

/// Controls displaying and collecting high score data.

///</summary>

/// <remarks>

///Data is saved to a file.

///</remarks>
Line 14


///<summary>

///The score structure is used to keep the name and

/// score of the top players together.

/// </summary>
Line 22


///<summary>

///Allows scores to be compared to facilitate sorting

///</summary>

///<param name="obj">the object to compare to</param>
///<returns>a value that indicates the sort order</returns>
Line 40
///<summary>

///Loads the scores from the highscores text file.

///</summary>

///<remarks>

///The format is

///# of scores

/// NNNSSS


///Where NNN is the name and SSS is the score

///</remarks>
Line 57
/Read in the # of scores
Line 78


///<summary>

///Saves the scores back to the highscores text file.

///</summary>

/// <remarks>

///The format is

///# of scores

///NNNSSS

///

///Where NNN is the name and SSS is the score

/// </remarks>
Line 104
/// <summary>

/// Draws the high scores to the screen.

/// </summary>
Line 116
'For all of the scores
Line 123


'for scores 1 - 9 use 01 – 09
Line 132
///<summary>

///Handles the user input during the top score screen.

///</summary>
/// <remarks></remarks>
Line 142


/// <summary>

/// Read the user's name for their highsSwinGame.

/// </summary>

/// <param name="value">the player's sSwinGame.</param>

/// <remarks>

///This verifies if the score is a highsSwinGame.

///</remarks>
Line 154


'is it a high score
Line 166


'Read the text from the user

MenuController.vb
Line 3
///<summary>

///The menu controller handles the drawing and user interactions

///from the menus in the game. These include the main menu, game

/// menu and the settings m,enu.

/// </summary>

Line 11
///<summary>

///The menu structure for the game.

///</summary>

///<remarks>

///These are the text captions for the menu items.

///</remarks>

Line 51
///<summary>

/// Handles the processing of user input when the main menu is showing

/// </summary>
Line 58
///<summary>

///Handles the processing of user input when the main menu is showing

///</summary>
Line 70


///<summary>

///Handle input in the game menu.

///</summary>

/// <remarks>

///Player can return to the game, surrender, or quit entirely

/// </remarks>
Line 80
/// <summary>

/// Handles input for the specified menu.

///</summary>

///<param name="menu">the identifier of the menu being processed</param>

/// <param name="level">the vertical level of the menu</param>

///<param name="xOffset">the xoffset of the menu</param>

///<returns>false if a clicked missed the buttons. This can be used to check prior menus.</returns>
Line 96
'IsMouseOver the i'th button of the menu
Line 104
'none clicked - so end this sub menu
Line 112


/// <summary>

/// Draws the main menu to the screen.

/// </summary>
Line 116
///Clears the Screen to Black

///'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)
Line 122


/// <summary>

///Draws the Game menu to the screen

///</summary>
Line 126
/Clears the Screen to Black

/SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)

Line 132


///<summary>

///Draws the settings menu to the screen.

///</summary>

/// <remarks>

///Also shows the main menu

/// </remarks>
Line 139
/Clears the Screen to Black

/SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)

Line 146
///<summary>

/// Draw the buttons associated with a top level menu.

/// </summary>

/// <param name="menu">the index of the menu to draw</param>
Line 154
///<summary>

///Draws the menu at the indicated level.

/// </summary>

///<param name="menu">the menu to draw</param>

///<param name="level">the level (height) of the menu</param>

/// <param name="xOffset">the offset of the menu</param>

///<remarks>

///The menu text comes from the _menuStructure field. The level indicates the height

///of the menu, to enable sub menus. The xOffset repositions the menu horizontally

///to allow the submenus to be positioned correctly.

///</remarks>
Line 173
/SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)
Line 182


///<summary>

/// Determined if the mouse is over one of the button in the main menu.

//</summary>

////<param name="button">the index of the button to check</param>

///<returns>true if the mouse is over that button</returns>
Line 191


/// <summary>

/// Checks if the mouse is over one of the buttons in a menu.

/// </summary>

/// <param name="button">the index of the button to check</param>

/// <param name="level">the level of the menu</param>

///<param name="xOffset">the xOffset of the menu</param>

///<returns>true if the mouse is over the button</returns>
Line 205
///<summary>

/// A button has been clicked, perform the associated action.

///</summary>

//<param name="menu">the menu that has been clicked</param>

///<param name="button">the index of the button that was clicked</param>
Line 221
/// <summary>

///The main menu was clicked, perform the button's action.

///</summary>

///<param name="button">the button pressed</param>
Line 238
///<summary>

/// The setup menu was clicked, perform the button's action.

///</summary>

///<param name="button">the button pressed</param>
Line 255
/// <summary>

///The game menu was clicked, perform the button's action.

/// </summary>

///<param name="button">the button pressed</param>
UtilityFunctions.vb
Line 1

///<summary>

///This includes a number of utility methods for

///drawing and interacting with the Mouse.

///</summary>
Line 37

/// <summary>

///This includes a number of utility methods for

/// drawing and interacting with the Mouse.

///</summary>
Line 62
///<summary>

///Draws a large field using the grid and the indicated player's ships.

///</summary>

/// <param name="grid">the grid to draw</param>

///<param name="thePlayer">the players ships to show</param>

///<param name="showShips">indicates if the ships should be shown</param>
Line 72
/// <summary>

///Draws a small field, showing the attacks made and the locations of the player's ships

///</summary>

///<param name="grid">the grid to show</param>

///<param name="thePlayer">the player to show the ships of</param>
Line 86


///<summary>

///Draws the player's grid and ships.

///</summary>

/// <param name="grid">the grid to show</param>

/// <param name="thePlayer">the player to show the ships of</param>

/// <param name="small">true if the small grid is shown</param>

/// <param name="showShips">true if ships are to be shown</param>

///<param name="left">the left side of the grid</param>

/// <param name="top">the top of the grid</param>

/// <param name="width">the width of the grid</param>

///<param name="height">the height of the grid</param>

''' <param name="cellWidth">the width of each cell</param>

''' <param name="cellHeight">the height of each cell</param>

''' <param name="cellGap">the gap between the cells</param>
Line 174


///<summary>

/// The message to display

///</summary>

///<value>The message to display</value>

///<returns>The message to display</returns>
Line 188
///<summary>

/// Draws the message to the screen

/// </summary>
Line 195
///<summary>

/// Draws the background for the current state of the game

/// </summary>
AIHardPlayer.vb
Line 1
///<summary>

///AIHardPlayer is a type of player. This AI will know directions of ships

///when it has found 2 ship tiles and will try to destroy that ship. If that ship

///is not destroyed it will shoot the other way. Ship still not destroyed, then

///the AI knows it has hit multiple ships. Then will try to destoy all around tiles

/// that have been hit.

/// </summary>
Line 10
/// <summary>

/// Target allows the AI to know more things, for example the source of a

///shot target

///</summary>

Line 18
///<summary>

/// The target shot at

/// </summary>

///<value>The target shot at</value>

///<returns>The target shot at</returns>
Line 29


///<summary>

///The source that added this location as a target.

///</summary>

///<value>The source that added this location as a target.</value>

///<returns>The source that added this location as a target.</returns>
Line 45
/// <summary>

/// If source shot and shootat shot are on the same row then 

///give a boolean true

/// </summary>
Line 55


///<summary>

///If source shot and shootat shot are on the same column then 

///give a boolean true 

///</summary>
Line 66


/// <summary>

/// If source shot and shootat shot are on the same column then 

/// give a boolean true 


///</summary>
Line 72
///<summary>

///The AI is searching for its next target

/// </summary>
Line 77
///<summary>

///The AI is trying to target a ship

///</summary>
Line 82
/// <summary>

/// The AI is locked onto a ship

/// </summary>
Line 97
///<summary>

///GenerateCoords will call upon the right methods to generate the appropriate shooting

///coordinates

///</summary>

///<param name="row">the row that will be shot at</param>

/// <param name="column">the column that will be shot at</param>
Line 107
///check which state the AI is in and uppon that choose which coordinate generation

///method will be used.
Line 124


///<summary>

///TargetCoords is used when a ship has been hit and it will try and destroy

/// this ship

///</summary>

///<param name="row">row generated around the hit tile</param>

///<param name="column">column generated around the hit tile</param>
Line 139
///<summary>

/// SearchCoords will randomly generate shots within the grid as long as its not hit that tile already

///</summary>

///<param name="row">the generated row</param>

/// <param name="column">the generated column</param>
Line 150
/// <summary>

///ProcessShot is able to process each shot that is made and call the right methods belonging

///to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location

///</summary>

///<param name="row">the row that was shot at</param>

/// <param name="col">the column that was shot at</param>

///<param name="result">the result from that hit</param>
Line 172


/// <summary>

/// ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets.

///It will also call RemoveShotsAround to remove targets that it was going to shoot at

/// </summary>

/// <param name="row">the row that was shot at and destroyed</param>

/// <param name="col">the row that was shot at and destroyed</param>

///<param name="ship">the row that was shot at and destroyed</param>
Line 187
/i = 1, as we dont have targets from the current hit...
Line 193
/Source is nnothing if the ship was originally hit in

/ the middle. This then searched forward, rather than

/ backward through the list of targets
Line 218
/// <summary>

///RemoveShotsAround will remove targets that belong to the destroyed ship by checking if 

/// the source of the targets belong to the destroyed ship. If they don't put them on a new stack.

///Then clear the targets stack and move all the targets that still need to be shot at back 

///onto the targets stack

///</summary>

///<param name="toRemove"></param>
Line 228
/check all targets in the _Targets stack
Line 231
/if the source of the target does not belong to the destroyed ship put them on the newStack
Line 246
/// <summary>

/// ProcessHit gets the last hit location coordinates and will ask AddTarget to

///create targets around that location by calling the method four times each time with

///a new location around the last hit location.

///It will then set the state of the AI and if it's not Searching or targetingShip then 

///start ReOrderTargets.

///</summary>

///<param name="row"></param>

///<param name="col"></param>
Line 274
///<summary>

/// ReOrderTargets will optimise the targeting by re-orderin the stack that the targets are in.

///By putting the most important targets at the top they are the ones that will be shot at first.

///</summary>
Line 289


''' <summary>

''' MoveToTopOfStack will re-order the stack by checkin the coordinates of each target

''' If they have the right column or row values it will be moved to the _Match stack else 

''' put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the 

///_Targets stack, these will be at the bottom making them less important. The move all the

///targets from the _Match stack on the _Targets stack, these will be on the top and will there

///for be shot at first

/// </summary>

/// <param name="row">the row of the optimisation</param>

/// <param name="column">the column of the optimisation</param>
Line 322
/// <summary>

/// AddTarget will add the targets it will shoot onto a stack

/// </summary>

///<param name="row">the row of the targets location</param>

/// <param name="column">the column of the targets location</param>
Line 2


///<summary>

/// The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship

/// if it has found a ship

///</summary>
Line 7
///<summary>

///Private enumarator for AI states. currently there are two states,

///the AI can be searching for a ship, or if it has found a ship it will

///target the same ship

///</summary>
Line 24


///<summary>

///GenerateCoordinates should generate random shooting coordinates

///only when it has not found a ship, or has destroyed a ship and 

///needs new shooting coordinates

/// </summary>

///<param name="row">the generated row</param>

///<param name="column">the generated column</param>
Line 49
/// <summary>

///TargetCoords is used when a ship has been hit and it will try and destroy

/// this ship

/// </summary>

///<param name="row">row generated around the hit tile</param>

/// <param name="column">column generated around the hit tile</param>
Line 63


/// <summary>

/// SearchCoords will randomly generate shots within the grid as long as its not hit that tile already

///</summary>

/// <param name="row">the generated row</param>

/// <param name="column">the generated column</param>
Line 73


/// <summary>

/// ProcessShot will be called uppon when a ship is found.

/// It will create a stack with targets it will try to hit. These targets

/// will be around the tile that has been hit.

/// </summary>

/// <param name="row">the row it needs to process</param>

/// <param name="col">the column it needs to process</param>

/// <param name="result">the result og the last shot (should be hit)</param>
Line 94
///<summary>

///AddTarget will add the targets it will shoot onto a stack

/// </summary>

///<param name="row">the row of the targets location</param>

///<param name="column">the column of the targets location</param>
AIOption.vb
Line 1
///<summary>

/// The different AI levels.

/// </summary>
Line 5
///<summary>

///Easy, total random shooting

/// </summary>
Line 10


///<summary>

///Medium, marks squares around hits

///</summary>
Line 15


/// <summary>

///As medium, but removes shots once it misses

///</summary>
AIPLayer.vb
Line 1
/// <summary>

/// The AIPlayer is a type of player. It can readomly deploy ships, it also has the

/// functionality to generate coordinates and shoot at tiles

/// </summary>
Line 7
/// <summary>

///Location can store the location of the last hit made by an

/// AI Player. The use of which determines the difficulty.

/// </summary>
Line 15


/// <summary>

///The row of the shot

///</summary>

///<value>The row of the shot</value>

///<returns>The row of the shot</returns>
Line 29
///<summary>

///The column of the shot

///</summary>

///<value>The column of the shot</value>

/// <returns>The column of the shot</returns>
Line 43
/// <summary>

///Sets the last hit made to the local variables

/// </summary>

///<param name="row">the row of the location</param>

/// <param name="column">the column of the location</param>
Line 53
///<summary>

///Check if two locations are equal

/// </summary>

///<param name="this">location 1</param>

///<param name="other">location 2</param>

/// <returns>true if location 1 and location 2 are at the same spot</returns>
Line 63
///<summary>

///Check if two locations are not equal

/// </summary>

///<param name="this">location 1</param>

///<param name="other">location 2</param>

///<returns>true if location 1 and location 2 are not at the same spot</returns>
Line 79


/// <summary>

///Generate a valid row, column to shoot at

/// </summary>

/// <param name="row">output the row for the next shot</param>

///<param name="column">output the column for the next show</param>
Line 86
///<summary>

///The last shot had the following result. Child classes can use this

/// to prepare for the next shot.

///</summary>

/// <param name="result">The result of the shot</param>

///<param name="row">the row shot</param>


///<param name="col">the column shot</param>
Line 95


/// <summary>

///The AI takes its attacks until its go is over.

///</summary>

///<returns>The result of the last attack</returns>
Line 115
/// <summary>

/// Wait a short period to simulate the think time

///</summary>
AttackResult.vb
Line 1
/// <summary>

///AttackResult gives the result after a shot has been made.

///</summary>
Line 11
/// <summary>

///The result of the attack

/// </summary>

/// <value>The result of the attack</value>

/// <returns>The result of the attack</returns>
Line 22
/// <summary>

/// The ship, if any, involved in this result

/// </summary>

///<value>The ship, if any, involved in this result</value>

///<returns>The ship, if any, involved in this result</returns>
Line 33


/// <summary>

/// A textual description of the result.

///</summary>

/// <value>A textual description of the result.</value>

///<returns>A textual description of the result.</returns>

///<remarks>A textual description of the result.</remarks>
Line 45
///<summary>

///The row where the attack occurred

/// </summary>
Line 54


///<summary>

///The column where the attack occurred

/// </summary>
Line 63
///<summary>

///Set the _Value to the PossibleAttack value

/// </summary>

/// <param name="value">either hit, miss, destroyed, shotalready</param>
Line 75


///<summary>

/// Set the _Value to the PossibleAttack value, and the _Ship to the ship

///</summary>

///<param name="value">either hit, miss, destroyed, shotalready</param>

/// <param name="ship">the ship information</param>
Line 85
///<summary>

///Displays the textual information about the attack

/// </summary>

/// <returns>The textual information about the attack</returns>
BattleShipsGame.vb
Line 1

/// <summary>

/// The BattleShipsGame controls a big part of the game. It will add the two players

/// to the game and make sure that both players ships are all deployed before starting the game.

/// It also allows players to shoot and swap turns between player. It will also check if players 

///are destroyed.

///</summary>
Line 9
/// <summary>

///The attack delegate type is used to send notifications of the end of an

///attack by a player or the AI.

///</summary>

/// <param name="sender">the game sending the notification</param>

/// <param name="result">the result of the attack</param>
Line 17
///<summary>

///The AttackCompleted event is raised when an attack has completed.

///</summary>

///<remarks>

///This is used by the UI to play sound effects etc.

///</remarks>
Line 28


/// <summary>

///The current player.

///</summary>

/// <value>The current player</value>

///<returns>The current player</returns>

/// <remarks>This value will switch between the two players as they have their attacks</remarks>
Line 40


/// <summary>

/// AddDeployedPlayer adds both players and will make sure

/// that the AI player deploys all ships

///</summary>

///<param name="p"></param>
Line 56
/// <summary>

///Assigns each player the other's grid as the enemy grid. This allows each player

///to examine the details visable on the other's sea grid.

///</summary>
Line 65
///<summary>

///Shoot will swap between players and check if a player has been killed.

///It also allows the current player to hit on the enemygrid.

///</summary>

/// <param name="row">the row fired upon</param>

///<param name="col">the column fired upon</param>

/// <returns>The result of the attack</returns>
Direction.vb
Line 1
///<summary>

///The direction the ship can be oriented.

/// </summary>
Line 5
/// <summary>

/// The ship is oriented left/right

///</summary>
Line 10
/// <summary>

///The ship is oriented up/down

///</summary>
ISeaGrid.vb
Line 1
///<summary>

///The ISeaGrid defines the read only interface of a Grid. This

///allows each player to see and attack their opponents grid.

///</summary>
Line 11
/// <summary>

///Indicates that the grid has changed.

/// </summary>
Line 16
/// <summary>

/// Provides access to the given row/column

/// </summary>

/// <param name="row">the row to access</param>

///<param name="column">the column to access</param>

///<value>what the player can see at that location</value>

///<returns>what the player can see at that location</returns>
Line 25


///<summary>

/// Mark the indicated tile as shot.

/// </summary>

/// <param name="row">the row of the tile</param>

/// <param name="col">the column of the tile</param>

///<returns>the result of the attack</returns>
Player.vb
Line 1
///<summary>

/// Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if

/// all ships are deployed and if all ships are detroyed. A Player can also attach.

/// </summary>
Line 17
///<summary>

/// Returns the game that the player is part of.

///</summary>

///<value>The game</value>

/// <returns>The game that the player is playing</returns>
Line 31
///<summary>

/// Sets the grid of the enemy player

///</summary>

///<value>The enemy's sea grid</value>
Line 54
/// <summary>

///The EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships

///</summary>
Line 66


///<summary>

///The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen

///</summary>
Line 75


///<summary>

/// ReadyToDeploy returns true if all ships are deployed

///</summary>
Line 91


///<summary>

/// Returns the Player's ship with the given name.

///</summary>

///<param name="name">the name of the ship to return</param>

/// <value>The ship</value>

///<returns>The ship with the indicated name</returns>

/// <remarks>The none ship returns nothing/null</remarks>
Line 106
/// <summary>

/// The number of shots the player has made

///</summary>

///<value>shots taken</value>

///<returns>teh number of shots taken</returns>
Line 123


/// <summary>

/// Total number of shots that missed

/// </summary>

/// <value>miss count</value>

///<returns>the number of shots that have missed ships</returns>
Line 144
/// <summary>

///Makes it possible to enumerate over the ships the player

///has.

///</summary>

///<returns>A Ship enumerator</returns>
Line 158
/// <summary>

///Makes it possible to enumerate over the ships the player

/// has.

/// </summary>

/// <returns>A Ship enumerator</returns>
Line 172
/// <summary>

///Virtual Attack allows the player to shoot

///</summary>
Line 180
/// <summary>

/// Shoot at a given row/column

/// </summary>

///<param name="row">the row to attack</param>

///<param name="col">the column to attack</param>

///<returns>the result of the attack</returns>
ResultOfAttack.vb
Line 1

''' <summary>

''' The result of an attack.

''' </summary>
Line 5
///<summary>

/// The player hit something

///</summary>
Line 10
///<summary>

///The player missed

///</summary>
Line 15
///<summary>

///The player destroyed a ship

/// </summary>
Line 20


/// <summary>

/// That location was already shot.

/// </summary>
Line 25
///<summary>

/// The player killed all of the opponents ships

/// </summary>
SeaGrid.vb
Line 1

///<summary>

/// The SeaGrid is the grid upon which the ships are deployed.

/// </summary>

/// <remarks>

/// The grid is viewable via the ISeaGrid interface as a read only

///grid. This can be used in conjuncture with the SeaGridAdapter to 

///mask the position of the ships.
/// </remarks>
Line 19
///<summary>

/// The sea grid has changed and should be redrawn.

/// </summary>
Line 24
///<summary>

///The width of the sea grid.

/// </summary>

///<value>The width of the sea grid.</value>

/// <returns>The width of the sea grid.</returns>
Line 35


///<summary>

/// The height of the sea grid

///</summary>

/// <value>The height of the sea grid</value>

///<returns>The height of the sea grid</returns>
Line 46


/// <summary>

/// ShipsKilled returns the number of ships killed

/// </summary>
Line 55


///<summary>

///Show the tile view

///</summary>

/// <param name="x">x coordinate of the tile</param>

///<param name="y">y coordiante of the tile</param>

///<returns></returns>
Line 67
///<summary>

///AllDeployed checks if all the ships are deployed

/// </summary>
Line 82


///<summary>

///SeaGrid constructor, a seagrid has a number of tiles stored in an array

///</summary>
Line 97


/// <summary>

///MoveShips allows for ships to be placed on the seagrid

/// </summary>

///<param name="row">the row selected</param>

///<param name="col">the column selected</param>

///<param name="ship">the ship selected</param>

///<param name="direction">the direction the ship is going</param>
Line 110


///<summary>

///AddShip add a ship to the SeaGrid

///</summary>

///<param name="row">row coordinate</param>

///<param name="col">col coordinate</param>

///<param name="direction">direction of ship</param>

///<param name="newShip">the ship</param>
Line 155


/// <summary>

///HitTile hits a tile at a row/col, and whatever tile has been hit, a

///result will be displayed.

///</summary>

///<param name="row">the row at which is being shot</param>

///<param name="col">the cloumn at which is being shot</param>

///<returns>An attackresult (hit, miss, sunk, shotalready)</returns>
SeaGridAdapter.vb
Line 1

///<summary>

///The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is

///presented it changes the view into a sea tile instead of a ship tile.

///</summary>
Line 10
/// <summary>

/// Create the SeaGridAdapter, with the grid, and it will allow it to be changed

///</summary>

///<param name="grid">the grid that needs to be adapted</param>
Line 19
/// <summary>

///MyGrid_Changed causes the grid to be redrawn by raising a changed event

/// </summary>

///<param name="sender">the object that caused the change</param>

///<param name="e">what needs to be redrawn</param>
Line 30
/// <summary>

///Changes the discovery grid. Where there is a ship we will sea water

/// </summary>

///<param name="x">tile x coordinate</param>

/// <param name="y">tile y coordinate</param>

///<returns>a tile, either what it actually is, or if it was a ship then return a sea tile</returns>
Line 48
///<summary>

/// Indicates that the grid has been changed
/// </summary>
Line 53


///<summary>

///Get the width of a tile

///</summary>
Line 62


///<summary>

///Get the height of the tile

///</summary>
Line 71


///<summary>

///HitTile calls oppon _MyGrid to hit a tile at the row, col

///</summary>

///<param name="row">the row its hitting at</param>

/// <param name="col">the column its hitting at</param>

/// <returns>The result from hitting that tile</returns>
Ship.vb
Line 1
/// <summary>

/// A Ship has all the details about itself. For example the shipname,

///size, number of hits taken and the location. Its able to add tiles,

///remove, hits taken and if its deployed and destroyed.

///</summary>

///<remarks>

///Deployment information is supplied to allow ships to be drawn.

/// </remarks>
Line 18


/// <summary>

///The type of ship

///</summary>

///<value>The type of ship</value>

///<returns>The type of ship</returns>
Line 33


///<summary>

///The number of cells that this ship occupies.

///</summary>

///<value>The number of hits the ship can take</value>

///<returns>The number of hits the ship can take</returns>
Line 44


/// <summary>

/// The number of hits that the ship has taken.

///</summary>

///<value>The number of hits the ship has taken.</value>

///<returns>The number of hits the ship has taken</returns>

///<remarks>When this equals Size the ship is sunk</remarks>
Line 56


///<summary>

/// The row location of the ship

/// </summary>

/// <value>The topmost location of the ship</value>

///<returns>the row of the ship</returns>
Line 87
///<summary>

/// Add tile adds the ship tile

///</summary>

///<param name="tile">one of the tiles the ship is on</param>
Line 95
///<summary>

/// Remove clears the tile back to a sea tile

///</summary>
Line 109


/// <summary>

///IsDeployed returns if the ships is deployed, if its deplyed it has more than

///0 tiles

/// </summary>
Line 125


///<summary>

/// Record that the ship is now deployed.

/// </summary>

/// <param name="direction"></param>

///<param name="row"></param>

///<param name="col"></param>


ShipName.vb
Line 1
/// <summary>

///The names of all of the ships in the gam

/// </summary>

/// <remarks></remarks>
Tile.vb
Line 1
///<summary>

/// Tile knows its location on the grid, if it is a ship and if it has been 

/// shot before

/// </summary>
Line 11


/// <summary>

///Has the tile been shot?

///</summary>

///<value>indicate if the tile has been shot</value>

/// <returns>true if the tile was shot</returns>
Line 25
///<summary>

/// The row of the tile in the grid

///</summary>

/// <value>the row index of the tile in the grid</value>

///<returns>the row index of the tile</returns>
Line 36


/// <summary>

/// The column of the tile in the grid

///</summary>

///<value>the column of the tile in the grid</value>

/// <returns>the column of the tile in the grid</returns>
Line 47


/// <summary>

/// Ship allows for a tile to check if there is ship and add a ship to a tile

/// </summary>
Line 66
///<summary>

/// The tile constructor will know where it is on the grid, and is its a ship

///</summary>

///<param name="row">the row on the grid</param>

///<param name="col">the col on the grid</param>

///<param name="ship">what ship it is</param>
Line 78
/// <summary>

/// Clearship will remove the ship from the tile

///</summary>
Line 86
///<summary>

///View is able to tell the grid what the tile is

''' </summary>
Line 112


///<summary>

/// Shoot allows a tile to be shot at, and if the tile has been hit before

///it will give an error

///</summary>
TileView.vb
Line 1

///<summary>

/// The values that are visable for a given tile.

///</summary>
Line 5
/// <summary>

///The viewer can see sea

/// </summary>

///<remarks>

///May be masking a ship if viewed via a sea adapter

/// </remarks>
Line 13


///<summary>

///The viewer knows that site was attacked but nothing

///was hit

///</summary>
Line 19


///<summary>

///The viewer can see a ship at this site

/// </summary>
Line 24


///<summary>

///The viewer knows that the site was attacked and

///something was hit

///</summary>

