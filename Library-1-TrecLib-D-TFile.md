_TFile_ is Anagame's dedicated File class. It is intended to support multiple encoding types and adapt to the one it thinks the given file is.  

Currently Supported encodings include:  
* Unicode-16
* Unicode-16 (little-endian)
* ASCII

Encodings that should be supported:  
* Unicode-7
* Unicode-8
* Unicode-32
* Unicode-32 (little-endian)
* Raw binary

The flags to pass when Opening a file are static UINT's in the TFile:: scope, such as _TFile::t_file_read_ . Here are all the flags available and what they mean:  
* TFile::t_file_read: Opens the file for reading - the file should already exist
* TFile::t_file_write: Opens the file for writing
* TFile::t_file_share_delete: Allows other programs to open the file and delete the file
* TFile::t_file_share_read: Allows other programs to open the file for reading
* TFile::t_file_share_write: Allows other programs to open the file for writing
* TFile::t_file_create_always: Creates a new file or, if it already exists, erases the current contents of the file
* TFile::t_file_create_new: Creates a new file or FAILS if the file already exists
* TFile::t_file_open_always: Opens a file if it exists or creates a new one of it does not
* TFile::t_file_open_existing: Opens a file if it exists or fails if it does not
* TFile::t_file_truncate_existing: Truncates a file, if it exists or fails if it does not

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