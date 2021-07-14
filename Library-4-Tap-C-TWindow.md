# Overview

The _TWindow_ is Anagame's dedicated Window class, responsible for managing Windows that are drawn. Here are some of the functions that a TWindow is responsible for:  

1. Holding an HWND to the dedicated handle
2. Holding an Animation Manager, which Manages any Animation submitted and is capable of running them
3. Holding onto core drawing resources such as _DrawingBoard_ (for regular 2D drawing) and _TWindowEngine_ (needed for 3D drawing), both of which are provided by the _VideoGraphics_ library.
4. Holding onto a Page (or series of Pages), which in turn hold _TControls_ and an _EventHandler_ to respond to specific events a _TControl_ might generate.
5. Intercepting System messages from the _TInstance_ and forwarding them to the pages it holds until one of them respodes affirmatively to them.

# Creating

_TWindow_ is intended to be created by the _TInstance_. The constructor takes in these parameters:  

1. _TString&_ name: the name of the WIndow
2. _TString&_ winClass: the name to tell Windows to use for this Window type
3. _UINT_ style: the Style of window to use
4. _HWND_ parent: the Handle to the Parent Window (if any)
5. _int_ commandShow: How to show the Window (provided in WinMain)
6. _TrecPointer<TInstance>_ ins: pointer to the _TInstance_ involved (hence why _TInstance_ has a _SetSelf_ method)

After Creating the _TWindow_ object, _TInstance_ then calls the _PrepareWindow_ method which tells Windows to Show the Window and prepares the _AnimationManager._ 

The Final Step in establishing a _TWindow_ is to call _TWindow::CompileView_, which takes the TML file location and the _EventHandler_ in order to set up an Anaface for Drawing and intercepting system messages and turning them into events for the _EventHandler_ to respond to.  

# Sub-Types

While the _TWindow_ can provide all the needs for regular applications, sometimes, specialized Window types are needed.

## TDialog

This Type is meant to serve as a simplified Window with one Page and one Handler. They are also meant to be child Windows to the main Window, not Main Windows themselves. 

The _TDialog_ has all the parameters of the parent _TWindow_ class. It also comes with an extra parameter, _TDialogMode_ **mode**, which can be the following values:  

* dialog_mode_free: Other windows could still be interacted with
* dialog_mode_soft_modal: Other Windows will not respond to user interaction, but they could still be moved around
* dialog_mode_hard_model: Other Windows will not respond to User interaction in any way as long as the _TDialog_ is active

I added the _Soft Model_ option because often times, I found myself wanting to move the main Window around but being forced to close the Dialog Box before doing so.

## TIdeWindow

The _TIdeWindow_ was written to simplify the process of writing the Anagame Builder. When using a regular _TWindow_, I had to manually create pages and somehow have special _MiniHandlers_ hold on to them. Long story short, this lead to a lot of confusing code and complicated logic - some of which will eventually be cleaned up.

Enter the _TIdeWindow_. This class uses special _IDEPages_ that organize themselves into sections within the _TIdeWindow_. From there, it was easier to figure out how to break down a Window's content into different sections, having multiple pages, each with it's own handlers.

This lead to the addition of several new features:  

1. The ability to drag certain Pages around to different sections within the Window.
2. The introduction of _MiniApp's_ that can hold different Page/Handler combinations that can communicate with each other in order to fulfill the Purpose of the _MiniApp_
3. The Ability to shift the locations of the sections around (similar to how you could shift panels around in _Intelli-J_

Bear in mind, none of these features are considered complete and areas of improvement could show up on the _issues_ section of the Github repo.

## Possible others

Currently, there are only three types of Windows:  

1. Regular _TWindow_
2. _TDialog_ (which cannot be used as a main Window
3. _TIdeWindow_ (which allows for multiple pages to be maintained in an organized fashion.

Possible Other Window types could be:

* an Advanced IDE Window - the type that could rival the complex nature of the Visual Studio Window or the Eclipse Window
* A Dedicated Desktop Window - Which could make it easier to drag content outside of the current Window

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)
  * [TInstance](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-B-TInstance)
  * [Windows](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-C-TWindow)
  * [Page/Handler Combo](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-D-Page-Handlers)
  * [IDE Windows and Pages](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-E-IDE-Window-and-Page)
  * [MiniApps](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-F-MiniApp)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)