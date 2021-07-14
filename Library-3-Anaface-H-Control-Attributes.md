# Overview

Because Anaface uses TML for information regarding which TControls to create and how they appear, it's important to provide a page regarding the possible attributes in TML that can affect how the _TControl_ and specialized controls appear to the user.  

    ->TControl
    -|ContentColor:1.0,1.0,0.0,1.0 # Content will be yellow

The top line is the Object declaration and the second line is the Attribute line.  

## TControl

Because the _TControl_ holds the vast majority of attributes, these attributes are broken up into categories that affect the _TControl_ in different ways.  

### Structural Attributes

##### "VerticalScroll"

**Value Types:** boolean ["true"/"false"]  

**Description:** Used to force Control to generate a vertical scroll-bar  

##### "HorizontalScroll"

**Value Types:** boolean ["true"/"false"]  

**Description:** Used to force Control to generate a horizontal scroll-bar  

##### "Margin"

**Value Types:** 4 comma-separated integers (such as "5,5,5,5")  

**Description:** Used to pad the control’s location from it’s boundaries  

##### "Height"

**Value Types:** Integer  

**Description:** The original height of the Control  

##### "Width"

**Value Types:** Integer  

**Description:** The original width of the Control  

##### "MaxHeight"

**Value Types:** Integer  

**Description:** The Max height the control is allowed to be  

##### "MaxWidth"

**Value Types:** Integer  

**Description:** The Max height the control is allowed to be  

##### "MinHeight"

**Value Types:** Integer  

**Description:** The Minimum height the control is allowed to be  

##### "MinWidth"

**Value Types:** Integer  

**Description:** The Minimum width the control is allowed to be  

##### "FixedHeight"

**Value Types:** Integer  

**Description:** False by default, whether the control ever changes its height  

##### "FixedWidth"

**Value Types:** Integer  

**Description:** False by default, whether the control ever changes its width

##### "Shape"

**Value Types:** String [“Ellipse”, “RoundedRectangle”, “Custom”]  

**Description:** Sets the shape of the control (default is rectangle)  

##### “RoundedRectX”/ “RoundedRectY”

**Value Types:** float  

**Description:** Sets the degree of roundedness of the control --> only used if “Shape” is set to “RoundedRectangle”  

##### "Class"

**Value Types:** String (‘;’ separated)  

**Description:** Allows TControl to adopt the attributes of a certain class of control (similar to how it works in HTML)  

##### "id"

**Value Types:** String  

**Description:** Allows control to have a name (similar to HTML’s id)  

##### "ContainerLoc"

**Value Types:** 4 comma-separated integers  

**Description:** Used to set boundaries for child controls (set this attribute multiple times). Note: For _TLayout_ and sub-classes, use their mechanism for organizing child controls  

### Style Attributes

#### Border Attributes

##### "BorderThickness"

**Value Types:** float  

**Description:** The Thickness of the border (1.0f default)  

##### "BorderColor"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** The Basic Color of the border  

##### "BorderColor2"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** An optional second color of the Border. If not provided, the “BorderGrad…” attributes have no effect and brush style defaults to solid.  

##### "BorderGrad1" / "BorderGrad2"

**Value Types:** float  

**Description:** The Gradient push of each color, used by Direct2D and DirectWrite  

##### "BorderGradMode"

**Value Types:** String ["Radial" or "Lateral" (default)]  

**Description:** How a two-colored Border would look. Defaults to “Lateral” if not provided. If only one color is provided, this attribute has no affect

#### Content Attributes   

##### "ContentThickness"

**Value Types:** float  

**Description:** ?  

##### "ContentColor"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** The basic color of the content area  

##### "ContentColor2"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:**  An optional second color of the Content Area. If not provided, the “ContentGrad…” attributes have no effect and brush style defaults to solid. 

##### "ContentGrad1" / "ContentGrad1"

**Value Types:** float  

**Description:** The Gradient push of each color, used by Direct2D and DirectWrite    

##### "ContentGradMode"

**Value Types:** String ["Radial" or "Lateral" (default)]  

**Description:** How a two-colored Border would look. Defaults to “Lateral” if not provided. If only one color is provided, this attribute has no affect  

##### "ImageSource"

**Value Types:** String – file path relative to TML file  

**Description:** Allows an Image to be presented in the content area (if the image is available)  

#### Text Attributes

##### "Caption"

**Value Types:** String  

**Description:** What the text actually says  

##### "CaptionLocale"

**Value Types:** String (must be a real locale)  

**Description:** The locale of the text (default “en-us”)  

##### "Font"

**Value Types:** String (must be a real font)  

**Description:** The Font of the text  

##### "FontColor"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** The basic color of the font  

##### "FontSize"

**Value Types:** float  

**Description:** The Size of the Font (default is 12)  

##### "HorizontalAlignment"

**Value Types:** String [“Left”, “Right”, “Justified”, "Center"]  

**Description:** The horizontal alignment of the text (Default is Center)  

##### "VerticalAlignment"

**Value Types:** String [“Top”, “Bottom”, "Center"]  

**Description:** The Vertical alignment of the test (Default is center)  

##### "TextColor2"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** An optional second color of the text. If not provided, the “TextGrad…” attributes have no effect and brush style defaults to solid.  

##### "TextGrad1" / "TextGrad1"

**Value Types:** float  

**Description:** The Gradient push of each color, used by Direct2D and DirectWrite  

##### "TextGradMode"

**Value Types:** String ["Radial" or "Lateral" (default)]  

**Description:** How a two-colored Border would look. Defaults to “Lateral” if not provided. If only one color is provided, this attribute has no affect  

#### Hover and Click attributes

Hover Attributes manifest when the mouse is hovering over the given control and a "Hover" attribute is provided. When a Control is clicked on, then "Click" attributes will manifest, assuming that they are provided.  

Hover and Click attributes are the same as the regular Style Attributes - just with "Hover" and "Click" at the beginning. So "BorderColor" would become "HoverBorderColor" and "ClickBorderColor" respectively.  

## TGadgetControl (Extends _TControl_)

##### "BoxSize"

**Value Types:** Integer  

**Description:** The Size of the Small box  

##TComboBox (extends _TGadgetControl_)

##### "BoxEntry"

**Value Types:** String  

**Description:** The contents of the entry  

##### "SubHeight"

**Value Types:** Integer  

**Description:** The height of each sub-entry when they are shown  

##### "DefaultText"

**Value Types:** String  

**Description:** The text to initially display in the main control   

## TTextField (extends _TGadgetControl_)

##### "IsPassword"

**Value Types:** boolean ["true"/"false"]  

**Description:** Should the control mask the contents? (default is false)  

##### "PasswordPeek"

**Value Types:** boolean ["true"/"false"]  

**Description:** If the contents are masked, should there be a button to show the contents? (default is false)  

##### "CanEdit"

**Value Types:** boolean ["true"/"false"]  

**Description:** Whether the User can enter input into it through the keyboard (default is true)  

##### "IsNumberControl"

**Value Types:** boolean ["true"/ "false"]  

**Description:** Whether to only hold numbers (default is false)  

##### "DrawNumberBoxes"

**Value Types:** boolean: ["true"/"false]  

**Description:** Whether or not to draw number boxes on Fields set to hold numbers (defaults to true if _IsNumberControl_ is true)  

##### "Minimum"

**Value Types:** Float or Integer  

**Description:** The minimum value a Number Field can hold  

##### "Maximum"

**Value Types:** Float or Integer  

**Description:** The Maximum value a Number Field can hold  

##### "DefaultIncrement"

**Value Types:** Float or Integer  

**Description:** How much to change the value through the Number boxes  

## TLayout (extends _TControl_)

##### "ColumnWidth"

**Value Types:** Integer[*]  

**Description:** Adds a new Column of a given width at construction (add a ‘*’ to enable the column to have a flexible width)  

##### "RowHeight"

**Value Types:** Integer[*]  

**Description:** Adds a new Row of a given height at construction (add a ‘*’ to enable the row to have a flexible height)  

##### "InternalBorderColor"

**Value Types:** 4 comma-separated floats, all [0.0-1.0] and in the rgba format  

**Description:** The Color of the internal border   

##### "InternalBorderThickness"

**Value Types:** float  

**Description:** Sets the Thickness of internal borders  

## TArena (extends _TControl_)

##### "EngineID"

**Value Types:** String  

**Description:** The Name of the 3D “Engine” this control is going to work with  

##### "CameraType"

**Value Types:** String ["LookAt", "LookTo"]  

**Description:** Whether the camera is looking AT something or in a Particular location (Default is "LookTo")  

##### "StartingDirection"

**Value Types:** 3 comma-separated floats  

**Description:** Where in the 3D space is the camera looking to (if camera is LookTo, then these coordinate will be normalized)  
 
##### "StartingLocation"

**Value Types:** 3 comma-separated floats  

**Description:** Where in the 3D space is the camera positioned  
 
##### "Up"

**Value Types:** 3 comma-separated floats  

**Description:** 3D direction to consider Up (Defaults to [0.0,1.0,0.0]) 


# Template for additional attributes
 
##### ""

**Value Types:**   

**Description:**   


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