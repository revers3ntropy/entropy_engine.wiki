These functions can be run by using `entropy_engine.function_x()`. These functions can be run inside scripts (as long as you import entropy_engine to the file), or in the initialiser.

Note: vector type means a tuple () of (Zx1) size, containing (int) integers.

`init(screen_size)`

Inputs: screen_size - vector (2x1, int) - the size of the window to open in pixels (eg. [1000, 800] or (700, 400)

Outputs: None

Description: initialises entropy_engine at run time

***


`run_game()`

Inputs: None

Outputs: None

Description: runs the game. End your [[Initialiser]] with it.

***


`end()`

Inputs: None

Outputs: None

Description: Closes the window and stops the program

***


`create_sprite(name)`

Inputs: name - string - what your sprite's name should be. Used to find your sprite later on.

Outputs: Sprite - empty sprite object

Description: Creates and returns a new, empty sprite object.

***


`create_ui_element(name)`

Inputs: name - string - what you want your UI element to be called. Used to find it later in the code.

Outputs: Element - empty UI element

Description: Creates and returns an empty UI element

***


`get_screen_size()`

Inputs: None

Outputs: vector (2x1, int) - the size of the screen in pixels by pixels

Description: returns the size of the screen in pixels.

***


`force_screen_update()`

Inputs: None

Outputs: None

Description: forces the screen to refresh and update. Used for if you want to update the screen multiple times per tick, or slowly move 
             through screen updates.

***


`get_center()`

Inputs: None

Outputs: vector (2x1, float) - the coordinates of the center of the screen, or the screen size * 0.5.

Description: Returns the point at the center of the screen.

***


`chaos()`

Inputs: None

Outputs: int - the id of the chaos font

Description: returns the id of the font chaos, which can be used in UI element components by setting the font to that.

***


`retro()`

Inputs: None

Outputs: int - the id of the retro font

Description: returns the id of the font retro, which can be used in UI element components by setting the font to that. This is the default 
             font, so you do not need to set it to this font on initialisation.

***


`set_window_title(message)`

Inputs: message - string - what you want the header of the window to say.

Outputs: None

Description: Sets the header of the pygame window. Can be called at any time.

***


`keypress(key)`

Inputs: key - N/A - the ID of the key to be pressed

Outputs: bool - whether or not the key has been pressed

Description: Used to see if a key is being pressed or not. See [[Key inputs]] for more information.

***


`get_mouse_position()`

Inputs: None

Outputs: vector (2x1, int) - the position of the cursor

Description: Returns the position of the curser on the window. 

***


`get_mouse_down()`

Inputs: None

Outputs: vector (3x1, bool) - whether or not the mouse is currently being pressed. Each element of the vector is one of the buttons on the 
                              mouse (eg. get_mouse_down()[0] is for the left click)

Description:

***


`file_to_image(file_name)`

Inputs: file_name - string - the location of the image

Outputs: Pygame Image - the image object of the file.

Description: Turns the location of an image into a pygame image object, which can be passed into an Image component and then rendered on the screen.

***


`find_sprite(name)`

Inputs: name - string - the name of the sprite to find

Outputs: Sprite / bool - the Sprite object if it exists, or False if it does not.

Description: find the Sprite object in the game from its name.

***


`get_current_fps()`

Inputs: None

Outputs: float - the current frames per second. 

Description: Returns the number of calculative ticks are happening per second, which is normally also the number of graphical ticks per second.

***


`get_target_fps()`

Inputs: None

Outputs: float - how many frames per second the program is trying to run at. 

Description: Returns the current target FPS, or how many framed per second the program is trying to run at.

***


`set_target_fps(fps)`

Inputs: fps - float - how many frames per second you want the program to try to run at

Outputs: None

Description: Sets how fast you want the program to run

***


`get_current_tick()`

Inputs: None

Outputs: int - how many calculative ticks have gone past since the start of run-time.

Description: how many ticks the program has been through. Can be used to see how many ticks it takes for something to happen, or to print it off for debugging.
