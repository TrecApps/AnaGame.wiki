Functional Controls are Controls that provide functionality beyond itself. They can impact other controls in more profound ways or objects outside of Anaface.  

## AnafaceUI

_AnafaceUI_ is a control that shows only one of it's child controls at a time. It can come with a _TLayoutEx_ showcasing "tabs" or it can change controls to draw with a method call.  

**Note: current mechanism for tab management should eventually be placed with a dedicated _TTabBar_, which would then hold a reference to the _AnafaceUI_ (or an _IDEPage_ which would also hold a set of tabs)**

## TArena

_TArena_ holds a reference to _TArenaEngine_ which is a collection of 3D models and shaders so that a 3D scene can be drawn. It holds matrices related to the location and direction of the camera and submits that information (as well as the View-Port) to the engine when it is time to draw 3D content.  

## TImage

_TImage_ is a special control intended to offer editing functionality to the Image it holds. Another feature it should be able to hold is the ability to swap images upon convenience. Because Images are held in the new _TBitmapBrush_ class, it might be necessary to extend the _TBitmapBrush_ class to offer editing capabilities.  

## TScrollerControl

This Control is a dedicated scroller, intended to move around a TControl whose official drawing space is much large than it's own. It's possible (if not likely) that all Scrolling capability currently in the _TControl_ will be removed and Scrolling will be the burden of these Controls.  

## TTabBar

A newer control and not heavily developed, the TTabBar is intended to be Anagame's dedicated tab bar.  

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