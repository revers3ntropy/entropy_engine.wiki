The body component is the part of the sprite which can do basic physics, move, and gives the sprite a location.

This component would be initialised by using:
`sprite_body = sprite.add_component('body')`

You can then use the following commands on the body:

***

`sprite_body.change_velocity(change)`

This changes the velocity of the sprite with the value 'change', which is a 2-dimensional vector (list) of floats of ints. 

By setting the first value of change to a non-zero number, you change the amount the sprite moves in the x direction each tick.

The same is true for second, with y. 


***

`sprite_body.set_velocity(new_velocity)`

This sets the velocity of the sprite, similarly to `change_velocity()`. The initial velocity is [0, 0].

***

`sprite_body.get_velocity()`

This returns the current velocity of the sprite, in the form [float, float].


***

`sprite_body.move(position_change)`

This takes in a 2-dimensional vector (list) of floats or ints. The sprites position will then change by this amount, for the x and y.


***

`sprite_body.go_to(new_position)`


This takes in a 2-vector, and the sprites position is set to what you pass in. The initial position of sprites is the center of the screen.


***

`sprite_body.get_position()`

This returns the current position of the sprite, in the form [float, float].


***

`sprite_body.apply_force(force)`

This applies a force to the body, determined by 'force' passed in. Force has to be a 2-vector. 


***

`sprite_body.set_gravity(strength)`

This sets the downward gravity the sprite feels. Default gravity: 0