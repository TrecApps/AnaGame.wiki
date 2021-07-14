Media Foundation currently does not play well with the DrawingBoard or the rest of Anagame. The closest to success thus far had bee when the video would flicker between what Anagame was drawing and what Media Foundation was drawing.

## Attempt 1 (Underway, might be abandoned soon if Attempt 2 Succeeds):

The first major attempt to rectify the issue was to create a Media Sink similar to Microsoft's [DX11VideoRenderer](https://github.com/microsoft/Windows-classic-samples/tree/master/Samples/DX11VideoRenderer). However, notable deviations from this sample include:

1. The Scheduler Class is purely an Anagame class, no COM interfaces are implemented
2. Many Media Types are not supported
3. The Presenter's _PresentFrame_ is geared towards generating Bitmaps that the Drawing Board uses to feed the Drawing Board
4. The Stream Sink attempts to convert samples into a 3D Texture object.

Currently, this attempt has not succeeded:

* The samples provided to the sink are not compatible with the _IMFDXGIBuffer_ or the _IMF2DBuffer_ interfaces
* Sometime after the _PresentFrame_ is run, Anagame tends to Freeze, with Visual Studio being unable to find the point at which the code seems to be stuck.

## Attempt 2 (Soon to be brainstormed)

Write a Presenter capable of interacting with the DrawingBoard and somehow feed it to the "Enhanced Video Renderer"


### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)
  * [Anaface Integration](https://github.com/TrecApps/AnaGame/wiki/Video-Support-2-Anaface-Integration)
  * [Attempts to mix with the Drawing Board](https://github.com/TrecApps/AnaGame/wiki/Video-Support-3-Attempts-to-mix-with-the-DrawingBoard)