# Windows Frameworks

### Win32 API (Windows API)
**Meaning:** The foundational C API for Windows desktop applications, covering windows, messages, files, processes, and system services.
**Usage:** "Most of this is plain Win32 under the hood, whatever framework sits on top."
**Related:** HWND, message loop, User32, Kernel32

### HWND
**Meaning:** A handle to a window, the core identifier for a Win32 window on a thread.
**Usage:** "Pass the HWND to EmbedChildWindow so the control renders inside our pane."
**Related:** Win32 API, window procedure, message loop

### window procedure (WndProc)
**Meaning:** The callback function that receives messages sent to a window and decides how to handle them.
**Usage:** "The WndProc swallows WM_DESTROY and posts the quit message."
**Related:** HWND, message loop, DefWindowProc

### message loop
**Meaning:** The per-thread loop that retrieves queued messages and dispatches them to window procedures.
**Usage:** "A blocked message loop makes the whole window look frozen."
**Related:** HWND, window procedure, GetMessage, PumpMessages

### message queue
**Meaning:** The thread-local queue holding input and system messages destined for its windows.
**Usage:** "Flooding the input thread's message queue is why clicks lagged."
**Related:** HWND, message loop, SendMessage, PostMessage

### SendMessage
**Meaning:** A synchronous Win32 call that sends a message to a window and waits for its procedure to return a result.
**Usage:** "SendMessage blocks until the target thread processes it, so avoid it cross-process."
**Related:** PostMessage, message queue, cross-process

### PostMessage
**Meaning:** An asynchronous Win32 call that places a message on a queue and returns immediately.
**Usage:** "Post a message instead of calling directly, so we never deadlock the UI thread."
**Related:** SendMessage, message queue, window procedure

### WinUI
**Meaning:** Microsoft's modern native UI platform built on WinRT and XAML, shipping versions 2 and 3.
**Usage:** "We rebuilt the settings page in WinUI 3 for Fluent styling and performance."
**Related:** WinRT, XAML, WPF, Fluent Design

### WinUI 3
**Meaning:** The app-local, unpackaged-or-packaged evolution of WinUI that runs on Windows App SDK instead of UWP-only.
**Usage:** "WinUI 3 lets us ship a classic installer without giving up modern controls."
**Related:** Windows App SDK, WinUI, MSIX, unpackaged app

### Windows App SDK
**Meaning:** Microsoft's NuGet-delivered framework providing modern WinUI, windowing, and lifecycle APIs for desktop apps.
**Usage:** "The Windows App SDK brings AppWindow and notifications to unpackaged apps."
**Related:** WinUI 3, AppWindow, packaged app

### WPF (Windows Presentation Foundation)
**Meaning:** Microsoft's .NET desktop UI framework using XAML and a retained-mode rendering system with Direct3D.
**Usage:** "The legacy WPF shell still drives half the product while we migrate screens."
**Related:** XAML, .NET, WinForms, MVVM

### XAML
**Meaning:** An XML-based declarative UI language used by WPF, UWP, and WinUI to describe interface trees and bindings.
**Usage:** "The layout lives in XAML; code-behind only handles events."
**Related:** WPF, WinUI, data binding, code-behind

### WinForms (Windows Forms)
**Meaning:** Microsoft's original .NET rapid-application framework with a designer-first, control-based model.
**Usage:** "That old WinForms tool still works because nobody dares touch it."
**Related:** WPF, .NET, designer, control

### COM (Component Object Model)
**Meaning:** Microsoft's binary interface standard enabling cross-language, in-process and out-of-process component reuse.
**Usage:** "Shell extensions and Office add-ins still expose themselves through COM."
**Related:** ActiveX, IDispatch, coclass, apartment

### COM apartment
**Meaning:** A COM threading model (single-threaded (STA) or multi-threaded (MTA)) governing object access and marshalling.
**Usage:** "Creating that control on an MTA thread broke its STA apartment assumption."
**Related:** COM, STA, MTA, marshalling

### STA thread (single-threaded apartment)
**Meaning:** A thread that owns STA COM objects, serializes calls to them, and usually pumps messages.
**Usage:** "All clipboard and drag-drop work must happen on the STA UI thread."
**Related:** COM apartment, MTA thread, message loop

### MTA thread (multithreaded apartment)
**Meaning:** A thread where COM objects can be called concurrently and callers handle synchronization.
**Usage:** "Background workers run on MTA threads and marshal results back to the UI."
**Related:** COM apartment, STA thread, marshalling

### WinRT (Windows Runtime)
**Meaning:** Microsoft's modern component runtime underlying UWP and WinUI, with metadata-driven, language-projected APIs.
**Usage:** "WinRT projections let C# and C++ call the same async storage API."
**Related:** COM, WinUI, UWP, projection

### UWP (Universal Windows Platform)
**Meaning:** Microsoft's packaged app platform for Windows 10/11 with sandboxed lifecycle and Store distribution assumptions.
**Usage:** "The UWP build was retired once WinUI 3 supported unpackaged deployment."
**Related:** WinRT, MSIX, packaged app, AppContainer

### projection (language projection)
**Meaning:** Generated bindings that expose WinRT or COM interfaces idiomatically in C#, C++, Rust, or another language.
**Usage:** "CsWinRT generates the projection so async methods look like Tasks in C#."
**Related:** WinRT, COM, interop

### registry hive
**Meaning:** A top-level registry tree such as HKEY_CURRENT_USER or HKEY_LOCAL_MACHINE storing hierarchical configuration.
**Usage:** "Per-user settings belong in the current-user hive, not machine-wide."
**Related:** registry key, HKCU, HKLM, RegSetValue

### HKCU (HKEY_CURRENT_USER)
**Meaning:** The registry hive holding settings for the signed-in user, writable without elevation.
**Usage:** "Store the remembering-window-position prefs under HKCU."
**Related:** registry hive, HKLM, per-user install

### HKLM (HKEY_LOCAL_MACHINE)
**Meaning:** The registry hive holding machine-wide configuration, writable only with administrator rights.
**Usage:** "Writing to HKLM requires elevation and a UAC prompt."
**Related:** registry hive, HKCU, elevation, UAC

### registry key
**Meaning:** A node in the registry tree containing values and subkeys, addressed by path.
**Usage:** "The file-association keys live under the Classes registry key."
**Related:** registry hive, registry value, Wow6432Node

### registry value
**Meaning:** Named data stored under a registry key, with types such as REG_SZ, REG_DWORD, and REG_EXPAND_SZ.
**Usage:** "That DWORD registry value controls whether the tray icon shows."
**Related:** registry key, REG_SZ, REG_DWORD

### Wow6432Node
**Meaning:** The redirected registry view where 32-bit apps on 64-bit Windows see their keys virtualized.
**Usage:** "Check Wow6432Node: the 32-bit installer wrote its keys there."
**Related:** registry key, 32-bit app, redirection

### UAC (User Account Control)
**Meaning:** The Windows elevation mechanism prompting for consent or credentials before privileged operations.
**Usage:** "The installer triggers a UAC prompt because it writes to Program Files."
**Related:** HKLM, elevation, administrator manifest

### elevation manifest
**Meaning:** An embedded application manifest declaring the requested privilege level, such as requireAdministrator.
**Usage:** "Add an elevation manifest so Windows shows the shield icon and prompts correctly."
**Related:** UAC, requestedExecutionLevel, asInvoker

### asInvoker
**Meaning:** A manifest setting requesting the caller's current token with no automatic elevation.
**Usage:** "Our app is asInvoker; only the installer elevates."
**Related:** elevation manifest, UAC, per-user install

### Program Files
**Meaning:** The protected default install directory for 64-bit and 32-bit applications on Windows.
**Usage:** "Nothing writable at runtime belongs in Program Files."
**Related:** AppData, per-machine install, UAC

### AppData
**Meaning:** The per-user folder tree (Roaming and Local) holding application data and settings.
**Usage:** "Logs go to LocalAppData; roaming settings go to RoamingAppData."
**Related:** Program Files, per-user install, roaming profile

### LocalAppData
**Meaning:** The per-user, machine-local AppData folder for large caches and machine-specific state.
**Usage:** "The download cache lives in LocalAppData and never roams."
**Related:** AppData, RoamingAppData, cache

### RoamingAppData
**Meaning:** The per-user AppData folder whose contents sync across machines in a domain profile.
**Usage:** "Keep settings small and put them in RoamingAppData."
**Related:** AppData, LocalAppData, roaming profile

### Windows service
**Meaning:** A long-running background process managed by the Service Control Manager, with no interactive UI by default.
**Usage:** "The watchdog runs as a Windows service so it survives logoff."
**Related:** service control manager, session 0, autostart

### Service Control Manager (SCM)
**Meaning:** The Windows component that starts, stops, and configures services.
**Usage:** "SCM reported error 1053 because the service missed its start deadline."
**Related:** Windows service, service account, recovery options

### session 0 isolation
**Meaning:** The separation keeping services out of interactive user sessions, preventing service-to-desktop UI interaction.
**Usage:** "Session 0 isolation is why the service can't pop up a dialog anymore."
**Related:** Windows service, interactive session, UI0Detect

### scheduled task
**Meaning:** A Task Scheduler job that runs actions on triggers such as logon, schedule, or idle.
**Usage:** "Register a scheduled task at logon instead of a Run key for retry logic."
**Related:** Task Scheduler, autostart, trigger

### Task Scheduler
**Meaning:** The Windows service and API for creating time- and event-triggered jobs.
**Usage:** "Task Scheduler runs the nightly updater with highest privileges."
**Related:** scheduled task, trigger, action

### Run key
**Meaning:** The registry autostart entry under Run or RunOnce executed at user logon.
**Usage:** "The Run key autostart duplicates the tray helper on every sign-in."
**Related:** autostart, scheduled task, Startup folder

### Startup folder
**Meaning:** The per-user or all-users folder whose shortcuts launch at logon.
**Usage:** "Dropping a shortcut in the Startup folder is the simplest autostart."
**Related:** Run key, autostart, shell folder

### UI Automation (UIA)
**Meaning:** Microsoft's accessibility and automation framework exposing elements, patterns, and events to assistive tech and tests.
**Usage:** "Our UI tests drive the app through UI Automation element patterns."
**Related:** MSAA, accessibility, Invoke pattern, test automation

### MSAA (Microsoft Active Accessibility)
**Meaning:** The legacy COM-based accessibility API largely superseded by UI Automation.
**Usage:** "The old control only exposes MSAA, so screen readers miss half its state."
**Related:** UI Automation, IAccessible, accessibility

### Direct2D
**Meaning:** Microsoft's hardware-accelerated 2D graphics API used by WPF, DirectWrite apps, and custom renderers.
**Usage:** "The canvas redraw goes through Direct2D for GPU compositing."
**Related:** Direct3D, DirectWrite, rendering

### DirectWrite
**Meaning:** Microsoft's text-layout and rendering API paired with Direct2D.
**Usage:** "DirectWrite handles shaping and metrics for the custom editor surface."
**Related:** Direct2D, text layout, GDI

### GDI (Graphics Device Interface)
**Meaning:** Windows' legacy 2D graphics and device API, retained for compatibility and printing.
**Usage:** "GDI rendering is slower and blurry on high-DPI, but the legacy print path needs it."
**Related:** Direct2D, DPI awareness, printing

### DPI awareness
**Meaning:** A manifest/process declaration of how an app scales or handles per-monitor dots-per-inch changes.
**Usage:** "Without per-monitor DPI awareness the window blurs when dragged across displays."
**Related:** WM_DPICHANGED, scaling, GDI

### WM_DPICHANGED
**Meaning:** The window message sent when DPI changes, requiring the app to resize and re-layout.
**Usage:** "Handle WM_DPICHANGED or the toolbar stays tiny on the laptop screen."
**Related:** DPI awareness, HWND, message loop

### AppWindow
**Meaning:** The Windows App SDK windowing abstraction replacing raw HWND management in WinUI 3.
**Usage:** "AppWindow gives us title-bar customization and presenter control."
**Related:** Windows App SDK, HWND, OverlappedPresenter

### OverlappedPresenter
**Meaning:** An AppWindow presenter controlling border, title bar, maximization, and resizability.
**Usage:** "Set OverlappedPresenter.IsResizable to lock the utility window size."
**Related:** AppWindow, presenter, HWND

### packaged app
**Meaning:** An application deployed with an MSIX package manifest declaring identity, capabilities, and extensions.
**Usage:** "As a packaged app we get clean uninstall and per-user registration."
**Related:** MSIX, unpackaged app, package identity

### unpackaged app
**Meaning:** A classic desktop executable installed without MSIX package identity, using files and registry directly.
**Usage:** "The unpackaged build needs its own updater and uninstaller logic."
**Related:** packaged app, MSIX, Win32 API

### AppContainer
**Meaning:** The UWP/WinRT sandbox isolating packaged apps with capability-based access to resources.
**Usage:** "AppContainer blocked the arbitrary file access the old plugin assumed."
**Related:** UWP, capability, sandbox

### capability (app capability)
**Meaning:** A declared permission such as internetClient or runFullTrust granting a packaged app access to a resource.
**Usage:** "Declare runFullTrust so the packaged desktop app can run outside the AppContainer sandbox."
**Related:** AppContainer, manifest, full trust
