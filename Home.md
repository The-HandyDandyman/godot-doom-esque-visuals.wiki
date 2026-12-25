Welcome to the Doom-esque Visuals Shader Pack documentation! This is an in-depth wiki here for those looking to use the shaders found in the pack to their fullest in order to replicate the look of the software renderers used for early pseudo-3D raycaster games. 
## Quick Start
This wiki is split into multiple sections as many of these shaders are intertwined with one another: many aspects of this shader pack work in tandem. You will be learning about the use of:
* Sprite3Ds with the billboard sprite shader applied to them
* Directional sprites with MeshInstance3D and the directional sprite shader
* Flat sky-walls using MeshInstance3D
* Terrain made with MeshInstance3Ds and textured with the triplanar shader
* Dithered transparency effects
* Palette swapping and palette scrolling/cycling
* Lightmaps that affect your sprites and terrain using shader globals
* Post-processing effects such as the limited color palette & scene transitions

If you need to find any specific section, look through the Pages tab and scroll until you find what you are looking for.
# Before You Begin
Before taking the time to go through this wiki in depth, it is expected you are at least somewhat prepared for the task at hand.

## Prerequisites 
The reader is expected to have some level of knowledge in regards to Godot’s user interface and the GDScript programming language, along with some level of knowledge regarding image editing software. Knowledge regarding the shading language (GLSL), the usage of shaders in the engine and usage of art programs is recommended but not required.
If you do not know this information, please refer to Godot’s documentation at https://docs.godotengine.org/en/stable
## Required Tools
* _****Godot Game Engine 4.6+.****_  (https://godotengine.org/)
* _****Image Editing Software****_ (user's choice)
## Recommended Resources
* If you plan on using pre-existing art assets besides the ones provided here, it is recommended you try using OpenGameArt to find useful assets. https://opengameart.org/
* If you plan on making your own custom sprites or textures, there are a couple of resources that are recommended:
  * _**GIMP**_ (https://www.gimp.org) Image editing software, indexed dithering is especially useful for this aesthetic
  * _**Aseprite **_ OR _**Libresprite**_ (https://www.aseprite.org/, https://libresprite.github.io) Open source sprite art programs
  * _**Blender **_ (https://www.blender.org/) Popular modeling software, great for mimicking early CG & creating pre-rendered images

## Credits

**@The-HandyDandyman** (Github)
* Created the Doomesque Shaders Pack, responsible for modifying and adding onto most of the pre-existing shaders included, scripted the global classes and created the example scenes

**@dron1885** (Reddit) 
* Created the basis for the directional sprite shader https://www.reddit.com/r/godot/comments/13fgdek/shader_only_8_directional_billboarding/

**@tentabrobpy** (Godot Shaders) 
* Created the original “sky wall” shader (responsible for the Screen Space projection), assisted with touching up the directional sprite shader https://godotshaders.com/shader/n64-style-skybox/

**@ALT_OhDude** (Godot Shaders) 
* Created the Adapt to Palette shader https://godotshaders.com/shader/adapt-to-palette/

**@Badger_** (Godot Shaders) 
* Created the original Screen Palette Swap shader https://godotshaders.com/shader/palette-swap-post-process-image-parametrized/

**@Soup-o-Stat** (Github)
* Created the original version of the triplanar texture shader 
https://github.com/Soup-o-Stat/Triplanar-Texture-Shader

**@jacob** (Godot Shaders)
* Created a dither shader partially used to create the dithered transparency shader (specifically, the transparency effect) 
https://godotshaders.com/shader/transparency-dither/

**@Sam.bigos** (Github)
* Created a dither shader partially used to create the dithered transparency shader (specifically, the custom pattern) 
https://sambigos.itch.io/godot-dither-shader

**@cherrythecool** (Godot Shaders)
* Created a collection of blend mode functions, used to help create light guides and lightmaps 
https://godotshaders.com/shader/adobe-animate-blend-modes/

**@kureca8** (Godot Shaders)
* Created the flat-warping shader (based on Quake’s fluid shader)
https://godotshaders.com/shader/quake-style-fluid/

**@normalized** (Godot Forums)
* Provided guidance and assistance regarding lightmap implementation https://forum.godotengine.org/t/seeking-advice-regarding-attempts-to-replicate-the-behavior-of-doom-style-sector-lighting/139445

**@ericalfaro** (Godot Shaders)
* Created the Pixel Melt shader modified and used for the melting transition
https://godotshaders.com/shader/pixel-melt/

**@CharlieWagner** (Godot Shaders)
- Created the spatial panoramic shader used as the basis for the Panoramic projection mode in the sky material.
https://godotshaders.com/shader/spatial-panoramic-skybox-shader/

**@APirateHat** (itch.io)
* Created the Godot Plushie model that was then modified for use in asymmetrical spritesheet example https://apiratehat.itch.io/godot-plushie-3d-character

**@Useott** (SRB2 Message Boards)
* Created the palette used in PALETTESWAPTEST for the maxwellCleanColors addon made for Sonic Robo Blast 2
https://mb.srb2.org/addons/maxwellcleancolors-a-palette-mod.5754/

**Jazz Mickle** (Medium)
* Documented implementation of light diminishing into Unity using shaders, used as reference when implementing light diminishing and fog 
https://medium.com/@jmickle_/writing-a-doom-style-shader-for-unity-63fa13678634

**Bunny83** (Unity Forums)
* Shared a look at their DoomSky material which is used as a basis for the Cylindrical Projection mode on the sky shader.
https://discussions.unity.com/t/doom-style-billard-sprite-skybox-without-perspective-warping/207573/2

**Jayvee Enaguas** (DaFont)
* Created the Pixel Operator font used throughout the example scenes. https://www.dafont.com/pixel-operator.font

**Sonic Team Junior**
* Created the default palette which is pulled from Sonic Robo Blast 2. Also responsible for all of the "prefcolors" used to demonstrate palette swapping

**GDQuest (Tyson Tan, Thibaud Goiffon)**
* Created the Sophia character along with the model that was modified for use in the symmetrical spritesheet example
https://github.com/gdquest-demos/godot-4-3D-Characters

**OpenGameArt, Wikimedia Commons**
* Provided most of the sample sprites and textures (prior to being shrunken and edited, of course!)  
https://opengameart.org/			https://commons.wikimedia.org/wiki/Main_Page
