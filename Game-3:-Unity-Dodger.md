## Due: 10/1
## Prompt
Create a dodging game in Unity.

Your game must include the following features:
* The player should be able to move their character around in four directions.
  * The player should not be able to leave the bounds of the camera.
* There should hazards that reset the player's position if the player overlaps with them.
  * Sound effects should play when the player hits a hazard.
* You should have two different kinds of hazards:
  * Some hazards should move in one direction and upon reaching an end point return to their starting position.
  * Some hazards should move back and forth between two points.
* If the player reaches the end of the screen, they should reset their position.

## Grade Ranks:
### 8 : Basic
* Includes all the features outlined in the prompt.

### 9 : Power-up
* Include a power up object in the scene.
  * The power-up should increase the player's speed until the player either hits a hazard or reaches the scoring area.
* On any given run, there should be only one instance of the power-up. 
* The power-up should remove itself from the screen when the player touches it.
* Whenever the player resets their position, the power up should also reset their position.

### 10 : Better Behavior
* Include an extra hazard type that will follow the player if the player gets within a set distance of it.
* If the hazard is following the player, but the player manages to either outrun it (reach a farther distance from it) or reach the score area, the hazard should go to a new, random position in the game area.

## Turning it in:
[Game 3 Form](https://docs.google.com/forms/d/e/1FAIpQLSeOCbMiS9lMDDI6xtROFpNmxPMwsK9GiWosbkkyzZaeSzQ6rg/viewform?usp=publish-editor)