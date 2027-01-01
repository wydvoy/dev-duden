# Windows Frameworks

### Win32 API (Windows API)
**Meaning:** The foundational C API for Windows desktop applications, covering windows, messages, files, processes, and system services.
**Usage:** "Most of this is plain Win32 under the hood, whatever framework sits on top."
**Related:** HWND, message loop, User32, Kernel32
**Plain:** The basic set of functions Windows offers to programs written in C, for making windows, handling messages, reading files, running programs and using system services.
**Simple:** Whatever kit draws a Windows app's buttons, underneath it asks Windows the same basic requests: make a window, open a file.

### HWND
**Meaning:** A handle to a window, the core identifier for a Win32 window on a thread.
**Usage:** "Pass the HWND to EmbedChildWindow so the control renders inside our pane."
**Related:** Win32 API, window procedure, message loop
**Plain:** A handle (a number that stands for something) Windows gives each window, used by code to point at that exact window.
**Simple:** Like a coat-check ticket: show number 4072 and Windows knows exactly which window you mean.

### window procedure (WndProc)
**Meaning:** The callback function that receives messages sent to a window and decides how to handle them.
**Usage:** "The WndProc swallows WM_DESTROY and posts the quit message."
**Related:** HWND, message loop, DefWindowProc
**Plain:** A function that receives every message sent to a window, such as clicks or close requests, and decides what the window does with each.
**Simple:** Clicking the X sends a "closing" note; the window's handler reads it and asks "Save changes first?"

### message loop
**Meaning:** The per-thread loop that retrieves queued messages and dispatches them to window procedures.
**Usage:** "A blocked message loop makes the whole window look frozen."
**Related:** HWND, window procedure, GetMessage, PumpMessages
**Plain:** Each program thread (one line of work) keeps looping: take the next waiting message from its queue, then hand it to the right window to handle.
**Simple:** If the loop stops to do a long job, clicks pile up and the window shows "Not responding".

### message queue
**Meaning:** The thread-local queue holding input and system messages destined for its windows.
**Usage:** "Flooding the input thread's message queue is why clicks lagged."
**Related:** HWND, message loop, SendMessage, PostMessage
**Plain:** A waiting line, belonging to one program thread (one line of work), that holds clicks, key presses and system notices for that thread's windows until they're handled.
**Simple:** You click five times on a busy app; the clicks wait in line, then all happen at once.

### SendMessage
**Meaning:** A synchronous Win32 call that sends a message to a window and waits for its procedure to return a result.
**Usage:** "SendMessage blocks until the target thread processes it, so avoid it cross-process."
**Related:** PostMessage, message queue, cross-process
**Plain:** A Windows function that delivers a message to a window and waits until that window has handled it and sent back an answer.
**Simple:** Like phoning someone and staying on the line until they answer; if they're busy, you're stuck waiting too.

### PostMessage
**Meaning:** An asynchronous Win32 call that places a message on a queue and returns immediately.
**Usage:** "Post a message instead of calling directly, so we never deadlock the UI thread."
**Related:** SendMessage, message queue, window procedure
**Plain:** A Windows function that drops a message into a window's waiting line and returns right away without waiting for it to be handled.
**Simple:** Like posting a letter: you drop it in the mailbox and go home, no waiting for a reply.

### WinUI
**Meaning:** Microsoft's modern native UI platform built on WinRT and XAML, shipping versions 2 and 3.
**Usage:** "We rebuilt the settings page in WinUI 3 for Fluent styling and performance."
**Related:** WinRT, XAML, WPF, Fluent Design
**Plain:** Microsoft's current toolkit for building the look of native Windows apps, using a markup language called XAML to describe screens. It comes in versions 2 and 3.
**Simple:** A settings page rebuilt with the newer toolkit gets the same rounded buttons and soft panels as Windows 11's own settings.

### WinUI 3
**Meaning:** The app-local, unpackaged-or-packaged evolution of WinUI that runs on Windows App SDK instead of UWP-only.
**Usage:** "WinUI 3 lets us ship a classic installer without giving up modern controls."
**Related:** Windows App SDK, WinUI, MSIX, unpackaged app
**Plain:** The newer version of WinUI that ships inside the app itself and runs on the Windows App SDK, so apps can use modern controls with or without Store-style packaging.
**Simple:** A drawing app installs from an ordinary setup file but still shows Windows 11's modern sliders and menus.

### Windows App SDK
**Meaning:** Microsoft's NuGet-delivered framework providing modern WinUI, windowing, and lifecycle APIs for desktop apps.
**Usage:** "The Windows App SDK brings AppWindow and notifications to unpackaged apps."
**Related:** WinUI 3, AppWindow, packaged app
**Plain:** Microsoft's set of building blocks, downloaded as a NuGet package (a code library bundle), giving desktop apps modern screens, window control and start-and-stop handling.
**Simple:** An older desktop app adds one library and can suddenly show modern Windows notifications and styled windows.

### WPF (Windows Presentation Foundation)
**Meaning:** Microsoft's .NET desktop UI framework using XAML and a retained-mode rendering system with Direct3D.
**Usage:** "The legacy WPF shell still drives half the product while we migrate screens."
**Related:** XAML, .NET, WinForms, MVVM
**Plain:** Microsoft's .NET toolkit for Windows desktop apps. Screens are described in XAML, and the toolkit keeps the whole scene and draws it using the graphics card.
**Simple:** A banking app's charts and forms are laid out in a description file, and the graphics card paints them smoothly.

### XAML
**Meaning:** An XML-based declarative UI language used by WPF, UWP, and WinUI to describe interface trees and bindings.
**Usage:** "The layout lives in XAML; code-behind only handles events."
**Related:** WPF, WinUI, data binding, code-behind
**Plain:** A markup language based on XML (text with tags) that describes an app's screen layout and how parts connect to data, used by several Microsoft toolkits.
**Simple:** A text file lists "a column holding a title, a picture and an OK button", and the app shows exactly that.

### WinForms (Windows Forms)
**Meaning:** Microsoft's original .NET rapid-application framework with a designer-first, control-based model.
**Usage:** "That old WinForms tool still works because nobody dares touch it."
**Related:** WPF, .NET, designer, control
**Plain:** Microsoft's original .NET toolkit for quickly building Windows apps by dragging buttons and boxes onto a form in a visual designer.
**Simple:** You drag a button and a text box onto a gray window, double-click the button, and write what it does.

### COM (Component Object Model)
**Meaning:** Microsoft's binary interface standard enabling cross-language, in-process and out-of-process component reuse.
**Usage:** "Shell extensions and Office add-ins still expose themselves through COM."
**Related:** ActiveX, IDispatch, coclass, apartment
**Plain:** A Microsoft standard for how compiled program pieces talk to each other, so parts written in different languages can be reused inside one program or across programs.
**Simple:** A spreadsheet program uses a chart part written by another company in another language, like plugging any lamp into a standard socket.

### COM apartment
**Meaning:** A COM threading model (single-threaded (STA) or multi-threaded (MTA)) governing object access and marshalling.
**Usage:** "Creating that control on an MTA thread broke its STA apartment assumption."
**Related:** COM, STA, MTA, marshalling
**Plain:** A COM rule for threads (lines of work running at once): either one thread owns an object and calls are lined up for it, or many threads may call it at once.
**Simple:** A shop with one cashier who serves customers in turn, versus a shop where any clerk helps anyone, and customers must avoid bumping.

### STA thread (single-threaded apartment)
**Meaning:** A thread that owns STA COM objects, serializes calls to them, and usually pumps messages.
**Usage:** "All clipboard and drag-drop work must happen on the STA UI thread."
**Related:** COM apartment, MTA thread, message loop
**Plain:** A thread (one line of work) that owns certain COM objects, handles calls to them one at a time, and usually keeps processing window messages.
**Simple:** Only one librarian may hand out a rare book; everyone else's requests wait in line at that desk.

### MTA thread (multithreaded apartment)
**Meaning:** A thread where COM objects can be called concurrently and callers handle synchronization.
**Usage:** "Background workers run on MTA threads and marshal results back to the UI."
**Related:** COM apartment, STA thread, marshalling
**Plain:** A thread (one line of work) where COM objects may be called by several threads at once, so the callers must keep things from clashing.
**Simple:** A shared whiteboard anyone can write on at once; people must agree not to scribble over each other.

### WinRT (Windows Runtime)
**Meaning:** Microsoft's modern component runtime underlying UWP and WinUI, with metadata-driven, language-projected APIs.
**Usage:** "WinRT projections let C# and C++ call the same async storage API."
**Related:** COM, WinUI, UWP, projection
**Plain:** Microsoft's newer foundation for Windows app parts. Each part describes itself, so it can be used naturally from C#, C++ and other languages.
**Simple:** The same Windows "save file" feature feels natural in two different programming languages, as if written for each.

### UWP (Universal Windows Platform)
**Meaning:** Microsoft's packaged app platform for Windows 10/11 with sandboxed lifecycle and Store distribution assumptions.
**Usage:** "The UWP build was retired once WinUI 3 supported unpackaged deployment."
**Related:** WinRT, MSIX, packaged app, AppContainer
**Plain:** Microsoft's app platform for Windows 10 and 11. Apps come packaged, run in a fenced-off space, follow system rules for starting and pausing, and are expected to come from the Store.
**Simple:** A weather app from the Microsoft Store can only reach the files and features it asked permission for.

### projection (language projection)
**Meaning:** Generated bindings that expose WinRT or COM interfaces idiomatically in C#, C++, Rust, or another language.
**Usage:** "CsWinRT generates the projection so async methods look like Tasks in C#."
**Related:** WinRT, COM, interop
**Plain:** Automatically generated code that lets a programming language use a Windows component in that language's own natural style, without hand-written glue.
**Simple:** A helper booklet is made automatically, so a Spanish speaker can use an English-only machine's menu entirely in Spanish.

### registry hive
**Meaning:** A top-level registry tree such as HKEY_CURRENT_USER or HKEY_LOCAL_MACHINE storing hierarchical configuration.
**Usage:** "Per-user settings belong in the current-user hive, not machine-wide."
**Related:** registry key, HKCU, HKLM, RegSetValue
**Plain:** One of the top-level branches of the Windows registry (the system's settings database), such as current-user settings or whole-machine settings, each holding nested settings.
**Simple:** Like a filing cabinet with one drawer for your own preferences and another drawer for the whole household.

### HKCU (HKEY_CURRENT_USER)
**Meaning:** The registry hive holding settings for the signed-in user, writable without elevation.
**Usage:** "Store the remembering-window-position prefs under HKCU."
**Related:** registry hive, HKLM, per-user install
**Plain:** The Windows registry branch holding settings for the person currently signed in. Apps can change it without administrator permission.
**Simple:** Your music app remembers your volume level in your own settings drawer; your sister's account keeps her own.

### HKLM (HKEY_LOCAL_MACHINE)
**Meaning:** The registry hive holding machine-wide configuration, writable only with administrator rights.
**Usage:** "Writing to HKLM requires elevation and a UAC prompt."
**Related:** registry hive, HKCU, elevation, UAC
**Plain:** The Windows registry branch holding settings for the whole computer. Only administrators may change it.
**Simple:** Changing a setting for every user on the family computer pops up a box asking for the admin password.

### registry key
**Meaning:** A node in the registry tree containing values and subkeys, addressed by path.
**Usage:** "The file-association keys live under the Classes registry key."
**Related:** registry hive, registry value, Wow6432Node
**Plain:** A folder-like spot in the Windows registry (settings database) that holds settings and smaller nested spots, found by its path.
**Simple:** Like a labeled folder in a cabinet: "Software > Paint > Colors", holding papers and smaller folders inside.

### registry value
**Meaning:** Named data stored under a registry key, with types such as REG_SZ, REG_DWORD, and REG_EXPAND_SZ.
**Usage:** "That DWORD registry value controls whether the tray icon shows."
**Related:** registry key, REG_SZ, REG_DWORD
**Plain:** A named piece of data stored inside a registry key, with a set type such as text, a number, or text with placeholders.
**Simple:** Inside the "Paint" folder sits one card: "ShowGrid = 1", which turns on the drawing grid.

### Wow6432Node
**Meaning:** The redirected registry view where 32-bit apps on 64-bit Windows see their keys virtualized.
**Usage:** "Check Wow6432Node: the 32-bit installer wrote its keys there."
**Related:** registry key, 32-bit app, redirection
**Plain:** A separate registry area where Windows quietly sends settings written by older 32-bit apps on 64-bit Windows, so they see their own view.
**Simple:** An old game saves its high score; you look in the normal spot and find nothing, because Windows filed it in a side drawer.

### UAC (User Account Control)
**Meaning:** The Windows elevation mechanism prompting for consent or credentials before privileged operations.
**Usage:** "The installer triggers a UAC prompt because it writes to Program Files."
**Related:** HKLM, elevation, administrator manifest
**Plain:** Windows' safety check that asks you to confirm, or enter an administrator password, before a program does something that needs higher permission.
**Simple:** You start installing a game and the screen dims with a box asking "Allow this app to make changes?"

### elevation manifest
**Meaning:** An embedded application manifest declaring the requested privilege level, such as requireAdministrator.
**Usage:** "Add an elevation manifest so Windows shows the shield icon and prompts correctly."
**Related:** UAC, requestedExecutionLevel, asInvoker
**Plain:** A small description built into a program that tells Windows what permission level it needs when started, such as always running as administrator.
**Simple:** A disk-repair tool's icon shows a little shield, and every launch asks for the admin password.

### asInvoker
**Meaning:** A manifest setting requesting the caller's current token with no automatic elevation.
**Usage:** "Our app is asInvoker; only the installer elevates."
**Related:** elevation manifest, UAC, per-user install
**Plain:** A program setting that says: run with the same permissions as whoever started me, and never ask for administrator rights on my own.
**Simple:** A notes app opens with no permission pop-up; only its installer, earlier, asked for the admin password.

### Program Files
**Meaning:** The protected default install directory for 64-bit and 32-bit applications on Windows.
**Usage:** "Nothing writable at runtime belongs in Program Files."
**Related:** AppData, per-machine install, UAC
**Plain:** The protected Windows folder where installed programs live by default. Ordinary programs shouldn't save changing files there while running.
**Simple:** A game tries saving your progress next to its program files, Windows blocks it, so it saves in your own folder instead.

### AppData
**Meaning:** The per-user folder tree (Roaming and Local) holding application data and settings.
**Usage:** "Logs go to LocalAppData; roaming settings go to RoamingAppData."
**Related:** Program Files, per-user install, roaming profile
**Plain:** A hidden per-person folder in Windows where apps keep their data and settings, split into a Local part and a Roaming part.
**Simple:** Your drawing app remembers your brush size because it keeps a small settings file in your own hidden app-data folder.

### LocalAppData
**Meaning:** The per-user, machine-local AppData folder for large caches and machine-specific state.
**Usage:** "The download cache lives in LocalAppData and never roams."
**Related:** AppData, RoamingAppData, cache
**Plain:** The part of a user's app-data folder that stays on this one computer, used for big caches (saved copies) and settings tied to this machine.
**Simple:** A music app keeps downloaded songs in a folder on this laptop only; your work computer doesn't get them.

### RoamingAppData
**Meaning:** The per-user AppData folder whose contents sync across machines in a domain profile.
**Usage:** "Keep settings small and put them in RoamingAppData."
**Related:** AppData, LocalAppData, roaming profile
**Plain:** The part of a user's app-data folder that follows you to other computers on a work network, by copying its contents when you sign in.
**Simple:** You set dark mode at your office desk, sign in at a meeting-room computer, and dark mode is already on.

### Windows service
**Meaning:** A long-running background process managed by the Service Control Manager, with no interactive UI by default.
**Usage:** "The watchdog runs as a Windows service so it survives logoff."
**Related:** service control manager, session 0, autostart
**Plain:** A program that runs in the background for a long time, started and stopped by Windows' service manager, normally with no window for people to use.
**Simple:** A backup helper keeps copying your files at night, even after you sign out, with nothing on screen.

### Service Control Manager (SCM)
**Meaning:** The Windows component that starts, stops, and configures services.
**Usage:** "SCM reported error 1053 because the service missed its start deadline."
**Related:** Windows service, service account, recovery options
**Plain:** The part of Windows that starts, stops and sets up background services.
**Simple:** Like a building manager who switches the elevators and heating on and off and notes when one fails to start.

### session 0 isolation
**Meaning:** The separation keeping services out of interactive user sessions, preventing service-to-desktop UI interaction.
**Usage:** "Session 0 isolation is why the service can't pop up a dialog anymore."
**Related:** Windows service, interactive session, UI0Detect
**Plain:** Windows keeps background services in a separate session (a sign-in space) from people's desktops, so services can't show windows to the person using the computer.
**Simple:** A background printer helper tries to show a warning box, but nobody sees it; it lives in a walled-off room.

### scheduled task
**Meaning:** A Task Scheduler job that runs actions on triggers such as logon, schedule, or idle.
**Usage:** "Register a scheduled task at logon instead of a Run key for retry logic."
**Related:** Task Scheduler, autostart, trigger
**Plain:** A job set up in Windows' Task Scheduler that runs chosen actions when something triggers it, such as signing in, a set time, or the computer sitting idle.
**Simple:** Every night at two, the computer quietly starts the disk cleanup by itself.

### Task Scheduler
**Meaning:** The Windows service and API for creating time- and event-triggered jobs.
**Usage:** "Task Scheduler runs the nightly updater with highest privileges."
**Related:** scheduled task, trigger, action
**Plain:** The Windows service and set of functions for creating jobs that run at certain times or when certain events happen.
**Simple:** You set it once, and every Monday at nine the computer opens your weekly report script by itself.

### Run key
**Meaning:** The registry autostart entry under Run or RunOnce executed at user logon.
**Usage:** "The Run key autostart duplicates the tray helper on every sign-in."
**Related:** autostart, scheduled task, Startup folder
**Plain:** A Windows registry entry listing programs to start automatically when a user signs in, either every time or only once.
**Simple:** You sign in and a chat app's tray icon appears on its own, because it's on the sign-in start list.

### Startup folder
**Meaning:** The per-user or all-users folder whose shortcuts launch at logon.
**Usage:** "Dropping a shortcut in the Startup folder is the simplest autostart."
**Related:** Run key, autostart, shell folder
**Plain:** A Windows folder, for one user or everyone, where any shortcut placed inside opens its program automatically at sign-in.
**Simple:** You drop a shortcut to your to-do app into that folder, and it opens every morning when you sign in.

### UI Automation (UIA)
**Meaning:** Microsoft's accessibility and automation framework exposing elements, patterns, and events to assistive tech and tests.
**Usage:** "Our UI tests drive the app through UI Automation element patterns."
**Related:** MSAA, accessibility, Invoke pattern, test automation
**Plain:** Microsoft's framework that lets screen readers and automated tests see an app's buttons and fields, what they can do, and when they change.
**Simple:** A screen reader says "Save button" aloud, and a test program presses that same button without moving the mouse.

### MSAA (Microsoft Active Accessibility)
**Meaning:** The legacy COM-based accessibility API largely superseded by UI Automation.
**Usage:** "The old control only exposes MSAA, so screen readers miss half its state."
**Related:** UI Automation, IAccessible, accessibility
**Plain:** Microsoft's older way for screen readers to learn about an app's parts and state, mostly replaced by UI Automation.
**Simple:** An old app's checkbox is ticked, but the screen reader only says "checkbox", never whether it's ticked.

### Direct2D
**Meaning:** Microsoft's hardware-accelerated 2D graphics API used by WPF, DirectWrite apps, and custom renderers.
**Usage:** "The canvas redraw goes through Direct2D for GPU compositing."
**Related:** Direct3D, DirectWrite, rendering
**Plain:** Microsoft's 2D drawing toolkit that uses the graphics card to draw shapes, images and lines quickly.
**Simple:** A sketch app redraws thousands of brush strokes instantly as you zoom, because the graphics card does the painting.

### DirectWrite
**Meaning:** Microsoft's text-layout and rendering API paired with Direct2D.
**Usage:** "DirectWrite handles shaping and metrics for the custom editor surface."
**Related:** Direct2D, text layout, GDI
**Plain:** Microsoft's toolkit for arranging and drawing text, working alongside Direct2D.
**Simple:** In a note app, letters stay crisp, line up neatly, and wrap correctly as you resize the window.

### GDI (Graphics Device Interface)
**Meaning:** Windows' legacy 2D graphics and device API, retained for compatibility and printing.
**Usage:** "GDI rendering is slower and blurry on high-DPI, but the legacy print path needs it."
**Related:** Direct2D, DPI awareness, printing
**Plain:** Windows' older toolkit for 2D drawing and talking to devices like printers, still kept so older apps and printing keep working.
**Simple:** An old accounting app's screen looks slightly fuzzy on a sharp new monitor, but its printed invoices still come out fine.

### DPI awareness
**Meaning:** A manifest/process declaration of how an app scales or handles per-monitor dots-per-inch changes.
**Usage:** "Without per-monitor DPI awareness the window blurs when dragged across displays."
**Related:** WM_DPICHANGED, scaling, GDI
**Plain:** An app tells Windows how it handles screen sharpness (dots per inch), including whether it redraws itself correctly when moved between screens of different sharpness.
**Simple:** You drag a window from a laptop to a big monitor; one app stays crisp, another turns blurry.

### WM_DPICHANGED
**Meaning:** The window message sent when DPI changes, requiring the app to resize and re-layout.
**Usage:** "Handle WM_DPICHANGED or the toolbar stays tiny on the laptop screen."
**Related:** DPI awareness, HWND, message loop
**Plain:** A Windows message sent to a window when its screen sharpness changes, so the app must resize and rearrange its contents.
**Simple:** You move a window to a sharper screen; it gets a notice and enlarges its buttons so they're not tiny.

### AppWindow
**Meaning:** The Windows App SDK windowing abstraction replacing raw HWND management in WinUI 3.
**Usage:** "AppWindow gives us title-bar customization and presenter control."
**Related:** Windows App SDK, HWND, OverlappedPresenter
**Plain:** The Windows App SDK's tool for managing an app window, so code for WinUI 3 apps doesn't have to handle raw window handles directly.
**Simple:** With one simple setting, a music app paints its own colorful title bar instead of the plain default one.

### OverlappedPresenter
**Meaning:** An AppWindow presenter controlling border, title bar, maximization, and resizability.
**Usage:** "Set OverlappedPresenter.IsResizable to lock the utility window size."
**Related:** AppWindow, presenter, HWND
**Plain:** A setting group for an app window that controls its border, title bar, whether it can be maximized, and whether it can be resized.
**Simple:** A small calculator window has no maximize button, and dragging its edges does nothing.

### packaged app
**Meaning:** An application deployed with an MSIX package manifest declaring identity, capabilities, and extensions.
**Usage:** "As a packaged app we get clean uninstall and per-user registration."
**Related:** MSIX, unpackaged app, package identity
**Plain:** An app installed with an MSIX package, a bundle whose description file declares the app's identity, its permissions and the extra features it adds to Windows.
**Simple:** You remove a store-style app and it leaves nothing behind, because Windows knows every piece it installed.

### unpackaged app
**Meaning:** A classic desktop executable installed without MSIX package identity, using files and registry directly.
**Usage:** "The unpackaged build needs its own updater and uninstaller logic."
**Related:** packaged app, MSIX, Win32 API
**Plain:** A traditional desktop program installed without an MSIX package identity, writing its own files and registry settings directly.
**Simple:** An old game installs from a setup file and needs its own uninstaller to clean up everything it scattered around.

### AppContainer
**Meaning:** The UWP/WinRT sandbox isolating packaged apps with capability-based access to resources.
**Usage:** "AppContainer blocked the arbitrary file access the old plugin assumed."
**Related:** UWP, capability, sandbox
**Plain:** A sandbox for packaged Windows apps, keeping each app fenced in so it can only use things its declared permissions allow.
**Simple:** A photo app can open your Pictures folder, but trying to read your Documents folder is simply refused.

### capability (app capability)
**Meaning:** A declared permission such as internetClient or runFullTrust granting a packaged app access to a resource.
**Usage:** "Declare runFullTrust so the packaged desktop app can run outside the AppContainer sandbox."
**Related:** AppContainer, manifest, full trust
**Plain:** A permission a packaged Windows app declares up front, such as internet access or running with full desktop rights, granting it access to that resource.
**Simple:** A game lists "needs internet" in its package; without that line, its online scoreboard would never connect.

### .NET (dotnet)
**Meaning:** Microsoft's open-source, cross-platform developer platform: a runtime with garbage collection and JIT compilation, a large base class library, the dotnet CLI and SDK, and languages such as C#, F# and Visual Basic.
**Usage:** "Target .NET 8 so the tool runs on Linux build agents too, not just Windows."
**Related:** C# (C Sharp), CLR (Common Language Runtime), WPF, NuGet
**Plain:** A free set of programming tools and runtime from Microsoft for building apps that run on Windows, Mac and Linux.
**Simple:** Like a shared workshop and toolset where programs written in several Microsoft languages all run.

### C# (C Sharp)
**Meaning:** A statically typed, object-oriented programming language from Microsoft that runs on .NET, with garbage collection, generics, LINQ and async/await. It is used for desktop apps (WPF, WinForms, WinUI), web services and Unity games.
**Usage:** "The UI is C# and WPF, but the codec stays in C++ behind a P/Invoke layer."
**Related:** .NET (dotnet), WPF, Unity
**Plain:** A popular programming language from Microsoft used to build Windows programs, websites and games.
**Simple:** One of the main languages people write Windows apps and many video games in.

### data binding (XAML binding)
**Meaning:** A declarative link between a UI property and a data source property, such as a view model, so the UI updates when data changes and, with two-way binding, data updates when the user edits. Central to WPF, WinUI and MVVM.
**Usage:** "The label isn't updating because the view model never raises PropertyChanged for that binding."
**Related:** MVVM (Model-View-ViewModel), INotifyPropertyChanged, XAML
**Plain:** A way to connect what's on screen to the data behind it, so when one changes, the other updates automatically.
**Simple:** Like a thermostat display that always shows the current temperature without anyone updating it by hand.

### UI dispatcher (Dispatcher, DispatcherQueue)
**Meaning:** A per-thread work queue that runs callbacks on the UI thread, used to marshal work from background threads because UI objects may only be touched by the thread that created them. WPF uses Dispatcher.Invoke, WinUI DispatcherQueue.
**Usage:** "The crash is a cross-thread access; wrap the update in Dispatcher.Invoke."
**Related:** UI thread (main thread), message loop, async/await
**Plain:** A waiting line for tasks that must be done by the part of the program that draws the screen, so other parts can safely hand it updates.
**Simple:** Like passing notes to the one person allowed to write on the whiteboard instead of writing on it yourself.

### window message (WM_PAINT, WM_COMMAND)
**Meaning:** A numbered Win32 notification, such as WM_PAINT, WM_SIZE or WM_COMMAND, that Windows or other code posts or sends to a window, delivered through the message loop to the window procedure along with two parameters.
**Usage:** "The control repaints on WM_PAINT, so invalidate it instead of drawing directly."
**Related:** message loop, window procedure (WndProc), HWND
**Plain:** A small numbered note Windows sends to a program's window to tell it something happened, like "redraw yourself" or "button clicked".
**Simple:** Like a receptionist handing a window notes: "resize now", "someone clicked", "please repaint".

### console window (console host, conhost)
**Meaning:** The text-mode window that hosts command-line programs on Windows, provided by conhost or Windows Terminal, handling text buffers, input and the console API that the program uses.
**Usage:** "Double-clicking the tool flashes a console window, so build it as a GUI app."
**Related:** GUI subsystem vs console subsystem, terminal emulator, stdin/stdout, Windows Terminal
**Plain:** The black or dark text window on Windows where command-line programs show their output and read what you type.
**Simple:** Like a typewriter window: text only, line by line, no buttons or pictures.

### DataTemplate (ControlTemplate)
**Meaning:** XAML templates: a DataTemplate defines how a data object is displayed, for example each list item, while a ControlTemplate replaces a control's whole visual structure without changing its behaviour.
**Usage:** "Use a DataTemplate for the order rows and restyle the button with a ControlTemplate."
**Related:** XAML, data binding (XAML binding), ResourceDictionary (XAML resources), visual tree (logical tree)
**Plain:** Layout patterns in Windows apps: one decides how each piece of data looks on screen, the other redesigns how a control like a button looks.
**Simple:** Like a cookie cutter for each item in a list, and a new costume for a button that still works the same.

### dependency property (WPF)
**Meaning:** A property backed by the WPF/WinUI property system rather than a field, supporting data binding, styles, animation, inheritance down the element tree and change callbacks, and resolving its value by precedence.
**Usage:** "Make Header a dependency property or the binding won't work."
**Related:** data binding (XAML binding), XAML, attached property, INotifyPropertyChanged
**Plain:** A special kind of setting on screen elements in Windows apps that can be linked to data, styled and animated automatically.
**Simple:** Like a thermostat setting that a schedule, a person, or a smart app can all change, with clear rules for who wins.

### DWM (Desktop Window Manager)
**Meaning:** The Windows compositing window manager that renders every window into an off-screen surface and composes the desktop with the GPU, enabling transparency, animations, live thumbnails and Mica effects; it also exposes DwmSetWindowAttribute options.
**Usage:** "Use DwmSetWindowAttribute to get the dark title bar on Windows 11."
**Related:** compositor, Mica (Acrylic, Windows materials), vsync, client area (non-client area)
**Plain:** The part of Windows that draws all open windows together on screen, adding effects like shadows, see-through backgrounds and smooth animations.
**Simple:** Like a stage manager arranging all the painted backdrops into one final scene for the audience.

### GUI subsystem vs console subsystem
**Meaning:** A flag in a Windows executable's PE header that tells the OS whether to attach a console window at launch; console apps get one automatically, while GUI apps start without one and must allocate or attach a console explicitly.
**Usage:** "Link with the Windows subsystem so the release build doesn't pop up a console."
**Related:** PE header (COFF header), console window (console host, conhost), linker, PE format (Portable Executable)
**Plain:** A setting inside every Windows program that decides whether a black text window appears when it starts, or only the normal app window.
**Simple:** Like a shop sign that says whether customers enter through the front showroom or the back service counter.

### ICommand (command binding)
**Meaning:** The .NET interface with Execute, CanExecute and CanExecuteChanged that lets XAML buttons and menu items bind to view-model actions, automatically enabling or disabling the control based on CanExecute.
**Usage:** "Expose Save as an ICommand so the button greys out when nothing changed."
**Related:** MVVM (Model-View-ViewModel), data binding (XAML binding), RelayCommand, INotifyPropertyChanged
**Plain:** A way to link buttons in a Windows app to actions in the app's logic, including whether the button should currently be clickable.
**Simple:** Like a lift button that lights up only when the lift can actually come.

### INotifyPropertyChanged
**Meaning:** A .NET interface with a single PropertyChanged event that a class raises when a property's value changes, so data bindings in WPF, WinUI and MAUI refresh the UI.
**Usage:** "The label never updates because the view model doesn't raise PropertyChanged."
**Related:** MVVM (Model-View-ViewModel), data binding (XAML binding), ObservableCollection, dependency property (WPF)
**Plain:** A standard way for a piece of app data to announce that it has changed, so the screen showing it updates itself.
**Simple:** Like a kitchen bell that rings whenever an order is ready, so the waiter knows to pick it up.

### MAX_PATH (long path support)
**Meaning:** The traditional 260-character limit on Windows file paths in many Win32 APIs; Windows 10 and later allow longer paths when both a system policy and the app's manifest opt in, or via the \\?\ prefix.
**Usage:** "The build fails in deep node_modules folders because of MAX_PATH; enable long paths."
**Related:** Win32 API (Windows API), application manifest, UNC path, file system
**Plain:** An old Windows limit of 260 characters for a file's full location. Newer Windows can allow longer ones, but programs must ask for it.
**Simple:** Like an address form with only so many boxes: a long street name doesn't fit unless you use the extended form.

### MFC (Microsoft Foundation Classes)
**Meaning:** Microsoft's long-standing C++ class library that wraps Win32 with document/view architecture, dialogs and controls; still maintained in Visual Studio but mainly used for legacy desktop applications.
**Usage:** "That module is still MFC, so new screens get hosted in it through XAML Islands."
**Related:** Win32 API (Windows API), C++, document/view architecture, WinUI
**Plain:** An older Microsoft toolkit for building Windows programs in C++. Many long-running business programs are still built on it.
**Simple:** Like an old but sturdy house frame that many families still live in, with new rooms added on.

### NuGet
**Meaning:** The package manager for .NET, which publishes and restores libraries as .nupkg files from nuget.org or private feeds, referenced in project files via PackageReference with version resolution and a lock file option.
**Usage:** "Bump the NuGet package and run restore; the old version has the vulnerability."
**Related:** package manager, dependency, lock file, .NET
**Plain:** The system .NET developers use to download and share ready-made code libraries, so they don't have to write everything themselves.
**Simple:** Like an app store for building blocks that programmers can add to their projects.

### PerMonitorV2 (per-monitor DPI awareness v2)
**Meaning:** The most complete Windows DPI awareness mode, in which a window receives WM_DPICHANGED and rescales itself when moved between monitors of different scaling, with the OS also scaling non-client areas, dialogs and common controls.
**Usage:** "Declare PerMonitorV2 in the manifest so the window stays crisp on the 4K monitor."
**Related:** DPI awareness, WM_DPICHANGED, application manifest, high-DPI
**Plain:** A setting that lets a Windows app redraw itself sharply at the right size when you drag it between screens with different sharpness settings.
**Simple:** Like a poster that reprints itself at the right size whenever you move it to a bigger wall.

### resource script (.rc file)
**Meaning:** A text file compiled by the Windows resource compiler into a .res file and linked into an executable, defining dialogs, menus, icons, string tables, version info and manifests.
**Usage:** "Bump the FileVersion in the .rc file so the installer sees the update."
**Related:** PE format (Portable Executable), application manifest, string table, version resource
**Plain:** A text file listing a Windows program's built-in extras, such as icons, menus, dialog layouts and version numbers, that get packed into the program file.
**Simple:** Like the packing list for a product box: manual, stickers, spare parts, all sealed inside.

### SynchronizationContext
**Meaning:** The .NET abstraction that represents where code should resume, such as a UI thread; await captures it so continuations return to the UI thread, and ConfigureAwait(false) opts out for library code.
**Usage:** "The deadlock is .Result blocking the UI thread while the continuation waits for the SynchronizationContext."
**Related:** async/await, UI thread, ConfigureAwait, UI dispatcher (Dispatcher, DispatcherQueue)
**Plain:** A .NET feature that remembers which worker should continue a task after waiting, so screen updates happen in the right place.
**Simple:** Like a relay race where the baton must return to the same runner who handles the finish line.

### window class (RegisterClassEx)
**Meaning:** A Win32 registration that names a type of window and binds its window procedure, cursor, icon, background brush and styles; windows are then created from the class name with CreateWindowEx.
**Usage:** "Register a hidden window class just to receive the tray messages."
**Related:** window procedure (WndProc), Win32 API (Windows API), message loop, Spy++
**Plain:** In classic Windows programming, a template that says how a kind of window behaves and looks, from which actual windows are created.
**Simple:** Like a cake recipe registered with the bakery; every cake of that kind is made from it.

### child window (owned window)
**Meaning:** Win32 window relationships: a child window lives inside its parent's client area and is clipped to it, like a control, while an owned window is a separate top-level window that stays above its owner and minimises with it.
**Usage:** "Make the tool palette an owned window so it never falls behind the main window."
**Related:** window class (RegisterClassEx), z-order, modal dialog, Win32 API (Windows API)
**Plain:** Two ways Windows windows belong together: a child sits inside its parent, while an owned window floats separately but always stays in front of its owner.
**Simple:** Like a picture on a wall versus a sticky note on the window glass that moves with the house.

### ClearType (subpixel antialiasing)
**Meaning:** Microsoft's text rendering technique that smooths font edges by lighting the individual red, green and blue subpixels of LCD pixels, increasing horizontal sharpness; it can cause colour fringes on rotated or non-RGB screens.
**Usage:** "Text looks fringed in screenshots because ClearType renders against the subpixel layout."
**Related:** anti-aliasing, font rendering, DirectWrite, high-DPI
**Plain:** A Windows way of making text look sharper on flat screens by using the tiny red, green and blue dots inside each pixel separately.
**Simple:** Like drawing finer letters by using each tip of a three-coloured pen instead of the whole pen.

### client area (non-client area)
**Meaning:** A window's client area is the content region the app draws, while the non-client area is the frame, title bar, borders and caption buttons drawn by the system; apps customise it via WM_NCCALCSIZE and hit testing.
**Usage:** "To extend the tab strip into the title bar, shrink the non-client area in WM_NCCALCSIZE."
**Related:** DWM (Desktop Window Manager), window procedure (WndProc), custom title bar, hit testing
**Plain:** The part inside a window where the program shows its content, versus the frame and title bar around it that the system draws.
**Simple:** Like a painting versus its frame: the artist does the painting, the shop supplies the frame.

### Common Controls (comctl32 v6)
**Meaning:** The Win32 library of standard controls such as list views, tree views, progress bars and tab controls; version 6 enables themed visual styles and must be opted into with an application manifest dependency.
**Usage:** "The buttons look like Windows 95 because the manifest doesn't request comctl32 v6."
**Related:** application manifest, Win32 API (Windows API), visual styles, side-by-side assemblies (WinSxS)
**Plain:** The standard set of buttons, lists and other parts that classic Windows programs use. The modern-looking version must be asked for explicitly.
**Simple:** Like a furniture catalogue where you must tick a box to get the new design instead of the old one.

### Mica (Acrylic, Windows materials)
**Meaning:** Windows 11 backdrop materials: Mica tints a window's background with the user's desktop wallpaper for long-lived windows, while Acrylic is a translucent blur for transient surfaces like flyouts and menus.
**Usage:** "Set the backdrop to Mica so the settings window matches Windows 11."
**Related:** DWM (Desktop Window Manager), vibrancy (NSVisualEffectView), WinUI 3, Fluent Design
**Plain:** Windows 11 visual effects that let a window's background softly pick up colour from your wallpaper or blur what is behind it.
**Simple:** Like a window tinted with the colour of the room behind it, softly glowing instead of plain grey.

### owner-drawn control (custom draw)
**Meaning:** A Win32 control whose appearance the application paints itself, via the owner-draw style and WM_DRAWITEM or the NM_CUSTOMDRAW notifications, while the control still handles input and behaviour.
**Usage:** "Make the list box owner-drawn so each row can show an icon and two lines of text."
**Related:** window procedure (WndProc), Common Controls (comctl32 v6), GDI, custom control
**Plain:** A standard control, like a list, that keeps its normal behaviour but lets the program paint how it looks.
**Simple:** Like a standard shop sign frame where you paint your own picture inside.

### ResourceDictionary (XAML resources)
**Meaning:** A XAML keyed collection of shared resources such as styles, brushes, templates and converters, merged at app, page or control level and looked up by StaticResource or ThemeResource references.
**Usage:** "Move the colours into a ResourceDictionary so dark and light themes can swap them."
**Related:** XAML, DataTemplate (ControlTemplate), theme, style
**Plain:** A shared list of design settings, such as colours and styles, that every screen in a Windows app can reuse by name.
**Simple:** Like a paint chart for a house: everyone uses 'ocean blue' by name instead of mixing their own.

### routed event (WPF)
**Meaning:** A WPF/WinUI event that travels through the element tree, either bubbling up from the source to ancestors or tunnelling down via Preview events, so parent elements can handle input from their children.
**Usage:** "Handle the routed Click on the panel instead of wiring every button."
**Related:** event bubbling, visual tree (logical tree), XAML, event handler
**Plain:** An event in Windows apps that travels up or down through the nested parts of the screen, so a container can react to clicks on things inside it.
**Simple:** Like a complaint that passes from clerk to manager to director until someone handles it.

### side-by-side assemblies (WinSxS)
**Meaning:** A Windows mechanism that stores multiple versions of shared DLLs in the WinSxS store and binds each application to the versions named in its manifest, avoiding DLL conflicts between apps.
**Usage:** "The app fails with a side-by-side configuration error; the manifest references a runtime that isn't installed."
**Related:** DLL hell, application manifest, Visual C++ Redistributable (VC++ runtime, vcredist), Common Controls (comctl32 v6)
**Plain:** A Windows system that keeps several versions of the same shared files, so each program gets the version it was built for.
**Simple:** Like a library keeping several editions of a textbook so each class reads the one its teacher assigned.

### toast activator (COM activator)
**Meaning:** A COM server class registered by a Windows desktop app so that clicking a toast notification or its buttons launches or wakes the app and passes the arguments, required for unpackaged apps to handle activation.
**Usage:** "Clicks on the toast do nothing until the app registers its COM activator CLSID."
**Related:** toast notification (Windows), COM (Component Object Model), app user model ID (AUMID), MSIX
**Plain:** The piece of a Windows app that lets the system wake the app up when someone clicks one of its pop-up notifications.
**Simple:** Like a doorbell wired to the right flat, so pressing it reaches the person who sent the invitation.

### UNC path (Universal Naming Convention)
**Meaning:** The Windows syntax for network resources, \\server\share\folder\file, which addresses files on SMB shares without a mapped drive letter; many tools and some APIs handle it differently from local paths.
**Usage:** "Mapped drives aren't visible to the service, so use the UNC path instead."
**Related:** SMB, file share, MAX_PATH (long path support), network drive
**Plain:** A way of writing the address of a file on another computer in the network, starting with two backslashes and the computer's name.
**Simple:** Like writing a full postal address instead of saying 'the blue house down the road'.

### visual tree (logical tree)
**Meaning:** Two hierarchies in WPF and XAML frameworks: the logical tree mirrors the elements written in markup, while the visual tree also includes every element generated by templates and is used for rendering, hit testing and event routing.
**Usage:** "The border you can't find is in the visual tree from the ControlTemplate, not the logical tree."
**Related:** XAML, DataTemplate (ControlTemplate), routed event (WPF), hit testing
**Plain:** Two ways of looking at the nested parts of a Windows app screen: the parts the developer wrote, and every tiny piece actually drawn.
**Simple:** Like a floor plan showing rooms versus a builder's plan showing every brick and pipe.

### Win2D (Windows.UI.Composition)
**Meaning:** Windows graphics APIs: Win2D is a GPU-accelerated immediate-mode 2D drawing library over Direct2D, and the Composition visual layer is a retained tree of visuals, brushes and animations rendered by the system compositor.
**Usage:** "Draw the waveform with Win2D and animate the panel with a composition animation."
**Related:** DWM (Desktop Window Manager), Direct2D, WinUI 3, retained mode
**Plain:** Windows tools for drawing fast graphics and smooth animations using the graphics card, so apps feel fluid.
**Simple:** Like giving a sketch artist a fast digital tablet instead of paper and pencil.

### x:Bind (compiled binding)
**Meaning:** A UWP and WinUI binding markup extension that is resolved and type-checked at compile time against the page's code-behind, generating code instead of using runtime reflection, making it faster than {Binding}.
**Usage:** "Switch these to x:Bind; the typo would have been a compile error instead of a silent blank."
**Related:** data binding (XAML binding), XAML, WinUI 3, UWP (Universal Windows Platform)
**Plain:** A way of linking screen elements to data in Windows apps that is checked while building, so mistakes are caught early and it runs faster.
**Simple:** Like proofreading an invitation before printing it, instead of discovering the wrong date at the party.

### XAML Hot Reload
**Meaning:** A Visual Studio feature that applies edits to XAML in a running WPF, WinUI or .NET MAUI app without restarting it, preserving app state, so layout and style changes appear immediately.
**Usage:** "Keep the app running and tweak the margins with XAML Hot Reload."
**Related:** hot reload (live code reloading), XAML, live visual tree, debugger
**Plain:** A developer tool that shows layout changes in a running Windows app instantly, without closing and restarting it.
**Simple:** Like rearranging furniture while guests are still sitting in the room, without asking them to leave.

### C++/WinRT
**Meaning:** A header-based C++17 projection for using and writing Windows Runtime APIs in standard C++, replacing the older C++/CX extensions.
**Usage:** "Call the notification API from the native module with C++/WinRT."
**Related:** WinRT, projection, COM, Windows App SDK
**Plain:** A way to use modern Windows features from ordinary C++ code.
**Simple:** A bilingual menu that lets you order in your own language without changing the kitchen.

### CsWin32
**Meaning:** A Microsoft source generator that creates P/Invoke signatures and types for the Win32 functions you list, from official metadata. It avoids hand-copied and often wrong declarations.
**Usage:** "Add SetWindowPos to the CsWin32 list instead of copying a signature from a forum."
**Related:** P/Invoke, source generator, Win32 API, HWND
**Plain:** A tool that writes the connecting code between C# programs and Windows functions automatically.
**Simple:** Ordering a key cut from the maker's code instead of filing one by eye.

### MVVM Toolkit (CommunityToolkit.Mvvm)
**Meaning:** A lightweight .NET library whose source generators write observable properties and commands from attributes. It works across WPF, WinUI, MAUI and Avalonia.
**Usage:** "With the MVVM Toolkit this whole property is just an attribute on a partial property."
**Related:** MVVM, INotifyPropertyChanged, ICommand, source generator
**Plain:** A library that writes the repetitive code connecting a program's data to its screen.
**Simple:** A form with your address preprinted, so you fill in only what is new.

### attached property (XAML attached property)
**Meaning:** A XAML property defined by one class but set on other elements, such as Grid.Row on a button inside a Grid. It lets parents store layout data on children that know nothing about them.
**Usage:** "Set the row with the attached property, since Button has no Row of its own."
**Related:** dependency property, XAML, ResourceDictionary, attached behavior
**Plain:** A setting that one element places on another, for example telling a button which row of a grid to sit in.
**Simple:** A luggage tag: the airline adds the destination, though the suitcase was never made with one.

### value converter (IValueConverter)
**Meaning:** A small class used in XAML bindings that turns a source value into what the UI needs, such as a boolean into a visibility. In WinUI, function binding with x:Bind often makes one unnecessary.
**Usage:** "Add a value converter so an empty list hides the panel."
**Related:** data binding, x:Bind, XAML, DataTemplate
**Plain:** Code that translates stored data into something the screen can show, such as yes or no into visible or hidden.
**Simple:** A currency exchange desk between what you hold and what the shop accepts.

### VisualStateManager (visual states)
**Meaning:** A XAML feature that defines named states for a control, such as pressed or narrow, and switches properties between them. Adaptive layouts use it with window width triggers.
**Usage:** "Let the VisualStateManager collapse the side panel below 640 pixels."
**Related:** XAML, DataTemplate, foldables and large screens, media query
**Plain:** Defines how a control or page looks in each situation and switches between those looks.
**Simple:** A stage crew with fixed lighting plans for day, night and storm.

### airspace problem (HwndHost, WebView airspace)
**Meaning:** A WPF limitation where a native window embedded through HwndHost always draws over WPF content in the same area. Menus or overlays placed above an embedded browser therefore disappear behind it.
**Usage:** "The popup hides behind the browser control: classic airspace problem."
**Related:** WPF, HWND, WebView2, XAML Islands
**Plain:** When old-style content is embedded in a WPF window, nothing can be drawn on top of it.
**Simple:** A fish tank set into a wall: posters go around it, never across the glass.

### XAML Islands (DesktopWindowXamlSource)
**Meaning:** A technology for hosting modern WinUI XAML controls inside an existing Win32-based desktop window. It allows gradual modernisation without a full rewrite.
**Usage:** "Host just the new settings page with XAML Islands and leave the MFC app alone."
**Related:** WinUI 3, Windows App SDK, airspace problem, strangler fig pattern
**Plain:** Lets an older Windows program show modern-looking parts inside its existing windows.
**Simple:** Fitting a new kitchen into an old house without rebuilding the walls.

### Control.Invoke (BeginInvoke, InvokeRequired)
**Meaning:** The WinForms way to run code on the thread that owns a control. Touching a control from another thread throws a cross-thread exception under the debugger and is unsafe anywhere.
**Usage:** "Wrap the label update in Control.Invoke, because the callback runs on a worker thread."
**Related:** WinForms, UI dispatcher, SynchronizationContext, BackgroundWorker
**Plain:** Passes screen updates to the one part of the program that is allowed to change the window.
**Simple:** Only the referee may change the scoreboard, so the players pass on the score.

### BackgroundWorker
**Meaning:** An older .NET component for WinForms and WPF that runs work on a pool thread and reports progress and completion back on the UI thread. New code normally uses async and await with Task.Run instead.
**Usage:** "Replace the BackgroundWorker with async and IProgress when you touch that form."
**Related:** Control.Invoke, SynchronizationContext, async/await, progress bar
**Plain:** An older helper that lets a Windows program do long jobs without freezing its window.
**Simple:** A runner sent to the archive who calls in with updates while you keep serving.

### RegisterHotKey (Win32 global hotkey)
**Meaning:** A Win32 function that reserves a system-wide key combination and sends WM_HOTKEY when it is pressed, even while another app has focus. It fails if another program already owns the combination.
**Usage:** "RegisterHotKey returned false because the screenshot tool already owns that shortcut."
**Related:** globalShortcut, window message, Windows hook, keyboard accelerator
**Plain:** Lets a Windows program respond to a key combination even when you are using another program.
**Simple:** Booking a radio channel: once someone has it, you must pick another.

### Windows hook (SetWindowsHookEx)
**Meaning:** A Win32 mechanism for observing events such as keyboard or mouse input before they reach their target. A slow low-level hook delays input system-wide, and security tools watch for misuse.
**Usage:** "Our low-level keyboard hook does too much work, so typing lags in every app."
**Related:** RegisterHotKey, raw input, hooking, window message
**Plain:** A way for a program to see key presses or clicks before other programs do.
**Simple:** A sorting clerk who glances at every letter first: if the clerk is slow, all post is late.

### AppUserModelID (AUMID)
**Meaning:** An identifier Windows uses to group an app's windows, taskbar button, jump list and toast notifications. A mismatch between shortcut and process gives duplicate taskbar icons or missing toasts.
**Usage:** "Toasts don't show until the shortcut carries the same AppUserModelID as the process."
**Related:** toast notification, jump list, Start menu entry, package identity
**Plain:** A name tag that tells Windows which windows and notifications belong to the same program.
**Simple:** Matching luggage labels that let the airline know three bags belong to one passenger.

### HRESULT (GetLastError, Win32 error code)
**Meaning:** A 32-bit status value returned by COM and many Windows APIs, encoding success or failure, a facility and a code. Older Win32 calls instead signal failure and leave details for GetLastError.
**Usage:** "Log the HRESULT in hex, because 0x80070005 tells us it's access denied."
**Related:** COM, Win32 API, exit code, exception
**Plain:** A number Windows returns to say whether something worked and, if not, why.
**Simple:** The error code on a washing machine that you look up in the manual.

### ANSI and Unicode Win32 functions (A and W suffix)
**Meaning:** Many Win32 functions exist in two versions: names ending in A use the legacy code page and those ending in W use UTF-16. Calling the A version garbles characters outside the code page.
**Usage:** "File names with Japanese characters fail because we call CreateFileA, so use the W version."
**Related:** Win32 API, UTF-16, MAX_PATH, code page
**Plain:** Older and newer versions of the same Windows function, where only the newer handles all languages properly.
**Simple:** A typewriter with only local letters beside one that can print every alphabet.

### Restart Manager (Windows Restart Manager)
**Meaning:** A Windows API that finds which processes hold files an installer must replace, closes them and restarts them afterwards. Using it can avoid a reboot during updates.
**Usage:** "Let the Restart Manager close the running app rather than failing on a locked DLL."
**Related:** locked file, PendingFileRenameOperations, MSI, deferred restart
**Plain:** Helps an installer find and close the programs blocking an update, then start them again.
**Simple:** A road crew that asks the owners of parked cars to move, then lets them back.

### Windows ML (WinML)
**Meaning:** Microsoft's framework for running AI models locally on Windows, built on ONNX Runtime and delivered with the Windows App SDK. It uses the CPU, GPU or NPU through execution providers that Windows can supply and update.
**Usage:** "Ship the ONNX model and let Windows ML choose the NPU when there is one."
**Related:** ONNX, Windows App SDK, NPU, on-device runtimes
**Plain:** Lets Windows programs run AI on the computer itself, using the best chip available.
**Simple:** A dispatcher gives each parcel to whichever van, bike or truck is fastest that day.

### ConPTY (Windows pseudoconsole)
**Meaning:** A Windows API that lets a program host console applications through input and output pipes, translating them to terminal escape sequences. Windows Terminal and editor terminals are built on it.
**Usage:** "The embedded terminal uses ConPTY, so PowerShell and WSL both work in it."
**Related:** console window, WSL, terminal emulator, pseudo-terminal
**Plain:** Lets a modern program show and control old-style text windows inside itself.
**Simple:** A translator booth that lets an old radio play talk to a modern studio.

### .NET Framework vs modern .NET
**Meaning:** .NET Framework is the older Windows-only platform that ends at the 4.8 line and gets maintenance. Modern .NET, formerly .NET Core, is cross-platform, actively developed and can ship with the app. WPF and WinForms run on both.
**Usage:** "The plugin host is still on .NET Framework 4.8, so we can't move that part to modern .NET yet."
**Related:** CLR, self-contained deployment, WPF, Windows Forms
**Plain:** Two generations of Microsoft's base for running apps. The old one is only kept working, new features go into the new one.
**Simple:** An old building that still gets repairs, and a new one next door where all extensions happen.

### CLR (Common Language Runtime)
**Meaning:** The .NET engine that loads assemblies, compiles their intermediate language to machine code, manages memory with garbage collection and handles exceptions. .NET desktop apps on Windows run inside it.
**Usage:** "The CLR failed to start, that machine is probably missing the desktop runtime."
**Related:** JIT compilation, garbage collection, assembly, .NET runtime
**Plain:** The behind-the-scenes engine that runs apps written with Microsoft's .NET and cleans up their memory.
**Simple:** A stage manager who sets up each scene, clears away props nobody needs and handles mishaps.

### JIT compilation (.NET startup)
**Meaning:** The runtime turns each method's intermediate code into machine code the first time it is used. In desktop apps this adds to cold start time, which precompilation options such as ReadyToRun reduce.
**Usage:** "The first click is slow because of JIT compilation, the second is instant."
**Related:** ReadyToRun, CLR, Native AOT, cold start
**Plain:** The program translates parts of itself into the computer's language just before first using them. JIT means "just in time".
**Simple:** Translating a manual page the first time someone needs it: slow once, then it's ready.

### ReadyToRun (R2R)
**Meaning:** A .NET publish option that compiles assemblies to machine code ahead of time while keeping the intermediate code. Startup needs less JIT work, at the cost of larger files and a build per target platform.
**Usage:** "Publish with ReadyToRun, we trade some disk space for a faster launch."
**Related:** JIT compilation, Native AOT, publish profile
**Plain:** A way of preparing much of a program in advance, so it opens faster.
**Simple:** Pre-chopping vegetables before guests arrive: the fridge is fuller, dinner comes sooner.

### .NET MAUI (Multi-platform App UI)
**Meaning:** Microsoft's framework for building apps for Windows, macOS, Android and iOS from one C# and XAML project, using native controls. On Windows it uses WinUI and on the Mac it builds on Mac Catalyst; Linux is not officially supported.
**Usage:** "MAUI covers Windows and Mac for us, but Linux would need something else."
**Related:** WinUI, Mac Catalyst, Xamarin, XAML
**Plain:** A Microsoft toolkit for writing one app that runs on computers and phones.
**Simple:** One script performed in several theaters, each using its own stage and lights.

### Blazor Hybrid (BlazorWebView)
**Meaning:** Running Blazor's Razor components inside a BlazorWebView in a WPF, WinForms or MAUI app. The C# runs natively in the app process, not in the browser, and the webview only draws the interface.
**Usage:** "Reuse the web components through Blazor Hybrid and call the file system directly from C#."
**Related:** Blazor, WebView2, .NET MAUI, webview
**Plain:** A way to build an installed app's screens with web page techniques while the logic stays ordinary app code.
**Simple:** A web page in a picture frame inside your app, with full access to the machine behind it.

### code-behind (.xaml.cs)
**Meaning:** The C# file paired with a XAML file, sharing one partial class. It holds event handlers and view-specific logic; in MVVM apps, business logic moves to view models and code-behind stays small.
**Usage:** "Keep only the drag handling in code-behind, the save logic belongs in the view model."
**Related:** XAML, MVVM, event handler, partial class
**Plain:** The code file that sits behind a screen's layout file and reacts to what you do there.
**Simple:** The layout is the front of a vending machine; this file is the mechanism behind the buttons.

### XAML designer (WinForms designer)
**Meaning:** The visual design surface in Visual Studio for laying out windows. The XAML designer edits markup, while the WinForms designer writes C# into a .Designer.cs file that should not be edited carelessly by hand.
**Usage:** "The WinForms designer won't load the form because the constructor calls the database."
**Related:** XAML, code-behind, Visual Studio
**Plain:** A screen in the programming tool where you drag buttons and boxes into place.
**Simple:** Moving stickers around on a page, while the tool writes down each position for you.

### Visual Studio (Windows IDE)
**Meaning:** Microsoft's full development environment for Windows apps in C#, C++ and other languages, with project system, designers, debugger and profiler. It is a separate product from Visual Studio Code.
**Usage:** "Install the desktop development workload in Visual Studio and the WPF templates appear."
**Related:** MSVC, XAML designer, Windows SDK, MSBuild
**Plain:** Microsoft's big program for writing, testing and building Windows apps.
**Simple:** A fully equipped garage where you can build the car, test it and find the rattle.

### MSVC (Microsoft C++ compiler, cl.exe)
**Meaning:** Microsoft's C and C++ toolchain for Windows, with the compiler cl.exe, linker and runtime libraries. Native apps and many native add-ons for other platforms are built with it, and its runtime must be present on users' machines unless linked statically.
**Usage:** "The native module needs MSVC, install the build tools before running the package install."
**Related:** Visual Studio, Windows SDK, Visual C++ Redistributable, linker
**Plain:** The Microsoft tool that turns C++ code into Windows programs.
**Simple:** A press that turns your written design into the actual part, shaped to fit Windows.

### Windows SDK (windows.h)
**Meaning:** The headers, import libraries and tools needed to call Windows APIs, with windows.h as the main C and C++ header. Building against a newer SDK does not by itself raise the minimum Windows version you support.
**Usage:** "That constant isn't defined because we build against an older Windows SDK."
**Related:** Win32 API, MSVC, Windows build number
**Plain:** The official kit that tells programmers' tools what Windows can do. SDK means software development kit.
**Simple:** The catalog and order forms for everything Windows offers to programs.

### WinMain (wWinMain)
**Meaning:** The conventional entry point of a Windows graphical program in C or C++, receiving the instance handle, command line and show setting. wWinMain is the Unicode version. It typically creates the window and runs the message loop.
**Usage:** "Call the DPI setup at the very top of wWinMain, before any window exists."
**Related:** message loop, HINSTANCE, CreateWindowEx
**Plain:** The place where a Windows program with windows begins running.
**Simple:** The front door of the program: everything that happens starts by walking through it.

### CreateWindowEx
**Meaning:** The Win32 function that creates a window or a child control from a registered window class, with styles, extended styles, position and parent. It returns a window handle, or null on failure.
**Usage:** "CreateWindowEx returns null because the class was never registered."
**Related:** window class, HWND, window styles, DefWindowProc
**Plain:** The basic command that asks Windows to make a new window, button or text box.
**Simple:** Ordering a window frame: you state type, size and where it goes, and get back a ticket for it.

### DefWindowProc
**Meaning:** The Windows function that gives messages their default handling. A window procedure passes it every message it does not process itself, so moving, resizing and closing keep working.
**Usage:** "The title bar stopped responding because we return zero instead of calling DefWindowProc."
**Related:** window procedure, message loop, WM_CLOSE
**Plain:** The Windows fallback that takes care of everything your program doesn't want to handle itself.
**Simple:** You answer the letters you care about and hand the rest to an assistant who knows the routine.

### GetMessage (PeekMessage, DispatchMessage)
**Meaning:** The calls at the heart of a Windows message loop. GetMessage waits for the next message, PeekMessage checks without waiting, and DispatchMessage delivers it to the window's procedure.
**Usage:** "The game-style loop uses PeekMessage so it can keep rendering when no messages are waiting."
**Related:** message loop, window procedure, WM_CLOSE, UI thread
**Plain:** How a Windows program picks up its incoming events, one by one, and hands each to the right window.
**Simple:** Waiting at the mailbox for a letter, or just glancing in and getting back to work.

### WM_CLOSE (WM_DESTROY, WM_QUIT)
**Meaning:** Three stages of shutting a Windows window. WM_CLOSE asks it to close and can be refused, WM_DESTROY says it is being removed, and WM_QUIT, usually posted by PostQuitMessage, ends the message loop.
**Usage:** "The window closes but the process stays, we never call PostQuitMessage on WM_DESTROY."
**Related:** message loop, DefWindowProc, GetMessage
**Plain:** The notes Windows and a program pass around when a window is being closed and the app is ending.
**Simple:** First "may I leave?", then "I'm packing up", and finally "lock the building".

### WM_TIMER (SetTimer)
**Meaning:** SetTimer asks Windows to send a WM_TIMER message at an interval. It is a low-priority, imprecise timer handled by the message loop, fine for periodic interface updates but not for exact timing.
**Usage:** "Blink the cursor with SetTimer, but don't measure audio timing with WM_TIMER."
**Related:** message loop, DispatcherTimer, WinForms Timer
**Plain:** A simple alarm clock for a window: Windows reminds it every so often, though not to the split second.
**Simple:** A kitchen timer you only hear once you've finished the task in your hands.

### HINSTANCE (HMODULE, module handle)
**Meaning:** A value identifying an executable or DLL loaded into a process, in practice its base address. Win32 calls use it to find resources and window classes; HINSTANCE and HMODULE are interchangeable today.
**Usage:** "Load the icon from the DLL's HINSTANCE, not from the exe's."
**Related:** WinMain, LoadLibrary, window class
**Plain:** A reference number that says which loaded program file you mean.
**Simple:** The shelf mark of one book among several open on the desk, so you look up the icon in the right one.

### kernel object handle (HANDLE)
**Meaning:** An opaque value a process uses to refer to a Windows kernel object such as a file, process, thread or event. It is only meaningful in that process, carries access rights and must be closed when no longer needed.
**Usage:** "The handle count keeps climbing, something opens processes and never closes the HANDLE."
**Related:** CloseHandle, handle leak, Process Explorer
**Plain:** A ticket Windows gives a program so it can refer to something it has opened.
**Simple:** A coat check ticket: you hold the number, not the coat, and you hand it back when done.

### CloseHandle
**Meaning:** The Windows function that closes a kernel object handle. The object itself is destroyed only when all handles and references to it are gone. Forgetting the call leaks handles and can keep files locked.
**Usage:** "Call CloseHandle on both the process and thread handles after CreateProcess."
**Related:** kernel object handle, CreateProcess, handle leak
**Plain:** Telling Windows you are finished with something you opened.
**Simple:** Returning your ticket at the coat check; the coat goes only when every ticket for it is back.

### device context (HDC)
**Meaning:** The Windows GDI object that represents a drawing surface, such as a window, bitmap or printer, with its current pen, brush and font. Code gets one, draws and releases it with the matching call.
**Usage:** "We leak a GDI handle per repaint because the HDC from GetDC is never released."
**Related:** GDI, WM_PAINT, handle leak
**Plain:** The thing a Windows program draws on, together with the tools currently picked up.
**Simple:** A sheet of paper with a chosen pen and color, which could be headed for the screen or the printer.

### user32.dll
**Meaning:** The core Windows library for the user interface: windows, messages, input, menus, cursors and dialogs. Native apps link against it, and managed apps call it through P/Invoke for things the framework does not expose.
**Usage:** "Import SetForegroundWindow from user32.dll to bring the existing instance forward."
**Related:** kernel32.dll, Win32 API, DllImport, shell32.dll
**Plain:** A built-in Windows file of code that handles windows, mouse and keyboard.
**Simple:** The front-of-house team of Windows: everything you see and click goes through them.

### kernel32.dll
**Meaning:** A core Windows library exposing basic services such as processes, threads, memory, files and loading other libraries. It sits in user mode and passes much of the work on to lower layers; it is not the kernel itself.
**Usage:** "That import is from kernel32.dll, it's just the standard file and memory functions."
**Related:** user32.dll, ntdll.dll, LoadLibrary
**Plain:** A basic Windows file of code that almost every program uses for files and memory.
**Simple:** The building's utilities: water and power that every room relies on without thinking.

### shell32.dll (Windows Shell API)
**Meaning:** The Windows library behind Explorer-related features: opening files and links, known folders, file operations, tray icons and drag and drop of files.
**Usage:** "Use the shell32 known folder call to find Documents, users often redirect it."
**Related:** ShellExecute, known folders, system tray, Explorer.exe
**Plain:** The Windows file of code for desktop conveniences, such as finding your folders or putting an icon by the clock.
**Simple:** A concierge: ask where Documents is, or to open this file with the usual program.

### DLL (dynamic-link library)
**Meaning:** A Windows file of compiled code and resources that programs load at run time and that several can share. A desktop app ships its own DLLs and uses system ones, and loading them from safe locations matters for security.
**Usage:** "Ship the native DLL next to the exe, or set the search path explicitly."
**Related:** LoadLibrary, DLL not found, DllMain, DLL search order
**Plain:** A file of ready-made code that a Windows program borrows while it runs.
**Simple:** A shared toolbox: several programs take the same wrench from it instead of each carrying one.

### DLL not found (missing DLL error)
**Meaning:** The startup or load failure when Windows cannot find a required library or one of its dependencies. Common causes are a missing Visual C++ runtime, an incomplete installer or a 32-bit and 64-bit mismatch in what was shipped.
**Usage:** "Clean VM says a VCRUNTIME DLL is missing, add the redistributable to the installer."
**Related:** DLL, Visual C++ Redistributable, DLL search order, Process Monitor
**Plain:** The app won't start because a file of code it depends on is not on the computer.
**Simple:** A toy that says "batteries not included": without that extra part, nothing happens.

### DllImport (P/Invoke, LibraryImport)
**Meaning:** How C# calls functions in native libraries, known as Platform Invoke. DllImport generates the bridging at run time, and the newer LibraryImport generates it at compile time, which suits trimmed and ahead-of-time builds.
**Usage:** "Replace the DllImport with LibraryImport so it survives Native AOT."
**Related:** marshaling, user32.dll, Native AOT, source generator
**Plain:** A way for C# code to use functions from code written in other, lower-level languages.
**Simple:** A phone extension to another department: you dial the function's name and they do the work.

### marshaling (.NET interop marshalling)
**Meaning:** Converting data between .NET's managed representation and what native code expects, such as strings, structs, arrays and callbacks. A wrong declaration can corrupt memory or return garbage.
**Usage:** "The struct comes back scrambled, the marshaling layout doesn't match the C header."
**Related:** DllImport, StructLayout, COM interop, character encoding
**Plain:** Repacking information so that two kinds of code can understand each other's data.
**Simple:** Converting a recipe from cups to grams before handing it to a cook who only has a scale.

### COM interop (RCW, Marshal.ReleaseComObject)
**Meaning:** Using COM objects from .NET through a Runtime Callable Wrapper that stands in for the native object. The wrapper releases it eventually; code that needs it sooner calls Marshal.ReleaseComObject, carefully.
**Usage:** "Excel stays in Task Manager because some COM interop wrappers are still holding references."
**Related:** IUnknown, Office automation, garbage collection, marshaling
**Plain:** The bridge that lets .NET programs use older Windows components, such as parts of Office.
**Simple:** A stand-in who passes your requests to the real person, and who must hang up when the call is over.

### Office automation (Excel interop)
**Meaning:** Controlling Word, Excel or Outlook from your own program through their COM object models. It needs Office installed on that machine and is not suited to unattended server use.
**Usage:** "If all we do is write a spreadsheet, use a file library instead of Excel interop."
**Related:** COM interop, Office add-in, VBA, Open XML
**Plain:** Your program operates Word or Excel for you, like a user would, but through code.
**Simple:** A script opens Excel, fills in the monthly numbers, saves the file and closes it again.

### Office add-in (VSTO, Office JS)
**Meaning:** An extension that adds features inside Office apps. VSTO add-ins are .NET code for Windows desktop Office, while Office JS add-ins are web apps that also run on Mac and in the browser.
**Usage:** "Mac users need it too, so it has to be an Office JS add-in, not VSTO."
**Related:** Office automation, COM interop, ribbon, manifest
**Plain:** An extra tool that appears inside Word, Excel or Outlook.
**Simple:** A new button on Excel's toolbar that pulls in today's sales figures.

### ActiveX control (OCX)
**Meaning:** A COM component with its own user interface that can be embedded in host apps, often shipped as an .ocx file. Found in older business software and once in Internet Explorer pages; new projects avoid it.
**Usage:** "The legacy form depends on a 32-bit OCX, so the whole app has to stay 32-bit."
**Related:** COM, regsvr32, WebBrowser control, CLSID
**Plain:** An old style of plug-in block for Windows programs, such as a calendar or grid inside a window.
**Simple:** A built-in appliance from an old kitchen: it still works, but only fits that old cabinet.

### IUnknown (QueryInterface, AddRef, Release)
**Meaning:** The base interface of every COM object. QueryInterface asks for another interface it supports, AddRef and Release count references, and the object frees itself when the count reaches zero.
**Usage:** "Somewhere we call QueryInterface and never Release, so the object lives forever."
**Related:** COM, reference counting, IDispatch, smart pointer
**Plain:** The three basic things every Windows component of this kind can do: say what it offers, count its users and leave when nobody needs it.
**Simple:** A shared meeting room: everyone signs in and out, and the lights go off when the last one leaves.

### CLSID (GUID, class ID)
**Meaning:** A 128-bit unique identifier naming a COM class. The registry maps it to the DLL or EXE that implements it, so a program can create the object without knowing where the code lives.
**Usage:** "Class not registered means Windows found no entry for that CLSID on this machine."
**Related:** COM, Windows Registry, regsvr32, ProgID
**Plain:** A very long unique number that tells Windows which component a program wants.
**Simple:** An order number so long that no two products anywhere would share it.

### regsvr32
**Meaning:** A Windows command that registers or unregisters a COM DLL or OCX by calling its registration function, which writes the needed registry entries. Machine-wide registration needs administrator rights, and the bitness must match.
**Usage:** "Run regsvr32 from an elevated prompt, or let the installer register the OCX."
**Related:** CLSID, ActiveX control, Windows Registry
**Plain:** A command that introduces a component to Windows, so other programs can find it.
**Simple:** Adding a new plumber to the office phone list so colleagues can call them.

### IDispatch (COM automation)
**Meaning:** A COM interface that lets callers look up methods and properties by name and invoke them at run time. Scripting languages and VBA rely on it to control apps such as Excel without compile-time knowledge.
**Usage:** "The object supports IDispatch, so we can drive it from a script."
**Related:** IUnknown, COM, VBA, Office automation
**Plain:** A way for scripts to ask a Windows component to do something just by naming it.
**Simple:** Ordering by saying the dish's name, without needing to know where it is on the menu.

### OLE (Object Linking and Embedding)
**Meaning:** A COM-based technology for putting content from one app into another's document, either embedded as a copy or linked to the source file, editable with the original app. Also the basis of much Windows drag and drop.
**Usage:** "The report has an embedded OLE chart, so the reader needs Excel to edit it."
**Related:** COM, Office automation, drag and drop
**Plain:** Putting a working piece of one program, such as a spreadsheet, inside a document from another.
**Simple:** Double-click the table in your letter and the spreadsheet tools appear right there.

### C++/CLI (managed C++)
**Meaning:** Microsoft's extension of C++ that compiles to .NET and can mix managed and native code in one assembly. Mainly used as a bridge to wrap existing C++ libraries for C# apps; it targets Windows.
**Usage:** "We wrap the old C++ engine in a thin C++/CLI layer and call it from WPF."
**Related:** marshaling, DllImport, CLR, assembly
**Plain:** A special form of C++ that can talk both to older native code and to Microsoft's .NET.
**Simple:** A bilingual colleague sitting between two teams and translating in both directions.

### Registry Editor (regedit, .reg file)
**Meaning:** The Windows tool for browsing and changing the registry. A .reg file is a text export of keys and values that can be imported to apply them; back up before editing, since mistakes can break apps or Windows.
**Usage:** "Export the key to a .reg file first, then try your change in regedit."
**Related:** Windows Registry, REG_SZ and REG_DWORD, registry hive
**Plain:** A Windows tool for looking at and changing the central settings database.
**Simple:** Opening the control cupboard of a building: useful, but label things before flipping switches.

### Microsoft.Win32.Registry (registry API in .NET)
**Meaning:** The .NET classes for opening, reading, writing and deleting registry keys and values, with Registry and RegistryKey as the main types. They are Windows only, and 32-bit processes may see a redirected view.
**Usage:** "Read the install path with Registry.LocalMachine and handle the case where the key is missing."
**Related:** Windows Registry, RegistryKey, WOW64, Registry Editor
**Plain:** Ready-made C# tools for reading and saving entries in the Windows settings database.
**Simple:** Instead of opening the settings cabinet by hand, your program asks for a drawer by name.

### REG_SZ and REG_DWORD (registry value types)
**Meaning:** Two common data types of registry values: REG_SZ holds a text string and REG_DWORD a 32-bit number. Writing the wrong type can make the reading program ignore or misread a setting.
**Usage:** "The policy is ignored because you created it as REG_SZ, it has to be REG_DWORD."
**Related:** Windows Registry, Registry Editor, REG_EXPAND_SZ
**Plain:** Two kinds of entries in Windows settings: one stores words, the other stores a number.
**Simple:** A form with a text box and a number box: writing "one" where 1 belongs doesn't count.

### application manifest (app.manifest)
**Meaning:** XML embedded in or beside an exe that tells Windows how to run it: requested privilege level, DPI awareness, supported OS versions and side-by-side dependencies.
**Usage:** "Set requireAdministrator in the app manifest only if the whole app truly needs elevation."
**Related:** UAC elevation, DPI awareness, Windows build number
**Plain:** A small note attached to a program telling Windows what it needs and can handle.
**Simple:** The tag in a shirt: before washing, Windows reads how this one wants to be treated.

### integrity level (low, medium, high)
**Meaning:** A Windows security label on processes and objects that limits writing from lower to higher levels. Normal apps run at medium, elevated ones at high, and sandboxed processes such as browser renderers at low or lower.
**Usage:** "Drag and drop fails because the editor runs at high integrity and Explorer at medium."
**Related:** UAC, UIPI, least privilege, sandbox
**Plain:** A trust rank Windows gives each program, so a less trusted one can't meddle with a more trusted one.
**Simple:** Visitors may leave notes at reception but can't rewrite files in the manager's office.

### UIPI (User Interface Privilege Isolation)
**Meaning:** The Windows rule that stops a process from sending most window messages or simulated input to a window of a higher integrity level. Automation and hotkey tools fail silently against elevated apps because of it.
**Usage:** "SendInput does nothing when the target runs as administrator, that's UIPI."
**Related:** integrity level, SendInput, UAC
**Plain:** Windows stops ordinary programs from clicking or typing into programs running with administrator rights.
**Simple:** Your remote control works on your own TV, not on the one behind the locked office door.

### WPF Application class (App.xaml)
**Meaning:** The object representing a running WPF app, usually declared in App.xaml. It holds application-wide resources, startup and exit events, shutdown behavior and the DispatcherUnhandledException event.
**Usage:** "Hook DispatcherUnhandledException in App.xaml.cs and log whatever reaches it."
**Related:** XAML, code-behind, resource dictionary, Application.Run
**Plain:** The central object of a Windows app built with WPF, where startup and shared settings live.
**Simple:** The head office of the app: house rules, opening and closing time are decided there.

### WPF Window and Page
**Meaning:** A Window is a top-level frame with title bar and buttons. A Page is content shown inside a Window or Frame and reached by navigation, with back and forward history.
**Usage:** "Make the settings a Page inside the main Window rather than yet another Window."
**Related:** UserControl, XAML, navigation
**Plain:** One is a whole window of its own, the other is a screen you move to inside a window.
**Simple:** A window is the picture frame; pages are the pictures you swap inside it.

### UserControl (WPF, WinForms)
**Meaning:** A reusable piece of interface you compose from existing controls, with its own layout and code. Used to split large windows and repeat a block in several places.
**Usage:** "That address block appears in three dialogs, turn it into a UserControl."
**Related:** custom control, XAML, data binding
**Plain:** A group of screen parts bundled into one, so you can use it again.
**Simple:** A ready-assembled drawer unit: build it once, slot it into any cupboard.

### Style and Setter (WPF styles)
**Meaning:** A WPF Style is a named or type-wide set of property values applied to controls, and each Setter assigns one property. Styles can build on others and include triggers, usually in resource dictionaries.
**Usage:** "Add a Setter for Margin to the button Style instead of repeating it everywhere."
**Related:** resource dictionary, trigger, control template, XAML
**Plain:** A saved look that many buttons or boxes can share, so you change it in one place.
**Simple:** A paint recipe for all doors: edit the recipe and every door gets the new color.

### trigger (WPF DataTrigger)
**Meaning:** A rule in a WPF style or template that applies setters while a condition holds. A DataTrigger watches a bound data value, and a property Trigger watches a property of the control itself.
**Usage:** "Use a DataTrigger to turn the row red when IsOverdue is true, no code needed."
**Related:** Style and Setter, data binding, control template
**Plain:** A rule like "while this is true, look like that".
**Simple:** A warning lamp that glows while the fuel is low and goes off once you fill up.

### ObservableCollection
**Meaning:** A .NET list that raises a notification when items are added, removed or moved, so bound controls update. Changes inside an item still need that item to report them, and updates usually belong on the UI thread.
**Usage:** "The list doesn't refresh because it's a plain List, use an ObservableCollection."
**Related:** INotifyPropertyChanged, data binding, UI thread
**Plain:** A list that tells the screen whenever something is added or removed.
**Simple:** A shopping list on a shared screen: add milk and everyone sees it appear at once.

### binding error (BindingExpression path error)
**Meaning:** A WPF data binding that cannot find its source property, often from a typo or wrong DataContext. The app keeps running with an empty or default value and only writes a message to the debugger output.
**Usage:** "The label is blank, check the output window for a BindingExpression path error."
**Related:** DataContext, data binding, Live Visual Tree
**Plain:** The screen is connected to a piece of data that isn't there, and nothing loudly complains.
**Simple:** A sign wired to the wrong sensor just stays blank; only the maintenance log mentions it.

### DataContext (binding source)
**Meaning:** The object that bindings on a WPF element use by default. Child elements inherit it from their parent, so setting a view model on a window makes its properties available throughout.
**Usage:** "Inside the template the DataContext is the row item, not the window's view model."
**Related:** data binding, MVVM, binding error
**Plain:** The source of information a part of the screen reads from, passed down to everything inside it.
**Simple:** Open a customer's file on the desk, and every form on that desk is filled from that file.

### VirtualizingStackPanel
**Meaning:** A WPF panel that creates visual elements only for items in or near view, used by list controls by default. Wrapping the list in an outer ScrollViewer or changing the items panel can silently switch the benefit off.
**Usage:** "Ten thousand rows freeze the window because the outer ScrollViewer defeats the VirtualizingStackPanel."
**Related:** UI virtualization, ListBox, container recycling
**Plain:** It only builds the rows you can see, so long lists stay fast.
**Simple:** Looking at a long paper roll through a small window: only the lines in the window get written, and new ones appear as you scroll.

### Freezable (Freeze)
**Meaning:** A WPF base class for objects such as brushes and bitmaps that can be made read-only with Freeze. Frozen objects stop tracking changes, which saves work, and can be used from other threads.
**Usage:** "Freeze the bitmap on the background thread before handing it to the UI."
**Related:** UI thread, Dispatcher, brush
**Plain:** Locking a picture or color so it can't change, which makes it cheaper to use and safe to share.
**Simple:** Laminating a notice: nobody can edit it, so anyone can safely read it.

### DispatcherTimer
**Meaning:** A timer in WPF and WinUI whose Tick runs on the UI thread through the dispatcher, so it can update controls directly. Long work in Tick freezes the interface, and timing is not exact.
**Usage:** "Use a DispatcherTimer for the clock label and you skip the cross-thread exception."
**Related:** Dispatcher, UI thread, WinForms Timer
**Plain:** A repeating alarm that rings on the part of the program that draws the screen.
**Simple:** Every second the clock on screen is redrawn by the same hand that draws everything else.

### WebBrowser control (legacy IE control)
**Meaning:** The old WinForms and WPF control that embeds the Internet Explorer engine. Modern websites often break in it; WebView2, based on Microsoft Edge, is the usual replacement.
**Usage:** "The login page is blank in the WebBrowser control, switch that window to WebView2."
**Related:** WebView2, ActiveX control, webview
**Plain:** An outdated way of showing web pages inside a Windows app, using the old Internet Explorer.
**Simple:** An old TV in the app that can't receive today's channels.

### WinForms Timer
**Meaning:** The System.Windows.Forms.Timer component, which raises Tick on the UI thread through the message loop. Handy for simple periodic updates, not precise, and it stalls while the thread is busy.
**Usage:** "A WinForms Timer is enough to refresh the status bar every few seconds."
**Related:** DispatcherTimer, WM_TIMER, message loop
**Plain:** A simple repeating alarm for a Windows form that lets you update the screen safely.
**Simple:** A reminder that pops up between your tasks, so it waits if you're in the middle of something.

### SuspendLayout and ResumeLayout
**Meaning:** WinForms methods that pause a container's layout calculations while many controls or properties are changed, then apply them once. This reduces flicker and startup work.
**Usage:** "Wrap the loop that adds the checkboxes in SuspendLayout and ResumeLayout."
**Related:** layout pass, double buffering, XAML designer
**Plain:** Telling a window to stop rearranging itself until you've finished adding everything.
**Simple:** Move all the furniture in first, then arrange the room once, not after every chair.

### Application.Run
**Meaning:** The call that starts the message loop of a WinForms or WPF app on the current thread and shows the main window if one is passed. It returns when the application exits.
**Usage:** "Do the single-instance check before Application.Run, not in the form's load event."
**Related:** message loop, STAThread attribute, UI thread
**Plain:** The line that starts the app's waiting-and-reacting cycle. The program stays there until it closes.
**Simple:** Opening the shop: you stay behind the counter serving until closing time.

### STAThread attribute ([STAThread])
**Meaning:** An attribute on Main that puts the main thread into a single-threaded COM apartment. Windows UI features such as the clipboard, drag and drop and file dialogs expect this.
**Usage:** "The clipboard call throws because someone removed [STAThread] from Main."
**Related:** COM apartment, Application.Run, UI thread
**Plain:** A label that tells Windows the main part of the program handles certain features one at a time.
**Simple:** A single clerk for one desk: requests to that desk are handled in turn, never simultaneously.

### DataSet and DataTable (ADO.NET)
**Meaning:** In-memory table structures in .NET. A DataTable holds rows and columns and tracks changes, and a DataSet groups tables with relations. Older business apps bind them to grids and save changes back through data adapters.
**Usage:** "The grid is bound to a DataTable, so edits are tracked until we call Update on the adapter."
**Related:** ADO.NET, data binding, DataGridView, ORM
**Plain:** Copies of database tables held in the program's memory, where they can be shown and edited.
**Simple:** A photocopy of a ledger page you scribble on, then carry back to update the real book.

### ODBC (data source name, DSN)
**Meaning:** A standard interface for reaching databases through drivers. A data source name stores the connection settings on the machine, so older desktop apps refer to it by name; 32-bit and 64-bit entries are separate.
**Usage:** "The report tool is 32-bit, so create the DSN in the 32-bit ODBC administrator."
**Related:** database driver, connection string, ADO.NET
**Plain:** A common plug for connecting programs to databases. A DSN is a saved nickname for one connection.
**Simple:** A speed-dial entry: the app presses "Accounting" and ODBC knows which number to call.

### Visual Basic 6 (VB6)
**Meaning:** Microsoft's older programming language and IDE for Windows apps, no longer developed or sold. Many business tools still run on it, and teams maintain, wrap or migrate them.
**Usage:** "The warehouse program is VB6, we'll replace it screen by screen."
**Related:** VBA, ActiveX control, VB.NET, legacy code
**Plain:** An old tool for making Windows programs that many companies still depend on.
**Simple:** An old delivery truck: nobody makes it anymore, but it still does the rounds every day.

### VBA (Visual Basic for Applications)
**Meaning:** The macro language built into Office apps for automating documents and spreadsheets. Because macros can do harm, Office restricts them, especially in files from the internet.
**Usage:** "The whole monthly report lives in VBA inside one workbook, which worries me."
**Related:** macro, Office automation, Office add-in, IDispatch
**Plain:** A small programming language inside Excel and Word for automating repetitive work.
**Simple:** One button that sorts, totals and formats the sheet, instead of twenty clicks every Friday.

### Delphi (VCL, Lazarus)
**Meaning:** A development environment using Object Pascal for native desktop apps, with the VCL component library on Windows. Lazarus is a free, cross-platform alternative built on Free Pascal.
**Usage:** "That inventory tool was written in Delphi, most screens are plain VCL forms."
**Related:** Object Pascal, Free Pascal, RAD, native app
**Plain:** A tool for quickly building desktop programs by dragging parts onto windows and writing Pascal code.
**Simple:** A building kit with ready windows and buttons: snap them together, then add the behavior.

### Microsoft Access database (.mdb, .accdb)
**Meaning:** A file-based database used by Microsoft Access, with .accdb the newer format. Small office apps often rely on one; sharing it over a network by many users risks slowness and corruption.
**Usage:** "The Access database on the shared drive keeps locking up, time to move to a server database."
**Related:** ODBC, SQL Server, record locking, VBA
**Plain:** A database kept in a single file, often behind small office programs.
**Simple:** One filing box the whole office reaches into: fine for a few people, messy for many.

### Power Automate Desktop (RPA)
**Meaning:** Microsoft's tool for building desktop flows that click, type and read data across Windows apps and websites, often by recording. RPA means robotic process automation, used when systems offer no API.
**Usage:** "The old system has no API, so a desktop flow types the orders in."
**Related:** UI automation, AutoHotkey, macro recorder
**Plain:** A tool that repeats computer chores for you by operating programs like a person would.
**Simple:** Show it once how to copy invoices into the form, and it does the next hundred.

### AutoHotkey (AHK)
**Meaning:** A free Windows scripting language for custom hotkeys, text expansion and automating windows, keyboard and mouse. Scripts can be compiled to standalone executables.
**Usage:** "I have an AutoHotkey script that pastes the ticket template with one shortcut."
**Related:** global hotkey, SendInput, macro, Power Automate Desktop
**Plain:** A small scripting tool that lets you make your own keyboard shortcuts on Windows.
**Simple:** Type "brb" and it turns into "I'll be right back" by itself.

### PowerShell (desktop administration)
**Meaning:** Microsoft's shell and scripting language that works with objects, not just text. Administrators use it to install and configure desktop software, query the system and manage services; script execution policy affects what runs.
**Usage:** "Write a PowerShell script that silently installs the app and sets the registry policy."
**Related:** execution policy, WMI, silent install, Windows Terminal
**Plain:** A typed command tool for setting up and managing Windows computers automatically.
**Simple:** Instead of clicking through setup on fifty PCs, you write the steps once and run them everywhere.

### Windows Terminal
**Meaning:** Microsoft's tabbed terminal app that hosts shells such as PowerShell, Command Prompt and WSL distributions, with profiles and settings. It is the window around the shell, not a shell itself.
**Usage:** "Add a profile in Windows Terminal that opens straight in the project folder."
**Related:** PowerShell, WSL, ConPTY, command prompt
**Plain:** A modern window for typing commands on Windows, with tabs like a web browser.
**Simple:** One TV with several channels: each tab shows a different command tool.

### Task Manager (Windows)
**Meaning:** The built-in Windows tool listing processes with CPU, memory, disk and network use, and managing startup apps and services. It can end tasks and create a dump file of a hung process.
**Usage:** "When it freezes, right-click it in Task Manager and create a dump file before ending it."
**Related:** Process Explorer, dump file, startup apps
**Plain:** The Windows window that shows what is running and lets you close stuck programs.
**Simple:** One program stops responding; you find it in the list and press "End task".

### Explorer.exe (Windows Explorer, File Explorer)
**Meaning:** The Windows shell process that draws the desktop, taskbar and File Explorer windows. Shell extensions load into it, so a faulty one can crash or slow the whole desktop.
**Usage:** "Explorer.exe crashes on right-click since we installed our context menu handler."
**Related:** shell extension, taskbar, shell32.dll, context menu
**Plain:** The Windows program behind your desktop, taskbar and folder windows.
**Simple:** The stage set of Windows: if it collapses, icons and taskbar vanish until it's rebuilt.

### rundll32
**Meaning:** A Windows program that loads a DLL and calls a specially shaped exported function from it. Used by some system features and installers; because malware also abuses it, unusual command lines attract scrutiny.
**Usage:** "That control panel dialog opens through rundll32, check the command line to see which DLL."
**Related:** DLL, LoadLibrary, Process Explorer
**Plain:** A small Windows helper that runs code stored in a library file, which can't start on its own.
**Simple:** A player for a disc: the disc holds the content, the player makes it run.

### svchost.exe (service host)
**Meaning:** A Windows process that hosts services implemented as DLLs. Several instances run at once, each carrying one or a few services, so Task Manager's services view is needed to see which one is busy.
**Usage:** "One svchost is eating CPU, expand it in Task Manager to find the actual service."
**Related:** Windows service, Task Manager, service account
**Plain:** A container program that Windows uses to run its background helpers.
**Simple:** A shared office building: from outside it's one address, inside are different tenants.

### service account (LocalSystem, NetworkService)
**Meaning:** The identity a Windows service runs under, which sets its rights. LocalSystem is very powerful, NetworkService and LocalService are limited, and a service sees none of the logged-in user's drives or settings.
**Usage:** "Don't run it as LocalSystem if NetworkService has all the access it needs."
**Related:** Windows service, least privilege, virtual service account
**Plain:** The user identity a background program runs as, which decides what it is allowed to touch.
**Simple:** A night cleaner gets a badge for the rooms they clean, not the master key.

### service recovery options (restart on failure)
**Meaning:** Windows settings that say what to do when a service process ends unexpectedly, such as restart it after a delay or run a program. They can be set in the Services console or with sc.exe.
**Usage:** "Have the installer set the service to restart on failure, with a delay between attempts."
**Related:** Windows service, sc.exe, watchdog
**Plain:** Instructions for Windows on what to do if a background program crashes.
**Simple:** If the power breaker trips, someone waits a minute and switches it back on.

### Worker Service (BackgroundService)
**Meaning:** A .NET project template for long-running background apps, built around the BackgroundService class. With the Windows Services hosting package it can run as a Windows service, or as a systemd service on Linux.
**Usage:** "Start from the Worker Service template and put the polling loop in ExecuteAsync."
**Related:** Windows service, systemd, dependency injection
**Plain:** A starting point for programs that work quietly in the background with no window.
**Simple:** A night shift worker: no shop front, just steady work while others are away.

### sc.exe (New-Service)
**Meaning:** sc.exe is the Windows command for creating, configuring, starting, stopping and deleting services. New-Service is the PowerShell cmdlet for creating one. Both need administrator rights.
**Usage:** "Register it with sc.exe create, and note the space after binPath=."
**Related:** Windows service, PowerShell, service recovery options
**Plain:** Typed commands for adding and controlling Windows background programs.
**Simple:** Hiring a worker by command: name them, say where they work and tell them to start.

### WMI (Windows Management Instrumentation, CIM)
**Meaning:** Windows' management interface for querying and controlling hardware, operating system and process information through classes. PowerShell reaches it with the CIM cmdlets, such as Get-CimInstance.
**Usage:** "Get the serial number with a WMI query, via Get-CimInstance."
**Related:** PowerShell, CIM, performance counter
**Plain:** A built-in Windows question service: programs can ask about the computer's parts and state.
**Simple:** Asking the building manager "what equipment do we have and how is it doing?"

### performance counter (PerfMon)
**Meaning:** A named numeric measurement Windows or an app publishes, such as processor time or private bytes. Performance Monitor graphs and records them over time, which helps find leaks in long-running apps.
**Usage:** "Log the private bytes and handle count counters overnight in PerfMon."
**Related:** Performance Monitor, memory leak, Task Manager, ETW
**Plain:** A running number about how the computer or a program is doing, which can be charted.
**Simple:** A car's dashboard gauges, recorded all night so you can see which needle crept up.

### RawInput (WM_INPUT)
**Meaning:** A Windows API that delivers input straight from HID devices as WM_INPUT messages, without pointer acceleration, and tells which device sent it. Used for games, drawing tools and setups with several keyboards.
**Usage:** "Use RawInput if the barcode scanner must be told apart from the real keyboard."
**Related:** virtual key code, HID, SendInput, mouse acceleration
**Plain:** A way for an app to get mouse and keyboard signals unpolished, and to know which gadget sent them.
**Simple:** Two doorbells that sound alike: this tells you whether the front or the back one rang.

### SendInput (keyboard and mouse simulation)
**Meaning:** A Windows function that inserts synthetic keyboard and mouse events into the input stream, where they go to whatever has focus. It cannot reach windows of higher integrity.
**Usage:** "Our text expander uses SendInput, so make sure the right window has focus first."
**Related:** UIPI, virtual key code, AutoHotkey, UI automation
**Plain:** A way for a program to press keys and move the mouse as if a person did.
**Simple:** A ghost typist: the letters appear wherever the cursor happens to be.

### virtual key code (VK_ constant)
**Meaning:** A number Windows uses to identify a keyboard key independently of the hardware, with constants such as VK_RETURN. The character it produces still depends on the keyboard layout and modifiers.
**Usage:** "Register the hotkey with the virtual key code and show the user the localized key name."
**Related:** scan code, WM_KEYDOWN and WM_CHAR, global hotkey
**Plain:** The number Windows gives each key, so programs know which key was pressed.
**Simple:** Seat numbers in a theater: they identify the seat, not who is sitting in it.

### WM_KEYDOWN and WM_CHAR
**Meaning:** Two Windows messages for typing. WM_KEYDOWN reports that a key was pressed, as a virtual key code, and WM_CHAR delivers the character produced after layout and modifiers are applied.
**Usage:** "Handle arrows on WM_KEYDOWN, but read typed text from WM_CHAR."
**Related:** virtual key code, message loop, TranslateMessage, IME
**Plain:** One message says which key went down, the other says which letter came out.
**Simple:** Pressing the A key with Shift: first "that key is down", then "the letter is a capital A".

### GetSystemMetrics (SystemParametersInfo)
**Meaning:** Windows functions that report system sizes and user preferences, such as border widths, screen size, wheel scroll lines or animation settings. DPI-aware apps use the per-DPI variants.
**Usage:** "Don't hardcode three lines per wheel notch, ask SystemParametersInfo."
**Related:** DPI awareness, Win32 API, accessibility settings
**Plain:** Asking Windows how big things are and how the user likes them.
**Simple:** Checking how far a guest likes the chair pulled out, instead of assuming.

### SetWindowPos
**Meaning:** The Win32 function that changes a window's position, size and stacking order in one call, including making it topmost. Flags say which of these to leave unchanged.
**Usage:** "Call SetWindowPos with the no-activate flag so the overlay doesn't steal focus."
**Related:** HWND, window styles, always on top, DPI awareness
**Plain:** The command that moves or resizes a window, or puts it in front.
**Simple:** Sliding a paper across the desk and deciding whether it goes on top of the pile.

### window styles (WS_OVERLAPPEDWINDOW, WS_EX)
**Meaning:** Bit flags set on a Windows window that decide its border, title bar, buttons and behavior. WS_OVERLAPPEDWINDOW is the standard main window combination, and WS_EX_ flags add extras such as topmost or tool window.
**Usage:** "Add the tool window extended style so the palette stays out of the taskbar."
**Related:** CreateWindowEx, layered window, SetWindowPos
**Plain:** Switches that decide how a window looks and acts, such as whether it can be resized.
**Simple:** Checkboxes on an order form: border yes, maximize button no, always in front yes.

### layered window (transparent window)
**Meaning:** A Windows window with the WS_EX_LAYERED style, which allows whole-window or per-pixel transparency. Used for splash screens, overlays and custom shapes; click-through needs an additional style.
**Usage:** "The drag preview is a layered window with per-pixel alpha."
**Related:** window styles, alpha blending, DirectComposition, overlay
**Plain:** A window you can see through, fully or in parts.
**Simple:** A sheet of clear film over the desk with a drawing on it: the rest shows what's below.

### message-only window (HWND_MESSAGE)
**Meaning:** A window created with HWND_MESSAGE as its parent. It is never visible and receives no broadcast messages, and exists to get messages sent or posted to it, for example from a tray or background component.
**Usage:** "Create a message-only window to receive the callbacks, no hidden form needed."
**Related:** window procedure, message loop, CreateWindowEx
**Plain:** An invisible window whose only job is to receive notes from Windows or other code.
**Simple:** A mailbox with no house behind it: it collects mail, nothing more.

### subclassing (window subclassing)
**Meaning:** Replacing or chaining a window's procedure to intercept its messages and change how a control behaves, passing the rest to the original. This is unrelated to inheriting a class in object-oriented code.
**Usage:** "Subclass the edit control to swallow Enter and forward everything else."
**Related:** window procedure, DefWindowProc, SetWindowSubclass
**Plain:** Stepping in front of a Windows control to handle some of its messages your own way.
**Simple:** An assistant opens the boss's mail first, handles a few letters and passes the rest on.

### ShellExecute (ShellExecuteEx)
**Meaning:** Windows functions that open a file, link or program the way Explorer would, using file associations. The "runas" verb requests elevation through the UAC prompt.
**Usage:** "Use ShellExecute to open the help link in the user's default browser."
**Related:** file association, UAC elevation, CreateProcess, verb
**Plain:** Asking Windows to open something with whatever program is normally used for it.
**Simple:** Handing a PDF to Windows and saying "open this"; it picks the reader.

### CreateProcess (Process.Start)
**Meaning:** CreateProcess is the Win32 function that starts a program with a command line, environment, working directory and inherited handles. Process.Start is the .NET way, which can also open documents through the shell.
**Usage:** "Quote the exe path in CreateProcess, spaces in Program Files will bite you."
**Related:** ShellExecute, job object, command-line arguments
**Plain:** The way one program starts another and decides what it is given to work with.
**Simple:** Calling in a helper and handing them instructions, a desk and a folder to work from.

### job object
**Meaning:** A Windows kernel object that groups processes so limits and actions apply to all of them. With the kill-on-close limit, child processes end when the parent's last handle to the job closes, even after a crash.
**Usage:** "Put the helper processes in a job object so they don't linger after a crash."
**Related:** CreateProcess, kernel object handle, orphan process
**Plain:** A Windows way to tie programs together so they can be limited or ended as a group.
**Simple:** A school trip on one bus: when the bus leaves, nobody is left behind at the museum.

### DllMain (loader lock)
**Meaning:** The optional entry function Windows calls when a DLL is loaded or unloaded and when threads start or stop. It runs under the loader lock, so loading libraries or waiting on threads there can deadlock.
**Usage:** "Move that initialization out of DllMain, we're deadlocking on the loader lock."
**Related:** DLL, LoadLibrary, deadlock
**Plain:** Code that runs at the very moment a library file is loaded, where only tiny tasks are safe.
**Simple:** Making a phone call while blocking the only doorway: the person you need can't get in.

### LoadLibrary (GetProcAddress)
**Meaning:** LoadLibrary loads a DLL into the process at run time, and GetProcAddress returns the address of an exported function in it. Used for plugins and optional features; specify safe, full paths.
**Usage:** "Load the newer API with GetProcAddress so the app still starts on older Windows."
**Related:** DLL, DllMain, DLL search order, plugin architecture
**Plain:** Fetching extra code while the program is already running, and finding the function wanted inside it.
**Simple:** Borrowing a tool only when the job calls for it, and managing without if it isn't there.

### WASAPI (Windows Audio Session API)
**Meaning:** The Windows low-level audio API for playing and recording streams, in shared mode through the system mixer or exclusive mode directly. Loopback mode captures what the system is playing.
**Usage:** "Record system sound with WASAPI loopback, no virtual cable needed."
**Related:** audio latency, exclusive mode, loopback capture
**Plain:** The part of Windows that programs use for detailed control over playing and recording sound.
**Simple:** A meeting recorder captures what comes out of your speakers as well as your microphone.

### Media Foundation (DirectShow)
**Meaning:** Windows frameworks for media playback, capture and conversion. Media Foundation is the newer pipeline, while DirectShow is the older filter-graph API still found in camera and legacy video software.
**Usage:** "The old capture card only has a DirectShow filter, Media Foundation doesn't see it."
**Related:** codec, webcam capture, GStreamer, WASAPI
**Plain:** Built-in Windows toolkits for handling video and sound files and cameras.
**Simple:** A production line for video: one station reads it, one decodes it, one shows it.

### Windows.Graphics.Capture
**Meaning:** A Windows API for capturing frames of a window or display, normally after the user picks it in a system picker, with a visible border indicating capture. Frames arrive as GPU textures.
**Usage:** "Switch the recorder to Windows.Graphics.Capture, the old BitBlt gives black frames."
**Related:** screen capture, Direct3D swap chain, Media Foundation
**Plain:** The modern Windows way for an app to record a window or the whole screen.
**Simple:** You choose which window to film, and a colored frame shows it's being recorded.

### DirectComposition (visual layer)
**Meaning:** A Windows API for combining bitmaps into visual trees with transforms and animation, composed by the system on the GPU. The WinUI and Windows App SDK visual layer offers similar higher-level composition.
**Usage:** "Animate it in the composition layer so it stays smooth when the UI thread is busy."
**Related:** Desktop Window Manager, Direct3D swap chain, visual layer
**Plain:** A Windows feature that stacks and moves picture layers using the graphics chip.
**Simple:** Sliding transparent cels over a background, without redrawing any of the drawings.

### Direct3D swap chain (DXGI)
**Meaning:** The set of buffers through which a window shows GPU-rendered frames: the app draws into a back buffer and presents it. DXGI manages swap chains, and resizing or a lost device must be handled.
**Usage:** "Resize the swap chain buffers when the window size changes, or the image gets stretched."
**Related:** Direct3D, DXGI, vsync, device lost
**Plain:** The way a program prepares the next picture out of sight and then shows it all at once.
**Simple:** Two whiteboards: you draw on the hidden one, then flip it to face the audience.

### WinUI Gallery (WPF Gallery)
**Meaning:** Microsoft sample apps that show controls and design patterns live, with code you can copy. WinUI Gallery covers WinUI 3, and WPF Gallery shows WPF controls.
**Usage:** "Open WinUI Gallery and see how the navigation view behaves before we build ours."
**Related:** WinUI, WPF, Fluent Design, XAML
**Plain:** An app that displays the available buttons and screen parts, with the code for each.
**Simple:** A showroom of kitchen fittings where every item has its installation instructions beside it.

### Windows Template Studio (Template Studio)
**Meaning:** A Visual Studio extension with a wizard that generates a starting project for WinUI or WPF apps with chosen pages and features. Windows Template Studio is the earlier name.
**Usage:** "Generate the shell with Template Studio, then delete the pages we don't need."
**Related:** Visual Studio, WinUI, MVVM, project template
**Plain:** A step-by-step helper that creates the skeleton of a new Windows app for you.
**Simple:** Ordering a prefab house frame: pick the rooms, then do the interior yourself.

### Insider build (Windows Insider Program)
**Meaning:** A preview version of Windows released to program members before general availability. Developers test upcoming changes on one to catch breakage early, ideally on a spare machine or virtual machine.
**Usage:** "The crash only happens on the Insider build, file it with Microsoft and watch the next one."
**Related:** Windows build number, virtual machine, compatibility testing
**Plain:** An early test version of Windows that people can try before everyone else gets it.
**Simple:** A dress rehearsal: you find out your costume snags before opening night.

### Windows build number (19045, 26100)
**Meaning:** The number identifying the exact Windows release, for example 19045 for Windows 10 22H2 and 26100 for Windows 11 24H2. Apps check it, or better check for the feature itself, before using newer APIs.
**Usage:** "That backdrop effect needs a newer build number, so hide the option on 19045."
**Related:** application manifest, feature detection, Windows SDK
**Plain:** A detailed version number of Windows that tells developers exactly what it can do.
**Simple:** A car's exact model code: "the red one" isn't enough to know which parts fit.

### compatibility mode (app compat shim)
**Meaning:** Windows settings and small fixes, called shims, that change what an old program sees or how some calls behave, such as reporting an earlier Windows version. It does not fix every incompatibility, especially drivers.
**Usage:** "Try Windows 7 compatibility mode; if that helps, we know it's a version check."
**Related:** application manifest, Windows build number, WOW64
**Plain:** An option that makes Windows behave like an older version so an old program will run.
**Simple:** An old visitor asks which year it is, and you give the answer they expect, so they carry on without trouble.

### WOW64
**Meaning:** The Windows subsystem that runs 32-bit programs on 64-bit Windows. It redirects certain system folders and registry keys, which explains surprising paths, and 32-bit processes cannot load 64-bit DLLs.
**Usage:** "Our 32-bit installer writes under WOW6432Node, that's WOW64 redirecting the registry."
**Related:** system32 folder, registry redirection, x86
**Plain:** The built-in layer that lets older 32-bit programs run on today's 64-bit Windows.
**Simple:** An adapter for an old plug: it fits the new socket, but the wiring goes a slightly different way.

### system32 folder (SysWOW64)
**Meaning:** The Windows folders for system libraries and tools. Despite the names, System32 holds the 64-bit files on 64-bit Windows and SysWOW64 holds the 32-bit ones, and 32-bit processes are redirected automatically.
**Usage:** "You copied the 64-bit DLL, but the 32-bit app looks in SysWOW64."
**Related:** WOW64, DLL, DLL search order
**Plain:** Two important Windows folders whose names seem the wrong way round: "32" holds the newer 64-bit files.
**Simple:** Like a room labeled "Old Archive" that actually holds this year's papers, for historical reasons.

### PRI file (resources.pri)
**Meaning:** A compiled index of resources in packaged Windows and Windows App SDK apps, mapping names to strings and files for each language, scale and theme. The build generates it, and a missing one breaks resource loading.
**Usage:** "The unpackaged build crashes on start because resources.pri wasn't copied next to the exe."
**Related:** MSIX, WinUI, localization, resw file
**Plain:** A lookup table that helps a Windows app pick the right text and pictures for your language and screen.
**Simple:** A book's index: ask for "greeting" and it points to the German or English page.

### ILSpy (dnSpy, .NET decompiler)
**Meaning:** Tools that turn compiled .NET assemblies back into readable C#. Developers use them to understand third-party behavior or recover lost source; dnSpy can also debug and edit, and its original version is no longer maintained.
**Usage:** "Open the vendor DLL in ILSpy and see what that method does with a null path."
**Related:** assembly, intermediate language, obfuscation, decompiler
**Plain:** Tools that show roughly the original code inside a finished .NET program.
**Simple:** Tasting a sauce and writing down a very close version of the recipe.

### Costura.Fody (ILMerge)
**Meaning:** Two ways to turn a .NET app with many DLLs into one file. Costura.Fody embeds the dependencies as resources and loads them at run time, while ILMerge combines assemblies into one. Modern .NET offers single-file publishing instead.
**Usage:** "The tool ships as one exe because Costura.Fody packs the dependencies inside."
**Related:** single-file publish, assembly, DLL
**Plain:** Ways to pack a program's extra files into the program itself, so users get just one file.
**Simple:** Packing all the camping gear into one backpack instead of carrying loose bags.

### assembly (.NET assembly)
**Meaning:** The unit of compiled .NET code, a DLL or EXE containing intermediate language, type metadata, version information and references to other assemblies. Not to be confused with assembly language.
**Usage:** "Two plugins want different versions of the same assembly, that's our load problem."
**Related:** CLR, NuGet package, strong naming, Global Assembly Cache
**Plain:** One packaged file of a .NET program's code, with a label saying what it is and what it needs.
**Simple:** A boxed component with a spec sheet listing its version and the other boxes it relies on.

### strong naming (strong-named assembly)
**Meaning:** Signing a .NET Framework assembly with a key so its name, version and public key form a unique identity. It helps the loader tell libraries apart and is not proof of who published it.
**Usage:** "We can't reference that library from our signed assembly unless it's strong named too."
**Related:** Global Assembly Cache, assembly, Authenticode, assembly binding redirect
**Plain:** Giving a library a full, unique name so it isn't mixed up with another. It is not a security seal.
**Simple:** Using full name and birth date to tell two people called Alex apart, which doesn't prove honesty.

### Global Assembly Cache (GAC)
**Meaning:** A machine-wide store for strong-named .NET Framework assemblies that several apps share, holding different versions side by side. Modern .NET does not use it.
**Usage:** "It works on the server only because an old copy sits in the GAC."
**Related:** strong naming, assembly, assembly binding redirect
**Plain:** A central shelf on Windows for shared code libraries used by older .NET apps.
**Simple:** A shared office bookshelf where two editions of the same manual can stand next to each other.

### assembly binding redirect
**Meaning:** An entry in a .NET Framework app's config file that tells the loader to use a particular assembly version when code asks for another. It resolves version clashes between dependencies and is not used by modern .NET.
**Usage:** "Add a binding redirect in app.config, two packages disagree on the JSON library version."
**Related:** assembly, app.config, Global Assembly Cache, NuGet
**Plain:** A note telling an older .NET app: when something asks for the old version, hand it the newer one.
**Simple:** Mail forwarding: letters to the old address are delivered to the new one.

### could not load file or assembly
**Meaning:** The .NET exception message when a required assembly is missing, has a different version than expected, or was built for the wrong architecture. Its inner details and binding logs show which one.
**Usage:** "Could not load file or assembly: check that the DLL shipped and that its version matches."
**Related:** assembly binding redirect, assembly, FileNotFoundException, BadImageFormatException
**Plain:** The app needs one of its code files and either can't find it or finds the wrong one.
**Simple:** Assembly instructions call for part B, but the box has no part B or a slightly different one.
