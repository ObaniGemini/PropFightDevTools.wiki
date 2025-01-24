### Summary

The powerup is a scene that has a more or less random chance of spawning every round (depending on game parameters) and can be picked up by a player by going over it. The powerup mod only defines the look of the powerup and what it should do when picked up.

A powerup is composed of 2 main scenes: the **PowerupPickup** and the **PowerupEffect**.

The **PowerupPickup** should be in the `res://Powerups/` folder
The **PowerupEffect** should be **in a subfolder** of `res://Powerups/`

| **Powerup Requirement** | **Value**                          	     |
| ----------------------  | ---------------------------------------- |
| Folder                  | `res://Powerups/`			     |
| Base script             | `res://Scenes/Classes/powerup_pickup.gd` |
|			  | `res://Scenes/Classes/powerup_effect.gd` |
| Class name		  | **PowerupPickup**			     |
|			  | **PowerupEffect**			     |
| Must create new script  | **Yes**				     |
| Node type               | **Node2D**				     |
| Example                 | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Powerups) |


## PowerupPickup

- `effect`: The **PowerupEffect** node used on pickup
- `type`:
	- `Malus` (displayed in red): powerup effect will be added to every other player
	- `Bonus` (displayed in green): powerup effect will be added to the picker only
- `can_duplicate`: wether or not the `effect` can be added multiple times to a player
- `time`: the time the `effect` will stay (0.0 or less will make it stay for the whole round).

# PowerupEffect

**functions you can override**:

- `exit()`: if you want to have a custom exit behavior during the smooth out.