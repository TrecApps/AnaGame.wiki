MiniApp's are provided in order to organize certain Page-Handlers that that could and should be grouped together. Here are two examples of how certain groups might function together:  

* Source Code App
  * 1 Source-code Page and handler
  * A Debug Terminal
  * A Build Terminal
* A 3D Arena App
  * a 3D Page-Handler holding the 3D control
  * A Page-Handler holding controls to the Camera of that 3D Control

![Role of MiniApps](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Tap/Mini-App%202.png)

MiniApp's are held by the _TIdeWindow_ and the _MiniApp_ can call upon the window to provide specific Pages and handlers. For instance, the _TIdeWindow_ can provide the built-in Terminal Page/Handler, Arena Page/Handler, Camera Page/Handler, etc. They could also, through the application that defines it, provide it's own handler and Page TML file and simply register those Pages and Handlers in the _TIdeWindow_.

# MiniApp Generation

![](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Tap/Mini-App.png)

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