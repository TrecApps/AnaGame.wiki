# Using the TrecComPointer

Microsoft has the COM interface available in C++ and the rules for interacting with those objects are different than the conventional rules. Here are the things to know about COM objects:  

1. DirectX objects are COM objects so Anagame DOES use them
2. You never call a COM objects constructor directly. You have to go through Factory Functions and Methods, most of which return an HRESULT
3. When you're done with them, DO NOT call _delete_ but rather their _Release()_ method.
4. If Anagame is ported to platforms such as Linux or OS X, there is a good chance COM objects won't be used, so this page is Windows Specific

Using an ID2D1Factory1 object as an example, here is the conventional way of initializing it:  

    `
    ID2D1Factory1* factory = nullptr;
    D2D1_FACTORY_OPTIONS d2dDebugLevel = { D2D1_DEBUG_LEVEL_ERROR };	// prepare the parameters for the factory function

    HRESULT result = D2D1CreateFactory(D2D1_FACTORY_TYPE_MULTI_THREADED, d2dDebugLevel, &factory);
    
    If(!SUCCEEDED(result))
    {
        // Failure, respond accordingly
    }
    `  

While the TrecPointerKey calls the constructor for other types of objects, it's not supposed to do that for COM objects. Therefore, _TrecComPointer<T>_ provides the _TrecComHolder<T>_, which can be used to hold the raw pointer until it can be initialized and given to a _TrecComPointerT>_.  

    `
    TrecComPointer<ID2D1Factory1>::TrecComHolder factoryHolder;			// Declare the holder object
    D2D1_FACTORY_OPTIONS d2dDebugLevel = { D2D1_DEBUG_LEVEL_ERROR };v	// prepare the parameters for the factory function
    
    // Use the holder's GetPointerAddress to get the new object
    D2D1CreateFactory(D2D1_FACTORY_TYPE_MULTI_THREADED, d2dDebugLevel, factoryHolder.GetPointerAddress());
    factory = factoryHolder.Extract();		// Call Extract to get the functional TrecComPointer
    `  

Note: Extract will throw if the underlying raw pointer is null. It will also set the raw pointer to null once the _TrecComPointer<T>_ has the reference, so calling _Extract()_ twice in a row is a bad idea.  

Suppose you want to initialize a sub class but hold it in a TrecComPointer for a base class. The TrecPointerKey can manage the extraction.  

For this example, lets use the _ID2D1HwndRenderTarget_ as the sub class and _ID2D1RenderTarget_ as the base class:  

    `
    TrecComPointer<ID2D1HwndRenderTarget>::TrecComHolder renderHw;		// Declare the holder
    
    // assume props and hProps are ready for use
    HRESULT res = fact->CreateHwndRenderTarget(props, hProps, renderHw.GetPointerAddress());
    
    // Use the TrecPointerKey to get the TrecComPointer
    renderer = TrecPointerKey::GetComPointer<ID2D1RenderTarget, ID2D1HwndRenderTarget>(renderHw);
    `  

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
  * [TrecPointer Initialization](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-2-Initializing)
  * [COM Objects for DirectX](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-3-COM-objects)
  * [Sub-Classes](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-4-Sub-Classes)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)