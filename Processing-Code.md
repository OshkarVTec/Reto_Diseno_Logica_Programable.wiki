# Character Design 
For the creation of the character we decided to made 4 actions:
* Right movement
* Left movement, 
* Jump 
* Transformation

For the previous actions we made a state machine for the action's animations.
In the state machine we defined the frames for all animations, this was very useful to determine flags and conditions to make the frame transitions, for example if the character was looking to the right a flag called _Side_flag_ will have a value of '1', instead, if the character was looking to the left the side_flag_ will have a value of '0'. This is an example of a flag that determines which frame is going to appear. The state machine is the following:
![](https://github.com/OshkarVTec/Reto_Diseno_Logica_Programable/blob/main/Hollow_Knight_State_Machine.jpeg)

Each frame will appear on screen depending on a variable called _state_, also the frames depends on the x-axis movement, for this we implemented a value of acceleration, if the acceleration in the x-axis is greater than 0 the state will change its value, in the other case if the aceeleration is equal to 0 or lower than 0 the state will reset to a initial value depending in which side the character was looking.

For the jump we implemented a y-axis acceleration to represent a vertical movement, also there is a gravity value to reduce the y-axis acceleration.

The character transformation implements another flag called _transformation_ depending on the value of this flag tha character will have  a knight's form or a worm's form, this flag also allows the the shapeshift using the accelerometer. To implement the altern form of the worm we do the same process as the knight only changing the images for the animations.

# Stage design
The stage in the game is also very important, for the platform generation we generate a 16*8 matrix, each tile ie 80x80 pixels and has a boolean value, this value admits if the tile is available or not, if the tile is not available in that tile will appear a platform, this platform has gravity physics, its able to stop the knight's fall and allows him to jump if he is above them.

