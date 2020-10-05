Your game is split into different scenes. When you initialise entropy engine, a new scene is created. This scene will contain you sprite and ui managers. you can use scenes to separate levels in your game, or the main menu from the game. 

You can interact with scenes through the scene_manager. For example, you can create a new scene through:

```python
ee.scene_manager.new_scene('name')

```

Here are the other functions you can use to interact with scenes:

```python
# to get the current scene as a Scene object
ee.scene_manager.current_scene()

# to set the current active scene.
ee.scene_manager.set_active_scene('name')
ee.scene_manager.set_active_scene(0)

# you get get any scene through its name or id with
# it returns the Scene object
ee.scene_manager.get_scene('name')
ee.scene_manager.get_scene(0)
```

You can interact with the current scene by default, or access any scene through the get_scene() or current_scene(). Then you can use these commands directly with the scene:

```python

```