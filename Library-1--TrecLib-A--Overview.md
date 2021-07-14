The TrecLib Library is the bottom-most library for Anagame. It is responsible for managing core classes and abstract classes that upper-libraries might need. Chief among them are:  

* **TObject:** the core class. Most (not all) classes in Anagame are derived from TObject  

* **TrecPointers:** Found in _TrecReference.h_ These have their own section

* **TString:** Anagame's dedicated String class. Note, this string uses Unicode-16 as the encoding  

* **TFile:** Anagame's dedicated File class. This class allows read and write operations to be performed  

* **TFileShell:** An object that can provide basic information about a file on the Computer
* **TDirectory:** Sub-class of TFileShell, this type is returned if the provided path is a Directory/Folder and can list the contents of the Folder

* **TObjectNode:** An Abstract class that provides an interface through which Tree's can easily be browsed and read from. It is up to Sub-Classes to manage the node relation-ships
* **TFileNode:** A Sub-class of TObjectNode that focuses on Files in a given directory

* **TArray<T>:** The first Array Type offered by Anagame, this type holds TrecPointers of type T (may be depricated soon).
* **TDataArray<T>:** the major Array Type that holds data close together and can be compared to std::vector
* **TTrecPointerArray<T>:** Variation of the TDataArray that holds TrecPointers to the actual data
* **TMap<T>:** Map collection that uses TString as keys

* **TShell:** Manages shell operations for use in Anagame command-line controls. Holds Processes

* **DirectoryInterface:** Set of functions that allow quick access to special folders as well as _Shadow Folders_
* **Configuration:** manages properties used to customize Anagame
* **PathConfiguration:** Holds path information for programs outside of Anagame that the _TShell_ might call upon.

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

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)
