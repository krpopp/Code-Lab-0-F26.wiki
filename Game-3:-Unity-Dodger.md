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
* Include a score that increments every time the player reaches a certain area in the scene (for example, the top of the screen in [Space Race](https://www.youtube.com/watch?v=0eBUoY6W8BY)).
  * The score should be displayed somewhere on the screen.

## Grade Ranks:
### 8 : Basic
* Includes all the features outlined in the prompt.

### 9 : Power-up
* Include a power up object in the scene.
  * The power-up should increase the player's speed until the player either hits a hazard or reaches the scoring area.
* On any given run, there should be only one instance of the power-up. 
* The power-up should remove itself from the screen when the player touches it.
* When the player reaches the scoring area, the power-up should go to a new, random position on the screen.

### 10 : Better Behavior
* Include an extra hazard type that will follow the player if the player gets within a set distance of it.
* If the hazard is following the player, but the player manages to either outrun it (reach a farther distance from it) or reach the score area, the hazard should go to a new, random position in the game area.

## Turning it in:
[Game 3 Form](https://docs.google.com/forms/d/e/1FAIpQLSeOCbMiS9lMDDI6xtROFpNmxPMwsK9GiWosbkkyzZaeSzQ6rg/viewform?usp=publish-editor)