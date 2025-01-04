# Test your mods

**Most mods won't work when executed alone. They need to be tested in-game to see if they properly work**

To test your mods, simply **execute the PropFightDevTools godot project** *(you will need PropFight installed on Steam)*. If you didn't modify the main scene, it should start the game in sandbox mode where you can load your mod.

If you want to test it in-game, quit the sandbox mode and make sure your newly added mods are enabled.

Another way to test the mods in-game is to export them and put the exported file in the location of the game's executable.



# Export your mods

[Official Godot documentation for exporting project](https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html)

In the *Resources* tab of your export window, select the Export Mode *"Export selected scenes (and dependencies)"* and select the scenes your mod features (if some scenes depend on others, the dependencies will be added as well).

Then, instead of clicking on ***Export project***, you will need to click ***Export PCK/Zip*** and export your mod as a ***ZIP*** file.

*Et voila*, your mod is created and you can test it in-game by putting it in the same folder as the executable.


# Publish your mods