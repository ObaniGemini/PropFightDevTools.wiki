### Summary

The level is the arena you play on. It changes every round. 

It can define what props are allowed/excluded from playing on it to avoid having really unfitting props be on it.

| **Level Requirement**  | **Value**                       |
| ---------------------- | ------------------------------- |
| Folder                 | `res://Levels/` 	           |
| Base script            | `res://Scenes/Classes/level.gd` |
| Class name		 | **Level**	 		   |
| Must create new script | **No**                          |
| Node type              | **Node2D**                      |
| Example                | [link](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Levels) |

### Level vars

- `forced_bg`: An optional [Background]() scene to override the current background.
- `size`: The allowed size of props
- `movement`: The allowed movement types for props
- `filtered_props`: The list of props to filter
- `filter_type`: The type of filter for props:
	- `Exclude` will allow every prop **except** the ones in the `filtered_props` list
	- `Restrict` will allow **only** the props in the `filtered_props` list
