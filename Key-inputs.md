To get wether or not a key is being pressed, simply use the following function:

```python
import entropy_engine as ee
ee.keypress(key)
```
This will return True or False, depending on if the key is being pressed or not.

To get which key is being pressed, you have to do the following:

```python
ee.keypress(ee.py.key)

```
You can find the list of keys on the pygame website, and all of these should work.

some example keys are:

```python
ee.py.K_LEFT
ee.py.K_RIGHT
ee.py.K_UP
ee.py.K_DOWN

ee.py.K_a
ee.py.K_b
ee.py.K_c

ee.py.K_1
ee.py.K_2
ee.py.K_3
```