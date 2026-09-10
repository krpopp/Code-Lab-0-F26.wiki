## Animation

### Useful built-in instance variables:
* [sprite_index](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/sprite_index.htm): Refers to the object's sprite FILE (the image in the asset folder)
* [image_index](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_index.htm): Refers to the individual frame WITHIN a sprite file (0 meaning the first frame, 1 meaning the second frame, etc.)
* [image_speed](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_speed.htm): Refers to the speed GameMaker runs a sprite's animation, as a multiplier (0 means do no run; 1 means run at the FPS set in the sprite's file; 2 means double the FPS in the sprite's file)
* [image_xscale](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_xscale.htm): Refers to the horizontal scale of the object's image. A negative scale flips the image.


<img width="1032" height="606" alt="Screenshot 2026-09-10 at 6 00 30 PM" src="https://github.com/user-attachments/assets/63aec2ee-8a7f-4a9d-9a96-84014d53629e" />


I drew 3 sprites: spr_karina_forward, spr_karina_side, and spr_karina_behind. Each sprite has 3 frames: both legs on the ground, one leg up, the opposite leg up.


<img width="683" height="69" alt="Screenshot 2026-09-10 at 5 50 38 PM" src="https://github.com/user-attachments/assets/75dda962-140e-4a88-9090-9c2d448aa88a" />


For each direction my player can go, I have to code the logic for which animation to play (or not play, if the player is stationary). 

For each input, I set the sprite_index (that's the object's actual image file) to the . Then I set the animation to run by making its speed, image_speed, 1.

<img width="704" height="88" alt="Screenshot 2026-09-10 at 5 57 06 PM" src="https://github.com/user-attachments/assets/7b79eba1-8113-452b-a80b-afa4cc292baa" />

For left and right, I also have to make sure the player is facing the correct direction. By setting image_xscale to -1, I can flip the image to the opposite of how I drew it.

Note: I also set the origin of player's sprite to middle center to get a clean "flip". Because spites draw based on their origin point, if my origin is the top left, the sprite flips on that top left point, making my player look like they teleported!

<img width="576" height="61" alt="Screenshot 2026-09-10 at 5 59 04 PM" src="https://github.com/user-attachments/assets/5b7361dd-5546-437f-9f30-abd63b84a568" />

If the player isn't moving, I set the image_index to 0 since that's the standing still sprite for each animation I drew. I also turn off the animation by making its speed 0.

## Triggering Overlap Effects Once

I want the sound "hi" to play whenever I overlap with a student. But if I just play the sound like this:
<img width="787" height="198" alt="Screenshot 2026-09-10 at 6 06 24 PM" src="https://github.com/user-attachments/assets/a06df6bd-e6cc-49e5-9ca2-ab7e7a1ec6b2" />
The "hi" sound will play continuously. This is because our overlap code is in the step event, which runs every frame. The result is that as long as I'm overlapping with a student, the condition is met so GameMaker keeps playing the sound clip.

To fix this, I made an instance variable called player_hi_sound. This will track when I play the "hi" audio after overlapping with a student for the first time.

<img width="465" height="75" alt="Screenshot 2026-09-10 at 6 08 40 PM" src="https://github.com/user-attachments/assets/302a660d-3394-4272-841b-64fdcad7c103" />

Then in step, I declare a local variable called _hit, set to false. This will track if I'm overlapping with a student this frame. (And remember, step runs every frame so _hit begins each frame as false.)

If I'm overlapping with a student, _hit will flip to true.

If the "hi" sound hasn't played for this overlap, it'll play and then set played_hi_sound to true since I've now played the "hi" sound for this overlap.

<img width="795" height="167" alt="Screenshot 2026-09-10 at 6 12 38 PM" src="https://github.com/user-attachments/assets/6c998b13-3a3d-4095-bd6f-d5449b4ee78f" />

After setting the variable that tells me if I'm overlapping with a student or not, I check that variable. If I didn't hit a student, I reset the played_hi_sound to false. This means that the next time I overlap with a student I can play the sound again.

## Parents and Children

<img width="595" height="611" alt="Screenshot 2026-09-10 at 6 20 28 PM" src="https://github.com/user-attachments/assets/a7010051-bbc6-4c01-88e4-bd3435d76da3" />

In a game, you'll often have lots of objects which are _almost_ identical, like enemies that behave the same way but have different sprites. Your instinct might be to make duplicate objects or to copy paste code. In GameMaker, we can use the parent-child feature to inherent code.

In Flat Lab, all my student objects do the same thing: they stand there and the player says hi to them when they overlap. The only difference between students is their sprites. Think of how complicated the above audio code would be if I had to write a separate if statement for each student just to play the same "hi" sound!

But because I made each individual student a child of the parent obj_student, checking obj_student alone with detect overlap with all children.




