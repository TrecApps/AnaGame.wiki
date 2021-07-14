# Overview

The Directory Interface is a series of Functions designed to provide quick folder path generation. The functions return a _TString_ specifying the folder requested. 

Two functions are offered by the Directory Interface:  

* TString GetDirectory(CentralDirectories cd)
  Retrieves the Directory requested via the CentralDirectories enum class (values are bulleted above)  

* TString GetDirectoryWithSlash(CentralDirectories cd)
  Retireves the same path as _GetDirectory_ but slashes are added at the end.

The following folders are available (via the values for the _CentralDirectories_ enumeration):  

* cd_Executable: The location of the Native application currently running
* cd_AppData: The location of the User's AppData folder
* cd_Desktop: The location of the User's Desktop folder
* cd_Documents: The location of the User's Documents folder
* cd_Music: The location of the User's Music folder
* cd_Pictures: The location of the User's Pictures folder
* cd_Videos: The location of the User's Video folder
* cd_Downloads: The location of the User's Downloads folder
* cd_public: The location of the public home folder
* cd_public_Desktop: The location of the Public Desktop Folder
* cd_public_Documents: The location of the Public Documents Folder
* cd_public_Downloads: The location of the Public Downloads Folder
* cd_public_Music: The location of the Public Music Folder
* cd_public_pictures: The location of the Public Pictures Folder
* cd_public_videos: The location of the Public Videos Folder
* cd_User: the location of the **HOME** Directory

## Shadow Directories

For software that requires excess files to be made, but would easily clog-up the User's folders, Anagame provides _Shadow Directories_ which are folders found within *%HOME%\\AppData\\ShadowFiles* . Possible reasons for using a Shadow Directory could be:

* A compiler that creates versions of source code that have the comments filtered out.
* A video editor that stores cropped versions of photo or video files
* A Web Browser that cache's web resources

There are three functions available related to shadow directories:  

* TString GetShadowDirectory(CentralDirectories cd)
* TString GetShadowDirectoryWithSlash(CentralDirectories cd)

  These two are similar to their regular counterparts, but the directory is in Anagame's Shadow location

* TString GetShadowFilePath(TFile& f)

  This function is offered if you have an Open file in a regular Directory and wish to get the path for a Shadow Version of the file.

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
  * [TObject](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-B-TObject)
  * [TString](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-C-TString)
  * [TFile](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-D-TFile)
  * [Directory Interface](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-E-Directory-Interface)
  * [TFileShell/TDirectory](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-F-TFileShell-TDirectory)
  * [TObjectNode and TFileNode](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-G-TObjectNode-(and-TFileNode))
  * [Containers](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-H-Containers)
  * [Configuration](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-I-Configuration)
  * [Path Configuration](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-J-Path-Configuration)
  * [TShell](https://github.com/TrecApps/AnaGame/wiki/Library-1-TrecLib-K-TShell)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)