# Overview

_TControls_ are the root controls in Anagame's UI Library - Anaface. As such, they provide the basic functionality needed to manage a User Interface:  

* Location management
* Scrolling Management (not well tested, there is a Control called _TScrollerControl_ that specializes in this field
* Basic Resizing functionality (other controls should see fit to override this functionality)
* Text management
* Border Management
* Content Management
* Event Handling
* Child Control management

# TControl Generation

1. Anaface Parser creates a _TControl_ (or a subclass) and passes a style-list, and a _DrawingBoard_
2. Attributes are added by the Anaface Parser and stored in a TMap
3. On Create is called, either by the (Tap) _Page_ or a parent _TControl_
    a. _onCreate_ will check the encompassing Rectangle it is to be drawn in, check the _margin_ and size attributes to determine the controls proper location and whether Scroll Bars are needed.
    b. Other _onCreate_ methods will be called to asses attributes for the border, text, and content. If such attributes are found, then an object specializing in those fields will be created.
    c. Child Controls will be managed
4. Whenever _onDraw_ is called, _TControl_ will check to see which state it is in (_normal_, _ms hover_, or _click_) and draw the appropriate objects.

![Basic flow of Control for TControl Generation](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Anaface/onCreate.png)

# Functionality offered

## Location management

Every _TControl_ has a location object that determines where it is drawn. When the _onCreate_ method is called, the method is provided a location object in which the _TControl_ is expected to reside.  

If the _margin_ attribute is set, then it will shrink itself by the values of those margins.  

If dimensions are set and they are deduced to be larger than the allocated space, the _TControl_ will create scroll bars.  

if a _margin_ attribute and dimension attributes are set and appear to conflict with each other, then the _margin_ takes precedence.  

## Scrolling Management 

**Note: This not well tested, though there is a Control called _TScrollerControl_ that specializes in this field**

As stated earlier, there is a means through which the _TControl_ can detect when it will take up more space than its parent allows and thus switch to activating it's scrollbars. An old version had it such that each _TControl_ would have a _location_ where the control was and a _snip_ where the control was allowed to draw. This has since been replaced with the use of the _DrawingBoard's_ (and in Windows, the _ID2D1RenderTarget's_) support for layered drawing.

**Note: For simplicity, all scrolling functionality might be shifted to the _TScrollerControl_. Whenever a control detects that the space it needs exceeds the room it has, it will call upon it's parent to insert a _TScrollerControl_ between it's parent and itself, so the Scroller control becomes the new parent.** 

## Basic Resizing functionality

Since Anagame relies upon windows and the user can resize the windows, the _TControl_ needs to have a means to respond to the new location it needs to reside in, often with different dimensions than it's current size.

Note: While Resizing has been implemented, the ability to resize back to it's original size is buggy as some controls can disappear after a time.

## Text management

_TControl's_ support text rendering through the use of _TText_ objects. When a text related attribute is detected, a _TText_ object will be created if it hasn't already and the _TControl_ will set that object's attributes.

Currently, there are three _TText_ objects held by the _TControl_. One is the _normal_ one. the Second is meant to be drawn if the control detects that the mouse is hovering about it. the third is meant to be drawn if the control is clicked.

## Border Management

_TControl's_ support Border rendering through the use of _TBorder_ objects. When a border related attribute is detected, a _TBorder_ object will be created if it hasn't already and the _TControl_ will set that object's attributes.

Currently, like with the _TText_, there are three _TBorder_ objects held by the _TControl_. One is the _normal_ one. the Second is meant to be drawn if the control detects that the mouse is hovering about it. the third is meant to be drawn if the control is clicked.

## Content Management

_TControl's_ support content rendering through the use of _TContent_ objects. When a content related attribute is detected, a _TContent_ object will be created if it hasn't already and the _TControl_ will set that object's attributes.

Currently, like with the _TText_ and _TBorder_,there are three _TText_ objects held by the _TControl_. One is the _normal_ one. the Second is meant to be drawn if the control detects that the mouse is hovering about it. the third is meant to be drawn if the control is clicked.

## Event Handling

Because the _TControl_ has access to the location it is in, it is tasked with receiving messages related to mouse movements and keyboard strokes and determining if it or a child it the control needs to react to it.

Each handler method is virtual in the event a sub-class has a specific task to perform with a message or event. Each _TControl_, if it is given a handler ID for a specific event, will respond to the event by placing handler parameters in a TDataArray referenced by the method's parameters for a handler (Tap) to process.

## Child Control management

TControl's also manage a collection of child controls. 

# TControl is the Root Control of (most) controls

Should be updated soon

![TControl Hierarchy](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Read_me_images/Control%20Hierarchy.png)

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