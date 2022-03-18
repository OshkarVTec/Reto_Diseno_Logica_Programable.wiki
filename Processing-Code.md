# Character Design 
For the creation of the character we decide to made 4 actions:
* Right movement
* Left movement, 
* Jump 
* Transformation

For the previous actions we made a state machine for the action's animations.
In the state machine we defined the frames for all animations, this was very useful to determine flags and conditions to make the frame transitions, for example if the character was looking to the right a flag called _Side_flag_ will have a value of '1', instead, if the character was looking to the left the side_flag_ will have a value of '0'. This is an example of a flag that determines which frame is going to appear. The state machine is the following:
