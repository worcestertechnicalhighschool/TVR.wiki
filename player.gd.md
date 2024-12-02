**# PLAYER SCRIPT **

The player script is where player movement, player attacking , and player health tracking happens and is attached to the player scene in our Godot project 

In the physics process function this is where the movement and attacking input is read and processed. 



<img width="606" alt="Screenshot 2024-11-12 at 7 32 24 AM" src="https://github.com/user-attachments/assets/2ce25c17-60f5-4f0e-a3b8-2757f2f20500">



Here is the first half of the function, in the initial lines it sets the player's hitbox and checking whether the player has a weapon equipped
this is important for later when we get to damage:
