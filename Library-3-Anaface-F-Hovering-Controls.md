**Note: Development in this field is currently behind, so the information presented on this page is largely going to be more of an ideal scenario rather than how things currently work.**

# Idea

The idea behind these controls is that they are to be drawn by the Page after all of the other controls have been drawn and be the first to receive messages assuming they are currently initialized. In fact, it is even possible that it should be held by the Window, rather than the page, in the event that the contents spill outside the bounds of the page.  

## TFlyout

### Mainstream branches

Intended to be the root Control for all Hovering controls, the _TFlyout_ currently extends the _TLayout_ class but may soon be rewritten to extend the _TControl_ class and offer a special draw method that implements drawing after the main cast of controls have drawn their content.  

### _flyouts_ branch

In the _flyouts_ branch, the _TFlyout_ has been completely revamped. It no longer extends the _TControl_ but rather serves as a special class that the Tap library's _TWindow_ can hold on to as a control to draw last and send click messages to first. 

## TContextMenu

The _TContextMenu_ which inherits from _TFlyout_, is intended to be Anagame's Context Menu, the menu that appears when you right click somewhere. 

## TComboMenu (proposed)

_TComboMenu_ should be a new control held by instances of the _TComboBox_. When the ComboBox is clicked, this control should be drawn and when this control is clicked, it should send a message to the _TCombobox_ to update its contents.  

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