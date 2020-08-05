There are two types of buttons to choose from: standard buttons, and switch buttons. Standard buttons are very simple: when they are pressed, they call any on_press() functions in their scripts. switch buttons however change between their list of states when they are pressed. You can have any number of states, so you could have a on/off switch button, or a difficulty button which cycles through 20 levels. You can also have any text you like in each state. 

Here is an example of using both standard and switch buttons:
```python
#initialising entropy engine
import entropy_engine as ee
ee.init_ee()

# creating a empty player sprite, as an example
player = ee.create_sprite('player')

# creating a mode button
mode_button = ee.create_ui_element('mode button')
mode_button_ = play_button.add_component('switch button')
# creating the states of the mode buttton
mode_button_.set_states(['easy', 'normal', 'hard', 'very hard'])
# makes the button start on 'normal'
mode_button_.set_starting_state(1)


# creates the play button script
class PlayButtonController:
    def __init__(self, button, mode_button, player):
         self.button = button
         self.mode_button = mode_button
         self.player = player
         # player doesn't currently contain this script, but you can imagine creating one
         player_controller = self.player.get_component('script').get_script()

    def on_click():
        self.button.set_state(False)
        self.mode_button.set_state(False)
        player_controller.start_player()
        print('starting...')

# initialises the play button
play_button = ee.create_ui_element('play button')
play_button_ = play_button.add_component('standard button')
# adds our script to the button
play_button.add_component('script').set_script(PlaybuttonController(play_button_, mode_button_, player))

```