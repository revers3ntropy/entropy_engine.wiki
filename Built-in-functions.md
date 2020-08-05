There are lots of functions that you can use in your scripts which will run automatically at certain times. 

For example, a function which would run every tick in a script for a sprite 'player' is:
```python
class PlayerController:
    def __init__(self, body):
        self.body = body
    
    def update():
        self.body.move((10, 0))

# player is the an example sprite, not actually defined
player_controller = player.add_component('script')

# player_body is the body of the example player, also not defined here
player_controller.set_script(PlayerController(player_body))
```

Please note that if you do not accept the right number of variables, the function will not run.

***

```python
    start()
```

passes in: nothing

Can be used in: UI elements, sprites

Called: after everything is initiated, once

***

```python
    update()
```

passes in: nothing

Can be used in: UI elements, sprites

Called: called every game tick

***

```python
    on_collision(collided_with)
```

passes in: collided_with - the sprite which contains the collider which was collided with

Can be used in: sprites with a collider component

Called: when two colliders intersect (touch)

***

```python
    on_press()
```

passes in: nothing

Can be used in: UI elements with buttons components

Called: called when the button is clicked on by the curser