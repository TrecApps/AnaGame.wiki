## Status: **Ready** for Cloning/forking

**Development OS:** Windows 10  
**Minimum Desired OS:** Windows 7 (Currently do not have a Windows 7 copy to test on)  
**Current IDE:** Visual Studio 2019 Community Edition  

Anagame is designed to be an Environment through which App/Game development can be simplfied through the use of simple API's. The project is structured via a layered set of Libraries.  

* TrecLib: Bottom-most library responsible for providing classes that the rest of Anagame uses
* VideoGraphics: wrapper library for Direct2D and Direct3D resources
* Anaface: UI Engine that Holds controls as well as the majority of Animations available for Anagame
* Tap: Provides Windows, Pages, and Instances required to make an Anagame application run
* TrecCode: Holds Environments through which a project-oriented Application might use for management. Also intended to provide a dedicated Anagame Compiler


![Overview of Anagame](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Project%20Overview.png)

Other Libraries Currently Present, though not yet fully integrated in the stack:

* TcDataStruct: Support library for TrecCode, providing Variable management and an Interpreter Interface
* Anasock: Intended to support networking (has very little development at all)

# Links to rest of the Wiki:

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)





