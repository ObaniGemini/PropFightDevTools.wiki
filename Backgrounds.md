### Summary

The background is the decorative element that makes up all the background space.

It is on `layer -110` and *doesn't interact with main physics*.

| **Background/Scenery Requirements** | **Value**                            |
| -------------------------- | ------------------------------------ |
| Folder                     | `res://Backgrounds/`                 |
| Base scripts               | `res://Scenes/Classes/background.gd` |
|			     | `res://Scenes/Classes/scenery.gd`    |
| Class names		     | **Background**			    |
|			     | **Scenery**			    |
| Must create new script     | **No**                               |
| Node type                  | **Node2D**                           |
| Example                    | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Backgrounds) |


### Background/Scenery vars

- `FRONT_LAYER`: an optional foreground element that will be instanced with the background, on `layer 100`. It *must* be a **Scenery** element. *It should probably be stored in a* ***subfolder*** *of* `res://Backgrounds/`


The scenery base script is used to define in/out transitions of the decorative object, and is also the base of the background base script.

- `TIME_MIN`: the minimum number of rounds the background will stay
- `TIME_RANGE`: the random max amount of rounds it can stay after TIME_MIN is passed
- `sounds` **(Scenery var)**: the list of sounds used in the background. This is used to do smooth in/out sound transitions on background change.

### Background/Scenery funcs

**helper functions**:
- `add_sound(_stream:Node)`: this function is used to add sounds to the `sounds` array var from script (preferably in your `_ready()` function)

**functions you can override**:
- `exit()`: if you want to have a custom exit behavior during the smooth out. 
