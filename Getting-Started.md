The first thing we will need to do it download the engine. To do this, 

Next, we need to create a new file. This will be the main program, so call it something like main.py. Then go into the file. 

To initialise entropy_engine, we need to use the following command:
```python
import entropy_engine as ee
ee.init()
```

This will bring the game engine into your project, and start it up when you run it. 
Then we can start on our game! 

In your project, you only have access to some functions like keypress() and set_window_size(), but also sprites and UI elements. These are the thing which will appear in your game. See the sprite and ui pages for more information, but to create one of each, you do the following:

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