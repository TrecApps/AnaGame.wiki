# TWindowEngine

The _TWindowEngine_ is the Object for holding all the Objects necessary for Direct3D management and is meant to be a per-Window class. Because this is such a low-level object, the only resources it needs are the HINSTANCE and HWND parameters, which are Windows types, in it's constructors.  

This object holds the _PrepareScene_ and the _FinalizeScene_ methods, which must be called before and after (respectively) any Draw calls are made to a _TArenaEngine_. 

# TArenaEngine

The _TArenaEngine_ holds a collection of models as well as an interface for manipulating shaders, both shaders held by the TArenaEngine and shaders held by the TWindowEngine. To create one, you need to have a _TWindowEngine_ already provided to use in the constructor. 

This object holds the _RenderScene_ method, which is basically the Draw method. Before calling this method, make sure that the _PrepareScene_ method of the corresponding _TWindowEngine_ object and call the _TWindowEngine::FinalizeScene_ sometime after to ensure that the content is presented on the window.  

# Note

Both _TWindowEngine_ and _TArenaEngine_ inherit the _TShaderHost_ class and thus are capable of holding shaders.

The _TWindowEngine_ holds shaders native to Anagame. The _TArenaEngine_ holds shaders a 3rd party application might provide.

Because of the complexity of shader manipulation, the shaders and _TShaderHost_ are covered in the next section.

![](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Video%20graphics/Engine.png)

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