### Summary

The event is a mod that spawns every few rounds (depending on game parameters) and stays for multiple rounds.

Events can be quite tricky to make, since it is highly undefined what they should do, and they should probably not totally break the game.

There can be only one event at a time (unless an event changes that?)

| **Event Requirement**  | **Value**                            |
| ---------------------- | ------------------------------------ |
| Folder                 | `res://Events/`                      |
| Base script            | `res://Scenes/Classes/event.gd`      |
| Class name		 | **Event** 				|
| Must create new script | **Probably**                         |
| Node type              | **Node2D**                           |
| Example                | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Events)                             |

### Event vars

- `CHARGE`: the number of rounds the event will stay

### Event funcs

**functions you can override with precaution**:
- `exit()`: this function just calls `queue_free()` to delete the event on exit. If you want a smoother/more specific exit behavior, you can override this function. Be careful tho as you need to be sure that it will be properly deleted.