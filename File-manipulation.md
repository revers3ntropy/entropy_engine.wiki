To save game data to a file, a File object has to be created. This can store any data you want, for example the players health. This can then be saves and retrieved from a file. 

To create a new File, use:

```python
new_file = ee.game_data_manager.new_file('my file name')
```
Data can then be stored in the file like this:

```python
my_data = [0, 1, 2, 3]
new_file.data = my_data
new_file.save()
```

This will save the data to a file.
The data can then be retrieved like this:
```python
my_file.load()
my_data = my_file.data
```
