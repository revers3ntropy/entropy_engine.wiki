The first thing we will need to do it download the engine. To do this, go into terminal and type `git clone 'https://github.com/revers3ntropy/entropy_engine'`

Next, we need to create a new file. This will be the main program, so call it something like main.py. Then go into the file. 

To initialise entropy_engine, we need to use the following command:
```python
import entropy_engine as ee
ee.init()
```

This will bring the game engine into your project, and start it up when you run it. 
Then we can start on our game! 

In your project, you only have access to some functions like keypress() and set_window_size(), but also sprites and UI elements. These are the thing which will appear in your game. The way you run the actual game is simply saying entropy_engine.run(). See the sprite and ui pages for more information on those, but to create one of each, you do the following:

```python
new_sprite = ee.create_sprite('name')
ui_element = ee.create_ui_element('ui name')
```

This creates two empty objects, both assigned to variables. We'll focus on the `new_sprite` for now.

At the moment, our sprite doesn't do anything. It doesn't even have a position! So the first thing we will need to do is give it a position, and access to some physics-engine stuff. I'll create a new sprite, called player, for this example. 

```python
player = ee.new_sprite('player')
player_body = player.add_component('body')
```
This creates a new component of player called body, which hold the players movement, position and functions to change and get these. We assigned it to a variable for easy access later. The next thing to do it give our sprite an image. For this, you will need access to a png or jpg file in for project. I'll use the example 'player.png' for my player, you can imagine it being a little red square if you like. So now we need to add this to our player:

```python
player_image = player.add_component('image')

player_image.set_image_from_file('player.png')
```
So what i did there was create the component of player, which was an empty image. Then I added our image file to this. Now, this image will display on the screen at the players location.

The last step in this is to make the player move around when we press the arrow keys. To do this, we are going to create a script component in our player. To make a script, you first need to make a class. This is going to contain some functions, which will be run automatically or manually (see built-in functions page for some automatic functions).

```python
# I would recommend moving this to a different file for readability
class PlayerMovement:
    # this function is run automatically, so you can pass in the player_body when you add the script in easily
    def __init__(self, player_body):
        self.player_body = player_body

    # this is an automatic function which is run every game tick
    def update():
        if ee.keypress(ee.py.K_LEFT):
            self.player_body.move((-2, 0))
       elif ee.keypress(ee.py.K_RIGHT):
            self.player_body.move((2, 0))

# creates the script component for the player
player_movement_script = player.add_component('script')
# adds an instance of our class PlayerMovement to the script. Basically, makes the player do the things which are in the class PlayerMovement
player_movement_script.set_script(PlayerMovement(player_body))

```