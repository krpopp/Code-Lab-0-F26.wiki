## Animation

### Useful built-in instance variables:
* [sprite_index](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/sprite_index.htm): Refers to the object's sprite FILE (the image in the asset folder)
* [image_index](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_index.htm): Refers to the individual frame WITHIN a sprite file (0 meaning the first frame, 1 meaning the second frame, etc.)
* [image_speed](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_speed.htm): Refers to the speed GameMaker runs a sprite's animation, as a multiplier (0 means do no run; 1 means run at the FPS set in the sprite's file; 2 means double the FPS in the sprite's file)
* [image_xscale](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Instance_Variables/image_xscale.htm): Refers to the horizontal scale of the object's image. A negative scale flips the image.

<img width="683" height="69" alt="Screenshot 2026-09-10 at 5 50 38 PM" src="https://github.com/user-attachments/assets/75dda962-140e-4a88-9090-9c2d448aa88a" />

I drew 3 sprites: spr_karina_forward, spr_karina_side, and spr_karina_behind. Each sprite has 3 frames: both legs on the ground, one leg up, the opposite leg up.

<img width="1032" height="606" alt="Screenshot 2026-09-10 at 6 00 30 PM" src="https://github.com/user-attachments/assets/63aec2ee-8a7f-4a9d-9a96-84014d53629e" />

For each direction my player can go, I have to code the logic for which animation to play (or not play, if the player is stationary). 

For each input, I set the sprite_index (that's the object's actual image file) to the . Then I set the animation to run by making its speed, image_speed, 1.

<img width="704" height="88" alt="Screenshot 2026-09-10 at 5 57 06 PM" src="https://github.com/user-attachments/assets/7b79eba1-8113-452b-a80b-afa4cc292baa" />

For left and right, I also have to make sure the player is facing the correct direction. By setting image_xscale to -1, I can flip the image to the opposite of how I drew it.

<img width="576" height="61" alt="Screenshot 2026-09-10 at 5 59 04 PM" src="https://github.com/user-attachments/assets/5b7361dd-5546-437f-9f30-abd63b84a568" />

If the player isn't moving, I set the image_index to 0 since that's the standing still sprite for each animation I drew. I also turn off the animation by making its speed 0.

