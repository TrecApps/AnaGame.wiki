TML (or Tormonscript Markup Language) is a mark-up language designed with simplicity in mind, both in terms of writing it and in terms of parsing it. It was designed in late 2015, early 2016 as Anaface was being develop and the TControl class was being written. Using XML was not viable at the time.  


# TML Template

    `
    ->TML		   # Header for TML file (note # begins a comment)
    -|Type:TML_type # Purpose of THIS tml file
    -|Version:0.0.1	   # Version of TML type (used to flag incompatibility issues)
    -/		   # Ending of header
    
    ->ObjectType			# Declares parent object
    -|Attribute1: Value1		# First attribute of the object
    -|Attribute2: Value2		# Second attribute of the object
    -->ObjectType			# Child Object declared
    --|childAttribute: childValue
    `

This is a generic TML file and likely won’t be used in real life. However, it does provide a visual example as to what a TML file looks like.  

The first four lines are the header of the TML file. It’s purpose is to establish itself as a TML file, allow the reader to check to see if the parser and TML type match up, and check versioning (since new standards can introduce new features that old parsers might not support).

* Objects are declared via the “->” operator followed by a token representing the object type. Acceptable tokens depend on your TML use/implementation. (“->” <object type>)  
* Attributes are set via the “-|” operator, followed by an attribute name, “:”, and the attribute’s value (“-|” <attribute name> “:” <attribute value>)  
* Comments are signified by “#”. Anything to the right of “#” is considered a comment and ignored by the TML reader.
* Parent/child relationships are managed by the number of dashes “-“ before each operator. If you look at the example above, the parent object uses “->” and “-|” which include 1 dash. The Child Object used “-->” and “--|”, which have 2 dashes.  

**Note:** TML is sensitive to the number of dashes before the operators and should only increase by 1. You can decrease (i.e. go up the tree) as many times as available.  

    `
    ->Object1
    --> Object2     # Okay, dash count was incremented by only 1
    ---->Object 3  # Error, you can only increment by 1, this increments by 2
    `

# an Anaface example

The following snippet is an example of an Anaface TML file.  

    `
    ->TML
    -|Type:Anaface_UI
    -|Version:0.0.1
    -/
    
    ->TGrid
    -|ColumnWidth:500
    -|ColumnWidth:500
    -|RowHeight:300
    -|RowHeight:500
    -|BorderColor:0.1,0.9,0.2,0.8
    -|BorderThickness:1.5
    -->TControl(0,0)
    --|Caption:ChildControl
    --|FontColor:0.1,0.1,1.0,1.0
    --|BorderColor:0.1,1.0,0.1,1.0
    --/
    -->TControl(1,0)
    --|BorderColor:0.5,0.9,0.0,1.0
    --|BorderThickness:0.2
    --|ContentColor:0.3,0.3,0.3,0.7
    --/
    `

Notice how in the child controls, the objects are given parameters. These parameters serve as metadata about the object that may not make sense as the object’s attribute. In this case, the metadata represents where in the parent object the child object belongs.  

The metadata could also be used to manage abstraction. For instance, if you have an abstract class with common attributes, this metadata could help you decide which subclass you want to use.  


# Parser vs. Reader

AnaGame parses Mark-up files using two different objects that work together. The Reader is an abstract class that reads the file and processes its contents. The parser is an abstract class that is called by the reader depending on the contents of the file.  

AnaGame currently has two specific readers: TML and HTML. Hopefully, an XML reader and a JSON parser are provided by the time AnaGame reaches version 1.0.  

There are also three major parsers implemented within the libraries: AnafaceParser (Anaface), ShaderParser (VideoGraphics), and HTMLParser (Anaface). Parsers are not meant to care about what type of reader is calling them. Currently, the HTMLParser is called by the HTML Reader while the other two are used by the TML Reader.  

**NOTE: The HTML Parser is extremely out-dated and might be marked for deprecation.**

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)