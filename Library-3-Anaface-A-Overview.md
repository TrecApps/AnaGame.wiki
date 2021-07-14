Anaface is AnaGame’s User Inferface engine, holding classes that represent controls that draw themselves to the screen and respond to user input. In terms of the library stack, it is located in the middle, with two libraries below it and two libraries above it.  

Anaface (in Windows) uses Direct2D and DirectWrite to render controls (and the Video Graphics library and Direct3D in the case of TArena controls).  

# Available classes

* TControl: Root control, provides support for basic Event handling, location/snip management, Text/Border/Content management, and UI hierarchy.
    * TLayout: Organizes its children into rows, columns, or both
        * TLayoutEx: extends TLayout to support adding columns and rows
        * TSpreadSheet: meant to support Excel-like cells in a layout
    * TCanvas: Meant to be the “Drawing Board” of Anaface
    * TArena: Serves as the Camera for an ArenaEngine (see VideoGraphics library)
    * TVideo: Meant to play videos
    * TDataBind: Attaches to an Array of TObjects and add/removes rows based off of the contents of that array
    * TFlyout: Meant to operate outside the traditional hierarchy of TControls that appear when code calls for them to appear
        * TContext-Menu: Meant to appear when the user right-clicks
    * TGadgetControl: meant to allocate a space in the content for another drawing unique to subclasses
        * TRadioButton: Serves as the Radio Button of Anaface
        * TCheckBox: Serves as Anaface’s check-box
        * TTextField: Supports more complex text control, accepting keyboard input, and offers basic formatting, password and number management
            * TPromptControl: Holds a TShell and accepts command and prints their output
        * TComboBox: Holds a drop-down menu that selects an option

![Updated Chart of all the Controls currently available](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Anaface/All%20Controls.png)

# Building an Anaface

    1. Application identifies the TML file it wishes to use for its Anaface
    2. Application opens up a TFile (TrecLib) of that file.
    3. Application Creates a Page (Tap) and provides it with the file
    4. Page creates an AnafaceParser (Anaface) and provides it the following parameters
        a. A DrawingBoard (VideoGraphics) – used by the controls to draw themselves
        b. A Window Handle – for controls that need to actually access the window itself
        c. A TString representing the directory (helps with referencing files with a relative path)
    5. Application creates a TML_Reader_ (In TrecLib) with the Parser and file from steps 2 and 3.
    6. Application calls the Read method of the Reader object.
        a. Reader parses the TML file.
            i. New Objects are added to the tree
            ii. Attributes are added to the current object, which in turn stores these attributes in a String map (called children)
        b. If an error occurs during parser, the Read method returns false (setting the line number on which it occurred)
    7. If Read returns true, Page retrieves the root control generated (and can delete the parser/reader after this).
    8. The root control’s onCreate is called with the screen area the control is allowed to take.
        a. The control checks for various attributes and sets its actual attributes based off of these String attributes and   the screen-space it was provided
        b. The control calls on Create for its children
    9. The application is now free to call onDraw on the application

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
