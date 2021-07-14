# Overview
For this page, we'll only focus on the basic TrecPointer<T>.

To create a new object, you would use the TrecPointerKey, which is a utility class that provides factory methods.

Suppose we have this class:  

    `
    class ExampleClass
    {
    public:
        ExampleClass(int i, char c);
    /// Code for the rest of the class
    
    };
    `  

In order to get a TrecPointer to a new Instance of _ExampleClass_ We would call this function:  

    `
    int i = 2;
    char c = 'c';
    TrecPointer<ExampleClass> tc_example = TrecPointerKey::GetNewTrecPointer<ExampleClass>(i, c);

    // Example of assigning TrecPointers
    TrecPointer<ExampleClass> tc_example_2 = tc_example;

    // Using the copy constructor
    TrecPointer<ExampleClass> tc_example_3(tc_example);
    `  

## No Raw Pointers?

The idea behind smart pointers is that developers should be inoculated from the inherit dangers of using raw pointers. To that end, the TrecPointer keeps the Constructor that takes in a raw pointer private (the TrecPointerKey has access).  

    `
    ExampleClass *raw_example = new ExampleClass(i, c);

    TrecPointer<ExampleClass> tc_example(raw_example); // Compile Error!

    std::shared_ptr<ExampleClass> sp_example(raw_example); // Can work!
    std::shared_ptr<ExampleClass> sp_example_2(raw_example); // DANGER!
    `  

## TrecPointerSoft

_TrecPointerSoft<T>_ is a type of smart pointer that shares a counter with the standard _TrecPointer<T>_ but does not increase or decrease the counter. The idea behind it is to avoid a circular reference that would prevent the counter from reaching zero. 

It can be compared to _std::weak_ptr_.

To get a _TrecPointerSoft<T>_ from a _TrecPointer<T>_ (and vice versa), use the TrecPointerKey:  

    `
    TrecPointer<ExampleClass> tc_example // initialize

    TrecPointerSoft<ExampleClass> tc_soft_example = TrecPointerKey::GetSoftPointerFromTrec<ExampleClass>(tc_example);

    TrecPointer<ExampleClass> tc_example_2 = TrecPointerKey::GetTrecPointerFromSoft<ExampleClass>(tc_soft_example);
    `  

## SetSelf

In Anagame, some classes provide the _SetSelf(TrecPointer<T>)_ . These classes are expected to hold a TrecSoftPointer to themselves. Here is an example of a class that provides such a method:  

    `
    // SelfExample.h
    class SelfExample
    {
    public: 
        SelfExample();
        void SetSelf(TrecPointer<SelfExample> self);
        TrecPointer<SelfExample> GetSelf();
    private:
        TrecPointerSelf<SelfExample> self;
    };

    // SelfExample.cpp
    SelfExample::SelfExample()
    {
        // Code goes here
    }

    void SelfExample::SetSelf(TrecPointer<SelfExample> self)
    {
        if(self.Get() != this) throw L"Error";
        this->self = TrecPointerKey::GetSoftPointerFromTrec<SelfExample>(self);
    }

    TrecPointer<SelfExample> SelfExample::GetSelf()
    {
        return TrecPointerKey::GetTrecPointerFromSoft<SelfExample>(self);
    }
    `  

In this scenario, it is better to use the TrecPointerKey::GetNewSelfTrecPointer<T> function as follows:  

    `
    TrecPointer<SelfExample> tc_self = TrecPointerKey::GetNewSelfTrecPointer<SelfExample>();
    `  

#### Anagame Classes with a SetSelf Method:
* TControl (Anaface)
* EventHandler (Tap)
* MiniApp (Tap)
* MiniHandler (Tap, note method is for the EventHandler super-class, not for MiniApp)
* Page (Tap)
* TInstance (Tap)
* TWindow (Tap)
* TObjectNode (TrecLib)
* ArenaModel (VideoGraphics)
* DrawingBoard (VideoGraphics)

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