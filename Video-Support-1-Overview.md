For video support (which hasn't been fully achieved), Anagame on Windows has turned to Microsoft's Media Foundation, which is a framework that centers around a session object with a topology (pipeline featuring Media Sources, Media Sinks, and Transform nodes in between them).

Applications typically create a media session, a COM object through which the app can manage the topology. When Constructing the topology, the App should specify the Media Source and Media Sink. The media Source is a COM object that reads video/audio data from a source (whether a video file, a camera, URL stream, etc.). The Media Sink is a COM object that outputs video data to some output mechanism (whether a screen, a drawing object, or an archive file). 

Sometimes, when a Partial Topology is created, Media Foundation might see fit to add Transform Nodes between the Source Node and the Sink Node (they just convert data into a form that can be used by the node following it in the pipeline).


### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)
  * [Anaface Integration](https://github.com/TrecApps/AnaGame/wiki/Video-Support-2-Anaface-Integration)
  * [Attempts to mix with the Drawing Board](https://github.com/TrecApps/AnaGame/wiki/Video-Support-3-Attempts-to-mix-with-the-DrawingBoard)



