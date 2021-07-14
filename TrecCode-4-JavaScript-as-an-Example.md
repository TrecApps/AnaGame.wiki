In this page, we'll explore the TcJavaScriptInterpretor class as an example for how an interpreter could run it's corresponding code. JavaScript was chosen because it is one of the most popular high-level programming languages out there and as Anagame is implementing a Web Browser, JavaScript support is a must.

# TcInterpretor

Recall that Interpreters implement the _TcInterpretor_ (Anascript still uses the old _TInterpretor_ mechanism, but that can change). Here are the following Methods that an interpreter MUST implement:

#### void ProcessIndividualStatement(const TString& statement, ReturnObject& ret)

This makes it easy to use an interpreter to process a simple statement without having to go through the _CodeStatement_ class to do so, just submit a string (the implementation might create a _CodeStatement_ object but the calling code doesn't have to). Any Command Prompt shell using the interpreter in the background could use this method to process whatever the User typed in.

If a given interpreter could not feasibly process individual statements (such as hypothetical C++ interpreters), then the method could simply add a line of code:

```
ret.returnCode = ret.ERR_UNSUPPORTED_OP;  // Lets caller know that this object does not truly support this operation
```

#### void PreProcess(ReturnObject& ret)

This method is intended to be called after _CodeStatements_ are generated and provide a way for the Interpreter to figure out what statements the interpreter is working with (figure out what statements are regular statements, if-statements, and so forth). It is also a way to catch some of the errors uncaught by statement generation before the code is actually run or compiled.

If much of this work is done during the Statement generation step or at the beginning of the run step, simply implement a blank method here.

#### void SetIntialVariables(TDataArray<TrecPointer<TVariable>>& params)

This method is meant to establish default Variables (the ones provided during a function call). While it might be easy to simply implement this method in the TcInterpretor class, JavaScript provides programmers with the _arguments_ array that holds all parameters passed. As a result, the _TcJavaScriptInterpretor::SetInitialVariables_ method makes sure that this _arguments_ variable is available before the interpreter is actually run.

#### ReturnObject Run()

This method is where the real work begins, but there are multiple ways in which this could be done, hence why this method is abstract. If the interpreter is meant to compile and NOT run, simply add the same line seen under _ProcessIndividualStatement_. Otherwise, the logical course of action is to simply go through the various statements and run them (returning immediately if the _returnCode_ of the _ret_ object is non-zero unless run in some try-catch block). 

#### void SetFile(TrecPointer<TFileShell> codeFile, ReturnObject& ret, bool isFirst = true)

This method is meant to collect the statements and report any error if such an error is caught at that point. The following code sample illustrates this point:

```
   StatementCollector collector;
    UINT line = 0;
    TString stack;
    switch (collector.RunCollector(codeFile, ret.errorMessage, line))
    {
    case 1:
        ret.errorMessage.Format(L"Could not Open JavaScript File '%ws' for reading!", codeFile->GetPath().GetConstantBuffer().getBuffer());
        ret.returnCode = ReturnObject::ERR_INVALID_FILE_PARAM;
        return;
    case 2:
        ret.returnCode = ReturnObject::ERR_GENERIC_ERROR;
        stack.Format(L"In File '%ws'", codeFile->GetPath().GetConstantBuffer().getBuffer());
        ret.stackTrace.push_back(stack);
        stack.Format(L"At Line: %d", line);
        ret.stackTrace.push_back(stack);
        return;
    }
    collector.CollectStatement(statements);
    readyToRun = false;
```

You could also establish any global variables your interpreter needs, especially if the _isFirst_ is true.

#### void Compile(COMPILE_TYPE type, ReturnObject& ret)

Attempt to compile the statements according to the interpreters specifications, if such an operation is supported. If not, simply report to the _ret_ object that the compile operation is not supported. Otherwise, read the _type_ parameter and make sure that your interpreter can generate Intermediate code that follows what is in the _type_ parameter.

#### COMPILE_TYPE CanCompile()

Reports whether the Interpreter CAN compile. Return 0 if no, otherwise, look at the COMPILE_TYPE definition and add any bit that your interpretor purports to support.

# TcJavaScriptInterpretor

Now that we have established what the _TcInterpretor_ is supposed to do, lets look into how the _TcJavaScriptInterpretor_ pulls it off.

#### Code Collection

Recall the code sample for _SetFile_ that collect the statements. This is also the opportunity for the Interpreter to establish global variables (ideally if this is the first interpretor being made). 

```
    if (isFirst)
    {
        // Initialize Objects meant for the main Interpretor

        // Intitialize a Console Object
        // Console Object
        variables.addEntry(L"console", TcVariableHolder(false, L"", GetJsConsole()));
        // Object Object
        variables.addEntry(L"Object", TcVariableHolder(false, L"", JavaScriptFunc::GetJSObectVariable(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment)));
        // Number methods and final values
        variables.addEntry(L"Number", TcVariableHolder(false, L"", JsNumber::GetJsNumberObject(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment)));
        // Math Object
        variables.addEntry(L"Math", TcVariableHolder(false, L"", JsMath::GetJsMathObject(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment)));
        // Array Object
        variables.addEntry(L"Array", TcVariableHolder(false, L"", JsArray::GetJsArrayMehtods(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment)));

        // Iterator
        variables.addEntry(L"Iterator", TcVariableHolder(false, L"", GetJsIteratorMethods(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment)));
        //Promise
        this->classes.addEntry(L"Promise", JsPromise::GetPromiseClass(TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment));

        // Timer Functionality
        JsTimer::GetFunctions(variables, TrecPointerKey::GetSubPointerFromSoft<TVariable>(self), environment);
    }
```

If you were to read [Mozilla's documentation on JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript), you'll notice that JavaScript comes with a bunch of built-in Objects and Functions. As a result, the _SetFile_ method is an ideal opportunity to ensure that such functions/objects are available.

Are all of the Objects/Methods provided? No!
Are all of the ones that are implemented fully tested? No!

As of July 2021, I'm just one guy. However, the interpreter and some of it's methods/objects have undergone some testing and revisions as a result of such testing.

#### Processing Expressions

This is probably the most complex aspect of the Interpreter as this functionality can take in a wide-variety of valid inputs. the following is a list of Methods that Process Expressions:

1. ProcessExpression - The main function for Processing Expressions, it is responsible for calling the other functions as necessary as well as collating a series of expressions and operators and assessing the final value of each operation.
2. ProcessArrayExpression - Called by Process Expression when the function reaches an open square bracket and returns when encountering a closing square bracket.
3. ProcessJsonPiece - Called by _ProcessJsonExpression_ to manage the code within a block
4. ProcessJsonExpression - Called by _ProcessExpression_ when it reaches the end of a statement string and there is more to the expression provided. Typically, when this happens, the Calling instances of the Process Expression functions will increment the number they return by 1 to indicate how many blocks have been passed.
5. ProcessVariableExpression - Called when _ProcessExpression_ encounters a letter or an underscore. This Function is responsible for going through various portions of the expression, scoping into objects (finding '.' or .?'), identifying keywords such as 'async', 'await,' 'get', 'set', 'new', and 'function'. This method is also responsibly for making Procedural calls and determining when a new function is being defined.
6. ProcessFunctionExpression  - handles scenario where a function is being defined
7. ProcessNumberExpression - Called by _ProcessExpression_ when function encounters a number in the string
8. ProcessStringExpression - Called by _ProcessExpression_ when function encounters quotation marks (and checks for inline expressions if quote is '`'.
9. ProcessPotentalArrowNotation - Called by _ProcessExpression_ on each round to assess whether the statement/expression has an arrow-notation defined
10. ProcessProcedureCall - called when _ProcessVariableExpression_ produces an Interpreter as a value-expression. This function receives the interpreter to call and calls _ProcessExpression_ on each parameter in string form and compiles a list of parameters in their value form.

The Parameters of each of these methods are pretty common and hardly differ from each other. For instance, here is the signature of the _ProcessExpression_ method:

```
UINT ProcessExpression(UINT& parenth, UINT& square, UINT& index, TrecPointer<CodeStatement> statement, ReturnObject& ret);
```

* UINT& parenth - how many parenthesis we are in the expression when method is called
* UINT& square - how many square brackets we are in the expression when method is called
* UINT& index - the index of the statement string to begin at
* TrecPointer<CodeStatement> statement - the statement to analyze
* ReturnObject& ret - information about the result

UINT is returned. This value starts out as 0 but increments at every block in the expression. This informs the caller of how many blocks it needs to jump.

Some variations on the parameters include:
1. _ProcessPotentalArrowNotation_ - the _statement_ parameter is copy by reference instead of copy by value
2. _ProcessProcedureCall_ - Additional parameters include
  * TrecPointer<TVariable> object - any object that this interpreter is being called on (interpretor effectively represents a method
  * TrecPointer<TVariable> proc - the interpretor to call (can be an Accessor or other var type that supports calling)
  * bool doAwait = false - whether to wait for the call to complete (assume false, if true, function must be an async function).
3. _ProcessJsonPiece_ - This method does not follow the parameter patterns in any noticable way.

#### Processing An Expression

Take the following expression:

```
|a = [1,2,3,4,5];
```

Assume 'a' has already been defined (doesn't matter what). Also, '|' is not part of the expression, it is being used as a marker indicating where _ProcessExpression_ is in processing this expression.

_ProcessExpression_ calls _ProcessPotentalArrowNotation_. this has no effect as no '=>' is in the expression. It sees the letter 'a' and calls _ProcessVariableExpression_. It gains an expression with 'a' as the text and whatever _a_ actually held as a value. 

```
a |= [1,2,3,4,5];
```

_ProcessExpression_ encounters '=' and deduces that it is an operator. The expression and operator arrays now have 1 element each.

```
a = |[1,2,3,4,5];
```

_ProcessExpression_ encounters '[' and calls _ProcessArrayNotation_. The _square_ parameter is incremented by 1 to inform nested calls to _ProcessExpression_ that it is within the confines of an array.

_ProcessArrayExpression_ calls _ProcessExpression_ which encounters a 1 and returns upon reading a ','. _ProcessArrayExpression_ takes that value and places it in a container variable. this process repeats until ']' is encountered. _ProcessArrayExpression_ places it's container variable in _ret.errorObject_ and returns. The _square_ parameter is now also back at 0.

```
a = [1,2,3,4,5]|;
```

_ProcessExpression_ has reached the end of the statement and now has 2 expressions and 1 operator. It then calls a series of _Handle_ methods written to respond to various operators, calling them in order of Operator Precedence. 

_HandleAssignment_ will bite as the operator is '=', an assignment operator. The method will find the variable on the left hand side ('a') and if it can't, then an error is thrown (_ret.returnCode_ is set to a non-0 value and a message is added). Otherwise, _a_ is updated with the array value and both the expression array and operator array loose one element.

The left hand entry in the expression array is also updated.

At the end of all of this, the expression array managed by _ProcessExpression_ should have 1 element. if it does, then this expression becomes the return value.

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
  * [Interpreters](https://github.com/TrecApps/AnaGame/wiki/TrecCode-2-The-Interpreters)
  * [Variables](https://github.com/TrecApps/AnaGame/wiki/TrecCode-3-The-Variables)
  * [JavaScript Examples](https://github.com/TrecApps/AnaGame/wiki/TrecCode-4-JavaScript-as-an-Example)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)