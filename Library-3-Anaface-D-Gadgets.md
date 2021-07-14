# TGadgetControl

This class provides a base through which Controls might have Extra functionality to provide and this have an extra component to draw and respond to, apart from the Text, Content, and Border that _TControl_ already provides,  

## TRadioButton

This is a Gadget control that organizes itself into various groups named by the TML fie. Radio Controls that identify with the same group are able to ensure that only one if them is selected at a time. When ever a gadget is selected to be active, it seeks out other radio buttons in the group and deactivates them.  

The gadget drawn is a circle. If selected, the circle will be filled. Otherwise, the circle is whited-out.  

## TCheckBox

This is one of the simplest gadget controls available. It's only job is to report whether it is selected or not. Unlike the _TRadioButton_, it only needs to be concern with it's own status and not the status of any other control.  

The gadget drawn is a box. If selected, the box will have an "X" in it.  

## TComboBox

This Control is meant to extend itself when selected. It comes with a default text to be displayed upon the first draw, but is meant to provide a set of alternative Strings to show upon being selected.  

The ComboBox (in the _flyouts_ branch) now holds a special class called the _TComboBoxExtension_, whise job it is to draw the list of Strings provided to it. _TComboBox_ holds the extension Object in a _TFlyouts_ object and when a click down and click-up is detected, it will send an event to the Page with the _TFlyout_ attached such that the _TWindow_ (Tap library) will attempt to draw it last and feed it Windows messages first.

**Note: The change has only been made in the _flyouts_ branch. The _TComboBox_ remains broken in every other branch.** 

## TTextControl

This Control provides basic Text editing. It can be used for a multitude of purposes:  

* Regular Text control that can be edited
* Number meter, with an increment and decriment bar
* password holder, which can even feature a peek button.

### TPromptControl

This Control extends the _TTextControl_ to take in commands from the user as if it was a terminal and submit the command to a _TShell_ (TrecLib). Each time it draws, it checks the TShell to see if it has any output to provide or if the process is still running.  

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