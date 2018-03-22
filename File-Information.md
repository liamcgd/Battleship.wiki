**File Information**

Battleship

<ul>
  <li>Resources<br \>
    <em>This folder contains any images/sounds/fonts related to the game including sounds, fonts, animations and images.</em>
    <ul>
      <li>animations<br \>
        <ul>
          <li>splash.txt - <em>SwinGame splash and explosion animation</em></li>
          <li>startup.txt - <em>SwinGame splash screen animation</em></li>
        </ul>
      </li>
      <li>bundles<br \>
        <ul>
          <li>FileDialog.txt - <em>contains information regarding file dialogs - loads associated images, fonts, sounds and panel</em></li>
          <li>splash.txt - <em>loads all resources used by SwinGame splash screen.</em></li>
        </ul>
      </li>
      <li>fonts<br \>
        <em>This folder contains all the fonts that are used by the game.</em>
        <ul>
          <li>arial.ttf</li>
          <li>cour.ttf</li>
          <li>ffaccess.ttf</li>
          <li>maven_pro_regular.ttf</li>
        </ul>
      </li>
      <li>images<br />
        <em>This folder contains all images that relate to the game.</em>
        <ul>
          <li>deploy.jpg - <em>Deploy screen (grid, ships images on left and header </em></li>
          <li>deploy_button_hl.png - <em>Overlay that is displayed over ship menu on left of deploy screen to show which ship is selected.</em></li>
          <li>deploy_dir_button_horiz.png - <em>deploy buttons with the horizontal button highlighted.</em></li>
          <li>deploy_dir_button_vert.png - <em>deploy buttons with the vertical button highlighted.</em></li>
          <li>deploy_play_button.png - <em>Play button graphics</em></li>
          <li>deploy_randomize_button.png - <em>Randomize button graphics</em></li>
          <li>discover.jpg - <em>Game screen (displayed after deployment phase is over</em></li>
          <li>explosion.png - <em>Explosion animation for hit</em></li>
          <li>fdFile.png - <em>File icon</em></li>
          <li>fdFolder.png - <em>Folder icon</em></li>
          <li>FileDialog_Active.png - <em>Active dialog screen</em></li>
          <li>FileDialog_Background.png - <em>Inactive dialog screen</em></li>
          <li>FileDialog_Inactive.png - <em>Inactive dialog screen</em></li>
          <li>FileDialog_Scroll.png - <em>Scroll dot for scrollbar</em></li>
          <li>FileDialog_ScrossSmall.png - <em>Small scroll dot for scrollbar</em></li>
          <li>loader_empty.png - <em>Empty loading bar</em></li>
          <li>loader_full.png - <em>Full loading bar</em></li>
          <li>main_page.png - <em>Main menu graphic </em></li>
          <li>ship_deploy_horiz_1.png - <em>1 Tile ship horizontal image</em></li>
          <li>ship_deploy_horiz_2.png - <em>2 Tile ship horizontal image</em></li>
          <li>ship_deploy_horiz_3.png - <em>3 Tile ship horizontal image</em></li>
          <li>ship_deploy_horiz_4.png - <em>4 Tile ship horizontal image</em></li>
          <li>ship_deploy_horiz_5.png - <em>5 Tile ship horizontal image</em></li>
          <li>ship_deploy_vert_1.png - <em>1 Tile ship vertical image</em></li>
          <li>ship_deploy_vert_2.png - <em>2 Tile ship vertical image</em></li>
          <li>ship_deploy_vert_3.png - <em>3 Tile ship vertical image</em></li>
          <li>ship_deploy_vert_4.png - <em>4 Tile ship vertical image</em></li>
          <li>ship_deploy_vert_5.png - <em>5 Tile ship vertical image</em></li>
          <li>splash.png - <em>Splash animation for miss</em></li>
          <li>SplashBack.png - <em>Background during loading screen</em></li>
          <li>Swinburne.jpg - <em>Swinburne logo</em></li>
          <li>SwinGameAni.jpg - <em>SwinGame animation</em></li>
          <li>SwinGameAni.png - <em>SwinGame animation</em></li>
        </ul>
      </li>
      <li>sounds<br />
        <ul>
          <li>error.wav - <em>error sound effect</em></li>
          <li>hit.wav - <em>hit sound effect - when a player hits an enemy ship.</em></li>
          <li>horrordrone.mp3 - <em></em></li>
          <li>lose.wav - <em>defeat sound effect.</em></li>
          <li>sink.wav - <em>sinking ship sound effect</em></li>
          <li>SwinGameStart.ogg - <em>SwinGame loading screen</em></li>
          <li>SwinGameStart.wav - <em>SwinGame loading screen</em></li>
          <li>watershot.wav - <em>sound of hitting the water (miss)</em></li>
          <li>winner.wav - <em>victory sound effect.</em></li>
        </ul>
      </li>
      <li>highscores.txt - <em>contains the highscores to display in high score screen</em></li>
      <li>SwinGames.icns - <em>SwinGame icon</em></li>
      <li>SwinGame.ico - <em>SwinGame icon</em></li>
    </ul>
  </li>
  <li>src<br \>
    <ul>
      <li>Model <br \>
        <ul>
          <li>AIHardPlayer.vb - <em>logic for a Hard AI, inherits from AIPlayer.vb</em></li>
          <li>AIMediumPlayer.vb - <em>logic for a Medium AI, inherits from AIPlayer.vb</em></li>
          <li>AIOption.vb - <em>contains enumeration of possible AI difficulties</em></li>
          <li>AIPlayer.vb - <em>contains methods allowing AI to take it's turn, inherits from Player.vb</em></li>
          <li>AttackResult.vb - <em>Gives result after a shot has been made. (hit , miss, shotalready)</em></li>
          <li>BattleShipsGame.vb - <em>Adds two players to the game, confirms all ships are deployed before starting game - allows players to shoot and swaps turns as well as check if players have been destroyed.</em></li>
          <li>Direction.vb - <em>contains enumration of directions in which a ship can be oriented</em></li>
          <li>ISeaGrid.vb - <em>Defines read-only interface of grid allowing players to see and attack their opponents grids.</em></li>
          <li>Player.vb - <em>player has it's own grid and can see enemy grid - it can also check if all ships are deployed and if all ships are destroyed.</em></li>
          <li>ResultOfAttack.vb - <em>contains enumeration of attack results (hit, miss, already shot, player has killed all enemy ships)</em></li>
          <li>SeaGrid.vb - <em>Grid upon which ships are deployed, can be viewed through ISeaGrid as read only</em></li>
          <li>SeaGridAdapter.vb - <em>Allows for change in sea grid view - whenever ship is presented it changes view into a sea tile instead of a ship tile.</em></li>
          <li>Ship.vb - <em>contains details about itself: name, no. of hits takenm location - is able to add tiles, remove itself, add to hits taken and whether it is destroyed or not. </em></li>
          <li>ShipName.vb - <em>contains enumeration of all possible ship names</em></li>
          <li>Tile - <em>Tiles know their location, if they contain a ship and if they have been shot before.</em></li>
          <li>TileView.vb - <em>contains enumeration of values that are visable for a given tile (sea, miss, ship, hit)</em></li>
        </ul>
      </li>
      <li>DeploymentController.vb - <em>Controls players actions during deployment phase</em></li>
      <li>DiscoveryController.vb - <em>Handles 'battle phase' of the game.</em></li>
      <li>EndingGameController.vb - <em>Responsible for managing end of game interactions.</em></li>
      <li>GameController.vb - <em>Responsible for controlling the game, managing user input, displaying current state.</em></li>
      <li>GameLogic.vb - <em>Contains game loop</em></li>
      <li>GameResources.vb - <em>Loads resources used by the game.</em></li>
      <li>GameState.vb - <em>Enumeration representing the state of the game player - controls actions and view displayed to the player.</em></li>
      <li>HighScoreController - <em>Displays and collects high score data.</em></li>
      <li>MenuController.vb - <em>Handles drawing and user interactions from menus in game</em></li>
      <li>UtilityFunctions.vb - <em>Utility methods for drawing and interacting with the mouse</em></li>
    </ul>
  </li>
</ul>
