TrecPointers are Anagame's means of memory management. As Anagame is a C++ project, it is up to our code to call _delete_ (or _Release()_ for COM objects such as those provided by DirectX). Most C++ project rely upon Smart Pointers to handle the calls to _delete_ and Anagame is no different.  

What differentiates Anagame from other projects is that it provides it's own Smart Pointers, the most basic type of which is the TrecPointer<T>.  

### Note: Do not attempt to mix TrecPointers with Smart Pointers outside of Anagame (such as those from the C++ Standard Library or the Boost Library). There is no way to have a TrecPointer share a counter with an std::shared_ptr, for example.  

There are multiple types of TrecPointers currently available:

* **TrecPointer<T>:** basic Smart pointer for Anagame
* **TrecPointerSoft<T>:** Smart pointer meant to share the counter with TrecPointer's but does not change the counter. This can be comparable to std::weak_ptr
* **TrecSubPointer<T, U>:** Smart pointer that is optimized for type U, which is assumed to be a sub-class of type T
* **TrecSubPointerSoft<T, U>:** Soft version of the TrecSubPointer<T,U>, meaning it does not increase or decrease the counter.
* **TrecComPointer<T>:** Used for COM objects provided by DirectX

## Before using a TrecPointer, you should perform a NULL check on it

    `
        if(trec_pointer.Get())
        {
            // We have PASSED the null chack, we can now use the trec pointer
        }
        else
        {
            // We have FAILED the null check, handle issue accordingly
        }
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