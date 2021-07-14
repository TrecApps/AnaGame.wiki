# TFileShell

The TFileShell is intended to provide information about a file or Directory. The classes are written such that you access them through a TrecPointer<TFileShell>. The following code showcases how to acquire one:  

    `
    TString path(L"[some valid path]");

    TrecPointer<TFileShell> fileInfo = TFileShell::GetFileInfo(path);

    if (fileInfo.Get())
    {
         // Path was valid, do something with object
    }
    `

## TDirectory

If the TString _path_ has a path that references a folder, the _fileInfo_ pointer will hold a *TDirectory*, which extends the _TFileShell_ object to report _true_ when _IsDirectory()_ is called and to provide a list of files/folders held by the folder.  

    `
    TrecPointer<TFileShell> fileInfo = TFileShell::GetFileInfo(path_to_folder);

    if (fileInfo.Get() && fileInfo->IsDirectory())
    {
        TrecSubPointer<TFileShell, TDirectory> folderInfo = TrecPointerKey::GetTrecSubPointerFromTrec
            <TFileShell, TDirectory>(fileInfo);

        // Note: Ideally, we should do a null check on folderInfo as theoretically we might not have a TDirectory in
        //     which case the TrecSubPointer would report being null. However, this should not happen as only a 
        //     TDirectory would return true in a call to "IsDirectory"
        TDataArray<TrecPointer<TFileShell>> fileList = folderInfo->GetFileListing();

        // Browse the files within the folder
    }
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