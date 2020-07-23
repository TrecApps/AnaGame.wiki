TrecCode is a utility intended to allow scripting to be done on Anagame. While intended to one day support a Language-independent Compiler, currently, the focus will be on developing source-code interpreters with a focus on high-level programming (or scripting) languages such as JavaScript and Python. The main class involved in this project is the _TInterpretor_ which is an abstract class that will be the focus of the next section.

This section will introduce the two major libraries involved with the architecture of TrecCode:

## TcDataStruct

This is a low-level library expected to sit above _TrecLib_ and below _VideoGraphics_, though whether it is above or below _AnaSock_ remains to be seen. It provides the _TInterpretor_ interface as well as other classes that could constitute "variables" declared in a given scripting language.

## TrecCode

Initially, most of the infrastructure was supposed to be in this library, but encompassing Anagame into an interface that interpreters could tap into would have made the library considerably bloated so the _TcDataStruct_ library was created and placed beneath _VideoGraphics_. It's purpose is to implement interpreters for the most common scripting languages as well as provide implementations for common environment types.

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)