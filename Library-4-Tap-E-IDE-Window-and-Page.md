When developing the original Anagame_Builder (not including the long dropped builder that used an MFC-Ribon), it relied upon a regular _TWindow_ and would create multiple pages, most of which had to be embedded in an _AnafaceUI_ control and was managed by a handler.  

Long story short, the code for that became complicated, the structure was complicated, and the need for a Window Specializing in partitioning drawing space between pages became clear. This is why the Tap library now provides the _TIdeWindow_ and _TIDEPage_ classes. _TIdeWindow_ extends the _TWindow_ class and is optimized to hold a series of page-handlers while providing room for a main set. _IDEPage_ extends the _Page_ class and is optimized to fit into a _TIdeWindow_.  

# TIdeWindow

The _TIdeWindow_ provides all of the functionality that the standard _TWindow_ provides and also adds these features:  

1. Partitions it's drawing space into 7 distinct regions (though currently, 3 are hidden)
2. Allows the main Handler to request a Page/Handler combo in a certain location
3. Allows the main Handler to request a built-in Page/Handler combo
4. Stores a collection of _MiniApp's_ through which Save functionality can be called
5. Holds a _TEnvironment_ that can be used to get the Directory of the current "project"

# IDEPage

The _IDEPage_ extends the conventional Page class in order to support features such as:

* Tabs in Pages (currently using the _IDEPageHolder_)
* Tabs can be transferred from _IDEPage_ to _IDEPage_
* IDEPages and shift each others borders at the User's command by having one detect that it's border was clicked and sending the right signals to the relevant _IDEPages_

### Tabs in Pages

Each IDE Page, if set as a non-dragable page, is capable of holding a set of _IDEPageHolder_s, each of which holds an _IDEPage_ that holds a _TControl_ (like the regular Pages). The holders are given a space in which they can occupy and they calculate how much space they actually need and report that back to their creator.

### Transferring Tabs and Pages

Each _IDEPageHolder_ can be held by the _TIdeWindow_ and thus the window can track when a user is dragging it and send it to a different region of the window. When that happens and the user releases the mouse button, the Window will message the old region to remove the Holder and then signal the new _IDEPage_ to add the holder which will then add it to itself and the Page held by the holder will conform to the region it is now in.

### IDEPages can shift borders

When the user clicks, the Window checks to see which page was clicked and make that page the "focusPage". Then whenever the User moved the mouse around, the "focusPage" would get that signal. If that page detected that it's border was clicked, it will attempt to move it's border and if it detects _IDEPages_ in the way, it will call upon that page to move it's appropriate borders.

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
