# Purpose

Interpreters (sub-classes of _TInterpretor_)have the following jobs:

1. Hold a collection of variables
2. Provide a path to the parent interpreter
3. Hold a reference to the scripting file as well as possible boundaries within that file
4. Run

## Holding Variables

The Interpreter holds a collection of variables via a _TMap_. The key would represent the variable name and the value would represent the variable itself, holding information such as type or the actual value that the code may be interested in.

## Holding the Parent Interpreter

When an interpreter encounters a block, it should create another interpreter and have that interpreter process the code within the block. This way, any variables declared within that block will be scoped to that interpreter and when that interpreter is no longer needed, the variables held by it are no longer accessible. 

An Interpreter should also create a child interpreter when it detects the implementation of a function or method according to the language it is interpreting. 

## Hold a file

The Interpreter provides two methods called _SetCode_. The first takes in a reference to a _TFile_, which should be the code file written in the language for that interpreter. It is expected to be open in READ mode and possibly have comments. It's job is to rewrite that file with the comments filtered out. If this method is called, than this interpreter is considered the top-level interpreter for that particular file and may or may not have a parent, depending on how the language/environment handles multi-file projects.

The second takes in a TrecPointer<TFile> as well as a starting and ending position for the file, indicating the block that the interpreter is expected to manage.

## Run

There are two major _Run_ methods, one with no parameters and one with 1 parameter at the C++ level. This one parameter is a TDataArray of variables that represent _parameters_ from the viewpoint of the scripting language/file.

Both Return a _ReportObject_, which provides information on how well the call went and provides error information in case something went wrong.

# TNativeInterpretor (Access to native functions/methods)

The _TNativeInterpretor_ was provided to allow for interpreters to make calls to Anagame itself, either to a standard Anagame Function or to an Anagame Object's method.

In order to tap into native code, there must be a special wrapper function for it. Such a function is of type _NativeFunction_ and has the following characteristics:

* Parameters:
    * TDataArray<TrecPointer<TVariable>>& params - series of parameters
    * ReportObject& ret - a means to report the results of calling this function, such as alearting the interpretor that the parameters provided will not work with the underlying function/method
* Returns: void

_NativeFunctions_ have the following jobs:

* Make sure that the objects in _params_ can be converted into the proper parameters for it's dedicated function/method
    * If it can - call the method/function
    * If it can't - (such as not enough parameters or some type mismatch) document the issue in the _ret_ parameter

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/TML:-Tormonscript-Markup-Language)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)