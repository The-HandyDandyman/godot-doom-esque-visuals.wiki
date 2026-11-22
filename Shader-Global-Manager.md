This resource built into the Doomesque Shaders Pack will enable many particular features in the Doomesque Shaders Pack! Though it is built into the Godot Doomesque Shaders repo, the user may need to do some extra work to get it imported into another project. This will also help set up some shader globals many of these shaders rely on to work at their best!
# Porting Shader Global Manager into a New Project
* **Copy and paste** _shader_global_manager.tscn_ and _shader_global_manager.gd_ into your Godot project’s assets folder.

  * For minimal patchwork, put shader_global_manager.tscn into a subfolder under scenes/global and put shader_global_manager.gd into a subfolder called scripts.

    * If the Shader Global Manager states that it is “missing dependencies”, **click** on the folder icon next to the missing script and **select** _shader_global_manager.gd_ at its proper path.

* **Click** on the Project button in the top left and **open** Project Settings.
* **Select** Globals and **open** the Autoload tab.
* **Press** _Select Scene/Script_, then locate and select shader_global_manager.tscn.
* **Open** the Shader Globals tab and **type** the global shader variable names and select their variable type. A reference picture will be provided on this page and a table with all of the variable names and types will be provided below.

| Name | Type | Default Value |
| --- | --- | --- |
| color_banding | bool | true |
| color_bands | int | 16 |
| fog_diminish_curve | float | 1.0 |
| fog_diminishing | bool | false |
| fog_max_diminish | float | 8.0 |
| fog_min_diminish | float | 0.0 |


