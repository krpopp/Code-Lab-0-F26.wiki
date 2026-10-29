## Due: 11/5
## Prompt
Create a platforming game in Unity.

Your game must include the following features:
* The game should use 2D sprites and 2D physics
* The game camera should be from a side scrolling perspective.
  * The player should be able to move left and right.
  * The player should be able to jump.
* There should be platforms that the player can jump on in order to traverse the level.
* If the player reaches the end of the level they win.
  * When the player wins, the screen should tell them they won and allow them to restart.
* There should be hazards throughout the level which cause the level to reset when the player touches them.
  * Examples: holes (falling off the level), spikes, lava, etc.
  * At least one of these hazards should use a physics joint component (hinge joint, spring joint etc.)
* The camera should follow the player.

## Grade Ranks:
### 8 : Basic
* Includes all the features outlined in the prompt.

### 9 : Lives 
* The player should have a set number of 3 lives.
* The lives should decrease if the player touches one of the hazards rather than the hazards immediately restarting the level.
  * The level should restart if the player reaches 0 lives. 
* If the player can be put in a situation where they continuously touch a hazard (ex: they fell into a pit of spikes), lives should decrease every 3 seconds in order to give the player a chance to escape the hazard before game over.

### 10 : Goomba-likes
* There should be 1 patrolling style enemy type (see: Goombas from Super Mario) which appear throughout the level.
* The enemy should move back and forth between two points.
* If the player touches the enemy from the bottom or sides they should lose a life.
* If the player touches the enemy from the top, the enemy should be destroyed and the player does not lose a life.


## Turning it in:
[Game 6 Form](https://forms.gle/h6xMw8eKXf85gJAMA)