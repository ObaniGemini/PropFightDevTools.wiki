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

To publish your mods, launch your game from Steam after adding `-- addon-creator` to the launch parameters. If you already have launch parameters starting with `-- ` (the space is very important), just add `addon-creator` after them.

The rest should be pretty simple to understand, but here are some details:



- **The addon's logo** should be of ratio *1:1* (for example: 512x512, 24x24, 100x100)

- Everytime you update your addon with additional previews, they are added to the addon's workshop page. If you update sevral times with the same additional previews, you will have duplicate previews (you can delete them from your addon's workshop page).

- The **Delete** button will only delete the addon locally. To avoid errors, addons are stored locally. If you really want to delete your addon, delete it from the **addon's workshop page**, then delete it locally. This way you can test pushing your addon to the workshop and keep it locally if you want to delete it from the workshop.

