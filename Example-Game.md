Here is a simple game that I have made using the engine.

You are a little 0, and you can jump around some platforms.
If you fall off, then the death counter goes up.

```python
# initialising entropy engine
import entropy_engine as ee
ee.init()


# the script to control the player
class PlayerController:
    def __init__(self, body, collider):
        self.body = body
        self.collider = collider
        self.colliding_with = None
        self.deaths = 0
        # some player initialisation
        self.body.set_gravity(1)
        self.collider.set_bounce(0.4)

    def die(self):
        # sends the player back to the start
        self.body.go_to((0, 0))
        self.deaths += 1
        # so the player doesn't keep the velocity from when they were falling
        self.body.set_velocity((0, 0))

    # automatically called every tick
    def update(self):
        # player movement
        if ee.keypress(ee.py.K_LEFT) or ee.keypress(ee.py.K_a):
            self.body.move((-2, 0))

        if ee.keypress(ee.py.K_RIGHT) or ee.keypress(ee.py.K_d):
            self.body.move((2, 0))

        if ee.keypress(ee.py.K_UP) or ee.keypress(ee.py.K_SPACE):
            # so you can only jump when touching the ground
            if self.colliding_with is not None:
                self.body.jump(5)

        self.colliding_with = None

        # if the player has fallen out the world, then die
        if self.body.get_position()[1] > 750:
            self.die()

    # automatically called when a collision is detected
    def on_collision(self, collision_object):
        self.colliding_with = collision_object

    # used by the death counter to get the number of times the player has died
    def get_deaths(self):
        return self.deaths


# script to control the camera
class CameraController:
    def __init__(self, body, player_body):
        # this is how you get the position of other sprites, pass in their body adn then call body.get_position()
        self.player_body = player_body
        # this is the camera's body
        self.body = body

    def update(self):
        # makes the camera follow the player
        player_pos = self.player_body.get_position()
        self.body.go_to(player_pos)


# this is not a script, just a normal class.
# doing this allows you to create lots of similar sprites easily
class Obstacle:
    def __init__(self, number, x, y):
        self.sprite = ee.create_sprite('obstacle ' + str(number))
        self.collider = self.sprite.add_component('collider')
        self.collider.set_size((100, 30))
        self.body = self.sprite.add_component('body')
        self.body.go_to((x, y))
        self.image = self.sprite.add_component('image')
        self.image.set_image_from_file('graphics/obstacle.png')

    """
    you could put a sub-class in here which is the obstacles script, like this:
    
    class ObstacleController:
        def __init__(self, body):
            self.body = body
            
        def update(self):
            # makes the platform move along
            self.body.move((1, 0))
            
    # automatically called when the program is run
    def start(self):
        # creates a new script component
        self.obstacle_controller = self.sprite.add_component('script')
        # adds our sub-class script to the Obstacle
        self.obstacle_controller.set_script(ObstacleController(self.body))
    """


# this is a list of the locations for our obstacle
obstacle_locations = [
    (200, 300),
    (300, 400),
    (600, 400),
    (0, 300),
    (400, 500)
]

# this is a list of our Obstacle sprites, which can be used later if we want
list_of_obstacles = []
# loops through our list of obstacle locations, and makes a new sprite for each one
for i in range(len(obstacle_locations)):
    # makes new sprite, using the location in the list of locations and our Obstacle class
    list_of_obstacles.append(Obstacle(i, obstacle_locations[i][0], obstacle_locations[i][1]))

# creates a player
player = ee.create_sprite('player')
# gives the player a body and a collider
player_collider = player.add_component('collider')
player_body = player.add_component('body')
# this is a 0 image used in fonts, but you can imagine having a graphics folder with your images in it
player.add_component('image').set_image_from_file('graphics/retro_8x10/0.png')
# this adds the PlayerController script to the player
player.add_component('script').set_script(PlayerController(player_body, player_collider))


# this scriopt controls the UI element death_counter, initialised below
class DeathCounterController:
    def __init__(self, player_controller, text):
        # this is the script PlayerController, which has the function get_deaths()
        self.player_controller = player_controller
        # this in the text ui component
        self.text = text

    def update(self):
        # sets the text to the number of deaths the player has had
        self.text.set_text('deaths: ' + str(self.player_controller.get_deaths()))


# this initialises the death counter ui element
death_counter = ee.create_ui_element('deaths')
death_counter_text = death_counter.add_component('text')
# quickly adds the DeathCounterController script to the death counter element
death_counter.add_component('script').set_script(DeathCounterController(player.get_component('script')[0].get_script(), death_counter_text))
# puts it in the corner on the screen
death_counter_text.set_position((ee.get_screen_size()[0] - 200, 50))

# adds the camera script to the camera game object, which has already been initialised
camera_controller = ee.find_sprite('camera').add_component('script')
camera_controller.set_script(CameraController(ee.find_sprite('camera').get_component('body'), ee.find_sprite('player').get_component('body')))

# runs the game
ee.run_game()

```