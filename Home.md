# Welcome!
Welcome to the Doom-esque Visuals Shader Pack documentation! This is an in-depth wiki here for those looking to use the shaders found in the pack to their fullest in order to replicate the look of the software renderers used for early pseudo-3D raycaster games. 
## Quick Start
This wiki is split into multiple sections as many of these shaders are intertwined with one another: many aspects of this shader pack work in tandem. You will be learning about the use of:
* Sprite3Ds with the billboard sprite shader applied to them
* Directional sprites with MeshInstance3D and the directional sprite shader
* Flat sky-walls using MeshInstance3D
* Terrain made with MeshInstance3Ds and textured with the triplanar shader
* Dithered transparency effects
* Palette swapping
* Lightmaps that affect your sprites and terrain using shader globals
* Post-processing effects such as the limited color palette & scene transitions

If you need to find any specific section, look through the Pages tab and scroll until you find what you are looking for.
# Before You Begin
Before taking the time to go through this guide, it is expected you are at least somewhat prepared for the task at hand.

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