# TObjectNode

TObjectNode is an abstract class written to provide an interface for nodes in a tree that are easy to parse. They were provided for the TTreeDataBind Control (found in the Anaface library). It has a list of all the necessary operations needed to extend the node, retract it, Retrieve a certain node, etc. However, it it the responsibility of the subclasses to implement the majority of those operations.  

### Sub-classes

Because the class is abstract, Applications have a lot of flexibility in how they use the TObject node (and the TTreeDataBind object) as they could use it for a wide variety of scenarios. Possible scenarios include but are not limited to:   

* A code editor that reports the types and variables declared in a certain file
* A Code editor that reports the methods and attributes of a class type
* A 3D Environment that reports all the 3D models that are included, and can report the components of models
* A Video Editor that stores videos, images, and audio in layers which are stores in scenes (such as the VSDC video editor)

#### TFileNode

Another use for nodes is the browsing of files and directories and because that is a common task, the _TFileNode_ is included in the _TrecLib_ library. It takes the interface of the _TObjectNode_ and piggy-backs off of the _TFileShell_ and _TDirectory_ classes.  

Nodes that can be extended hold _TDirectory_ objects while nodes that cannot hold regular _TFileShell_ objects.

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