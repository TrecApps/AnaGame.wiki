# Generating a TBrush

Direct2D has three major Brushes covered by the standard _TBrush_:  

1. Solid Color
2. Linear Gradient
3. Radial Gradient

To get a Solid Color _TBrush_, make a call like this  

    `
    // Note: Without a parameter, _TColor_ defaults to black
    TrecPointer<TBrush> brush = drawingBoard->GetBrush(TColor());
    `

To get a Linear Gradient _TBrush_, make a call like this  

    `
    // First, create a Gradient Collection
    TGradientStopCollection collection;

    // Add two Gradient Stops to the collection
    collection.AddGradient(TGradientStop(TColor(),0.1f));
    collection.AddGradient(TGradientStop(TColor(t_color::wheat),0.9f));

    // Generate two points: p1, and p2

    TrecPointer<TBrush> brush = GetBrush(collection, p1, p2);
    `

To get a Radial Gradient _TBrush_, make a call like this  

    `
    // First, create a Gradient Collection
    TGradientStopCollection collection;

    // Add two Gradient Stops to the collection
    collection.AddGradient(TGradientStop(TColor(),0.1f));
    collection.AddGradient(TGradientStop(TColor(t_color::wheat),0.9f));

    // Generate two points: p1, and p2
    // Generate two floats: x and y, for the radial radius

    TrecPointer<TBrush> brush = GetBrush(collection, p1, p2, x, y);
    `

### Drawing with the _TBrush_

In Direct2D, you call a Draw/Fill method on the RenderTarget and pass in a Brush. In Anagame, you call Draw/Fill on the Brush itself.  

There are four fill methods and five draw methods available.  

* Rectangle (Draw and Fill)
* Rounded Rectangle (Draw and Fill)
* Ellipse (Draw and Fill)
* Geometry (Draw and Fill)
* Line (Draw)

In addition to an object representing the shape, Draw methods can also take in an additional parameter of float, though it defaults to 1.0f.

### Note:

In Direct2D, Brushes can only be used by the Render Target that created them. Because a DrawingBoard that changes from pure 2D to 3D capable changes it's underlying RenderTarget in order to do so, TBrushes check the Render target and switch Brushes if different each time a Draw/Fill method is called.  

# TBitmapBrush

Anagame supplies the _TBitmapBrush_ to provide image support and is capable of drawing multi-frame images such as GIFs. To initialize one, you'll once again need the _DrawingBoard_:  

    `
    // Initialize a "TrecPointer<TFileShell>" called "picture"

    // Create a basic RECT_2D location called "loc"

    TrecSubPointer<TBrush, TBitmapBrush> bitBrush = drawingBoard->GetBrush(picture, loc);

    // Because something might have gone wrong in the initialization, call the "IsValid" method to ensure it works
    if (!bitBrush.Get() || !bitBrush->IsValid())
    {
        // ERROR, We don't have a working TBitmapBrush!
    }
    `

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