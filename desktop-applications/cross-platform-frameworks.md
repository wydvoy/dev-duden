# Cross-Platform Frameworks

### Electron
**Meaning:** A framework embedding Chromium and Node.js so web UIs run as native desktop applications.
**Usage:** "The Electron shell gives us one codebase for Windows, macOS, and Linux."
**Related:** Chromium, Node.js, main process, renderer process

### Tauri
**Meaning:** A framework pairing a webview frontend with a lightweight Rust backend and system webview.
**Usage:** "Tauri shrank the bundle because it uses the OS webview instead of Chromium."
**Related:** webview, Rust backend, IPC, capability

### Qt
**Meaning:** A cross-platform C++ framework for native-style GUI applications across desktop and embedded targets.
**Usage:** "The Qt build renders natively on all three desktops from one codebase."
**Related:** QWidgets, Qt Quick, QML, signal-slot

### QWidgets
**Meaning:** Qt's classic widget-based, immediate-mode-adjacent native UI toolkit.
**Usage:** "The legacy QWidgets screens are being ported to Qt Quick."
**Related:** Qt, Qt Quick, QML

### Qt Quick
**Meaning:** Qt's declarative QML-based UI layer with GPU-reinforced scene graph rendering.
**Usage:** "Qt Quick animates the dashboard without custom OpenGL code."
**Related:** QML, scene graph, Qt

### QML
**Meaning:** JavaScript-extended declarative language describing Qt Quick interfaces and behavior.
**Usage:** "Most of the touch UI is QML wired to C++ models."
**Related:** Qt Quick, JavaScript, binding

### signal-slot
**Meaning:** Qt's observer mechanism connecting senders emitting signals to receiver slots invoked on emission.
**Usage:** "Connect the button's clicked signal to the save slot."
**Related:** Qt, event emitter, callback

### main process (Electron)
**Meaning:** The privileged Node.js process in Electron that owns windows, lifecycle, menus, and native APIs.
**Usage:** "Only the main process can open the native file dialog."
**Related:** renderer process, IPC, preload script, contextBridge

### renderer process (Electron)
**Meaning:** The sandboxed Chromium process rendering one window's web content without direct Node access.
**Usage:** "The renderer crashed but the main process kept the app alive."
**Related:** main process, webContents, sandbox

### preload script
**Meaning:** A sandboxed script running in the renderer context before page scripts, exposing a narrow safe API.
**Usage:** "Expose only the needed calls from the preload script via contextBridge."
**Related:** contextBridge, main process, IPC

### contextBridge
**Meaning:** Electron's safe bridge letting preload scripts expose whitelisted APIs to the renderer page.
**Usage:** "contextBridge replaces the old remote module everyone removed."
**Related:** preload script, IPC, whitelist

### webContents
**Meaning:** Electron's abstraction of a page inside a window, handling load events and devtools.
**Usage:** "Listen on webContents for did-finish-load before sending the first IPC message."
**Related:** BrowserWindow, renderer process, load event

### BrowserWindow
**Meaning:** Electron's class creating and managing native application windows hosting webContents.
**Usage:** "Set show:false on the BrowserWindow until ready-to-show fires."
**Related:** webContents, window lifecycle, frameless window

### frameless window
**Meaning:** A window without OS decorations, drawing its own title bar and controls in web content.
**Usage:** "The frameless window needs custom minimize and drag regions."
**Related:** BrowserWindow, drag region, title bar overlay

### IPC (inter-process communication)
**Meaning:** Messaging between processes, in desktop frameworks typically between privileged host and sandboxed UI.
**Usage:** "IPC latency showed up every time we shipped a 10 MB payload."
**Related:** invoke/handle, send/on, channels

### invoke/handle pattern
**Meaning:** Request-response IPC where the renderer invokes a channel and awaits a handler's return value.
**Usage:** "Use invoke/handle for the save call so the UI gets the path back."
**Related:** IPC, channel, async handler

### send/on pattern
**Meaning:** Fire-and-forget IPC where one side sends a message and the other listens for events.
**Usage:** "Progress updates use send/on; the final result uses invoke."
**Related:** IPC, event channel, invoke/handle

### IPC channel
**Meaning:** A named string mailbox for a specific IPC message type in one direction.
**Usage:** "Name every IPC channel with a domain prefix to avoid collisions."
**Related:** invoke/handle, send/on, whitelist

### native module
**Meaning:** A compiled addon, typically C++, loaded into the host runtime to expose platform APIs.
**Usage:** "The native module crashed the main process with a bad pointer."
**Related:** Node-API, node-gyp, addon

### Node-API (N-API)
**Meaning:** A stable C ABI for Node.js native addons insulating them from V8 internals across Node versions.
**Usage:** "Rebuild against Node-API once and the addon works across Electron upgrades."
**Related:** native module, addon, ABI stability

### node-gyp
**Meaning:** The build tool compiling native Node addons against Node headers for a target runtime.
**Usage:** "node-gyp rebuilds the module against Electron's headers in CI."
**Related:** native module, Node-API, Electron ABI

### Electron ABI
**Meaning:** The binary interface version of the Node/V8 build inside a given Electron release.
**Usage:** "Upgrade Electron and you must rebuild native modules for the new ABI."
**Related:** node-gyp, @electron/rebuild, native module

### @electron/rebuild
**Meaning:** Tooling that rebuilds native dependencies against Electron's embedded Node headers.
**Usage:** "Run @electron/rebuild after every Electron bump."
**Related:** Electron ABI, node-gyp, native module

### webview (system webview)
**Meaning:** An OS-provided embedded browser control (WebView2, WKWebView, or WebKitGTK) hosting web UI.
**Usage:** "Tauri on Windows hosts everything in a WebView2 webview."
**Related:** Tauri, WebView2, WKWebView

### WebView2
**Meaning:** Microsoft's Chromium-based Evergreen webview control for Windows applications.
**Usage:** "WebView2 updates independently via Evergreen, unlike bundled Chromium."
**Related:** webview, Evergreen runtime, Edge

### WKWebView
**Meaning:** Apple's WebKit webview powering web content inside macOS and iOS apps.
**Usage:** "WKWebView message handlers are our IPC on macOS."
**Related:** webview, WebKit, message handler

### WebKitGTK
**Meaning:** The GTK port of WebKit used as the system webview on Linux.
**Usage:** "WebKitGTK quirks explain the Linux-only input bug."
**Related:** webview, Linux, GTK

### Chromium embedded build
**Meaning:** A pinned Chromium binary bundled with the app, guaranteeing consistent rendering everywhere.
**Usage:** "Electron's bundled Chromium makes rendering identical across OSes."
**Related:** Electron, Evergreen runtime, webview

### single-instance lock
**Meaning:** A mechanism ensuring only one app instance runs, forwarding second launches to the first.
**Usage:** "Acquire the single-instance lock before creating any window."
**Related:** second-instance event, deep link, lifecycle

### second-instance event
**Meaning:** The event fired on the primary instance when a user launches the app again or opens a file with it.
**Usage:** "Handle the second-instance event to focus the window and open the file."
**Related:** single-instance lock, argv, deep link

### app lifecycle events
**Meaning:** Framework callbacks for ready, activate, quit, and window-all-closed transitions.
**Usage:** "Quit on window-all-closed only on Windows; macOS stays alive."
**Related:** activate event, will-quit, BrowserWindow

### activate event (macOS)
**Meaning:** The macOS event fired when the user clicks the Dock icon or relaunches the app.
**Usage:** "Recreate the window on activate if the user closed it on macOS."
**Related:** app lifecycle events, Dock, darwin

### custom protocol handler (framework)
**Meaning:** A registered URL scheme routed into the app by a framework's protocol API.
**Usage:** "Register the app:// protocol so assets load without a dev server."
**Related:** protocol.handle, deep link, scheme

### protocol.handle
**Meaning:** Electron's API intercepting custom-scheme requests and supplying responses programmatically.
**Usage:** "protocol.handle serves bundled assets in production builds."
**Related:** custom protocol handler, intercept, scheme

### sandbox renderer
**Meaning:** An Electron renderer with Node integration disabled and OS sandboxing enabled.
**Usage:** "Keep sandbox:true on every renderer; preload is the only bridge."
**Related:** contextIsolation, nodeIntegration, preload script

### contextIsolation
**Meaning:** Electron setting separating preload and page JavaScript worlds so page code cannot tamper with the bridge.
**Usage:** "contextIsolation:true stopped the XSS from reaching Node APIs."
**Related:** preload script, sandbox renderer, contextBridge

### nodeIntegration
**Meaning:** Electron setting granting renderer pages full Node.js access, now discouraged and off by default.
**Usage:** "Turning nodeIntegration on in a renderer is a security review blocker."
**Related:** contextIsolation, sandbox renderer, security

### remote module
**Meaning:** Electron's removed module that proxied main-process objects into the renderer like local requires.
**Usage:** "The remote module made every import feel local while hiding IPC costs."
**Related:** IPC, contextBridge, deprecated API

### utility process
**Meaning:** Electron's child process type for running Node workloads away from the main process.
**Usage:** "Move the indexer to a utility process so main stays responsive."
**Related:** forked process, child process, main process

### DevTools (embedded)
**Meaning:** Chromium DevTools embedded in a desktop window for inspecting the renderer UI.
**Usage:** "Open embedded DevTools only in dev builds, never in shipped releases."
**Related:** Chromium, debugging, detachDevTools

### autoHideMenuBar
**Meaning:** Electron option hiding the native menu bar until Alt is pressed on Windows and Linux.
**Usage:** "autoHideMenuBar confuses users; we keep the menu visible."
**Related:** BrowserWindow, menu, accelerator

### nativeTheme
**Meaning:** Electron API detecting and responding to the OS light/dark appearance.
**Usage:** "nativeTheme shouldSyncColors keeps the web UI in step with the OS."
**Related:** theme source, dark mode, system preference

### systemPreferences (Electron)
**Meaning:** Electron API reading and setting OS preferences such as dark mode and accessibility flags.
**Usage:** "systemPreferences reports FFS accessibility changes we must honor."
**Related:** nativeTheme, accessibility, macOS

### dialog module (Electron)
**Meaning:** Electron API for native open/save/message dialogs owned by the main process.
**Usage:** "The dialog module blocks until the user picks a folder."
**Related:** main process, file picker, message box

### shell module (Electron)
**Meaning:** Electron API opening paths, URLs, and trash operations through the OS.
**Usage:** "shell.openPath delegates to the OS default handler for the file."
**Related:** openExternal, trashItem, OS integration

### clipboard module (Electron)
**Meaning:** Electron API reading and writing text and image clipboard formats via the main process.
**Usage:** "The clipboard module writes both plain text and HTML flavors."
**Related:** IPC, clipboard format, drag-drop

### powerMonitor
**Meaning:** Electron API emitting suspend, resume, lock, and shutdown events from the OS power system.
**Usage:** "powerMonitor pauses sync jobs on suspend and resumes cleanly."
**Related:** lifecycle, idle detection, suspend

### globalShortcut
**Meaning:** Electron API registering system-wide keyboard shortcuts available even when unfocused.
**Usage:** "globalShortcut toggles the recorder from any application."
**Related:** accelerator, hotkey, registration cleanup

### Tray
**Meaning:** The framework abstraction for a status-bar or system-tray icon with its context menu.
**Usage:** "The Tray icon disappears on Linux without an appindicator library."
**Related:** system tray, menu bar extra, context menu

### command (Tauri)
**Meaning:** A Rust function exposed to the webview frontend as an invocable backend operation in Tauri.
**Usage:** "Register each Tauri command explicitly in the invoke handler."
**Related:** IPC, invoke/handle, capability

### capability (Tauri)
**Meaning:** A Tauri permission set scoping which commands and plugins a specific window may use.
**Usage:** "Grant the capability only to the main window, not the settings popup."
**Related:** Tauri, command, plugin permission

### plugin (Tauri/Electron)
**Meaning:** A reusable packaged extension adding APIs (filesystem, notifications, updater) to the host app.
**Usage:** "The filesystem plugin wraps scoped paths so web code gets no raw access."
**Related:** capability, native module, extension

### GTK
**Meaning:** The cross-platform widget toolkit underlying Linux desktop environments such as GNOME.
**Usage:** "The GTK build needs libayatana-appindicator for the tray icon."
**Related:** WebKitGTK, Linux, meaning desktop theme

### appindicator
**Meaning:** The Linux status-notifier protocol/library providing system tray icons in modern desktops.
**Usage:** "Without appindicator support the Linux tray icon silently vanishes."
**Related:** Tray, system tray, status notifier
