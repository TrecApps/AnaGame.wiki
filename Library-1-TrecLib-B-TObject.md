# Purpose

TObject is the root class of (almost) all classes used by Anagame. In C++, dynamic casting requires the use of virtual methods in one of the types and TObject fits this requirement well.  

There are two major methods supplied by TObject that other classes can implement (though are not required to):  

#### virtual TString getVariableValueStr(const TString& varName):  

Intended for enabling code to retrieve a value in String form from an attribute in the object. Intended to simplify Data-Binding for controls within Anaface.

#### virtual TString toString():  

Allows the object to represent itself in String form (inspired by Java's toString() method.

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
  * [TObject](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-B-TObject)
  * [TString](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-C-TString)
  * [TFile](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-D-TFile)
  * [Directory Interface](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-E-Directory-Interface)
  * [TFileShell/TDirectory](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-F-TFileShell-TDirectory)
  * [TObjectNode and TFileNode](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-G-TObjectNode-(and-TFileNode))
  * [Containers](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-H-Containers)
  * [Configuration](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-I-Configuration)
  * [Path Configuration](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-J-Path-Configuration)
  * [TShell](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-K-TShell)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)