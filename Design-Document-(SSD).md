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
| TakeObject | Collision test with an object and collect it, then the corresponding bin for that object is marked as "open". Also checks for a collision with a tin - the object to be placed in the same tin will disappear from the side square and a point will be added to the player's cumulative score. |
| CursorHiderStart | The function of this script is to hide the mouse from the screen while the player is playing.|


| Script name| Description
--- | --- |
| AddCoins| Adding coins according to the current amount the player has been earning. |


* We will describe the script that a computer player has /NPC – (Child):</u>

| Script name | Description
--- | --- |
| Patroller| The child travels the world - free walking/movement in the field of play |
| Rotator| Rotates its object between angular bounds  |
| Runner| Runs away from the player  |
| Enemy Controller| Controls the child's situations |
| ChildThrowsObjects| The child is throwing garbage accross the map |
| PlayFunctionChatChild| After talking with the child, he stops throwing anymore garbage. |
| PointsRadiusFollowPlayer| The child is moving according to radius's points, which affects the runner algorithm |
| AnimationController| Containing all animation's possibilites (it's a general animation). |
| Chat| Dialog between the player to the NPC. Once it's over, the play function is activated |
| ChatContentMessages| Specific dialog between a player and NPC, also we can see at a given message who is talking. |
| ChatInterface| Contains the next message and an option to exit the chat |
| Conversation| Contains several dialogs |

* We will describe the script that a waste object has (Garbage):</u>

| Script name | Description
--- | --- |
| TypeObject| Defines the type of waste|


* We will describe the script that the object has in control of the game (Game Controller):</u>

| Script name| Description
--- | --- |
| GameController| Defines everything related to game loading: Restart, next level, exit, etc. |


* We will describe the script that the recycle bin object has (Recycle Bin):</u>

| Script name| Description
--- | --- |
| RecycleBin| Describes the bin states (open or closed) and what type it is (plastic, organic, papers, etc.). |

* We will describe the scripts of the recycle bin manager:</u>

| Script name| Description
--- | --- |
| RecycleBinManager| Contains the information of opened recycle bin (the one we want to put the object into) |

* We will describe the script that the game time object has (Timer Game):</u>

| Script name| Description
--- | --- |
| TimerGame| A stopwatch that appears to the player. Defines the time a player has to go through the stage.|


* We will describe the script that the object has "stores all objects" (CollectAllTheObjects):

| Script name| Description
--- | --- |
| CollectAllTheObjects | Checks if there are no more objects left in the game. If not left - the player moves on to the next stage |


* We will describe the script that the "Main Menu" object has (MainMenu):</u>

| Script name| Description
--- | --- |
| MainMenu | Opening the login screen and displaying the buttons. You can select one of the options using the keyboard |

## **Skills**

| Script name| Description
--- | --- |
| Skills| Activating skill according to player's choice |

| Script name| Description
--- | --- |
| Skill| Containing information on which skills exist (timer, speed boost) |

| Script name| Description
--- | --- |
| VisibleSkills| The player can see during the game which skills he has bought (available to use) |


### ![#1589F0](https://via.placeholder.com/15/1589F0/1589F0.png) `Sea Level`
-----------------------------------------------------------------------------
| Script name| Description
--- | --- |
| Buoyancy| Makes the object floating above the sea|

| Script name| Description
--- | --- |
| CircleRod| Helps the player to collect garbage from the sea|

| Script name| Description
--- | --- |
| FallToWater| If the player is "drowning", the player returns to the main scene of the game, where he can choose which level to play.|

| Script name| Description
--- | --- |
| FishCollisionObject| The fish ate a garbage from the sea.|

| Script name| Description
--- | --- |
| FishingRodUI| Changing the color to green/white relying on which button is pressed/released.|

| Script name| Description
--- | --- |
| Statistics| Level's statistics, for example how many floating objects are currently above the sea.|

-----------------------------------------------------------------------------

### ![#c5f015](https://via.placeholder.com/15/c5f015/c5f015.png) `Forest Level`
-----------------------------------------------------------------------------
| Script name| Description
--- | --- |
| LookAtPlayer| The player's POV|

-----------------------------------------------------------------------------



## Division into files
*
 | folder| Scripts inside the folder
--- | --- |
| NPC| SimpleSampleCharacterControl, LookX, TakeObject, CursorHider |
| Objects| TypeObject |
| GameController | GameController, MainMenu, TimerGame, CollectAllTheObjects |
| RecycleBin| RecycleBin |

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