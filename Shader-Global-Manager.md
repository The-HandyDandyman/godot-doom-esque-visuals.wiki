This resource built into the Doomesque Shaders Pack will enable many particular features in the Doomesque Shaders Pack! Though it is built into the Godot Doomesque Shaders repo, the user may need to do some extra work to get it imported into another project. This will also help set up some shader globals many of these shaders rely on to work at their best!
# Porting Shader Global Manager into a New Project
* **Copy and paste** _shader_global_manager.tscn_ and _shader_global_manager.gd_ into your Godot project’s assets folder.

  * For minimal patchwork, put shader_global_manager.tscn into a subfolder under scenes/global and put shader_global_manager.gd into a subfolder called scripts.

    * If the Shader Global Manager states that it is “missing dependencies”, **click** on the folder icon next to the missing script and **select** _shader_global_manager.gd_ at its proper path.

* **Click** on the Project button in the top left and **open** Project Settings.
* **Select** Globals and **open** the Autoload tab.
* **Press** _Select Scene/Script_, then locate and select shader_global_manager.tscn.
* **Open** the Shader Globals tab and **type** the global shader variable names and select their variable type. A reference picture will be provided on this page and a table with all of the variable names and types will be provided below.

## Global Shader Variables
| Name | Type | Default Value |
| --- | --- | --- |
| color_banding | bool | true |
| color_bands | int | 16 |
| fog_diminish_curve | float | 1.0 |
| fog_diminishing | bool | false |
| fog_max_diminish | float | 8.0 |
| fog_min_diminish | float | 0.0 |
| fog_modulate | color | |
| global_diminish_map | sampler2d | |
| global_dither_scale | float | 1.0 |
| global_dither_tex | sampler2d | |
| global_lightmap | sampler2d | |
| global_lightmap_origin | vec2 | 0.0, 0.0 |
| global_lightmap_size |vec2 | 40.0, 40.0 |
| light_diminish_curve | float | 5.5 |
| light_diminishing | bool |true |
| light_max_diminish | float | 6.0 |
| light_min_diminish | float | 0.0 |
| pausable_time	float | 0.0 |
| radial_diminish | bool | false |

# Built-In-Functions
When using the Shader Global Manager, there are a plethora of built in functions which are worth keeping in mind when using GDScript: thanks to the Shader Global Manager being part of the autoload, the user may call these functions whenever the time calls for it!

***

**use_pausable_time(active:bool)**
***
Enables and disables the pausable time shaders use in place of the default TIME variable.
***
**set_light_dim(active:bool,light_diminish_curve:float = 5.5,min_light:float = 0.0, max_light:float = 6.0)**
***
Toggles light diminishing and allows specific global values in the fog to be changed. Active is the only required parameter.
***
**set_fog (active:bool,fog_modulate:Color = Color.BLACK,fog_diminish_curve:float = 1.0,min_fog:float = 0.0, max_fog:float = 8.0
***
Acts similarly to set_light_dim, makes changes to the fog parameters.
***
**set_lightmap(lmap:Texture2D,dmap:Texture2D,maporigin:Vector2,mapsize:Vector2)**
***
Sets the lightmap and diminishmap along with the lightmap origin and size. Useful if you prefer to rely on global lightmaps!