# **Known Bugs**
Any bugs listed here are known but are difficult or impossible to solve or reproduce. If you have any information about these bugs then please report them.

* Changed names and tooltips will not reset to normal until after the game has been restarted. There are no plans on fixing this as it will require delving deeper into Terraria's code and possibly writing more functions to the exeuctable.

### Possible Bugs
* **Pretty sure this was a save corruption bug as it hasn't been encountered at all since restoring a backup.** Terraria sometimes throws a `NullReferenceException` in `Terraria.Graphics.Shaders.ArmorShaderData.Apply(Entity, DrawData?)` when loading a world. It's uncertain whether this issue is related to my possibly corrupted saves or an issue with the patch. This happens randomly and so far it's only happened on the first instance of starting a world per launch. Please report if you encounter this.