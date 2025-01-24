### Summary

The killscreen is a mod that is spawned after a certain time when the round lasts too long. It's used to ensure all players die and to avoid minutes long stalling. The tricky part of making a killscreen is it should ideally not be a random kill, but there should still be no way to escape it after a while.

| **Killscreen Requirement**  | **Value**                            |
| --------------------------- | ------------------------------------ |
| Folder                      | `res://Killscreens/`                 |
| Base script                 | `res://Scenes/Classes/killscreen.gd` |
| Class name		      | **Killscreen**			     |
| Must create new script      | **Probably**                         |
| Node type                   | **Node2D**                           |
| Example                     | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Killscreens) |

### Killscreen funcs

**helper functions**:
- `add_sound(node)`: Add a sound to the internal sound array of the killscreen. This is used for making a smooth out on exit

**functions you can override with precaution**:
- `exit(time)`: if you want to have a custom exit behavior during the smooth out (smooth out lasts `time` seconds)