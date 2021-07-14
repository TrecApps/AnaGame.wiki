Animations are supported in multiple libraries and are used to cause gradual changes in appearance in controls without the user causing every change. Here are some of the Anagame libraries and their contribution to the Animation framework:  

* TrecLib
  * Abstract class _Animation_ that provides an interface to controlling a specific animation
* Anaface
  * Provides specific Animation types
  * Parser creates _AnimationBuilder_'s as well as collects a list of StoryBoard names
* Tap
  * Provides the StoryBoard class
  * Provides the AnimationManager
  * Page and TWindow work together to set up Animations in a StoryBoard

![Management of Animation Resources](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Animations/1.png)

# Grouping

There are three major levels involved in managing Animations:

1. Animation: Object that has a start state and an end state. What those states are depends on the specific object type and info it was given but it is called to Update with a given float between 0.0f and 1.0f and it deduces what the current state should be

2. StoryBoard: Holds groups of Animations. The StoryBoard is responsible for creating a thread and managing it. The StoryBoard scans all of the Animations it holds and deduces the refresh rate for it's thread

3. AnimationManager: Scoped to a single Window, the manager holds a collection of StoryBoards and calls to start, pause, or resume a StoryBoard are sent through the Animation Manager 

# Animation Generation

## Anaface Parsing

1. TML File names storyboard and defines Animations
2. Parser collects StoryBoard names and Generates Builders from the attributes it collects

    ->Animation
    -|Type:Simple-Color
    -|Name:ContentChanger
    -|BeginColor:0.0,1.0,0.0,1.0
    -|Length:5000
    -|RefreshRate:400

3. TControls, when in the _onCreate_ stage, catch any Animation attribute and document the Animation and which control property is to be affected by the Animation
4. Page collects the list of StoryBoards and AnimationBuilders from the Parser

## Animation Compiling

Once a Page has set itself up and collected StoryBoards and Animation Builders, control returns to the TWindow

1. _TWindow_ calls _PrepAnimations_ on the _Page_ it just set an Anaface for, providing the _Page_ with it's _TAnimationManager_.
2. The _Page_ collects info about the Animations it needs to create as well as the Control's that called for it.
3. _Page_ generates the StoryBoards, providing them with the _TWindow_ to which the animation will work with, and adding them to the AnimationManager
4. _Page_ loops through the list of Animations it is supposed to build
  a. Animation name is collected and the corresponding AnimationBuilder is retrieved 
  b. Animation is Built
  c. Animation is provided with the TControl and/or TBrush upon which it is expected to operate
  d. If the StoryBoard for this Animation is acquired, the Animation is added to it. Otherwise, it is added to a special _begin_ StoryBoard in the _TAnimationManager_
4. StoryBoards are added to the _TAminationManager_
5. The Begin StoryBoards and Persistant StoryBoards are started

![Animation Generation](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Animations/5.png)

# Declaring an Animation

    ->Animation
    -|Type:Simple-Color
    -|Name:ContentChanger
    -|BeginColor:0.0,1.0,0.0,1.0
    -|Length:5000
    -|RefreshRate:400

Of the five attributes, four are needed for all animations:

* _Type_: the type of animation being created
* _Name_: Name of the Animation so that TControls can reference it
* _Length_: in Milliseconds, the total time the Animation is expected to run it's course
* _RefreshRate_: in Milliseconds, the maximum time to pause the animation thread between updates

the other attribute, _BeginColor_ is specific to the _Simple-Color_ animation type.  

Note: if Two animations are placed in the same StoryBoard, the Animation with the shorter (and faster refreshRate will take over and the Animation with the slower refresh rate will adopt the faster one.  

# Note about Gifs

The AnimatioParser automatically specifies a _GifRunner_ Story Board, as a Persistant storyboard. If a _TControl_ has a content object with an active _TBitmapBrush_, and that brush has multiple frames, then it will automatically register an animation for that storyboard. This is how Gif's currently work in Anagame.  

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