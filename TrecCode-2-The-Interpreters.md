# Purpose

__Note: The Previous version of this article focused on the depricated _TInterpretor._ This class is being replaced with the _TcInterpretor_ class which the new version of the wiki will focus on.__

Interpretors (sub-classes of _TcInterpretor_) have the following jobs:

1. Hold a collection of variables
2. Provide a path to the parent interpreter as well as the Environment in which it is Running
3. Hold a series of Code Statements extracted from a Source Code File
4. (Optional) Run - If the Interpretor is geared towards high-level languages such as JavaScript or Python, this is ideal, but for low level Languages like Rust, C, C++, this would not be ideal.
5. (Optional) Compile - (Currently not available, the Interpretor should compile against a (soon-to-be-provided) Anagame Virtual Machine and then an assembler could be used to translate that code into a more native machine code)

__Note:__ An interpretor should support either of the Run or Compile functions. Otherwise, it would be effectively useless

## Holding Variables

The Interpreter holds a collection of variables via a _TDataMap_. The key would represent the variable name and the value would represent the variable itself, holding information such as type or the actual value that the code may be interested in. The structure would also hold information such as whether the variable is _mutable_ (able to be changed once set).

## Holding the Parent Interpreter

When an interpreter encounters a block, it should create another interpreter and have that interpreter process the code within the block. This way, any variables declared within that block will be scoped to that interpreter and when that interpreter is no longer needed, the variables held by it are no longer accessible. However, Variables held by parent interpretors should be accessible to child interpreters as usually, those variables would be considered _in scope_.

An Interpreter should also create a child interpreter when it detects the implementation of a function or method according to the language it is interpreting. 

## Read a file

The Interpreter provides the method _SetFile_ which takes a TrecPointer to a TFile. Ideally, the pointer should be valid and the File should already be opened. It is expected to be open in READ mode and possibly have comments. It's job is to rewrite that file with the comments filtered out. The __TrecLib__ library provides _CodeStatements_ to aid in the Reading of this file and implementations of the _TcInterpretor_ are encouraged to use this structure.

## CodeStatement

There are two major classes involved with statement collection: The _CodeStatement_ and the _StatementCollector_. The _CodeStatement_ is held by the Interpretor (often as a collection of them) while the _StatementCollector_ is intended to be used once when reading a file.

The _StatementCollector_ takes into account what constitutes strings, comments and blocks. Because JavaScript is one of the most common high-level languages and the first of the common languages to be implemented for Anagame, the collector is optimized for that language. If a given language uses '#' to start single line comments, for instance, it should update the _StatementCollector_ object on that.

Here are the attributes seen in the _CodeStatement_ class:

```
    UINT lineStart;                                 // the line in the file the statement begins
    UINT lineEnd;                                   // The line where the statement ends
    TString statement;                              // The Statement
    TDataArray<TrecPointer<CodeStatement>> block;   // The block within this statement
    TrecPointer<TVariable> statementVar;            // Can be used by Interpretors to create a variable for this statement (likely an Interpretor to hold onto the block)
    TrecPointer<CodeStatement> next;                // Portions of the statement that come after the block (singly-linked list
    TrecPointerSoft<CodeStatement> parent;          // Statement holding onto this statement
    code_statement_type statementType;              // type of Statement, set by the interpretor to aid in processing (narrow down how statement should be processed
    USHORT space, tab;                              // Used by interpretors that use indentation to determine blocks
```
 
To understand what these attributes are used for, lets take the following JavaScript code

```
const int_a = 1;
if (int_a % 2) {
  console.log("Odd number");
} else {
  console.log("Even Number");
}
```

Since the Statements are set up, the Main Interpretor should have two Statements in it's collection. The First Statement will be set as
--lineStart: 0
--lineEnd: 0
--statement: "const int_a = 1;"
--statementType: code_statement_type::cst_not_set (after the Collector, the Interpreter should in pre-processing set this to code_statement_type::cst_const)
--Everything else: 0 or NULL

The Second Statement should look like:
--lineStart: 1
--lineEnd: 1
--statement: "if (int_a % 2)"
--statementType: code_statement_type::cst_not_set --> code_statement_type::cst_if
--block: 1 Statement
--next: an else statement

The _space_ and _tab_ attributes are relevant if the block attributes are set to blank in the _StatementCollector_ (added with languages like python in mind). For languages like JavaScript, these attributes are irrelevant.

## Run

Each Interpreter has a public _Run_ method that is used to Run the Interpreter. This Method Returns a _ReturnObject_.

## ReturnObject

This object contains information regarding the Results of a _Run_ call. Here is a brief summary of what this object contains:

1. returnCode - a number representing the basic result. If 0, then there was no error. If an Interpretor represents a Function/method, then 0 means it _returned_ while anything else means that it was _thrown_
2. errorMessage - Either holds a simple error or the expression that was used to get a certain value
3. errorObject - the Object that is returned by an Expression
4. mode - indicating how this interpretor returned. If the Interpretor represented a for or while block, then it could be set to "continue" or "break"

# TcNativeInterpretor (Access to native functions/methods)

The _TcNativeInterpretor_ was provided to allow for interpreters to make calls to Anagame itself, either to a standard Anagame Function or to an Anagame Object's method.

In order to tap into native code, there must be a special wrapper function for it. Such a function is of type _NativeFunction_ and has the following characteristics:

* Parameters:
    * TDataArray<TrecPointer<TVariable>>& params - series of parameters
    * TrecPointer<TEnvironment> env - the environment in which the Function is being run in
    * ReturnObject& ret - a means to report the results of calling this function, such as alerting the interpreter that the parameters provided will not work with the underlying function/method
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

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
  * [JavaScript Examples](https://github.com/TrecApps/AnaGame/wiki/TrecCode-4-JavaScript-as-an-Example)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)