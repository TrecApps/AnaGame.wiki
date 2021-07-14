# Problem Statement

Path Configuration is a module provided by Anagame to simplify management of the PATH configuration. As someone who uses _Git Bash_ a lot, one of the shortcomings  is being able to control command version utilizing the PATH variable. A common example would be the use of Python and how you might need both Python 2 and Python 3. You basically have to mess with the _.bashrc_ file and enter the right commands in order to get _python_ to point to one of the installations in PATH.  

# Solution

As a result, Anagame's TShell (see next section) provides a couple commands to make Path management easier and more organized. Instead of dumping all possible Command Paths into one variable that requires special manipulation to switch versions, TShell will organize paths by command and enter the current path configuration for you. If no path has been provided, then command processing might fall-back on the conventional PATH variable strategy.  

## Tasks

### Setting Paths

#### Submit a possible path

    `
    bool SubmitPossiblePath(TString& command, TString& path);
    `

This function is used to submit a possible path for a given command. If the command is not currently registered, then the new command will be set to the possible path entered here. Otherwise, the command will stick to it's current path while adding the new path to it's list of possible paths.

#### Set a path

    `
    UINT SetCurrentPath(TString& command, UINT number);
    `

This function is used to set a command by the index of possible paths held by the specific command. Note that the command has to be registered and the index cannot be out of bounds.  

### Getting the paths

#### Get the Current path

    `
    TString GetCurrentPath(TString& command);
    `

This function will return the current path of the given command, assuming it has been set.  

#### Get Possible Path

    `
    TString GetPossiblePath(TString& command, UINT number);
    `

Retrieves the Possible path held at the specified index.  The TString returned will be empty if the command does not exist or the index provided is out of bounds.  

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