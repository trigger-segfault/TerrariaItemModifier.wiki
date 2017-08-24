# **Known Bugs**
Any bugs listed here are known but are difficult or impossible to solve or reproduce. If you have any information about these bugs then please report them.

### Possible Bugs
* Terraria sometimes throws a `NullReferenceException` in `Terraria.Graphics.Shaders.ArmorShaderData.Apply(Entity, DrawData?)` when loading a world. It's uncertain whether this issue is related to my possibly corrupted saves or an issue with the patch. This happens randomly and so far it's only happened on the first instance of starting a world per launch.