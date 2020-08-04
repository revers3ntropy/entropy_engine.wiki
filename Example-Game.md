Here is a simple game that I have made using the engine. It is currently a little 0 which can move around and jump on a invisible platform.

```python
import entropy_engine as ee
ee.init()


class PlayerController:
    def __init__(self, player_body, player_collider):
        self.player_body = player_body
        self.player_collider = player_collider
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
                self.player_body.jump(2)

        self.colliding_with = None

    def on_collision(self, collision_object):
        self.colliding_with = collision_object


player = ee.create_sprite('player')
player_collider = player.add_component('collider')
player.add_component('script').set_script(PlayerController(player.add_component('body'), player_collider))
player.add_component('image').set_image_from_file('graphics/retro_8x10/0.png')


ground = ee.create_sprite('ground')
ground_collider = ground.add_component('collider')
ground_body = ground.add_component('body')
ground_body.go_to((ee.get_center()[0] - 500, ee.get_screen_size()[1] - 50))
ground_collider.set_size((1000, 10))

ee.run_game()

```