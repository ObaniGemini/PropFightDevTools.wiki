1. **Any mod that is created can't override the base game or another mod that was already loaded.**

This means **you can't load one of your mod's files if some file with the same name already exists**.

This is very important to take in account, because even if you don't have file name conflicts with the base game, you might have some with some other modders.

**POSSIBLE SOLUTION:** To avoid having this problem, you may want to create a folder with each of your assets/scripts in it with a very specific name (for example yourmod_yournickname), or even name your mods's scenes this way.


2. **You can overwrite any function from a base class**

When using base scripts like `character.gd` or `level.gd`, you can overwrite any of their functions in your extended script. This is very good for modding but may also generate behaviours that might break the game.

So always be careful when creating a function that it doesn't overwrite anything important from the base script. Also be careful to not change base scripts variable if it's not clearly intended.
