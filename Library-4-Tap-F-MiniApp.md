MiniApp's are provided in order to organize certain Page-Handlers that that could and should be grouped together. Here are two examples of how certain groups might function together:  

* Source Code App
  * 1 Source-code Page and handler
  * A Debug Terminal
  * A Build Terminal
* A 3D Arena App
  * a 3D Page-Handler holding the 3D control
  * A Page-Handler holding controls to the Camera of that 3D Control

MiniApp's are held by the _TIdeWindow_ and the _MiniApp_ can call upon the window to provide specific Pages and handlers. For instance, the _TIdeWindow_ can provide the built-in Terminal Page/Handler, Arena Page/Handler, Camera Page/Handler, etc. They could also, through the application that defines it, provide it's own handler and Page TML file and simply register those Pages and Handlers in the _TIdeWindow_.

