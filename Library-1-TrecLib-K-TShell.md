_TShell_ is the class responsible for maintaining terminal sessions and providing command processing support, including the use of creating other processes and retrieving their output to print to Higher level objects in Anagame, such as Anaface's _TPromptControl_. 

# Utilizing Path Configuration

As stated in the previous page, the Path Configuration module is a means through which path configuration is made simpler than the use of the PATH variable.  

### Example problem

To illustrate how the Path Configuration module can come in handy, lets set up a scenario where it would come in handy. Suppose you have both _Python 2_ and _Python 3_ installed. You usually use _Python 2_ so your PATH variable holds the installation to that version of Python. However, you start working on a project that requires _Python 3_. You can add the path to _Python 3_ but because the path to _Python 2_ comes earlier, any calls to _python_ continues to be directed to _Python 2_.

#### Using Git Bash

1. Find _~/.bashrc_
2. Open _~/.bashrc_
3. Type the following commands into the editor

    `
    export PATH=`echo $PATH | tr ":" "\n" | grep -v "python-2" | tr "\n" ":"
    export PATH=$PATH:PATH_TO_PYTHON_3
    `
4. Save the file
5. Relaunch Git Bash

There are multiple issues I have with this procedure:

* The export commands are pretty complicated
* You have to do this in a file and then it will take affect only in new instances of Git Bash
* I'm only typing from using Git Bash. This might not work with other Bash programs and likely won't work with non-bash terminals
* If you have to go back to _Python 2_, you have to open up the file again, comment out those commands, and call _python_ in a new instance.  

#### In Anagame, using the TShell and Path Configuration

##### Set-up

Admittedly, you do have to set-up, but this should only be a one time ordeal.  

    `
    -->setpath python PATH_TO_PYTHON_2
    -->setpath python PATH_TO_PYTHON_3
    `

Once you take care of that, you only need to take care of it again in you uninstall one version or reinstall to a different path.  

##### Switching

If you're unsure of which index points to your desired path, use the _lspath_

    `
    -->lspath python
    1. PATH_TO_PYTHON_2
    2. PATH_TO_PYTHON_3
    `

When it comes to actually setting the path, simply type this command (targeting _python 3_ based off of the output above):  

    `
    -->setpath python 2
    `

And if you want to go back to using _Python 2_ (which is the first in the list), simply type:

    `
    -->setpath python 1
    `

The benefits of this approach include:  

* You only need to add a path once
* Once the command/path is registered, it takes one command to switch the Path
* The change is instant. You don't need to shut-down Anagame and launch a new instance 

### Note about setting a command path

There are two main versions of the set command:

    `
    setpath [command] [path]
    
    setpath [command] [number_index]
    `

Refer back to this code when it comes to the first version.  

    `
    -->setpath python PATH_TO_PYTHON_2
    -->setpath python PATH_TO_PYTHON_3
    `

Assuming the _python_ ommand has not been registered prior to entering these commands, the following notes apply:  

1. The first call adds *PATH_TO_PYTHON_2* as a possible path *AND* the current path as it is the first time _python_ is being added.  
2. The second call adds *PATH_TO_PYTHON_3* as a possible path but the current path remains the same. That means that _python_ will still point to *PATH_TO_PYTHON_2* rather than *PATH_TO_PYTHON_3*
3. The call doesn't count if the provided path does not refer to a real path on your computer.
4. In order to switch _python_ to *PATH_TO_PYTHON_3*, you would have to use the *setpath [command] [number_index]* like so:

    `
    -->setpath python 2
    `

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