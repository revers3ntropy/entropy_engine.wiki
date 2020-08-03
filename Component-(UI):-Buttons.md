There are two types of buttons to choose from: standard buttons, and switch buttons. Standard buttons are very simple: when they are pressed, they call any on_press() functions in their scripts. switch buttons however change between their list of states when they are pressed. You can have any number of states, so you could have a on/off switch button, or a difficulty button which cycles through 20 levels. You can also have any text you like in each state. 

Here is an example of using both standard and switch buttons:
```python
import entropy_engine as ee
ee.init_ee()

class PlayButtonController:
    def __init__(self, button):
         self.button = button

    def on_click():
        self.button.set_state(False)


play_button = ee.create_ui_element('play button')
play_button_ = play_button.add_component('standard button')
play_button.add_component('script').set_script(PlaybuttonController(play_button_))


```