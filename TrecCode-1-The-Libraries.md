TrecCode is a utility intended to allow scripting to be done on Anagame. While intended to one day support a Language-independent Compiler, currently, the focus will be on developing source-code interpreters with a focus on high-level programming (or scripting) languages such as JavaScript and Python. The main class involved in this project is the _TInterpretor_ which is an abstract class that will be the focus of the next section.

This section will introduce the three major libraries involved with the architecture of TrecCode:

## TrecLib

The Lowest Level Library for Anagame responsible for Providing Basic Data Structures is also responsible for providing the Blue-print for the TrecCode Architexture. The _TVariable_ is the base class (and a pure virtual class) for Object variables used by Interpretors. It was previously placed in the __TcDataStruct__ library before being moved to the __TrecLib__ library. This library also provides the new _TcInterpretor_ class as well as the _CodeStatement_ structure that _TcInterpretors_ can use to organize the code they are interpreting.

## TcDataStruct

This is a low-level library expected to sit above _TrecLib_ and below _VideoGraphics_ as well as _AnaSock_ (the Internet Connectivity Library). It provides the (deprecated) _TInterpretor_ interface as well as other classes that could constitute "variables" declared in a given scripting language.

## TrecCode

Initially, most of the infrastructure was supposed to be in this library, but encompassing Anagame into an interface that interpreters could tap into would have made the library considerably bloated so the _TcDataStruct_ library was created and placed beneath _VideoGraphics_ (and _AnaSock_). It's purpose is to implement variable types for the most common scripting languages as well as provide implementations for common environment types.

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
  * [JavaScript Examples](https://github.com/TrecApps/AnaGame/wiki/TrecCode-4-JavaScript-as-an-Example)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)