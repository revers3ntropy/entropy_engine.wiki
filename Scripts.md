Scripts are relatively easy to incorporate into your game, and are very open with what you can do. 
The first thing you need to do is write you script (assuming you have a sprite to attach the script to).

The script will be stored in a class. To create your class, simply use:
```python
class PlayerController:
```

Then we can initialise some variables to be stored in it, like this:

```python
    def __init__(self, player_body):
        self.player_body = player_body  # creates a variable tied to the script called player_body
        self.speed = 2                  # creates another variable which determine how fast the sprite moves
```

Finally, we can add some other functions:

```python
    def move_right(self):
        self.player_body.move(self.speed)

    def update(self):
        self.move_right()
```

Once we have our script, we now just need to create a sprite and add it to said sprite, like so:

```python
# initialises the player
player = entropy_engine.create_sprite('player')     # creates the example sprite
player_body = player.add_component('body')          # creates the body component, used in example

# adds the script
new_script = player.add_component('script')          # creates the script component
new_script.set_script(PlayerController(player_body)) # creates instance of PlayerController class

```