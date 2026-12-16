# Final CG

All textures used were either from here or already on my computer downloaded from a third party noise generator
https://3dtextures.me/ 
https://noisegen.bubblebirdstudio.com/

**Water Shader**

For the Water shader I decided that it should have a little bit more movement to it while keeping it simple. It gives the background a little more appeal to it rather than a stationary image. 

For the water shader I made two main branches. One of them was for scrolling and the other was to alter the position of the water with movement. 

Starting with the tiling I used time and velocity to manage the scrolling and put it through a combine node. The reason for this was to make it so the scrolling only happens on one axis because a split node was not working the first time I tried it. I then put it a tiling and offset node to complete the scrolling effect.

For the movement of the water I made 2 variables to alter the speed and amplitude of the waves. I took the world position and split it up to the x and z axis so I could lock what axis the waves would be going across. I then used another time and velocity to create an effect that happens over time. Putting this into a sine node I could make the waves move up and down.

**Rim Lighting**

For the tank I decided to make a rim lighting shader so it is extremely obvious to the player who they are in the scene. Some people may get distracted by the chaos that is happening around them that they might lose focus on their character. By adding a rim lighting it will draw the players attention because it is standing out more from the rest of the environment.

I made it by multiplying the view direction by a normal vector and then combining the two with the dot product. I then multiplied a rim lighting strength value with the rim lighting so that I could change how large the rim should be. I also made this a slider value. I then multiplied the base colour value with the rim lighting because if I tried to add them together it would turn the entire shader into a different colour rather than just the rim changing colour. I then added the basic sample texture 2d branch with the rim to make the final shader. The rim wasn't working correctly at first but then I remembered that I needed to reverse the rim since it was the opposite of what I wanted it to be so I used a one minus node.

**Reflective Shader**

I made a reflective textured shader for the borders of the game screen. I made this for a little bit of extra detail on the sides of the screen so that it won't impact the game that much but still adds something. 

I used a basic sample texture node tree and I multiplied it with a reflection node using normal vectors and the view direction.

**NOTE**
The build camera didn't include the shader for the sides but should be in the image section

**Hologram**

The hologram shader is for the fireballs after they hit an enemy or expire. The point of this is to have a hologram looking fade out when they have been used up. I think that this would be good for the game since it provides a little bit of feedback for the player when their fireball is about to disappear rather than instantly vanishing without knowing if the fireball hit or not.

For this shader I made a base Fresnel effect using the view direction and normal vector nodes. On the other side of my shader graph I made a really quick flickering effect using the time node and using sine. Then I use the sine value to lerp between 2 different colours at rapid speed. I used 2 different colours here so that the effect would have more depth since its flickering between multiple colours. I then multiplied this with my texture to get my texture as the rim of the fireball. I also used a transparency node to add more of the fading effect.
<img width="672" height="258" alt="Water Position Movement" src="https://github.com/user-attachments/assets/affa6280-194c-455e-ac34-3f3598cb3c70" />
<img width="1382" height="657" alt="Rim Lighting Tank" src="https://github.com/user-attachments/assets/05657ddf-eb16-4670-b195-7a6640a0d4f2" />
<img width="655" height="537" alt="Rim Lighting Graph" src="https://github.com/user-attachments/assets/32f3129d-de35-4767-9b96-dcfa9b3719b4" />
<img width="928" height="642" alt="Hologram Graph" src="https://github.com/user-attachments/assets/756fbcae-e5f5-442b-a512-89018683bcf3" />
<img width="1382" height="661" alt="Holo Pellets" src="https://github.com/user-attachments/assets/71ccb47d-c6c0-44c4-874d-42ae99a82f3a" />
<img width="1386" height="659" alt="Basic Shader" src="https://github.com/user-attachments/assets/26fa48f2-d264-4c7e-bf1d-50211f0b1fd3" />
<img width="1058" height="342" alt="Water Tiling on one axis" src="https://github.com/user-attachments/assets/2fd5b586-bbeb-4efe-8c68-1ab20d44e8a3" />
<img width="1385" height="658" alt="Water Shader" src="https://github.com/user-attachments/assets/e5b6d271-8b81-493b-8c86-14bee4f876d6" />

