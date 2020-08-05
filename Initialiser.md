Note: this is not the way the game engine works, just a recommendation from me. 

There should be one main file which imports the entropy engine, and all scripts. Each script should be in its own file, imported to the initialiser script, or main.py. This script is run, and simply contains the necessary functions for the entropy engine to work, and the initialisation of the sprites, components etc. 

So this script should look something like this:

```python
import example.py
import entropy_engine as ee
ee.init()

example_sprite = ee.create_sprite('example')
example_sprite.add_component('body')
exmaple_sprite.add_component('collider')
example_sprite.add_component('script').set_script(example.Example(example_sprite))

ee.run_game()
```

Each script should have its own file, which should be laid out something like this:

example.py
```python
class Example:
    def __init__(self, sprite):
        self.body = sprite.get_component('body')
        self.collider = sprite.get_component('collider')

    def on_collision(self):
        self.body.move((10, 1))
```

This allows for easy reading, and although not very useful for very small projects, would be very useful for the readability of larger games with more than a few scripts and sprites. 

Note: again, just a recommendation. I think this simply because this is the way which Unity works (roughly), and I am assuming that that makes it at the very least reasonable.