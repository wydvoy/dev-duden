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
