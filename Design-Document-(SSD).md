<div lang="he" dir="ltr">

# Design document (SSD)

## Programming languages:
* C#



## Software tools:
* Unity(The game engine)
* Photoshop(Photo design)
* TreeSize(Checking the size of the project)
* Git
* ImageResizer(Resize an image)



## Files we used:
* [models](https://sketchfab.com/search?q=newspaper&type=models)

Jail, floor, Doughnuts, broken-wine, Banana, paper-bag, paper-coffee-cup, paper-cup, path, recycle-bin, walls, Waterbottle


* [animation player](https://assetstore.unity.com/?gclid=CjwKCAiA-9uNBhBTEiwAN3IlNEDGKLtSrvynV3_qubkfZyjmQTITOOBskEoPHt1dJDbHkLFSgrwQ7RoCLzwQAvD_BwE&gclsrc=aw.ds)

Supercyan Character Pack Free Sample

## Code structure:
* We will describe the different scripts that the player has

### Generic scripts

| Script name| Description
--- | --- |
| SimpleSampleCharacterControl | Displacement and animation of the actor. |
| LookX | Rotate the player with the mouse only horizontally.|
| LookY | Rotate the player with the mouse only vertically.|
| TakeObject | Collision test with an object and collect it, then the corresponding bin for that object is marked as "open". Also checks for a collision with a bin - the object to be placed in the same tin will disappear from the side square and a point will be added to the player's cumulative score. |
| CursorHiderStart | The function of this script is to hide the mouse from the screen while the player is playing.|
| AddCoins| Adding coins according to the current amount the player has been earning. |
| Patroller| The child travels the world - free walking/movement in the field of play |
| Rotator| Rotates its object between angular bounds  |
| Runner| Runs away from the player  |
| Enemy Controller| Controls the child's situations |
| ChildThrowsObjects| The child is throwing garbage accross the map |
| PlayFunctionChat| We **inherit** from this script in order to implement FunctionChat script|
| PlayFunctionChatChild| After talking with the child, he stops throwing anymore garbage. |
| PointsRadiusFollowPlayer| The child is moving according to radius's points, which affects the runner algorithm |
| AnimationController| Containing all animation's possibilites (it's a general animation). |
| Chat| Dialog between the player to the NPC. Once it's over, the play function is activated |
| ChatContentMessages| Specific dialog between a player and NPC, also we can see at a given message who is talking. |
| Conversation| Contains several dialogs |
| PlayFunctionChatFisherMan| After talking with Jason the fisherman, the player will be teleported to the boat. If the player finished cleaning the sea, the level will be successfully done; if not - he gets a chance to restart |
| PlayFunctionChatFisherManBoat| The function is being activated only after the dialog is over. |
| PlayFunctionChatWell| After talking to the well, the ammo is stacked/refilled. |
| TypeObject| Defines the type of waste|
| GameController| Defines everything related to game loading: Restart, next level, exit, etc. |
| RecycleBin| Recycle bin object; Describes the bin states (open or closed) and what type it is (plastic, organic, papers, etc.). |
| RecycleBinManager| Contains the information of opened recycle bin (the one we want to put the object into) |
| TimerGame| A stopwatch that appears to the player. Defines the time a player has to go through the stage.|
| CollectAllTheObjects | Checks if there are no more objects left in the game. If not left - the player moves on to the next stage |
| MainMenu | Opening the login screen and displaying the buttons. You can select one of the options using the keyboard |
| Skills| Activating skill according to player's choice |
| Skill| Containing information on which skills exist (timer, speed boost) |
| VisibleSkills| The player can see during the game which skills he has bought (available to use) |
| Buoyancy| Makes the object floating above the sea|
| CircleRod| Helps the player to collect garbage from the sea|
| FallToWater| If the player is "drowning", the player returns to the main scene of the game, where he can choose which level to play.|
| FishCollisionObject| The fish ate a garbage from the sea.|
| FishingRodUI| Changing the color to green/white relying on which button is pressed/released.|
| Statistics| Level's statistics, for example how many floating objects are currently above the sea.|
| LookAtPlayer| The player's POV|
| LoseGame| What happens when you lose/win game|
| OnHand| Responsible to change the image GUI wheather the player holds an object (the image's object) or not (changing to "empty")|
| PatrollerRegular| Gives an option for NPC to patroll across the map|
| TalkToSomeone| The player is able to talk with the NPC and start dialog with him|
| CollectAllTheObjects| This script checks wheather there are anymore objects to collect; if not - the player finishes the current stage he's at successfully.|
| Menu| Once the menu (settings) is opened, the cursor becomes visible and the game is paused. There is also an option to remove the cursor and continuing the game|
| OpenMenu| Opens the menu (settings) by pressing "Enter" button|
| OptionsGamePlay| Enable the player to change settings of audio and mouse's sensitivity|
| TimerGame| In each level there is different time limit respectively|
| AimWaterGun| The sight is shown to the player in order to aim to the fire. |
| CollisionFire| If the player accidently touches the fire, it's game over|
| Shooter| The script for the player's water gun (enables to shoot on fires)|
| TurnOff| How many lives are left for the fire till it's completely turned off.|
| TurnOffFire| The fire's timer|
| Well| The fire's timer|
| AudioManager| Manages the audio files for each level in the game|
| Sound| A sound's model - contains the options to play the audio file in loops, adding effects like stereo, etc.|
| **AutoSensitivityMouse**| Adjust the mouse's sensitivity to the average player, i.e. depends on the computer he plays on.|
| LevelSelection| The player can play only the levels he has unlocked (finished successfully)|
| NextLevel| Moves the player to the next level according to level's name|
| OpenButton| Opens the shop|
| TutorialGame| Changing the arrow's location and by that explains how to play the current level. Uses an array of TutorialModel|
| TutorialModel| Contains all the relevant details in tutorial such as Collision, if it's NPC, text's message...|
| Oscillator| This scripts makes the arrow to float up and down (by basic trigonometry)|
| DistanceArrow| Checks if the player has reached the destination. If yes - number of arrows is reduced by 1|
| Shop| Enables purchases for the player according to the price, and cummulative amount of coins the player has earned|
| ShopItem| After purchasing upgrade from the shop, the text's item is changing to "purchased", and the player won't be able to purchase same item again till it's used during the game.|
| MangeTextScene| This text's message is shown at the beginning of the level and explains to the player what to do. |
| MiniMapFollowCamera| Follows the player (relying on the player's head camera) |
| SpritePickUp| Once the player picked up an object, the UI knows how to react. |
-----------------------------------------------------------------------------

### Interface

| Script name| Description
--- | --- |
| PatrollerInterface| Has 2 functions: SelectNewTarget and FaceDestination |
| ChatInterface| Contains the next message and an option to exit the chat |
-----------------------------------------------------------------------------

### Our Design Pattern

| Script name| Description
--- | --- |
| SingletonByName| Singleton design pattern |
-----------------------------------------------------------------------------


## Division into files

 | Folder| Scripts inside the folder
--- | --- |
| Levels -> AudioManager| AudioManager, Sound |
| Levels -> ForestLevel| AimWaterGun, CollisionFire, TurnOff, TurnOffFire |
| Levels -> GameManager| CollectAllTheObjects, Menu, MenuGamePlay, OpenMenu, OptionsGamePlay, TimerGame |
| Levels -> Generic| AddCoins, AnimationController, Chat, ChatContentMessages, ChatMessages, ChatInterface, Conversation, DontDestroyObject, LookAtPlayer, LoseGame, ManageTextScene, MiniMapFollowCamera, OnHand, PatrollerInterface, PatrollerRegular, PlayFunctionChat, SingletonByName, SpritePickUp, TalkToSomeone|
| Levels -> NPC -> Child| ChildThrowObjects, EnemeyController3, PlayFunctionChatChild, PointsRadiusFollowPlayer, RadiusWatcher, Rotator, Runner |
| Levels -> NPC -> Child -> UI| Target |
| Levels -> Objects| TypeObject |
| Levels -> Player| CollectObject, CursorHider, CursorHiderStart, LookX, LookY, MoveOnY, SimpleSampleCharacterControl, TakeObject|
| Levels -> RecycleBin| RecycleBin, RecycleBinManager |
| Levels -> SeaLevel| buoyancy, DropFishingRod, FallToWater, FishCollisonObject, FishingRodUI, Statistics |
| Levels -> Skills| Skill, Skills, VisibleSkills |
| MainGame| AudioSensitivityMouse, LevelSelection, NextLevel, OpenButton |
| MainGame -> Shop| Shop, ShopItem |
| TutorialGame| DistanceArrow, HelpMessage, Oscillator, TutorialGame, TutorialModel|

## Main departments:
* RecycleBin
* TakeObject
* SimpleSampleCharacterControl
* TypeObject
* TimerGame

# Division of roles:

* programming: Snir Okashi

* Stage design : Stav Rada

* Tests : Or Mendel

* Educational content : Liron Asraf


</div>