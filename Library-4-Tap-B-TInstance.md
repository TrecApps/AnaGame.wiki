Before your Application can be considered an Anagame application, it must create an instance of the _TInstance_ class. This object is responsible for managing all major Objects generated in Anagame, with the _TWindows_ and _EventHandlers_ being direct examples of this and (most) every other object being indirect examples.  

# Creating a TInstance

The following code example shows how _Anagame Central  creates a _TInstance_:

// AnaGame Globls
TrecPointer<TInstance> mainInstance;

    int APIENTRY wWinMain(_In_ HINSTANCE hInstance,
                     _In_opt_ HINSTANCE hPrevInstance,
                     _In_ LPWSTR    lpCmdLine,
                     _In_ int       nCmdShow)
    {
        UNREFERENCED_PARAMETER(hPrevInstance);
        UNREFERENCED_PARAMETER(lpCmdLine);

        // TODO: Place code here.

	TString tmlFile(GetDirectoryWithSlash(CentralDirectories::cd_Executable));
	tmlFile.Append(L"CentralInterface.tml");

	TString title(L"Anagame Central");
	TString winClass(L"CentralWindow");

	mainInstance = TrecPointerKey::GetNewSelfTrecPointer<TInstance>(title, winClass, WS_OVERLAPPEDWINDOW, nullptr, nCmdShow, hInstance, WndProc);

Here are the parameters used to create a _TInstance_:

1. _TString_ title: the title to give to the Window
2. _TString_ winClass: the class to tell the Windows OS to register this window as
3. _UINT_ style: flags on how to style the window
4. _HWND_ parent: the Window Handle (redundant parameter)
5. _int_ commandShow: (according to the winMain link) determines whether the main window is minimized, maximized, or shown normally
6. _HINSTANCE_ ins: the Handle of the instance provided by Windows
7. _WNDPROC_ wp pointer to the WinProc function your application sets up so that TInstance can collect messages sent by Windows

# Setting up the main window

The following code sample is a continuation of the previous code:  

    WNDCLASSEXW wcex;

    wcex.cbSize = sizeof(WNDCLASSEX);

    wcex.style          = CS_HREDRAW | CS_VREDRAW;
    wcex.lpfnWndProc    = WndProc;
    wcex.cbClsExtra     = 0;
    wcex.cbWndExtra     = 0;
    wcex.hInstance      = hInstance;
    wcex.hIcon          = LoadIcon(hInstance, MAKEINTRESOURCE(IDI_ANAGAMECENTRAL));
    wcex.hCursor        = LoadCursor(nullptr, IDC_ARROW);
    wcex.hbrBackground  = (HBRUSH)(COLOR_WINDOW+1);
    wcex.lpszMenuName   = MAKEINTRESOURCEW(IDC_ANAGAMECENTRAL);
	wcex.lpszClassName = winClass.GetConstantBuffer();
    wcex.hIconSm        = LoadIcon(wcex.hInstance, MAKEINTRESOURCE(IDI_SMALL));


	mainInstance->SetMainWindow(wcex, tmlFile, TrecPointerKey::GetNewTrecPointerAlt<EventHandler, SwitchHandler>(mainInstance));

Here, we tell the Instance the specs of our main WIndow using a _WNDCLASSEXW_ struct (Windows API), a TString, and a Handler.

1. _WNDCLASSEXW&_ wcex: structure defining the Window
2. _TString&_ file: String that holds the location of the Anaface file to present
3. _TrecPointer<EventHandler>_ eh: The Event Handler that Intercepts messages that a _TControl_ might provide and provides Handlers for these events
4: _t_window_type_ winType: enumeration telling the _TInstance_ what type of TWindow to create
  a. _t_window_type_plain_ (default, hence it's not shown in the above code) - produces a regular _TWindow_
  b. _t_window_type_ide_: Produces a Window that organizes it's drwing space into sections, allowing for multiple Page/Handlers to be held in the same Window

![Instance initialization](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Tap/Initialization.png)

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