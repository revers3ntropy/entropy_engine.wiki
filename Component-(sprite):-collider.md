Colliders allow sprites to interact with each other. 

They can be initialised using `sprite.add_component('collider')`

The collider has two primary settings: 

   `is_trigger` - whether or not it should trigger `on_collision(collision)` function - can be through `collider.set_is_trigger()`, which takes a bool.

   `solid` - whether or not the object should interact with other colliders in the physics engine - can be set through `collider.set_solid()`, which takes a bool

It also has:

   `size` - the size of the hit box (note: this is not set automatically)

   `bounce` - the amount of velocity the body should retain when colliding (note: only effects the collider if `solid == True`)