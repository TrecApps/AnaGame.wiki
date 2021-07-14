# Scenario 1: Holding a sub-class in a regular TrecPointer

Suppose you have a _TrecPointer<T>_ but you wish to hold a subclass of T (using U as our subclass). You can initialize it as follows:  

    `
    TrecPointer<T> tc_pointer = TrecPointerKey::GetNewTrecPointerAlt<T,U>( /* U parameters here */ );

    // If the T class has a SetSelf method, you could use this:
    TrecPointer<T> tc_pointer = TrecPointerKey::GetNewTrecPointerAlt<T,U>( /* U parameters here */ );

    `  

This is a fine mechanism if U doesn't introduce too many public attributes/methids or if you have a way of keeping track of what U is.  

However, if you want to access the functionality of U more directly and with greater confidence:  

# Scenario 2: Using a TrecSubPointer

The _TrecSubPointer<T, U>_ has a counter of type T but assumes that the actual type it is holding is type U. If you need to access methods or attributes specific to U (i.e. not offered by base-class T), this type of smart pointer is for you.  

To initialize it:  

    `
    TrecSubPointer<T, U> point = TrecPointerKey::GetNewTrecSubPointer<T, U>( /* U params here */ );

    // If T has a SetSelf method
    TrecSubPointer<T, U> point = TrecPointerKey::GetNewSelfTrecSubPointer<T, U>( /* U params here */ );
    `  

You now have a pointer that gives you access to U methods/attributes  

### Switching Between TrecSubPointer and TrecPointer

    `
    // Getting a TrecPointer<T> from a TrecSubPointer<T, U> called point
    TrecPointer<T> trec = TrecPointerKey::GetTrecPointerFromSub<T, U>(point);

    // Getting a TrecSubPointer<T, U> from a TrecPointer<T>
    TrecSubPointer<T, U> point_2 = TrecPointerKey::GetTrecSubPointerFromTrec<T,U>(trec);
    `  

#### Warning: if you get a TrecSubPointer<T,U> from a TrecPointer<T>, you need to do a null check before using it. Even if the TrecPointer<T> has an object, if the type is NOT U, then the TrecSubPointer will effectively return NULL.

    `
    if(!trec.Get())
        return;
    TrecSubPointer<T, U> point_2 = TrecPointerKey::GetTrecSubPointerFromTrec<T,U>(trec);

    if(!point_2.Get())
    {
        // Error, point_2 is initialize but type is not U, so we can't use it
    }
    `  

### Switching between TrecSubPointer and TrecSubPointerSoft

    `
    // Assuming a TrecSubPointer<T, U> called sub exists and is initialized
    TrecSubPointerSoft<T, U> softSub = TrecPointerKey::GetSoftSubPointerFromSub<T, U>(sub);

    // Getting a new TrecSubPointer from the TrecSubPointerSoft
    TrecSubPointer<T, U> sub_2 = TrecPointerKey::GetSubPointerFromSoft<T, U>(softSub);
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