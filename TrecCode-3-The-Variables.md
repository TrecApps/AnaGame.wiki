Variables are defined by the abstract _TVariable_ class and its (currently) five implementations:

1. Primitive: used to hold _primitive_ variables such as numbers, characters, and booleans.
2. String: Holds a TString
3. Collection: Holds a collection, which can act like a JavaScript object, tuple, array, dictionary, etc.
4. Native Object: Represents a native (C++) level object that extends _TObject_
5. Interpreters: An instance of a sub-class of _TcInterpreter_
6. Interpreter Generators: An object that holds a function blueprint and Clones them when Requested
7. Accessor: Variable that holds two interpreters, intended to be a getter and setter
8. Special Values: Variables that represent values that don't fall into other categories, such as _undefined_ or _NaN_ (Not a number)
9. iterator: Variable that calls a method repeatedly or goes through a collection
10. Async: Represent a series of functions to call in a separete thread.

# Primitive (_TPrimitiveVariable_)

Though currently not a primitive variable in a strict sense, the _TPrimitiveVariable_ class is meant to be a good launch point in exploring how to manage primitive data-types when processing code. It holds a base value (officially which ever type code may declare but in reality an 8 byte unsigned integer whose data is copied into the specified type) as well as a byte indicating the type this variable is supposed to represent.

**Note:** The JavaScript Interpreter may ant to extend this class to hold information on how to print out the variable

# String (_TStringVariable_)

As stated before, this variable simply holds a TString as well as a getter and setter for this string object.

# Collection (_TContainerVariable_)

Holds a collection of variables, or can serve as an array. Because each language might have a different term for a given data type, those using TrecCode/Anagame should read the modes offered by this variable and compare them to th collection types their language specifies.

# Native-Object (_TObjectVariable_)

Holds a reference to a Native (most likely C++) level object - which, in conjunction with a TNativeInterpretor and a function representing a method, can be used to access methods for that object from the interpreter.

# Interpreter (_TcInterpretor_)

If a language supports storing functions/methods in variables, then interpreters implementing that language should be able to store other instances of an interpreter in a variable to be called when the right tokens are read.

# Accessor

Can hold a getter and setter interpreter.

# Async

Holds a main Interpreter and a series of resolve and Reject Interpreters, writen to be processed in a separate thread from the Caller,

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
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
  * [JavaScript Examples](https://github.com/TrecApps/AnaGame/wiki/TrecCode-4-JavaScript-as-an-Example)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)