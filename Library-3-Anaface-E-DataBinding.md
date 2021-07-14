Data-Binding is a common feature in modern app development and Anaface currently has two controls that offer this feature:
1. TDataBind
2. TTreeDataBind

# TDataBind

This control takes advantage of the fact that _TControl's __OnDraw_ method takes in one parameter: _TObject*_. Most of the time, this is null. However, if one is provided, then the method will feed this object to the _TText_ and strings in the format of "${varName}" will cause the _TText_ to enter "varName" (or whatever the string is) into the TObject's _getVariableValueStr(const TString& varName)_ method which returns a TString representation of the variable (assuming the object in question has implemented the method).  

Currently, the control simply goes down, drawing the next control underneath the previous one until it detects that it is out of bounds or it goes through it's collection of Objects to data-bind to.  

# TTreeDataBind

_TTreeDataBind_ acts in a manner similar to _TDataBind_, only it uses TrecLib's _TObjectNode_ API in order to get it's content and data. When drawing it's content (and assuming it's root node has been initialized), it goes through the tree in order, getting the content and even drawing a triangle based off of whether it can expand and if it IS expanded. It even shifts its content based off of the generation the given node is in the tree. 

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
  * [TControls](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-b-TControls)
  * [TLayouts](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-c-Layouts)
  * [Gadget Controls](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-D-Gadgets)
  * [Databinding controls](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-E-DataBinding)
  * [Hovering Controls](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-F-Hovering-Controls)
  * [Functional Controls](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-G-Functional-Controls)
  * [Control Attributes](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-H-Control-Attributes)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries) 
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)