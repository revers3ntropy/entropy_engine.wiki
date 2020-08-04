Here is a simple game that I have made using the engine.

You are a little 0, and you can jump around some platforms.

```python
import entropy_engine as ee
ee.init()


class PlayerController:
    def __init__(self, player_body, collider):
        self.player_body = player_body
        self.player_collider = collider
        self.player_body.set_gravity(1)
        self.player_collider.set_bounce(0.4)
        self.colliding_with = None

    def update(self):
        if ee.keypress(ee.py.K_LEFT) or ee.keypress(ee.py.K_a):
            self.player_body.move((-2, 0))

        if ee.keypress(ee.py.K_RIGHT) or ee.keypress(ee.py.K_d):
            self.player_body.move((2, 0))

        if ee.keypress(ee.py.K_UP) or ee.keypress(ee.py.K_SPACE):
            if self.colliding_with is not None:
                self.player_body.jump(7)

        self.colliding_with = None

    def on_collision(self, collision_object):
        self.colliding_with = collision_object


class CameraController:
    def __init__(self, body, player_body):
        self.player_body = player_body
        self.body = body

    def update(self):
        player_pos = self.player_body.get_position()
        self.body.go_to((ee.get_center()[0] - player_pos[0], ee.get_center()[1] - player_pos[1]))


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

camera_controller = ee.find_sprite('camera').add_component('script')
camera_controller.set_script(CameraController(ee.find_sprite('camera').get_component('body'), ee.find_sprite('player').get_component('body')))

ee.run_game()


```