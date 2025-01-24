### Summary

The prop is the character you play. A random prop is chosen for every round.

It probably is the most complex kind of mod to make since it needs to include a lot of behaviors and has a lot of functions you might want to learn about and use to make your mod.

A prop can define what kind of prop he is and what actions does it define.

| **Prop Requirement**   | **Value**                           |
| ---------------------- | ----------------------------------- |
| Folder                 | `res://Props/` 	               |
| Base script            | `res://Scenes/Classes/prop.gd`      |
| Class name		 | **Prop**			       |
| Must create new script | **Yes**                             |
| Node type              | **RigidBody2D**                     |
| Example                | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Props) |

### Prop vars

- `size_type`: The size of the prop (can be `Small`, `Medium` or `Big`), used for level restrictions
- `movement_type`: The movement type (can be `Normal` or `Flying`), used for level restrictions
- `CROSS`, `SQUARE`, `CIRCLE`, `TRIANGLE`: Wether the prop implements the `cross()`, `square()`, `circle()` or `triangle()` functions.


**Internal properties:**

- `self_color` *: Color* -> the color of the player
- `playerID` *: int* -> the ID of the player (please don't modify this)

- `jumping` *: bool* -> wether the player has pressed `cross` or not (this is a helper for jumping mechanics)
- `input` *: bool* -> wether the player's input is active or not (probably set by other scenes)
- `in_liquid` *: bool* -> wether the player is in a liquid or not (probably set by other scenes)

- `jump_force` *: float* -> jump force factor that will impact the push functions calculus (modified by the HighJump powerup for example)
- `movement_factor` *: float* -> the factor by which movement is multiplied (modified by the Revert powerup for example)
- `movement` *: Vector2* -> the direction the player is headed to (set by moving)

### Prop funcs

**helper functions**:

- `push(vforce: float, hforce: float, rotforce: float)`:
	apply `vforce` vertical force, `hforce` horizontal force and `rotforce` rotation force to the player
- `rotate_player(f: float)`:
	apply `f` rotation force to the player 
- `stronger_than(b) -> bool`:
	check if you're stronger than another body
- `force_reduce(f: float)`:
	reduce the hitting force by `f` force
- `jump(vforce : float, hforce : float, rotforce : float, apply_force_boost := false)`:
	similar to the `push` function, but this permits adding a hit power boost on jumping for props that only rely on jumping
- `hit_push(body, vel: Vector2, reduce := 0.0)`:
	hit `body` with force `vel` and if it's a player, call `force_reduce` with `reduce`
- `hit_rotate(body, f: float, reduce := 0.0)`:
	similar to `hit_push` but for rotation force
- `tween_scale(from: Vector2)`:
	calls a tween to scale the prop without messing up with physics. This is actually called at the prop's spawn and when the prop's color is changed.
- `restart_tween()`:
	restarts the `tween_scale` tween. If you modify scaling of some 2D nodes, it's recommended to call this after to cancel/restart the active tween.
- `fastfall(vel: float) -> float`:
	return the fastfall velocity `vel` if the player is pressing down
- `water() -> bool`:
	wether the player is or not in liquid
- `on_player() -> bool`:
	wether the player touches another player
- `land(on_ply := true) -> bool`:
	wether the player touches ground or another player (only if `on_ply` is true)
- `land_or_water(on_ply := true) -> bool`
	just `land(on_ply) or water()`
- `set_side(obj: CanvasItem, side: int)`:
	set the side of `obj` 2D node (useful if you want to flip a sprite for example)



#### This game uses the Playstation controller layout for actions. Action 1 is `cross()`, Action 2 `square()`, Action 3 `circle()`, Action 4 `triangle()`.


**functions you can override**:
- `_physics_process(delta: float)`: the physics loop for the player (usually where player movement is located)

- `cross()`: called when the player presses **Action 1**
- `uncross()`: called when the player releases **Action 1**
- `square()`: called when the player presses **Action 2**
- `unsquare()`: called when the player releases **Action 2**
- `circle()`: called when the player presses **Action 3**
- `uncircle()`: called when the player releases **Action 3**
- `triangle()`: called when the player presses **Action 4**
- `untriangle()`: called when the player releases **Action 4**

**functions you can override with precaution**:
- `update_color()`: this function sets the color of the prop to `self_color`, you can override it if you want to set the color in a specific way