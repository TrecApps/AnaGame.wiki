The VideoGraphics Library is the second lowest level library (for now) and it's purpose is to wrap Graphics Library Resources into an Anagame interface. The Windows version wraps Direct2D/Direct3D into objects. Upper-level libraries that previously used Direct2D resources directly (such as Anaface using _ID2D1RenderTargets_ and _ID2D1Brushes_ ) will now use them indirectly (through classes such as _DrawingBoard_ and _TBrush_). This should make resource management easier for upper-level libraries as well as make it easier to port Anagame over to non-Windows platforms such as Linux, where Anaface could use the DrawingBoard that uses OpenGL or another comparable library. 

Is anyone up for memorizing all of the Resources that the Anagame Objects have to manage?

![Resources manages by VideoGraphics](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Video%20graphics/Resources.png) 

# 2D Support

The Main Class provided by the Videographics library for 2D Drawing support is the _DrawingBoard_, which provides you with multiple _TBrush_ objects that perform the actual drawing. Here is a list of all the classes Provided by the library for 2D support.  

* DrawingBoard: Wraps around the ID2D1RenderTarget, the Drawing board is meant to be singleton in the scope of a Single Window (i.e. one per window). 
* TColor: Intended to provide an interface for color management whose interface is platform-independent, the TColor should be expanded to support operations related to multiple color expressions
* TBrush: Wrapper class for the _ID2D1Brush_, _TBrush_ provides methods for drawing and are provided by the DrawingBoard.
* TBitmapBrush: Extends the _TBrush_ to hold images and can hold multiple frames so it can be used to animate a GIF image
* TGeometry: Wrapper class for the _ID2D1Geometry_, this class represents simple geometries such as rectangles to complex ones represented by a series of points
* TGradientStop/TGradientStopCollection: represents values that can be used to specify the details of a linear or gradient brush (through the _TBrush_, provided by a factory method of the _DrawingBoard_.  

# 3D Support

In Windows, the library is intended to wrap Direct3D into easy to use classes. This functionality can be on or off and the _DrawingBoard_ can easily be switched from 2D only to 3D support. The following classes are used by Anagame to support 3D drawing:  

* TShaderHost: Class intended to provide support for shader management (3D Graphics relies on special programs called _shaders_ which run on the GPU.
* TWindowEngine: holding resources needed for drawing 3D content to a Window, the _TWindowEngine_ extends the _TShaderHost_ in order to hold built-in Shaders provided by Anagame.
* TArenaEngine: Holds a series of models in order to render a scene, this class is smaller in scope to the TWindowEngine as while usually, there would be one per window, it should be possible to have multiple instances per window. It extends _TShaderHost_ to provide support for shaders supplied by software written against Anagame.
* TArenaModel: Holds a series of Vectors, indexes, location/direction information needed to render a 3D model. It is managed by the _TArenaEngine_.
* TShaderParser: TML parser that works in conjunction with the _TShaderHost_ to collect information about a shader program (such as shader code, input data, constant info, and camera expectations.
* TCamera: Abstract class intended to hold all operations needed for any class purporting itself to be a camera (such as Anaface's _TArena_ class), such as rotation, transition, panning (needs implementation), etc.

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