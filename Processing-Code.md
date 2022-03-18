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

The code used to draw the platforms is the next one:
```c
 boolean place_free(int xx,int yy) {
   xx = int(floor(xx/80.0));
   yy = int(floor(yy/80.0));
   
   if ( xx > -1 && xx < level[0].length && yy > -1 && yy < level.length ) {
    if ( level[yy][xx] == 0 ) {
      return true;
    }
  }
   return false;
}  
```
With 2 nested _for_ cycles every tile is analyzed, if the tile has a '1' value in that place will appear the platform, in other case there won't be nothing. 
```c
for ( int ix = 0; ix < WIDTH; ix++ ) {
    for ( int iy = 0; iy < HEIGHT; iy++ ) {
      switch(level[iy][ix]) {
        case 1: 
          fill(color(52,73,94));
          rect(ix*80,iy*80,80,80);
      }
    }
```

# Game's objective
The goal of this game is to collect 3 masks with the knight accross the stage, the masks appear randomly, for the interaction between the knight and the mask we implemented positions values in each one, our program is based in OOP so each entity has it's own position atributes, for the mask recollection we used the next code to determine the interaction:

```c
if ((abs(p1.x - b1.x) < 79) && (abs(p1.y - b1.y) < 79)){
    counter++;
    level_Restart();
    }
```
There are 2 important things to highlight, first of all, tha counter will increment, this counter is very important, it determines the gme ending (remind that the game ends when you cllect 3 masks) when you collect a mask the stage will restart, all existing platforms will be deleted and another mask will appear randomly again, this is made by the function _level_Restart()_:

```c
void level_Restart(){
    for ( int ix = 0; ix < WIDTH; ix++ ) {
    for ( int iy = 0; iy < HEIGHT; iy++ ) {
      level[iy][ix] = 0; 
      }
    }
    b1.change_position();
  }
```
