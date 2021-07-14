# Overview

This page discusses a couple classes that extend _TControl_ in order to organize the drawing location of it's children. While _TControl_ can store a collection of child controls, the means to manage where they are is messy so _TLayout_ and sub-classes are provided.  

# TLayout

The simplest layout control, the _TLayout_ comes in 3 different modes: grid, stack, and gallery.  

* Stack: child controls are arranged vertically, one on top of the other
* Gallery: child controls are arranged horizontally, one next to each other
* Grid: Both, the Layout has rows and columns

Before using a _TLayout_, you need to establish the height and/or width of each row/column. for example:  

    ->TGrid
    -|ColumnWidth:1*
    -|ColumnWidth:2*
    -|RowHeight:100
    -|RowHeight:1*

In this example, we created a Grid with 2 rows and 2 columns. Notice the "*". This means that these values are flexible and will contort their sizes to fit. Say the Grid has 90 units of width available to it. The first column will take up 30 units and the second will take up 60.  

The first row, will take up 100 units, regardless as it does NOT have a * on it. the second row will take whatever height space is left.  

# TLayoutEx

The _TLayoutEx_ is similar to the _TLayout_, only it offers the ability to add or remove columns.

# TSpreadSheet

This control extends the _TLayoutEx_ and is intended to offer potential Excel functionality to Anaface. This control is a work in progress and should definitely be revamped.

![Heiarchy of TLayouts](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Anaface/Layouts.png)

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