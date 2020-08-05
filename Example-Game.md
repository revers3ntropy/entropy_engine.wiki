Here is a simple game that I have made using the engine.

You are a little 0, and you can jump around some platforms.
If you fall off, then the death counter goes up.

```python
import entropy_engine as ee
ee.init()


class PlayerController:
    def __init__(self, body, collider):
        self.body = body
        self.collider = collider
        self.body.set_gravity(1)
        self.collider.set_bounce(0.4)
        self.colliding_with = None
        self.deaths = 0

    def die(self):
        self.body.go_to(ee.get_center())
        self.deaths += 1
        self.body.set_velocity((0, 0))

    def update(self):
        if ee.keypress(ee.py.K_LEFT) or ee.keypress(ee.py.K_a):
            self.body.move((-2, 0))

        if ee.keypress(ee.py.K_RIGHT) or ee.keypress(ee.py.K_d):
            self.body.move((2, 0))

        if ee.keypress(ee.py.K_UP) or ee.keypress(ee.py.K_SPACE):
            if self.colliding_with is not None:
                self.body.jump(5)

        self.colliding_with = None

        if self.body.get_position()[1] > 750:
            self.die()

    def on_collision(self, collision_object):
        self.colliding_with = collision_object

    def get_deaths(self):
        return self.deaths


class CameraController:
    def __init__(self, body, player_body):
        self.player_body = player_body
        self.body = body

    def update(self):
        player_pos = self.player_body.get_position()
        self.body.go_to((player_pos[0] - ee.get_center()[0], player_pos[1] - ee.get_center()[1]))


class Obstacle:
    def __init__(self, number, x, y):
        self.sprite = ee.create_sprite('obstacle ' + str(number))
        self.collider = self.sprite.add_component('collider')
        self.collider.set_size((100, 30))
        self.body = self.sprite.add_component('body')
        self.body.go_to((x, y))
        self.image = self.sprite.add_component('image')
        self.image.set_image_from_file('graphics/obstacle.png')


obstacle_locations = [
    (200, 300),
    (300, 400),
    (600, 400),
    (ee.get_center()[0] - 50, 500)
]

list_of_obstacles = []
for i in range(len(obstacle_locations)):
    list_of_obstacles.append(Obstacle(i, obstacle_locations[i][0], obstacle_locations[i][1]))

player = ee.create_sprite('player')
player_collider = player.add_component('collider')
player.add_component('script').set_script(PlayerController(player.add_component('body'), player_collider))
player.add_component('image').set_image_from_file('graphics/retro_8x10/0.png')


class DeathCounterController:
    def __init__(self, player_controller, text):
        self.player_controller = player_controller
        self.text = text

    def update(self):
        self.text.set_text('deaths: ' + str(self.player_controller.get_deaths()))


death_counter = ee.create_ui_element('deaths')
death_counter_text = death_counter.add_component('text')
death_counter_text.set_text('deaths: 0')
death_counter.add_component('script').set_script(DeathCounterController(player.get_component('script')[0].get_script(), death_counter_text))
death_counter_text.set_position((ee.get_screen_size()[0] - 200, 50))

camera_controller = ee.find_sprite('camera').add_component('script')
camera_controller.set_script(CameraController(ee.find_sprite('camera').get_component('body'), ee.find_sprite('player').get_component('body')))

ee.run_game()
```