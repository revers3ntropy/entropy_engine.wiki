The image is a component of a sprite which can contain a image, which is displayed at the sprite's body's location.

The image object can be initialised using:

`image = sprite.add_component('image')`



The image can be set using either:

`image.set_image(image)`

or 

`image.set_image_from_file(file_name)`

The image in `set_image()` can be got from using `entropy_engine.file_to_image(file_name)`, and is a pygame image object.

The file name should be a string, similar to:
`"graphics/player/player_image.png"`