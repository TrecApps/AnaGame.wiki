The _Tap_ Library is provided to wrap the resources in the underlying libraries and provide Objects in an interface that should make it easy to build Anagame apps by providing building blocks for them.  

# TInstance

This is the main Entry object for maintaining an Native Anagame Application. There should be one _TInstance_ object per running instance of an Anagame Application. It is through the _TInstance_ that your Application gets a WIndow and can request a regular window or an IDE window.  

# TWindow

The TWindow is the base class for Window Management. It is responsible for managing _Pages_ as well as holding the _DrawingBoard_ needed for 2D drawing and a possible _TWindowEngine_ needed for 3D drawing, the Drawing call, and catching messages directed at a specific Window.

![Window vs Instance](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Tap/TInstance%20TWindow.png)

## TIdeWindow

This window type extends the _TWindow_ and provided additional features such as _MiniApp's_ that represent a single line of work the User may be doing. It also provided multiple different page types that organize themselves into specific sections of the window so that the Window resembles an IDE Window, most similar to _Intelli-J_.  

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)
  * [TInstance](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-B-TInstance)
  * [Windows](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-C-TWindow)
  * [Page/Handler Combo](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-D-Page-Handlers)
  * [IDE Windows and Pages](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-E-IDE-Window-and-Page)
  * [MiniApps](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-F-MiniApp)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)