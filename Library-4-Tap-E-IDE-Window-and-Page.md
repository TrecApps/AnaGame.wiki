When developing the original Anagame_Builder (not including the long dropped builder that used an MFC-Ribon), it relied upon a regular _TWindow_ and would create multiple pages, most of which had to be embedded in an _AnafaceUI_ control and was managed by a handler.  

Long story short, the code for that became complicated, the structure was complicated, and the need for a Window Specializing in partitioning drawing space between pages became clear. This is why the Tap library now provides the _TIdeWindow_ and _TIDEPage_ classes. _TIdeWindow_ extends the _TWindow_ class and is optimized to hold a series of page-handlers while providing room for a main set. _IDEPage_ extends the _Page_ class and is optimized to fit into a _TIdeWindow_.  

