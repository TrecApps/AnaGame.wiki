The _TString_ is Anagame's dedicated String class and offers a wide variety of methods for manipulation. The encoding used is Unicode (via the WCHAR (wchar_t) character type) although an ascii c-string or an ascii-based std::string can be used to create one (and an std::string can be retrieved from a TString via the _GetRegString()_ method).  

Many manipulation methods come in the form of in-place and new-string. Take for example these methods:  

* void SetLower();
* TString GetLower();
* void SetUpper();
* TString GetUpper();

The _GetLower()_ and _GetUpper()_ methods return a copy of the TString with the modifications made while keeping the original TString unchanged. The _SetLower()_ and _SetUpper()_ methods apply in-place changes to the TString.  

Other features of the TString include:  

* The ability to split the String into multiple tokens based off of characters in a provided TString. Note: This does NOT use regular Expressions (which could be considered an issue)  

* The ability to search the string outside of quotation marks via the _int FindOutOfQuotes(const TString& subString, int start = 0)_method  

* The ability to get basic decimal numbers out of the string. Note: the return value is the error and 0 indicates success. It is also picky and currently only supports signed numbers and in clear decimal form  

* Two means of accessing the underlying String:
  * WCHAR* GetBufferCopy()const: retrieves a copy of the string. NOTE: you must call _delete[]_ when you are done with it.

  * const WCHAR* GetConstantBuffer() const: retrieves the underlying String directly, assuming you won't change the contents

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