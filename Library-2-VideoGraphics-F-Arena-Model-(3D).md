The Arena Model is connected to a _TArenaEngine_ and uses it to access 3D drawing resources. It is responsible for holding:

* List of vertices
* List of Indexes
* Topology
* Location
* direction
* textures
* pipe color (for testing or possibly selection)
* token pointing to the shader to use.

While the Model does not hold the shader itself, it should be generated with a specific shader in mind or a shader should be provided with it.

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
  * [2D DrawingBoard](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-B-DrawingBoard-(2D))
  * [2D Brushes](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-C-TBrush-and-TBitmapBrush-(2D))
  * [3D Engines](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-D-TWindowEngine-and-TArenaEngine-(3D))
  * [3D Anagame Shaders and TShaderHost](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-E-TShaderHost-and-Shaders-(3D))
  * [3D Models](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-F-Arena-Model-(3D))
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)