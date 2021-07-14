# Purpose

_DrawingBoard_ is a major component of the _TWindow_ class (Tap Library) that Manages Drawing to the Window. In Windows, it serves as a Wrapper Class for Direct2D's ID2D1RenderTarget. As a result, it offers the following features:

* Brush Generation (though you now get a _TBrush_ or a _TBitmapBrush_ rather than a raw _ID2D1Brush_)
* Geometry Generation
* Matrix Transformations - managing the alterations (transitions, skewing, rotation, and sizing) done to drawing
* Layer Management - used for clipping some drawings (useful when implementing Scrolling)

![Drawing Board Features](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Video%20graphics/Drawing%20Board.png)

## 2D Vs. 3D

The Drawing Board is always capable of Drawing 2D Content. However, it should be set for 3D content before 2D Content is mixed with 3D Content. There are two ways of configuring the DrawingBoard to support 3D Content:  

1. Construct the Board with a _TrecPointer<TWindowEngine>_  
Note: More information about the _TWindowEngine_ is provided in [a later section]  

    
`    // Assume "d3dEngine" is a working TrecPointer<TWindowEngine> and "fact" is a working 
    // "TrecComPointer<ID2D1Factory1>" object
    
    // We're using the "Self" method because "DrawingBoard" has a "SetSelf" method
    TrecPointer<DrawingBoard> board = TrecPointerKey::GetNewSelfTrecPointer<DrawingBoard>(fact, d3dEngine);`
      

2. Construct a 2D DrawingBoard and later call it's _Set3D_ method  

     
`    // Assume "fact" is a working "TrecComPointer<ID2D1Factory1>" object and "win" an initialized "HWND"
    // (Window Handle)
    TrecPointer<DrawingBoard> board = TrecPointerKey::GetNewSelfTrecPointer<DrawingBoard>(fact, win);
    // Do Some 2D Drawing
    
    // Create the "d3dEngine"
    board->Set3D(d3dEngine);`
  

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