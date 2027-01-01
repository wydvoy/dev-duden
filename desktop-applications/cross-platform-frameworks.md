# Cross-Platform Frameworks

### Electron
**Meaning:** A framework embedding Chromium and Node.js so web UIs run as native desktop applications.
**Usage:** "The Electron shell gives us one codebase for Windows, macOS, and Linux."
**Related:** Chromium, Node.js, main process, renderer process
**Plain:** A toolkit that bundles a web browser engine and a JavaScript engine so apps built like web pages can run as desktop programs.
**Simple:** A team builds a chat app like a website, wraps it up, and it installs on Windows, Mac and Linux as a normal app.

### Tauri
**Meaning:** A framework pairing a webview frontend with a lightweight Rust backend and system webview.
**Usage:** "Tauri shrank the bundle because it uses the OS webview instead of Chromium."
**Related:** webview, Rust backend, IPC, capability
**Plain:** Tauri helps you build apps with web pages for screens and code written in Rust for tasks on the device. It displays those pages using the operating system’s built-in web viewer.
**Simple:** You click Save in a Tauri drawing app. A button on the web page asks the Rust code to write your picture to disk.

### Qt
**Meaning:** A cross-platform C++ framework for native-style GUI applications across desktop and embedded targets.
**Usage:** "The Qt build renders natively on all three desktops from one codebase."
**Related:** QWidgets, Qt Quick, QML, signal-slot
**Plain:** A toolkit for the C++ programming language for building apps with windows and buttons that look native on many computers and devices.
**Simple:** One team writes a music player once, and it looks at home on Windows, Mac, Linux and a car's screen.

### QWidgets
**Meaning:** Qt's classic widget-based, immediate-mode-adjacent native UI toolkit.
**Usage:** "The legacy QWidgets screens are being ported to Qt Quick."
**Related:** Qt, Qt Quick, QML
**Plain:** Qt's classic set of ready-made interface pieces, like buttons, menus and text boxes, that look like the system's own.
**Simple:** A settings window with ordinary tick boxes and drop-down menus that look like every other window on your computer.

### Qt Quick
**Meaning:** Qt's declarative QML-based UI layer with GPU-reinforced scene graph rendering.
**Usage:** "Qt Quick animates the dashboard without custom OpenGL code."
**Related:** QML, scene graph, Qt
**Plain:** Qt's layer for describing interfaces in a short descriptive language. It draws the screen using the graphics chip, making smooth animations easier.
**Simple:** A car dashboard's dials glide smoothly because the screen is described simply and drawn by the graphics chip.

### QML
**Meaning:** JavaScript-extended declarative language describing Qt Quick interfaces and behavior.
**Usage:** "Most of the touch UI is QML wired to C++ models."
**Related:** Qt Quick, JavaScript, binding
**Plain:** A language that describes Qt Quick screens by saying what they contain and how they behave, with JavaScript added for logic.
**Simple:** You write "a red button in the corner; when tapped, show the map," and the screen appears like that.

### signal-slot
**Meaning:** Qt's observer mechanism connecting senders emitting signals to receiver slots invoked on emission.
**Usage:** "Connect the button's clicked signal to the save slot."
**Related:** Qt, event emitter, callback
**Plain:** Qt's way of linking parts: when an object sends out a signal, every function connected to that signal is called.
**Simple:** Pressing a doorbell makes the chime ring and the porch light turn on, because both are wired to the button.

### main process (Electron)
**Meaning:** The privileged Node.js process in Electron that owns windows, lifecycle, menus, and native APIs.
**Usage:** "Only the main process can open the native file dialog."
**Related:** renderer process, IPC, preload script, contextBridge
**Plain:** In Electron, the one process with full access to the computer. It opens and closes windows, runs menus, and uses system features.
**Simple:** In a restaurant, only the manager can unlock the back office; waiters ask the manager when they need something from there.

### renderer process (Electron)
**Meaning:** The sandboxed Chromium process rendering one window's web content without direct Node access.
**Usage:** "The renderer crashed but the main process kept the app alive."
**Related:** main process, webContents, sandbox
**Plain:** In Electron, a restricted process that draws one window's web page and cannot use the computer's system features directly.
**Simple:** A waiter serves one table and can't open the safe; if one waiter trips, the restaurant stays open.

### preload script
**Meaning:** A sandboxed script running in the renderer context before page scripts, exposing a narrow safe API.
**Usage:** "Expose only the needed calls from the preload script via contextBridge."
**Related:** contextBridge, main process, IPC
**Plain:** A script that runs inside a window's page before the page's own scripts. It offers the page a small, safe set of extra functions.
**Simple:** Before guests arrive, a host puts out only the light switch and the TV remote, keeping the fuse box locked.

### contextBridge
**Meaning:** Electron's safe bridge letting preload scripts expose whitelisted APIs to the renderer page.
**Usage:** "contextBridge replaces the old remote module everyone removed."
**Related:** preload script, IPC, whitelist
**Plain:** Electron's safe link that lets a preload script hand the web page only an approved list of functions.
**Simple:** A hatch in a kitchen wall: cooks pass out approved dishes, but guests can't reach into the kitchen.

### webContents
**Meaning:** Electron's abstraction of a page inside a window, handling load events and devtools.
**Usage:** "Listen on webContents for did-finish-load before sending the first IPC message."
**Related:** BrowserWindow, renderer process, load event
**Plain:** Electron's object representing the web page inside a window. It reports when the page loads and opens the developer tools.
**Simple:** The page inside a picture frame tells you when it has finished appearing, so you know it's ready.

### BrowserWindow
**Meaning:** Electron's class creating and managing native application windows hosting webContents.
**Usage:** "Set show:false on the BrowserWindow until ready-to-show fires."
**Related:** webContents, window lifecycle, frameless window
**Plain:** Electron's object for creating and controlling a desktop window, which holds a web page.
**Simple:** You ask for a new window, set its size and title, and only show it once the page inside is ready.

### frameless window
**Meaning:** A window without OS decorations, drawing its own title bar and controls in web content.
**Usage:** "The frameless window needs custom minimize and drag regions."
**Related:** BrowserWindow, drag region, title bar overlay
**Plain:** A window with no standard system title bar or borders. The app draws its own title bar, buttons and drag area.
**Simple:** A music app's window has its own colourful top bar with custom close and minimise buttons instead of the usual grey one.

### IPC (inter-process communication)
**Meaning:** Messaging between processes, in desktop frameworks typically between privileged host and sandboxed UI.
**Usage:** "IPC latency showed up every time we shipped a 10 MB payload."
**Related:** invoke/handle, send/on, channels
**Plain:** Programs running separately send messages to each other. In desktop apps this usually links the powerful main part with the restricted part showing the interface.
**Simple:** A waiter writes an order slip and passes it to the kitchen, since waiters aren't allowed to cook.

### invoke/handle pattern
**Meaning:** Request-response IPC where the renderer invokes a channel and awaits a handler's return value.
**Usage:** "Use invoke/handle for the save call so the UI gets the path back."
**Related:** IPC, channel, async handler
**Plain:** A message pattern where the page asks the main process through a named channel and waits for an answer to come back.
**Simple:** You ask a shop assistant, "Where did you put my parcel?" and wait until they tell you the shelf.

### send/on pattern
**Meaning:** Fire-and-forget IPC where one side sends a message and the other listens for events.
**Usage:** "Progress updates use send/on; the final result uses invoke."
**Related:** IPC, event channel, invoke/handle
**Plain:** A message pattern where one side sends a message and doesn't wait for a reply, while the other side listens for those messages.
**Simple:** A coach shouts "halfway there!" to the runners. Nobody answers; they just hear it and keep going.

### IPC channel
**Meaning:** A named string mailbox for a specific IPC message type in one direction.
**Usage:** "Name every IPC channel with a domain prefix to avoid collisions."
**Related:** invoke/handle, send/on, whitelist
**Plain:** A named label for one kind of message travelling in one direction between processes.
**Simple:** A row of labelled mailboxes: letters marked "photos" go in one box, "settings" in another, never mixed up.

### native module
**Meaning:** A compiled addon, typically C++, loaded into the host runtime to expose platform APIs.
**Usage:** "The native module crashed the main process with a bad pointer."
**Related:** Node-API, node-gyp, addon
**Plain:** A compiled add-on, usually written in C++, loaded into a runtime like Node.js to give it access to system features it lacks.
**Simple:** Your app needs the fingerprint reader, so you plug in a special piece that knows how to talk to it.

### Node-API (N-API)
**Meaning:** A stable C ABI for Node.js native addons insulating them from V8 internals across Node versions.
**Usage:** "Rebuild against Node-API once and the addon works across Electron upgrades."
**Related:** native module, addon, ABI stability
**Plain:** A stable way for compiled add-ons to connect to Node.js, so they keep working across Node.js versions without being rebuilt for each one.
**Simple:** A standard wall socket: any lamp with the right plug works, even after the house's wiring is replaced.

### node-gyp
**Meaning:** The build tool compiling native Node addons against Node headers for a target runtime.
**Usage:** "node-gyp rebuilds the module against Electron's headers in CI."
**Related:** native module, Node-API, Electron ABI
**Plain:** A build tool that compiles native add-ons for Node.js so they match the specific runtime they will run inside.
**Simple:** A tailor adjusts a jacket to fit one exact person, because the same jacket won't fit everyone.

### Electron ABI
**Meaning:** The binary interface version of the Node/V8 build inside a given Electron release.
**Usage:** "Upgrade Electron and you must rebuild native modules for the new ABI."
**Related:** node-gyp, @electron/rebuild, native module
**Plain:** The version of the low-level connection between compiled add-ons and the Node.js engine built into a given Electron release. Add-ons must match it.
**Simple:** Upgrade your phone and your old charger's plug no longer fits, so you need one made for the new port.

### @electron/rebuild
**Meaning:** Tooling that rebuilds native dependencies against Electron's embedded Node headers.
**Usage:** "Run @electron/rebuild after every Electron bump."
**Related:** Electron ABI, node-gyp, native module
**Plain:** A tool that rebuilds an app's compiled add-ons so they fit the version of Node.js built into Electron.
**Simple:** After a new phone model arrives, you get every case re-cut so each one fits the new shape.

### webview (system webview)
**Meaning:** An OS-provided embedded browser control (WebView2, WKWebView, or WebKitGTK) hosting web UI.
**Usage:** "Tauri on Windows hosts everything in a WebView2 webview."
**Related:** Tauri, WebView2, WKWebView
**Plain:** A small browser window supplied by the operating system that apps can embed to show web pages as their interface.
**Simple:** A recipe app shows its pages using the browser already built into your computer, rather than carrying its own.

### WebView2
**Meaning:** Microsoft's Chromium-based Evergreen webview control for Windows applications.
**Usage:** "WebView2 updates independently via Evergreen, unlike bundled Chromium."
**Related:** webview, Evergreen runtime, Edge
**Plain:** Microsoft's embeddable browser window for Windows apps, built on Chromium (the open browser engine behind Chrome). It updates itself separately from the apps using it.
**Simple:** Several Windows apps show web pages through one shared browser engine, which updates itself without each app releasing a new version.

### WKWebView
**Meaning:** Apple's WebKit webview powering web content inside macOS and iOS apps.
**Usage:** "WKWebView message handlers are our IPC on macOS."
**Related:** webview, WebKit, message handler
**Plain:** Apple's embeddable browser window, built on WebKit (Apple's browser engine), that shows web content inside Mac and iPhone apps.
**Simple:** A shopping app on your iPhone shows a product page using Apple's built-in browser engine inside the app.

### WebKitGTK
**Meaning:** The GTK port of WebKit used as the system webview on Linux.
**Usage:** "WebKitGTK quirks explain the Linux-only input bug."
**Related:** webview, Linux, GTK
**Plain:** A version of the WebKit browser engine made for GTK (a set of window parts for Linux apps), used on Linux to show web pages inside apps.
**Simple:** On Linux, a note-taking app shows its pages through the system's own browser engine instead of carrying one.

### Chromium embedded build
**Meaning:** A pinned Chromium binary bundled with the app, guaranteeing consistent rendering everywhere.
**Usage:** "Electron's bundled Chromium makes rendering identical across OSes."
**Related:** Electron, Evergreen runtime, webview
**Plain:** A desktop app ships with its own fixed copy of the Chrome browser engine inside it. Pages in the app draw the same way on every computer instead of depending on whatever browser is installed.
**Simple:** A music app carries its own little web browser inside, so its buttons look identical on Dad's laptop and your old school computer.

### single-instance lock
**Meaning:** A mechanism ensuring only one app instance runs, forwarding second launches to the first.
**Usage:** "Acquire the single-instance lock before creating any window."
**Related:** second-instance event, deep link, lifecycle
**Plain:** An app makes sure only one copy of itself runs at a time. If you open it again, the new launch hands its request to the copy already running and quits.
**Simple:** You double-click a chat app that's already open. No second window appears; the existing one just pops to the front.

### second-instance event
**Meaning:** The event fired on the primary instance when a user launches the app again or opens a file with it.
**Usage:** "Handle the second-instance event to focus the window and open the file."
**Related:** single-instance lock, argv, deep link
**Plain:** When someone launches an app that is already running, or opens a file with it, the running copy receives a signal. It can then show its window or open that file.
**Simple:** Your photo editor is open. You double-click a picture on your desktop, and the already-open editor shows that picture.

### app lifecycle events
**Meaning:** Framework callbacks for ready, activate, quit, and window-all-closed transitions.
**Usage:** "Quit on window-all-closed only on Windows; macOS stays alive."
**Related:** activate event, will-quit, BrowserWindow
**Plain:** A desktop framework tells the app about big moments in its life: it is ready, it was brought back to the front, all windows closed, or it is quitting. The app reacts to each.
**Simple:** A game hears "ready" and shows the menu, hears "all windows closed" and saves, then hears "quit" and shuts down.

### activate event (macOS)
**Meaning:** The macOS event fired when the user clicks the Dock icon or relaunches the app.
**Usage:** "Recreate the window on activate if the user closed it on macOS."
**Related:** app lifecycle events, Dock, darwin
**Plain:** On a Mac, the app gets this signal when the user clicks its Dock icon or launches it again while it is running. Apps often use it to reopen a closed window.
**Simple:** You closed your notes window but the app kept running. You click its Dock icon, and a fresh notes window appears.

### custom protocol handler (framework)
**Meaning:** A registered URL scheme routed into the app by a framework's protocol API.
**Usage:** "Register the app:// protocol so assets load without a dev server."
**Related:** protocol.handle, deep link, scheme
**Plain:** An app registers its own web address prefix, like myapp://, with the desktop framework. Requests using that prefix are sent into the app, which decides what to return.
**Simple:** Links starting with "mygame://" go straight to your game, which opens the matching level instead of a web browser trying.

### protocol.handle
**Meaning:** Electron's API intercepting custom-scheme requests and supplying responses programmatically.
**Usage:** "protocol.handle serves bundled assets in production builds."
**Related:** custom protocol handler, intercept, scheme
**Plain:** A function in Electron (a framework for building desktop apps with web pages) that catches requests to a custom address prefix. The app's own code then builds and returns the answer to each request.
**Simple:** The app's page asks for "app://logo.png". Instead of the internet, the app's own code hands back the logo picture from inside the app.

### sandbox renderer
**Meaning:** An Electron renderer with Node integration disabled and OS sandboxing enabled.
**Usage:** "Keep sandbox:true on every renderer; preload is the only bridge."
**Related:** contextIsolation, nodeIntegration, preload script
**Plain:** In Electron, a window's web page runs with access to the computer's system tools switched off and the operating system's walled-off sandbox switched on. The page can only show things and ask for help.
**Simple:** The app's window is like a shop display behind glass: it can show products, but customers can't reach into the back storeroom.

### contextIsolation
**Meaning:** Electron setting separating preload and page JavaScript worlds so page code cannot tamper with the bridge.
**Usage:** "contextIsolation:true stopped the XSS from reaching Node APIs."
**Related:** preload script, sandbox renderer, contextBridge
**Plain:** An Electron setting that keeps the web page's code separate from the small helper script that connects it to the app. Page code then cannot change or hijack that connection.
**Simple:** A bank teller passes cash through a slot. Customers can use the slot but can't reach through it and rewire the teller's drawer.

### nodeIntegration
**Meaning:** Electron setting granting renderer pages full Node.js access, now discouraged and off by default.
**Usage:** "Turning nodeIntegration on in a renderer is a security review blocker."
**Related:** contextIsolation, sandbox renderer, security
**Plain:** An Electron setting that lets a window's web page use the full system tools, like reading files and running programs. It is now off by default and discouraged.
**Simple:** Letting any visitor's note on a bulletin board also unlock the building's front door. Nowadays that door stays locked unless someone deliberately changes it.

### remote module
**Meaning:** Electron's removed module that proxied main-process objects into the renderer like local requires.
**Usage:** "The remote module made every import feel local while hiding IPC costs."
**Related:** IPC, contextBridge, deprecated API
**Plain:** A former, now removed Electron feature that let a window's page use objects living in the main app process as if they were local. Every use quietly sent messages between processes.
**Simple:** Every time you ask for the salt, someone walks to another room to fetch it, even though it looked like it was on your table.

### utility process
**Meaning:** Electron's child process type for running Node workloads away from the main process.
**Usage:** "Move the indexer to a utility process so main stays responsive."
**Related:** forked process, child process, main process
**Plain:** In Electron, a separate helper process where heavy background work can run. Keeping that work away from the main process lets the app stay responsive.
**Simple:** While a helper in the back room sorts thousands of photos, the shop's front counter keeps serving customers without any waiting.

### DevTools (embedded)
**Meaning:** Chromium DevTools embedded in a desktop window for inspecting the renderer UI.
**Usage:** "Open embedded DevTools only in dev builds, never in shipped releases."
**Related:** Chromium, debugging, detachDevTools
**Plain:** The Chrome developer tools opened inside a desktop app's window. Developers use them to inspect and debug the app's web-based screens.
**Simple:** A mechanic pops open a panel on the side of the app to see exactly which piece made a button turn blue.

### autoHideMenuBar
**Meaning:** Electron option hiding the native menu bar until Alt is pressed on Windows and Linux.
**Usage:** "autoHideMenuBar confuses users; we keep the menu visible."
**Related:** BrowserWindow, menu, accelerator
**Plain:** An Electron option that hides an app's top menu bar on Windows and Linux. The menu bar appears when the user presses the Alt key.
**Simple:** The File and Edit menus are invisible until you tap the Alt key, then they slide into view at the top.

### nativeTheme
**Meaning:** Electron API detecting and responding to the OS light/dark appearance.
**Usage:** "nativeTheme shouldSyncColors keeps the web UI in step with the OS."
**Related:** theme source, dark mode, system preference
**Plain:** An Electron feature that tells the app whether the operating system is in light or dark mode and notices when that changes. The app can then switch its own colors to match.
**Simple:** You switch your computer to dark mode at night, and your notes app turns dark too, right away.

### systemPreferences (Electron)
**Meaning:** Electron API reading and setting OS preferences such as dark mode and accessibility flags.
**Usage:** "systemPreferences reports FFS accessibility changes we must honor."
**Related:** nativeTheme, accessibility, macOS
**Plain:** An Electron feature that reads, and sometimes changes, operating system settings such as dark mode and accessibility options. The app can then adapt to what the user has chosen.
**Simple:** The app checks your computer settings, sees you asked for reduced motion, and stops its bouncing animations.

### dialog module (Electron)
**Meaning:** Electron API for native open/save/message dialogs owned by the main process.
**Usage:** "The dialog module blocks until the user picks a folder."
**Related:** main process, file picker, message box
**Plain:** An Electron feature, run by the main app process, that shows the operating system's own windows for opening files, saving files and showing messages.
**Simple:** You click Save in the app, and your computer's usual "Save as" window appears, with all your normal folders.

### shell module (Electron)
**Meaning:** Electron API opening paths, URLs, and trash operations through the OS.
**Usage:** "shell.openPath delegates to the OS default handler for the file."
**Related:** openExternal, trashItem, OS integration
**Plain:** An Electron feature that hands tasks to the operating system: opening a file or folder, opening a web link in the default browser, or moving a file to the trash.
**Simple:** You click a link inside the app, and your usual web browser opens it, just like clicking a link anywhere else.

### clipboard module (Electron)
**Meaning:** Electron API reading and writing text and image clipboard formats via the main process.
**Usage:** "The clipboard module writes both plain text and HTML flavors."
**Related:** IPC, clipboard format, drag-drop
**Plain:** An Electron feature that reads from and writes to the system clipboard, including plain text, formatted text and images.
**Simple:** You press Copy in the app, then paste into an email, and the bold heading and picture arrive intact.

### powerMonitor
**Meaning:** Electron API emitting suspend, resume, lock, and shutdown events from the OS power system.
**Usage:** "powerMonitor pauses sync jobs on suspend and resumes cleanly."
**Related:** lifecycle, idle detection, suspend
**Plain:** An Electron feature that reports power events from the operating system, such as the computer going to sleep, waking up, locking or shutting down. The app can react to each.
**Simple:** You close your laptop lid, and your music sync app pauses its uploads, then picks them up again when you open it.

### globalShortcut
**Meaning:** Electron API registering system-wide keyboard shortcuts available even when unfocused.
**Usage:** "globalShortcut toggles the recorder from any application."
**Related:** accelerator, hotkey, registration cleanup
**Plain:** An Electron feature that registers a keyboard shortcut for the whole computer. The shortcut works even when the app's window is not the one in front.
**Simple:** While typing in a game chat, you press a key combo and your screen recorder in the background starts recording.

### Tray
**Meaning:** The framework abstraction for a status-bar or system-tray icon with its context menu.
**Usage:** "The Tray icon disappears on Linux without an appindicator library."
**Related:** system tray, menu bar extra, context menu
**Plain:** The framework's way to put a small app icon in the status bar or system tray, along with the menu that opens when you click it.
**Simple:** A little cloud icon sits by your clock. Click it, and a menu offers "Pause syncing" and "Quit".

### command (Tauri)
**Meaning:** A Rust function exposed to the webview frontend as an invocable backend operation in Tauri.
**Usage:** "Register each Tauri command explicitly in the invoke handler."
**Related:** IPC, invoke/handle, capability
**Plain:** In Tauri (a framework for desktop apps with web-page screens and a Rust backend), a Rust function the app makes callable from its web page. The page asks for it by name and gets its result.
**Simple:** The app's screen asks, "resize this photo," and a worker in the back does it and hands the smaller photo back.

### capability (Tauri)
**Meaning:** A Tauri permission set scoping which commands and plugins a specific window may use.
**Usage:** "Grant the capability only to the main window, not the settings popup."
**Related:** Tauri, command, plugin permission
**Plain:** In Tauri, a named set of permissions that says which backend functions and add-ons a particular window may use. Other windows don't get them.
**Simple:** The main window gets a key to the file cabinet; the small settings popup gets no key at all.

### plugin (Tauri/Electron)
**Meaning:** A reusable packaged extension adding APIs (filesystem, notifications, updater) to the host app.
**Usage:** "The filesystem plugin wraps scoped paths so web code gets no raw access."
**Related:** capability, native module, extension
**Plain:** A ready-made, reusable package that adds new abilities to a desktop app, such as file access, notifications or automatic updates.
**Simple:** You add a "notifications" add-on to your app, and now it can pop up reminders without you building that yourself.

### GTK
**Meaning:** The cross-platform widget toolkit underlying Linux desktop environments such as GNOME.
**Usage:** "The GTK build needs libayatana-appindicator for the tray icon."
**Related:** WebKitGTK, Linux, desktop theme
**Plain:** A toolkit of ready-made window parts, like buttons, menus and text boxes, used to build desktop apps. Many Linux desktops, such as GNOME, are built on it.
**Simple:** A box of matching buttons, scrollbars and menus that many Linux programs grab from, so they all look like family.

### appindicator
**Meaning:** The Linux status-notifier protocol/library providing system tray icons in modern desktops.
**Usage:** "Without appindicator support the Linux tray icon silently vanishes."
**Related:** Tray, system tray, status notifier
**Plain:** A Linux standard and library that lets apps show icons in the system tray of modern Linux desktops. Without it, tray icons may simply not appear.
**Simple:** On some Linux computers, a chat app's little icon by the clock only shows up if a small helper is installed.

### widget toolkit (GUI toolkit, UI framework)
**Meaning:** A library that provides windows, standard controls like buttons and text fields, layout, event handling and drawing, so apps can build GUIs. Examples include Qt, GTK, WinUI, Cocoa/AppKit and Swing.
**Usage:** "Pick the toolkit first; Qt gives us all three desktop platforms from one codebase."
**Related:** GUI (graphical user interface), QWidgets, cross-platform framework
**Plain:** A set of ready-made building blocks, like buttons, menus and text boxes, that programmers use to build an app's on-screen interface.
**Simple:** Like a box of standard building bricks for making app screens instead of carving each piece yourself.

### Avalonia
**Meaning:** An open-source cross-platform .NET UI framework using XAML and MVVM, similar to WPF, that renders its own controls with Skia on Windows, macOS, Linux, mobile and WebAssembly.
**Usage:** "Porting the WPF tool to Avalonia lets it run on the Mac."
**Related:** WPF (Windows Presentation Foundation), XAML, MVVM, Uno Platform
**Plain:** A toolkit for building one .NET desktop app that runs on Windows, Mac and Linux with the same look.
**Simple:** A recipe that cooks the same in any kitchen because it brings its own pans.

### CEF (Chromium Embedded Framework)
**Meaning:** An open-source framework for embedding Chromium-based web views in native applications, exposing a C/C++ API for browser windows, rendering and JavaScript bindings. Many desktop apps and game launchers use it to show web content.
**Usage:** "The launcher UI is HTML in a CEF view, and the game itself is native."
**Related:** Chromium embedded build, WebView2, Electron, off-screen rendering
**Plain:** A building block that lets a regular program include a full web browser window inside itself.
**Simple:** A TV set built into a fridge door, using a standard TV part inside.

### ipcMain / ipcRenderer (Electron IPC)
**Meaning:** Electron modules for messaging between the main process and renderer processes: renderers send or invoke on named channels, and the main process handles them, often through a preload script exposed via contextBridge. Handlers must validate input since renderers are less trusted.
**Usage:** "Expose a narrow API with contextBridge and handle it with ipcMain.handle; never give the renderer the raw ipcRenderer."
**Related:** main process (Electron), renderer process (Electron), contextBridge, Inter-window communication
**Plain:** The messaging system in Electron apps that lets the visible window ask the behind-the-scenes part of the app to do things, like saving a file.
**Simple:** A restaurant's order window between the dining room and the kitchen.

### JavaFX / Swing
**Meaning:** Java's desktop GUI toolkits: Swing is the older toolkit bundled with the JDK that draws its own lightweight components, and JavaFX is its successor, now a separate OpenJFX project, with a scene graph, CSS styling, FXML and hardware-accelerated rendering.
**Usage:** "The internal tool is still Swing; new screens are JavaFX."
**Related:** GUI (graphical user interface), scene graph, Native look and feel, Tkinter
**Plain:** Two toolkits for building desktop windows and buttons in the Java language. Swing is the older one; JavaFX is newer and more modern.
**Simple:** An older and a newer set of building blocks from the same toy company.

### native look and feel (platform-native UI)
**Meaning:** A user interface that uses or faithfully matches the host operating system's own controls, fonts, menus, shortcuts and behaviours. It makes an app feel at home and inherit accessibility, at the cost of looking different per platform.
**Usage:** "Users complain it doesn't feel native; the shortcuts and menu placement are Windows-style on the Mac."
**Related:** Human Interface Guidelines, wxWidgets, cross-platform framework, accessibility API
**Plain:** An app that looks and behaves just like the other programs on your computer, using the same style of buttons, menus and shortcuts.
**Simple:** A visitor who speaks the local language and follows local customs, so nobody notices they're foreign.

### Tkinter
**Meaning:** Python's standard GUI library, a binding to the Tcl/Tk toolkit, shipped with most Python installations. It is simple and dependency-free, suited to small tools, with themed ttk widgets for a more native look.
**Usage:** "It's a five-field form, Tkinter is plenty and needs no install."
**Related:** GUI (graphical user interface), JavaFX / Swing, Qt, Native look and feel
**Plain:** A simple toolkit that comes with Python for making basic windows, buttons and forms.
**Simple:** The basic toolbox that comes free with a new flat: enough for small repairs.

### Flutter desktop
**Meaning:** Flutter's support for building Windows, macOS and Linux apps from the same Dart codebase as mobile, rendering its own widgets with its engine and accessing native APIs through platform channels or plugins.
**Usage:** "We reused the mobile screens in Flutter desktop and only rewrote the menu bar."
**Related:** Flutter, platform channel, cross-platform framework, Native look and feel
**Plain:** Using the Flutter toolkit, usually used for phone apps, to also build programs for Windows, Mac and Linux from the same code.
**Simple:** Using the same cake recipe for cupcakes and a big birthday cake, adjusting just the pan.

### inter-window communication (multi-window messaging)
**Meaning:** Passing messages or shared state between several windows of one desktop application, typically through the main process, a shared store or broadcast channels. It keeps windows in sync, for example a settings window updating the editor.
**Usage:** "Route inter-window communication through the main process instead of windows talking directly."
**Related:** ipcMain / ipcRenderer (Electron IPC), state management, BroadcastChannel, main process (Electron)
**Plain:** How separate windows of the same app tell each other about changes, so they all stay up to date.
**Simple:** Walkie-talkies between rooms of a house so everyone hears when dinner is ready.

### NW.js (node-webkit)
**Meaning:** An open-source runtime for desktop apps built with HTML, CSS and JavaScript that combines Chromium and Node.js, allowing Node APIs to be called directly from page scripts. It predates Electron and is still used, notably for some HTML5 games.
**Usage:** "The game ships on NW.js, so desktop builds are Chromium plus Node in one context."
**Related:** Electron, Chromium embedded build, Node.js, Tauri
**Plain:** A tool that turns a website-style app into an installable desktop program by bundling a browser with extra computer access.
**Simple:** Putting a web page in its own picture frame so it hangs on the wall like a real program.

### Uno Platform
**Meaning:** An open-source .NET framework that runs apps written with WinUI-style XAML and C# on Windows, macOS, Linux, iOS, Android and WebAssembly, either with native controls or its Skia renderer.
**Usage:** "Uno lets us take the WinUI app to the browser via WebAssembly."
**Related:** WinUI 3, Avalonia, XAML, WebAssembly (Wasm)
**Plain:** A toolkit that lets a Windows-style .NET app also run on Mac, Linux, phones and in a web browser.
**Simple:** Writing a speech once and having it delivered in several countries with only small tweaks.

### Wails
**Meaning:** An open-source Go framework for desktop apps that pairs a Go backend with a web frontend rendered in the system webview, producing small binaries without bundling Chromium. Go methods are bound and callable from JavaScript.
**Usage:** "Wails gives us Tauri-sized binaries, but we keep the backend in Go."
**Related:** Tauri, Electron, WebView2, Go
**Plain:** A tool for building small desktop apps where the screens are made like a web page and the logic is written in the Go language.
**Simple:** A shop window display using the mall's own glass instead of bringing a whole new storefront.

### WebContentsView (BrowserView)
**Meaning:** An Electron API for embedding additional web contents, each with its own renderer, inside a window alongside or over the main page, such as a browser tab area. WebContentsView replaced the deprecated BrowserView in recent Electron versions.
**Usage:** "Use a WebContentsView for the docs panel instead of an iframe so it's isolated."
**Related:** renderer process (Electron), main process (Electron), webview tag, Electron
**Plain:** A feature of Electron that places an extra, separate web page inside an app window, like a second browser panel.
**Simple:** Mounting a second TV inside a picture frame on the same wall, each with its own channel.

### wxWidgets
**Meaning:** An open-source C++ GUI toolkit that wraps each platform's native widgets, Win32, Cocoa and GTK, so apps get a genuinely native look and feel from one codebase. Bindings exist for other languages such as wxPython.
**Usage:** "We chose wxWidgets because the dialogs must look exactly native on all three platforms."
**Related:** Native look and feel, Qt, GTK, Win32
**Plain:** A toolkit for building programs that run on Windows, Mac and Linux while using each system's real built-in buttons and menus.
**Simple:** A universal remote that presses each TV's own buttons instead of offering its own.

### QObject (Qt object model)
**Meaning:** The base class of most Qt types, providing signals and slots, properties, events and parent-child ownership. Its objects cannot be copied, and deleting a parent deletes its children.
**Usage:** "Give the dialog a parent QObject so it gets cleaned up with the window."
**Related:** signal-slot, moc, Qt property system, QWidgets
**Plain:** The basic building block of apps made with Qt, which lets parts of the app send each other messages.
**Simple:** A family tree in which moving house takes all the children along with the parents.

### moc (Meta-Object Compiler, Q_OBJECT)
**Meaning:** A Qt tool that reads C++ headers containing the Q_OBJECT macro and generates extra code for signals, slots and runtime type information. Forgetting to run it causes undefined vtable linker errors.
**Usage:** "The undefined vtable error means moc never ran on that header, so re-run CMake."
**Related:** QObject, signal-slot, qmake, code generation
**Plain:** A helper program that writes the extra code Qt needs before the app is built.
**Simple:** A secretary who reads your draft and fills in the standard forms that go with it.

### Qt property system (Q_PROPERTY)
**Meaning:** A mechanism for declaring named properties on a QObject with a getter, an optional setter and a change signal, readable at runtime. QML bindings rely on the change signal to stay up to date.
**Usage:** "The label never updates because the Q_PROPERTY has no notify signal."
**Related:** QObject, QML, signal-slot, data binding
**Plain:** A way to label values in a Qt app so other parts can read them and hear when they change.
**Simple:** A museum exhibit with a label and a bell that rings when the label is updated.

### Qt model/view (QAbstractItemModel)
**Meaning:** Qt's split between a model that provides data and views that show it as lists, tables or trees, with delegates drawing the cells. Views ask only for visible rows, so large data sets stay fast.
**Usage:** "Don't fill a QTableWidget with a million rows, write a Qt model."
**Related:** MVC, tree view, data grid, virtual scrolling
**Plain:** Keeps the data separate from how it is shown, so the same data can appear as a list, table or tree.
**Simple:** One warehouse of goods with several shop windows, each showing a small part of the stock.

### QThread (worker object)
**Meaning:** Qt's class for managing a thread, usually by moving a worker object into it and talking through queued signals. Widgets may only be touched from the main thread.
**Usage:** "Run the import in a worker on a QThread and send progress back with a signal."
**Related:** signal-slot, main-thread blocking, QObject, UI dispatcher
**Plain:** Lets a Qt app do slow work on the side while the window keeps responding.
**Simple:** A cook in the back kitchen sends plates through a hatch so the waiter never leaves the diners.

### Qt Style Sheets (QSS)
**Meaning:** A CSS-like language for styling Qt Widgets with colours, borders and padding. Heavy use can override native styling and slow down large interfaces, and it does not apply to Qt Quick.
**Usage:** "The checkbox lost its native look because the Qt Style Sheet sets a border on it."
**Related:** QWidgets, native look and feel, Qt, CSS
**Plain:** A way to change the colours and shapes in some Qt apps using rules similar to those for websites.
**Simple:** A dress code that says all door handles must be blue and round.

### Qt Designer (.ui file)
**Meaning:** A visual editor for laying out Qt Widgets forms, saved as XML files that become code at build time or are loaded at runtime. It is available on its own and inside Qt Creator.
**Usage:** "Change the layout in Qt Designer, not in the generated header."
**Related:** Qt Creator, QWidgets, Interface Builder, moc
**Plain:** A drag-and-drop tool for arranging the buttons and fields in a Qt window.
**Simple:** Arranging furniture on a floor plan before the movers arrive.

### Qt Creator
**Meaning:** The cross-platform development environment made for Qt, with code editing, form design, debugging and build kit management. It also works for ordinary C++ and CMake projects.
**Usage:** "Pick the MSVC kit in Qt Creator, because the prebuilt libraries don't match MinGW."
**Related:** Qt, Qt Designer, qmake, IDE
**Plain:** The main workshop program for building apps with Qt.
**Simple:** A workbench with the saw, drill and plans for one particular kind of furniture.

### PySide6 (Qt for Python, PyQt)
**Meaning:** The official Python bindings for Qt 6, available under the LGPL or a commercial licence. PyQt is a separate third-party binding with a very similar API but GPL or commercial terms.
**Usage:** "We chose PySide6 over PyQt because the app is closed source."
**Related:** Qt, Tkinter, PyInstaller, software licensing
**Plain:** Lets developers build Qt desktop apps in the Python language.
**Simple:** A foreign film with good subtitles: the same film, followed in your language.

### windeployqt (macdeployqt)
**Meaning:** Qt command-line tools that copy the libraries, plugins and QML modules an app needs next to its executable. Skipping this step typically gives a missing platform plugin error on other machines.
**Usage:** "It only runs on your PC because nobody ran windeployqt on the release folder."
**Related:** Qt, Visual C++ Redistributable, PyInstaller, DLL
**Plain:** A tool that gathers all the extra files a Qt app needs so it runs on other computers.
**Simple:** Packing the charger and cables along with the laptop before a trip.

### egui (eframe)
**Meaning:** A pure Rust immediate mode GUI library that runs natively and in the browser. The eframe package supplies the window and app shell, making it popular for small tools.
**Usage:** "egui was enough for the log viewer, and it also runs as a web page."
**Related:** Dear ImGui, immediate mode GUI, Slint, Tauri
**Plain:** A simple toolkit for making small app windows in the Rust language.
**Simple:** A folding camp table: quick to set up and useful almost anywhere.

### Slint
**Meaning:** A declarative GUI toolkit for desktop and embedded devices with its own markup language and APIs for Rust, C++, JavaScript and Python. Markup is compiled, which keeps resource use low.
**Usage:** "Slint runs on the device's small display and on our desktop simulator."
**Related:** QML, egui, Qt, embedded Linux
**Plain:** A toolkit for building screens for both computers and small devices, described in a compact layout language.
**Simple:** One sewing pattern that works for both a doll's coat and an adult's.

### Neutralinojs
**Meaning:** A lightweight framework for desktop apps in HTML and JavaScript that uses the system webview and a small native process instead of bundling Chromium and Node.js. Apps are small but behave differently across webviews.
**Usage:** "Neutralinojs kept the download tiny, but we had to test on every system's webview."
**Related:** Tauri, Electron, webview, Electrobun
**Plain:** A way to build small desktop apps with web technology by using the browser engine already on the computer.
**Simple:** A band that brings only its instruments and uses the venue's speakers.

### Electrobun
**Meaning:** A framework for building desktop apps in TypeScript or native languages such as Rust and Go, using the system webview or a bundled Chromium. It began on the Bun runtime, and version 2 lets developers choose others. It includes small patch-based updates and is much younger than Electron.
**Usage:** "Electrobun looks good for the prototype, but check its Linux support first."
**Related:** Electron, Tauri, Bun, delta update
**Plain:** A newer toolkit for making desktop apps with web-style code that aims for small downloads.
**Simple:** A new electric scooter brand: lighter than a car, with fewer garages that know it.

### GPUI
**Meaning:** A GPU-accelerated Rust UI framework created by the makers of the Zed editor. It moved into its own repository in December 2026, and its interface can still change between versions.
**Usage:** "We looked at GPUI for the editor pane because of its text rendering speed."
**Related:** egui, hardware acceleration, retained mode UI, Slint
**Plain:** A toolkit for building very fast desktop app interfaces that are drawn by the graphics chip.
**Simple:** A sign painter replaced by a printing press that redraws the whole poster instantly.

### pywebview
**Meaning:** A small Python library that opens a native window with the system webview, so a Python program can have an HTML interface. JavaScript in the page can call exposed Python functions.
**Usage:** "Wrap the local dashboard in pywebview so users get a window instead of a browser tab."
**Related:** webview, PySide6, Tkinter, PyInstaller
**Plain:** Gives a Python program a window that shows a web-style interface.
**Simple:** Putting a picture frame around a web page so it hangs on the wall by itself.

### JUCE
**Meaning:** A C++ framework for audio applications and plug-ins, building VST3, Audio Unit, AAX and standalone versions from one codebase. It covers audio processing as well as the interface.
**Usage:** "JUCE gives us the VST3 and Audio Unit builds from the same project."
**Related:** widget toolkit, Qt, volume / audio session integration, real-time audio thread
**Plain:** A toolkit for making music software and add-on effects for music programs.
**Simple:** One guitar pedal design sold with plugs for every brand of amplifier.

### session partition (Electron session)
**Meaning:** A named storage area in Electron holding cookies, cache and permissions for one or more web contents. Partitions starting with persist: are kept on disk; others live only in memory.
**Usage:** "Give each account its own session partition so the logins don't overwrite each other."
**Related:** webContents, BrowserWindow, permission prompts, cookie
**Plain:** A separate compartment for website data in an app, so two accounts can be open without mixing.
**Simple:** Two people sharing a wardrobe, each with a locked half.

### safeStorage (Electron)
**Meaning:** An Electron API that encrypts strings with a key protected by the operating system, such as Keychain or DPAPI. On Linux without a secret store it may fall back to weak protection, so check the backend.
**Usage:** "Encrypt the refresh token with safeStorage before writing it to the settings file."
**Related:** DPAPI, Keychain, Secret Service, credential vaulting principles
**Plain:** Lets an Electron app scramble secrets such as login tokens, using the computer's own protection.
**Simple:** A hotel safe: the item stays in your room, but the hotel supplies the lock.

### ready-to-show event (Electron)
**Meaning:** A BrowserWindow event fired when the page has rendered for the first time while the window is still hidden. Showing the window then avoids a white flash at startup.
**Usage:** "Create the window hidden and show it on ready-to-show."
**Related:** BrowserWindow, splash window, startup profiling, renderer process
**Plain:** A signal that a window's content is drawn, so the app can reveal it without a blank flash.
**Simple:** The curtain rises only once the actors are in place.

### MessagePort (Electron MessageChannelMain)
**Meaning:** A direct two-way channel that Electron processes can hand to each other, letting renderers or utility processes talk without routing every message through the main process.
**Usage:** "Send the audio data over a MessagePort so the main process isn't the bottleneck."
**Related:** IPC, utility process, ipcMain / ipcRenderer, inter-window communication
**Plain:** A private line between two parts of an app, so messages need not pass through the centre.
**Simple:** Two departments get a direct phone line instead of asking the receptionist to relay each sentence.

### electron-vite
**Meaning:** A build tool that configures Vite for all three parts of an Electron app: main, preload and renderer. It adds hot reloading for the interface and quick restarts for the main process.
**Usage:** "Moving to electron-vite cut our dev startup from a minute to seconds."
**Related:** Vite, preload script, electron-builder / Electron Forge, Hot module replacement
**Plain:** A tool that makes it faster to see changes while building an Electron app.
**Simple:** A kitchen where you taste after each pinch of salt instead of recooking the dish.

### Electron release cadence (Electron support policy)
**Meaning:** Electron publishes a new major version about every eight weeks, following Chromium, and supports the latest three stable majors. Apps that fall behind stop getting browser security fixes.
**Usage:** "We're four majors behind on Electron, so we no longer get Chromium security patches."
**Related:** Electron, Electron ABI, Chromium embedded build, embedded browser security
**Plain:** Electron gets a big update roughly every two months, and only the newest three versions still get fixes.
**Simple:** Milk with a printed date: skip shopping for too long and what you have goes off.

### Tauri sidecar (sidecar binary, bundled executable)
**Meaning:** An extra executable shipped inside a desktop app and started by it, such as a Python backend or FFmpeg. It needs a build per platform, must be signed too, and must be stopped when the app exits.
**Usage:** "Ship the converter as a sidecar and kill it when the window closes."
**Related:** Tauri, sidecar container, nested code signing, utility process
**Plain:** A helper program packed inside an app that the app starts when it needs it.
**Simple:** A tow truck carrying its own small forklift for jobs the truck cannot do.

### tauri.conf.json (Tauri configuration)
**Meaning:** The main Tauri config file that sets the app identifier, windows, build commands, bundle formats, security policy and updater settings. Permissions are usually defined separately in capability files.
**Usage:** "Set the content security policy in tauri.conf.json before the release build."
**Related:** Tauri, capability, bundle identifier, release manifest
**Plain:** The settings file that describes a Tauri app: its name, its windows and how it is packaged.
**Simple:** The order form for a custom van: size, doors, paint and name on the side.

### WRY and TAO (Tauri webview and window libraries)
**Meaning:** The Rust libraries underneath Tauri: WRY gives one interface over WebView2, WKWebView and WebKitGTK, while TAO creates windows and handles their events.
**Usage:** "That rendering bug comes from WebKitGTK, not from WRY."
**Related:** Tauri, webview, WebView2, WebKitGTK
**Plain:** Two building blocks inside Tauri: one shows web content and the other manages the window around it.
**Simple:** One company supplies the window glass, the other the frame it sits in.

### Chromium (Electron's browser engine)
**Meaning:** The open-source browser project that Electron bundles to draw its windows with HTML, CSS and JavaScript. Every app ships its own copy, which gives the same rendering everywhere but adds size and means security fixes arrive only with an Electron update.
**Usage:** "That CSS feature depends on the Chromium version inside our Electron release."
**Related:** Electron vs Tauri, GPU process (Chromium), V8 (JavaScript engine in Electron)
**Plain:** The inner workings of a web browser, packed inside some desktop programs to draw their screens.
**Simple:** A food truck that brings its own full kitchen: it cooks the same everywhere, but it is heavy to drive.

### Node.js (in Electron)
**Meaning:** The JavaScript runtime built into Electron that gives the main process access to files, processes and other system features. Renderer windows have it turned off by default and should reach those abilities through a preload script and IPC.
**Usage:** "Don't enable Node in the renderer just to read a file, expose one function from preload."
**Related:** Electron app structure (main, preload, renderer), V8 (JavaScript engine in Electron), npm
**Plain:** The part that lets a program written in JavaScript do computer things like opening files, which a normal web page can't.
**Simple:** A backstage pass: the crew member may enter the storeroom, while the audience has to ask them.

### V8 (JavaScript engine in Electron)
**Meaning:** Google's engine that compiles and runs JavaScript in both Electron's main and renderer processes. Each instance manages its own heap with a size limit, and tools such as bytecode caching can reduce startup parsing work.
**Usage:** "The import dies with a V8 heap out of memory error, stream the file instead."
**Related:** Node.js (in Electron), garbage collection (GC pause), Chromium (Electron's browser engine)
**Plain:** The engine that actually runs JavaScript code inside these programs, and tidies up its memory.
**Simple:** The motor in a car: you press the pedals in the driver's seat, and it does the actual turning.

### JavaScript (desktop apps)
**Meaning:** The language used for the interface of Electron and Tauri apps, and in Electron also for the main process. Web skills carry over, but desktop work adds windows, local files, inter-process messages and installed updates.
**Usage:** "Our front end is plain JavaScript, only the file access goes through the Rust side."
**Related:** TypeScript (desktop apps), Electron vs Tauri, Node.js (in Electron)
**Plain:** The programming language of websites, which can also be used to build programs you install on your computer.
**Simple:** A recipe writer who cooked only for a café now runs a home delivery service: same cooking, new logistics.

### TypeScript (desktop apps)
**Meaning:** JavaScript with static types, compiled to JavaScript before it runs. In Electron and Tauri apps, shared types can describe the messages between interface and native side, catching mismatches while coding, though incoming data still needs checking at run time.
**Usage:** "Put the IPC types in a shared file so renaming a channel breaks the build, not the app."
**Related:** typed IPC (electron-trpc, type-safe channels), JavaScript (desktop apps), preload script
**Plain:** JavaScript with labels saying what kind of information goes where, so many mistakes are spotted early.
**Simple:** Labeled sockets and plugs: a wrong connection is noticed while wiring, not when you switch on.

### Rust backend (Tauri core)
**Meaning:** The native side of a Tauri app, written in Rust, that creates windows and owns access to files, processes and the system. The web front end asks it to act through commands and events, limited by the app's permissions.
**Usage:** "Do the encryption in the Rust backend and just send the front end the result."
**Related:** invoke (Tauri invoke), Tauri permissions (ACL files), Tauri state (tauri::State)
**Plain:** The behind-the-scenes half of a Tauri program, written in the Rust language, that does the jobs the screen part may not.
**Simple:** A bank teller behind the glass: you request, and they handle the vault according to the rules.

### React in desktop apps (Vue, Svelte front end)
**Meaning:** Using web UI libraries such as React, Vue or Svelte to build the interface inside an Electron, Tauri or other webview shell. The library manages the page; native features like menus, dialogs and file access come from the host.
**Usage:** "The settings window is just another React route, but the file picker is the native one."
**Related:** JavaScript (desktop apps), webview, state management (desktop)
**Plain:** Tools made for building websites can also build the screens of desktop programs that show a web page inside.
**Simple:** The same furniture kit furnishes a shop and a home; the plumbing comes from the building.

### Electron vs Tauri
**Meaning:** Two ways to build desktop apps with web interfaces. Electron bundles Chromium and Node.js, giving consistent behavior and larger downloads. Tauri uses the system's webview with a Rust core, giving smaller apps whose rendering varies by platform.
**Usage:** "If size matters, try Tauri, but budget time for testing on the macOS and Linux webviews."
**Related:** Chromium (Electron's browser engine), Rust backend (Tauri core), webview differences (Safari vs Chromium rendering)
**Plain:** Two popular kits for turning web technology into desktop programs. One brings its own browser, the other borrows the computer's.
**Simple:** Taking your own towel to every hotel is heavy but predictable; using theirs is light but varies.

### Electron Fiddle
**Meaning:** An official app from the Electron project for writing and running small Electron examples, switching between Electron versions and sharing snippets. It is handy for reproducing a bug outside your own codebase.
**Usage:** "Reproduce it in Electron Fiddle and try two versions before filing the bug."
**Related:** Electron app structure (main, preload, renderer), Electron Forge makers, minimal reproducible example
**Plain:** A small playground program where developers can quickly try out ideas for Electron.
**Simple:** A test bench where you wire up just one lamp to see whether the switch or the house is at fault.

### Electron app structure (main, preload, renderer)
**Meaning:** The three script roles in Electron. The main process controls the app and its windows, each renderer shows a page, and the preload script runs before the page to expose a narrow, safe API between them.
**Usage:** "File writes go in main, the button lives in the renderer, preload connects the two."
**Related:** contextBridge, IPC, multi-process architecture
**Plain:** An Electron program is split into a boss part, a screen part and a go-between that passes approved requests.
**Simple:** A manager runs the office, the front desk meets visitors, and an intercom with set buttons links them.

### package.json main field (Electron entry)
**Meaning:** The entry in package.json that names the script Electron runs first as the main process. If it points to the wrong file, for instance a source file that the build did not emit, the packaged app fails to start.
**Usage:** "The build outputs to dist now, update the main field or Electron can't find the entry."
**Related:** Electron app structure (main, preload, renderer), app.whenReady, Electron Packager
**Plain:** A line in the project's description file that tells Electron where the program begins.
**Simple:** A note on the cover of a manual saying 'start on page 3': if that page moved, the reader is lost.

### loadURL and loadFile
**Meaning:** BrowserWindow methods that fill a window with content. loadFile opens a local HTML file by path, and loadURL opens an address such as a development server or custom protocol. Loading untrusted remote pages requires strict security settings.
**Usage:** "In dev we loadURL the Vite server, in the packaged app we loadFile the built index."
**Related:** white screen (blank Electron window), app.isPackaged (development vs production mode), BrowserWindow
**Plain:** Two commands that tell a program's window what page to show: one from a web address, one from a file on your computer.
**Simple:** A picture frame can show a photo from your drawer or a live feed from elsewhere.

### white screen (blank Electron window)
**Meaning:** A window that opens but shows nothing, often because the packaged app has wrong asset paths, a missing file, a script error or a route the router does not match. Developer tools and load-failure events reveal the cause.
**Usage:** "White screen only in the installed build, the script paths start with a slash instead of being relative."
**Related:** loadURL and loadFile, app.isPackaged (development vs production mode), render-process-gone
**Plain:** The program opens but its window stays empty, usually because it couldn't find or run what should fill it.
**Simple:** A projector is on, but the slides were left at home, so the wall stays blank.

### app.whenReady
**Meaning:** An Electron method returning a promise that resolves once the app has finished initializing. Windows, tray icons and many other APIs must be created after it, and calling them earlier throws or misbehaves.
**Usage:** "Create the tray inside app.whenReady, not at the top of the file."
**Related:** app startup (launch sequence), window-all-closed event, Electron app structure (main, preload, renderer)
**Plain:** A signal that the program has finished getting ready and may now open windows.
**Simple:** A restaurant doesn't seat guests until the ovens are warm and someone flips the sign to open.

### window-all-closed event
**Meaning:** An Electron app event fired when the last window closes. Subscribing lets the app decide whether to quit; by convention Windows and Linux apps quit, while macOS apps often stay running in the Dock.
**Usage:** "Call app.quit in window-all-closed, except on macOS."
**Related:** before-quit and will-quit, app lifecycle, system tray
**Plain:** A notice that you've closed every window, so the program can choose to exit or wait in the background.
**Simple:** The last guest leaves: some hosts lock up at once, others leave the light on in case someone returns.

### before-quit and will-quit
**Meaning:** Electron app events during shutdown. before-quit fires when quitting starts, before windows are closed, and will-quit after all windows have closed, just before exit. Calling preventDefault can delay quitting for cleanup, which must then quit again.
**Usage:** "Flush the database in will-quit, then call app.quit once it's done."
**Related:** window-all-closed event, app shutdown (graceful exit), app lifecycle
**Plain:** Two warnings a program gets while closing, giving it a chance to tidy up and save.
**Simple:** 'We're closing soon' while customers are still inside, then 'doors are empty' just before locking.

### app.getPath
**Meaning:** An Electron method that returns the correct system folder for a name such as userData, temp, downloads or documents. It saves the app from hard-coding platform paths that differ between operating systems and users.
**Usage:** "Write the log under app.getPath('logs') instead of next to the executable."
**Related:** user data directory (userData), known folders (SHGetKnownFolderPath), cache directory
**Plain:** A command that tells a program where the right folder is on this particular computer.
**Simple:** Asking at a hotel desk where the luggage room is, instead of guessing from another hotel.

### app.isPackaged (development vs production mode)
**Meaning:** An Electron property that is true when the app runs from a packaged build and false during local development. Code uses it to choose between a dev server and built files, and to keep developer tools out of releases.
**Usage:** "Only open DevTools automatically when app.isPackaged is false."
**Related:** loadURL and loadFile, debug build vs release build, process.resourcesPath (extraResources)
**Plain:** A yes-or-no check of whether this is the finished installed program or a developer's test run.
**Simple:** A theater knowing whether it's rehearsal, when notes are allowed on stage, or opening night.

### process.resourcesPath (extraResources)
**Meaning:** The path to a packaged Electron app's resources folder. Files listed under electron-builder's extraResources are copied there outside the archive, so the app builds their location from this value rather than from source folder paths.
**Usage:** "The bundled ffmpeg is under process.resourcesPath in production, not in our project folder."
**Related:** app.asar.unpacked (asarUnpack), app.isPackaged (development vs production mode), asar archive
**Plain:** The place where extra files shipped with an installed program end up, and how the program finds it.
**Simple:** After a move, the tools are in the new garage, so you look there and not in the old shed.

### app.asar.unpacked (asarUnpack)
**Meaning:** A folder beside an Electron app's asar archive holding files that must exist as real files on disk, such as native modules or helper executables. The asarUnpack build option decides which files go there.
**Usage:** "Spawning the binary fails with ENOENT, add it to asarUnpack."
**Related:** asar archive, process.resourcesPath (extraResources), prebuilt native addon (prebuildify, prebuild-install)
**Plain:** Some files can't work while packed inside the program's single bundle, so they are kept loose next to it.
**Simple:** Most things travel in a sealed box, but the fire extinguisher stays outside where it can be used.

### Menu.buildFromTemplate (Menu and MenuItem roles)
**Meaning:** An Electron method that builds application or context menus from an array of item descriptions. Items with a role such as copy, paste or quit get the platform's standard behavior, label and usually shortcut without custom code.
**Usage:** "Use role: 'copy' in the template, our handmade copy item doesn't work in text fields."
**Related:** app command (command system, action), keyboard accelerator, context menu
**Plain:** A way to create a program's menus from a list, with common items like Copy working by themselves.
**Simple:** Ordering a standard set of door signs by name instead of painting each one yourself.

### desktopCapturer
**Meaning:** An Electron module that lists screens and windows available for capture, so an app can record or share them through the web media APIs. The operating system may require the user's screen recording permission, notably on macOS.
**Usage:** "desktopCapturer returns black thumbnails until the user grants screen recording on the Mac."
**Related:** setPermissionRequestHandler, getDisplayMedia, screen recording permission
**Plain:** A tool that lets a program see which screens and windows it could record, with your permission.
**Simple:** A photographer gets a list of rooms, but still needs your consent before taking pictures in them.

### net module (Electron)
**Meaning:** An Electron module for making HTTP requests from the main process using Chromium's networking stack. It follows the system proxy settings and certificate store more naturally than Node's http module, which helps in company networks.
**Usage:** "Switch the update check to net.fetch, Node's request ignores the office proxy."
**Related:** corporate proxy (firewall blocking updates), webRequest (Electron request interception), Node.js (in Electron)
**Plain:** A way for an Electron program to fetch things from the internet the same way a browser would.
**Simple:** Sending mail through the office's own mailroom, which already knows the route out of the building.

### webRequest (Electron request interception)
**Meaning:** An Electron session API for observing, blocking or modifying network requests and response headers made by pages. Apps use it to add authentication headers, filter traffic or set security headers. Loosening protections such as CORS globally is risky.
**Usage:** "Add the content security policy header with onHeadersReceived."
**Related:** net module (Electron), Content Security Policy, setPermissionRequestHandler
**Plain:** A checkpoint where the program can look at, change or stop what its window sends and receives over the internet.
**Simple:** A guard at the loading dock checks each delivery, adds a label or turns it away.

### setPermissionRequestHandler
**Meaning:** An Electron session method that decides whether pages may use features such as camera, microphone, location or notifications. Without a handler, Electron approves permission requests automatically, so apps loading remote content should check the origin and deny by default.
**Usage:** "Set a permission handler that only lets our own origin use the microphone."
**Related:** desktopCapturer, webRequest (Electron request interception), context isolation
**Plain:** The program's rule for whether a page inside it may use your camera, location and the like.
**Simple:** A receptionist decides which visitors get a key to which room, instead of leaving all doors open.

### webview tag
**Meaning:** An Electron element that embeds another page inside a window as a separate guest. The Electron project discourages it because of stability and security concerns, suggesting an iframe or a view managed by the main process instead.
**Usage:** "Don't start with the webview tag, use a WebContentsView for the embedded page."
**Related:** WebContentsView, iframe, Electron app structure (main, preload, renderer)
**Plain:** An old way of showing one web page inside a program's own page, which is no longer recommended.
**Simple:** A shaky shelf bracket that still holds, but the maker advises using the newer one.

### offscreen rendering (Electron)
**Meaning:** A BrowserWindow mode where page output is delivered as images or textures to the main process instead of being shown in a window. It is used for thumbnails, video compositing or drawing web content inside another surface.
**Usage:** "Render the report offscreen and grab the frames, no window needed."
**Related:** GPU process (Chromium), desktopCapturer, paint event
**Plain:** The program draws a web page in memory, like taking pictures of it, without ever showing a window.
**Simple:** A chef plates a dish in the back just to photograph it for the menu.

### backgroundThrottling
**Meaning:** A BrowserWindow web preference, on by default, that slows timers and animations in hidden or minimized pages to save power. Turning it off keeps time-sensitive work running, at the cost of more CPU and battery use.
**Usage:** "The countdown drifts when minimized, set backgroundThrottling to false for that window."
**Related:** battery impact (energy usage), timer (UI timer vs background timer), CPU usage (idle CPU)
**Plain:** A switch deciding whether a hidden window slows down to save energy or keeps running at full pace.
**Simple:** Escalators that slow when nobody is on them save power, unless you tell them to keep full speed.

### GPU process (Chromium)
**Meaning:** A separate process in Chromium-based apps that talks to the graphics driver and composites what windows show. If a driver fault crashes it, Chromium can restart it without taking down the whole app.
**Usage:** "The log shows the GPU process crashing repeatedly on that old driver."
**Related:** multi-process architecture, disable-gpu (app.disableHardwareAcceleration), render-process-gone
**Plain:** A separate helper that handles drawing with the graphics chip, so a graphics fault doesn't close everything.
**Simple:** A separate fuse for the stage lights: when it blows, reset it while the show's other systems stay on.

### disable-gpu (app.disableHardwareAcceleration)
**Meaning:** A switch or Electron call that stops the app from using graphics hardware for rendering, falling back to software. It must be set before the app is ready. It works around driver glitches and black windows but raises CPU use.
**Usage:** "Add a setting to disable hardware acceleration for users seeing black boxes."
**Related:** GPU process (Chromium), command-line switches (app.commandLine), CPU usage (idle CPU)
**Plain:** An option to stop using the graphics chip when it causes strange pictures, letting the main processor draw instead.
**Simple:** When the electric mixer sputters, you whisk by hand: slower and more tiring, but it works.

### command-line switches (app.commandLine)
**Meaning:** Chromium and Node options applied to an Electron app at startup, added in code with app.commandLine.appendSwitch or passed when launching. Many must be set before the ready event, and some weaken security if shipped.
**Usage:** "Append the switch before app is ready, otherwise Chromium ignores it."
**Related:** argv handling (desktop), disable-gpu (app.disableHardwareAcceleration), app.whenReady
**Plain:** Settings handed to the built-in browser engine as the program starts, to change how it behaves.
**Simple:** Setting the oven's mode before preheating, because changing it halfway has no effect on this model.

### render-process-gone
**Meaning:** An Electron event reporting that a renderer process ended unexpectedly, with a reason such as a crash, being killed or running out of memory. The app can log it and reload or recreate the window instead of leaving it blank.
**Usage:** "Listen for render-process-gone and offer to reload the window."
**Related:** unresponsive event, multi-process architecture, crash recovery (document recovery)
**Plain:** A notice that the part drawing a window has died, so the program can react.
**Simple:** A screen in a station goes dark, and an alarm tells staff to restart that one display.

### unresponsive event
**Meaning:** An Electron event fired when a window's page stops answering, usually because its JavaScript is stuck in a long task. A matching responsive event follows if it recovers, and the app can meanwhile offer to wait or reload.
**Usage:** "We log the unresponsive event to find which action blocks the renderer."
**Related:** render-process-gone, web worker (Electron renderer), responsiveness (UI latency)
**Plain:** A signal that a window has stopped reacting, though it has not crashed.
**Simple:** Someone on a call goes silent but is still connected, so you ask whether to hold or redial.

### structured clone (object could not be cloned)
**Meaning:** The algorithm Electron uses to copy values sent over IPC. Plain objects, arrays, maps and dates work, while functions, DOM nodes and some host objects cannot be copied and cause an error. Class instances lose their methods.
**Usage:** "'An object could not be cloned' means you passed a function through IPC."
**Related:** IPC overhead (serialization cost), serialization (saving objects), contextBridge
**Plain:** Messages between parts of a program are copies, and some kinds of things, like actions in code, can't be copied.
**Simple:** You can fax a drawing of a dog, but not the dog.

### ipcRenderer.sendSync
**Meaning:** An Electron call that sends a message to the main process and blocks the renderer until a reply arrives. The window freezes meanwhile, and a missing reply hangs it, so asynchronous invoke is preferred.
**Usage:** "Replace sendSync with invoke, every settings read is stalling the UI."
**Related:** IPC, UI thread (main thread), unresponsive event
**Plain:** A request where the window stops completely until it gets an answer.
**Simple:** Holding your breath until someone replies to your text message.

### typed IPC (electron-trpc, type-safe channels)
**Meaning:** Sharing type definitions between Electron's main and renderer code so channel names, arguments and results are checked by the compiler. Libraries such as electron-trpc or hand-written contracts do this; runtime validation is still needed for untrusted input.
**Usage:** "With typed channels, renaming a handler shows errors everywhere it's called."
**Related:** TypeScript (desktop apps), contextBridge, structured clone (object could not be cloned)
**Plain:** Writing down exactly what messages the parts of a program send each other, so mistakes show up while coding.
**Simple:** Two departments agree on one order form, so a missing field is caught before it is sent.

### MODULE_VERSION mismatch (NODE_MODULE_VERSION error)
**Meaning:** A load error saying a native module was compiled for a different Node ABI than the one running it. It is common when a package built for system Node is used in Electron, and is fixed by rebuilding for the Electron version.
**Usage:** "Run electron-rebuild after upgrading Electron or better-sqlite3 won't load."
**Related:** prebuilt native addon (prebuildify, prebuild-install), Node.js (in Electron), better-sqlite3 (native SQLite module)
**Plain:** A compiled add-on was made for a different version than the one in use, so it refuses to load.
**Simple:** A spare part for last year's model doesn't fit this year's machine, even though it looks the same.

### hot module replacement (HMR in Electron)
**Meaning:** Swapping changed interface code into a running development window without a full reload, often keeping its state. It applies to renderer code through a dev server; changes to the main process or preload usually need a restart or reload.
**Usage:** "The button updated via HMR, but your main process change needs a restart."
**Related:** loadURL and loadFile, Electron app structure (main, preload, renderer), dev server
**Plain:** While developing, changes to the screen appear almost at once without closing the program.
**Simple:** Swapping one picture on the wall while the party carries on around it.

### prebuilt native addon (prebuildify, prebuild-install)
**Meaning:** A Node native module published with binaries already compiled for common platforms and architectures, so installing or packaging needs no compiler. Tools such as prebuildify bundle them in the package, and prebuild-install downloads them.
**Usage:** "There's no prebuild for Windows on ARM yet, so CI has to compile the addon."
**Related:** MODULE_VERSION mismatch (NODE_MODULE_VERSION error), app.asar.unpacked (asarUnpack), Node-API
**Plain:** A ready-made piece of machine code that comes with an add-on, so you don't have to build it yourself.
**Simple:** Buying a shelf already assembled in the sizes most people need.

### Electron Packager
**Meaning:** A tool that combines your app's code with the Electron binaries into a runnable app folder or bundle for a chosen platform and architecture. It does not create installers by itself; Electron Forge uses it for the packaging step.
**Usage:** "Packager gives you the app folder, you still need a maker for the installer."
**Related:** Electron Forge makers, asar archive, code signing
**Plain:** A tool that wraps your code together with everything Electron needs into a program that can run.
**Simple:** Putting a toy and its batteries into one ready-to-use box, before any gift wrapping.

### Electron Forge makers
**Meaning:** Plugins in Electron Forge that turn a packaged app into distributable formats, such as DMG, ZIP, deb, rpm or a Squirrel installer for Windows. Each maker has platform requirements, so builds usually run on each target system.
**Usage:** "Add the deb maker to the Forge config so Linux users get a package."
**Related:** Electron Packager, installer, code signing
**Plain:** Add-ons that turn your finished program into the download types each kind of computer expects.
**Simple:** The same cake boxed three ways: for the shop counter, for mailing and for a gift table.

### Spectron (deprecated Electron testing)
**Meaning:** A former official end-to-end testing library for Electron that is deprecated and no longer supported by current Electron versions. Projects move to Playwright's Electron support or WebdriverIO.
**Usage:** "We can't upgrade Electron until the Spectron tests are ported to Playwright."
**Related:** end-to-end test, Playwright, WebdriverIO
**Plain:** An old tool for automatically clicking through Electron programs to test them, now retired.
**Simple:** A discontinued car diagnostic device that can't talk to newer models, so the garage buys another.

### invoke (Tauri invoke)
**Meaning:** The front-end function in Tauri that calls a Rust command by name, passes arguments and returns a promise with the result or error. The command must be registered in Rust, and arguments and results are serialized.
**Usage:** "invoke rejects with 'command not found' because you forgot to add it to the handler list."
**Related:** Rust backend (Tauri core), Tauri event system (emit, listen), Tauri permissions (ACL files)
**Plain:** The way the screen part of a Tauri program asks the behind-the-scenes part to do something and waits for the answer.
**Simple:** Calling room service: you name what you want, give details and wait for it to arrive.

### Tauri event system (emit, listen)
**Meaning:** One-way messages between Tauri's Rust core and its windows. Code emits a named event with a payload and listeners receive it, which suits progress updates and status changes where no direct return value is needed.
**Usage:** "Emit a progress event from Rust and listen for it in the progress bar."
**Related:** invoke (Tauri invoke), Rust backend (Tauri core), progress reporting (IProgress)
**Plain:** A way for parts of the program to announce news to whoever is listening.
**Simple:** A station loudspeaker announces a platform change, and only those who care pay attention.

### Tauri state (tauri::State)
**Meaning:** Rust data registered with the Tauri app, such as a database connection or settings, and handed to commands that ask for it through tauri::State. Because commands can run concurrently, mutable state needs a Mutex or similar.
**Usage:** "Put the connection pool in managed state and take tauri::State in the command."
**Related:** Rust backend (Tauri core), mutex (lock), Tauri setup hook
**Plain:** Information the behind-the-scenes part of a Tauri program keeps in one place and hands to whichever job needs it.
**Simple:** A shared first-aid kit on the wall that any staff member can be handed, one at a time when using it.

### Tauri setup hook
**Meaning:** A function given to the Tauri builder that runs once during startup, with access to the app handle. It is used to create state, register things or open windows. Slow work there delays startup and belongs in a background task.
**Usage:** "Open the database in the setup hook, but run the indexing in a spawned task."
**Related:** Tauri state (tauri::State), app startup (launch sequence), startup time (launch performance)
**Plain:** A spot for one-time preparation when a Tauri program starts.
**Simple:** Laying the tables once before the doors open, not every time a guest sits down.

### tauri-cli (cargo tauri dev, tauri build)
**Meaning:** Tauri's command-line tool. The dev command runs the app with the front-end dev server and rebuilds Rust changes, and the build command produces a release build with platform installers or bundles.
**Usage:** "cargo tauri dev works, but tauri build fails because the front-end dist path is wrong."
**Related:** Tauri bundler, hot module replacement (HMR in Electron), debug build vs release build
**Plain:** Typed commands that let a developer try out a Tauri program and then build the version to hand out.
**Simple:** One button for a rehearsal you can adjust live, another for printing the final tickets.

### Tauri bundler
**Meaning:** The part of the Tauri tooling that packages a built app into formats such as MSI or NSIS on Windows, app and DMG on macOS, and deb, rpm or AppImage on Linux. Signing is configured per platform.
**Usage:** "Configure the bundler targets so CI only produces the NSIS installer on Windows."
**Related:** tauri-cli (cargo tauri dev, tauri build), installer, code signing
**Plain:** The step that turns a Tauri program into the installer file people download.
**Simple:** A packing station that boxes the same product differently for each country it ships to.

### Tauri updater plugin
**Meaning:** The official Tauri plugin that checks an endpoint for a newer version, downloads it and installs it. Updates must be signed with a private key, and the app verifies them with the built-in public key.
**Usage:** "Back up the updater signing key, without it existing installs can't accept new releases."
**Related:** code signing, GitHub Releases (update hosting), update failed error
**Plain:** An add-on that lets a Tauri program update itself, accepting only updates that carry the developer's digital seal.
**Simple:** A courier is let in only with the matching stamp, and losing the stamp means no more deliveries get through.

### Tauri permissions (ACL files)
**Meaning:** Tauri's access rules defining which commands and scopes, such as allowed file paths, a window may use. Permissions are grouped into capability files, and calls not granted are rejected.
**Usage:** "The file read is blocked until you add the permission to that window's capability."
**Related:** invoke (Tauri invoke), Rust backend (Tauri core), least privilege
**Plain:** A written list of what each window of the program is allowed to ask for.
**Simple:** A staff badge that opens the stockroom but not the cash office.

### Tauri mobile
**Meaning:** Tauri's support for building the same project for iOS and Android, sharing the web front end and much Rust code. Platform features may need mobile plugins in Swift or Kotlin, and desktop layouts usually need rework.
**Usage:** "Tauri mobile builds it, but the sidebar layout is unusable on a phone."
**Related:** Rust backend (Tauri core), single codebase (platform-specific code), cross-platform app
**Plain:** The option to turn a Tauri desktop program into a phone app too, with some extra work.
**Simple:** The same play staged in a small room: the script stays, but the set has to be rearranged.

### Evergreen WebView2 Runtime
**Meaning:** The shared, automatically updated Microsoft Edge-based engine that Windows apps use to show web content through WebView2. It is included with current Windows 11; installers should still check for it and install it when missing.
**Usage:** "We use the Evergreen runtime, so engine security fixes arrive without us shipping a release."
**Related:** WebView2 fixed version, Electron vs Tauri, webview differences (Safari vs Chromium rendering)
**Plain:** A browser engine already on many Windows computers that programs can borrow to show web pages, and that updates itself.
**Simple:** Using the building's heating that the landlord maintains, instead of bringing your own heater.

### WebView2 fixed version
**Meaning:** A WebView2 distribution mode where the app ships a specific runtime version with itself. Behavior stays predictable, but the package grows considerably and the developer must release updates to deliver engine security fixes.
**Usage:** "The regulated client wants the fixed version so the engine can't change under them."
**Related:** Evergreen WebView2 Runtime, bundle size (app download size), release (new version)
**Plain:** The program carries its own chosen copy of the browser engine, which only changes when the program does.
**Simple:** Packing your own dictionary: it never changes by surprise, but it also never updates by itself.

### webview differences (Safari vs Chromium rendering)
**Meaning:** Apps that use the system webview run on WebView2 (Chromium) on Windows and WebKit on macOS and Linux. CSS, JavaScript features and media formats can behave differently, and versions follow the user's system, so each platform needs testing.
**Usage:** "The date picker looks fine on Windows but breaks in the Mac webview."
**Related:** Electron vs Tauri, Evergreen WebView2 Runtime, minimum OS version (deployment target)
**Plain:** Different computers use different built-in browser engines, so the same screen can look or act a bit differently.
**Simple:** The same sheet music played on a piano and on a guitar doesn't sound quite alike.

### JavaScript bridge (host object, postMessage)
**Meaning:** The channel between a page in a webview and the native app hosting it, using message posting or exposed host objects. The native side should check the page's origin and validate every message, since page scripts can call it.
**Usage:** "The page posts a message, and the C# side handles only the actions on our allow list."
**Related:** contextBridge, invoke (Tauri invoke), Evergreen WebView2 Runtime
**Plain:** A doorway through which the web page inside a program can talk to the rest of the program.
**Simple:** A serving hatch between kitchen and dining room: only certain requests are passed through.

### QApplication (QGuiApplication, QCoreApplication)
**Meaning:** The object that initializes a Qt program and runs its event loop. QCoreApplication suits non-GUI programs, QGuiApplication adds windows and graphics, and QApplication adds support for Qt Widgets. One instance is created per process.
**Usage:** "You're creating a widget before QApplication exists, that's why it crashes."
**Related:** event loop (main loop), QMainWindow, app startup (launch sequence)
**Plain:** The starting object of a program built with Qt, which keeps it running and reacting to you.
**Simple:** The stage manager who must be in place before any actor walks on, and who cues everything until the end.

### QMainWindow
**Meaning:** A Qt Widgets class for a primary window with a built-in layout for a menu bar, toolbars, dock widgets, a status bar and a central widget. The app's main content goes into the central widget.
**Usage:** "Set the editor as the central widget of the QMainWindow and dock the file tree on the left."
**Related:** QDialog, QLayout (QVBoxLayout, QGridLayout), QApplication (QGuiApplication, QCoreApplication)
**Plain:** A ready-made main window with places for menus, buttons and a status line around your content.
**Simple:** A house shell with spots already planned for the door, windows and shelves; you furnish the middle.

### QDialog
**Meaning:** The Qt Widgets base class for dialog windows such as settings or confirmations, with accept and reject results. open shows it without a nested event loop, while exec blocks until it closes and can cause re-entrancy surprises.
**Usage:** "Use open and connect to the finished signal instead of calling exec here."
**Related:** QMainWindow, modal dialog, re-entrancy (DoEvents problem)
**Plain:** A small pop-up window in a Qt program that asks you something or shows options.
**Simple:** A clerk slides you a short form with OK and Cancel before carrying on.

### QLayout (QVBoxLayout, QGridLayout)
**Meaning:** Qt classes that size and position child widgets automatically, in rows, columns or grids. They adapt to window resizing, fonts, translations and screen scaling far better than fixed coordinates.
**Usage:** "Put the buttons in a layout, the German labels are getting cut off."
**Related:** QMainWindow, display scaling, localization (l10n, translated UI)
**Plain:** Helpers that arrange the buttons and fields in a window and rearrange them when its size changes.
**Simple:** Books on an adjustable shelf slide to fit, instead of each being glued to one spot.

### QPainter (paintEvent)
**Meaning:** Qt's class for 2D drawing of shapes, text and images. Custom widgets draw inside paintEvent, and code requests a repaint with update rather than painting whenever data changes.
**Usage:** "Draw the gauge in paintEvent and just call update when the value changes."
**Related:** QGraphicsView (graphics scene), double buffering (flicker reduction), Skia
**Plain:** The brush of a Qt program, used when a developer draws something custom on screen.
**Simple:** A sign painter repaints the board when asked, reading the current price each time.

### QGraphicsView (graphics scene)
**Meaning:** Qt's framework for showing many 2D items: a QGraphicsScene holds them and a QGraphicsView displays it with scrolling, zooming and selection. It suits diagram and node editors.
**Usage:** "Use a graphics scene for the node editor, we get hit testing and zoom for free."
**Related:** QPainter (paintEvent), drag and drop, canvas
**Plain:** A ready-made board in Qt where many shapes can be moved, zoomed and clicked.
**Simple:** A magnetic board with pieces you can drag around, viewed through a movable magnifying glass.

### Qt parent-child ownership
**Meaning:** A QObject given a parent is destroyed automatically when the parent is destroyed. This simplifies memory management for widgets, but deleting an owned object twice, or keeping a pointer to it afterwards, causes crashes.
**Usage:** "Pass this as the parent and you don't need to delete the timer yourself."
**Related:** QMainWindow, memory leak, dangling pointer
**Plain:** In Qt, when a containing object is thrown away, everything that belongs to it is thrown away too.
**Simple:** Recycle a binder and all the pages clipped inside go with it.

### queued connection (Qt::QueuedConnection)
**Meaning:** A Qt signal-slot connection where the signal posts an event and the slot runs later in the receiver's thread, with arguments copied. It is the usual safe way for workers to update the UI; the receiving thread needs a running event loop.
**Usage:** "Across threads the connection is queued, so register your custom type or the signal won't deliver."
**Related:** signals and slots, UI thread (main thread), event loop (main loop)
**Plain:** A message from one worker is put in another's in-tray and handled when that worker gets to it.
**Simple:** Leaving a note on a colleague's desk instead of interrupting them and grabbing their keyboard.

### QML property binding
**Meaning:** A QML expression assigned to a property that is re-evaluated automatically when the values it reads change. Assigning a plain value to that property from JavaScript later removes the binding.
**Usage:** "The label stopped updating because an assignment in the click handler broke the binding."
**Related:** Qt Quick Controls, data binding, signals and slots
**Plain:** In Qt's screen language, one value can be tied to others so it updates by itself.
**Simple:** A spreadsheet cell with a formula changes when its inputs do, until you type a number over it.

### Qt Quick Controls
**Meaning:** Qt's set of ready-made QML controls such as buttons, sliders, menus and dialogs, with selectable styles. They are the QML counterpart to many Qt Widgets and suit fluid, touch-friendly interfaces.
**Usage:** "Switch the Controls style to Material and check the spacing on desktop."
**Related:** QML property binding, QLayout (QVBoxLayout, QGridLayout), native controls
**Plain:** A box of ready-made buttons, menus and sliders for screens built with Qt's design language.
**Simple:** A set of matching light switches and handles you fit into a house instead of carving your own.

### Qt WebEngine
**Meaning:** A Qt module that embeds a Chromium-based browser view in a Qt app to show web content. It adds considerable size and processes, follows its own security update cycle and supports messaging with C++ through Qt WebChannel.
**Usage:** "Only the help page needs Qt WebEngine, is it worth the extra size?"
**Related:** Chromium (Electron's browser engine), JavaScript bridge (host object, postMessage), bundle size (app download size)
**Plain:** An add-on that lets a Qt program show web pages inside its own window.
**Simple:** Installing a television inside a cabinet: handy, but it is big and needs its own care.

### Qt resource system (.qrc)
**Meaning:** A Qt mechanism that compiles files such as icons, QML and translations into the application binary, listed in a .qrc file or through CMake. Code reads them with paths starting with a colon, so they cannot be lost at install time.
**Usage:** "Add the icon to the qrc, the relative path only works on your machine."
**Related:** resource (embedded resource), asset (bundled asset), CMake (desktop builds)
**Plain:** Pictures and other extra files are baked into the program itself so they can't go missing.
**Simple:** Sewing your name into a coat instead of carrying it on a loose tag.

### Qt Linguist (tr(), .ts files)
**Meaning:** Qt's translation workflow. Developers wrap visible text in tr(), lupdate collects it into .ts files, translators edit them in Qt Linguist and lrelease compiles .qm files that the app loads at run time.
**Usage:** "That string isn't in the .ts file because nobody wrapped it in tr()."
**Related:** localization (l10n, translated UI), string table (localized strings file), pseudo-localization
**Plain:** The tools Qt provides to collect a program's words, translate them and show the right language.
**Simple:** Numbering every sign in a museum, handing the list to translators and swapping in the new cards.

### Qt platform plugin error (could not load "xcb" or "windows")
**Meaning:** A startup failure where Qt cannot load the plugin that connects it to the window system. Typical causes are a missing plugins folder in the deployed app, mismatched Qt files or, on Linux, missing system libraries.
**Usage:** "Run windeployqt, the installer is missing the platforms folder."
**Related:** dependency (runtime dependency), shared library (.so, .dll, .dylib), QApplication (QGuiApplication, QCoreApplication)
**Plain:** A Qt program can't open any window because a file it needs for that kind of computer is missing or broken.
**Simple:** A projector without the right cable: the film is there, but nothing reaches the screen.

### Qt licensing (LGPL vs commercial)
**Meaning:** Most Qt libraries are available under LGPL or GPL open-source licenses or a paid commercial license, and some modules are GPL only. Shipping a closed app under LGPL brings duties, such as letting users replace the Qt libraries.
**Usage:** "Check the module licenses with legal before we link Qt statically."
**Related:** static linking vs dynamic linking, software license, shared library (.so, .dll, .dylib)
**Plain:** The rules for using Qt: free with certain obligations, or paid with fewer of them.
**Simple:** Borrowing a tool for free if you follow the lender's conditions, or renting it on a contract.

### QTest (Qt Test)
**Meaning:** Qt's own framework for unit tests, with helpers to simulate key presses and mouse clicks on widgets, wait for signals and run data-driven and benchmark tests.
**Usage:** "Use QTest to click the button and a signal spy to check it fired."
**Related:** unit test, signals and slots, CMake (desktop builds)
**Plain:** A tool for automatically checking that a Qt program's parts behave as they should.
**Simple:** A robot finger that presses each button on a new remote and checks the television reacts.

### Qt for WebAssembly
**Meaning:** A Qt build target that compiles a Qt C++ app to WebAssembly so it runs in a browser. Browser limits on files, networking, threads and startup size mean some desktop features need changes.
**Usage:** "The demo runs on Qt for WebAssembly, but we can't open local files the same way."
**Related:** WebAssembly, target platform (OS and architecture), web app vs desktop app
**Plain:** A way to run a program made with Qt inside a web page, without installing it.
**Simple:** Performing a street act indoors: most tricks work, but no fire juggling under this roof.

### pyqtSignal (PySide Signal)
**Meaning:** The class attribute used to declare custom Qt signals in Python, named pyqtSignal in PyQt and Signal in PySide. Objects emit it to notify connected slots, which is a safe way to report from worker threads.
**Usage:** "Declare the progress signal on the class, not inside __init__, or it won't connect."
**Related:** signals and slots, queued connection (Qt::QueuedConnection), background thread (worker thread)
**Plain:** A way for parts of a Python program built with Qt to announce that something happened.
**Simple:** A kitchen bell: whoever rings it doesn't need to know who comes to collect the plate.

### qmake (.pro file)
**Meaning:** Qt's older build tool, which reads a .pro project file and generates makefiles. Qt now uses and recommends CMake for new projects, but many existing apps still build with qmake.
**Usage:** "We're still on qmake, porting the .pro file to CMake is on the list."
**Related:** CMake (desktop builds), build system (MSBuild), Qt resource system (.qrc)
**Plain:** An older tool that reads a list of a project's files and prepares the steps to build the program.
**Simple:** An old shopping-list app that still works, although the household is slowly moving to a newer one.

### Dear ImGui
**Meaning:** A C++ immediate-mode GUI library where code describes widgets every frame and the library returns draw data for your renderer. It is popular for internal tools, inspectors and debug panels, with limited native look and accessibility.
**Usage:** "Throw a Dear ImGui panel on it so we can tweak the parameters live."
**Related:** SDL (GLFW, windowing library), immediate mode GUI, wgpu (WebGPU on desktop)
**Plain:** A small toolkit for quickly making control panels, mostly for developers' own use.
**Simple:** A whiteboard control panel redrawn many times a second, showing exactly what is true right now.

### Iced (Rust GUI)
**Meaning:** A cross-platform GUI library for Rust inspired by the Elm architecture: application state, messages, an update function and a view function. The view is rebuilt from state, which keeps data flow predictable.
**Usage:** "In Iced the button only sends a message, update is where the state changes."
**Related:** Elm architecture, winit, Dioxus
**Plain:** A kit for building program windows in the Rust language, where the screen is always drawn from the current information.
**Simple:** A scoreboard: events are reported, the score is updated and the board simply shows the new score.

### Dioxus
**Meaning:** A Rust framework for building interfaces with React-like components and a markup macro, targeting desktop, web and mobile. Its common desktop setup renders in the system webview.
**Usage:** "Prototype it in Dioxus so the web and desktop builds share components."
**Related:** React in desktop apps (Vue, Svelte front end), Iced (Rust GUI), Tauri mobile
**Plain:** A Rust toolkit for making screens out of reusable pieces that can run on computers, the web and phones.
**Simple:** Building blocks you can assemble once and set up in different rooms.

### Compose Multiplatform (Compose for Desktop)
**Meaning:** JetBrains' framework that brings Kotlin's declarative Compose UI to Windows, macOS and Linux as well as other targets. Desktop apps run on the JVM and draw their own controls with Skia.
**Usage:** "We reuse the Android screens with Compose for Desktop and add a proper menu bar."
**Related:** Skia, declarative UI, GraalVM native image (Java desktop)
**Plain:** A toolkit for the Kotlin language where you describe what the screen should show, and it draws it on different computers.
**Simple:** You describe the room you want in one plan, and the crew builds it in each house.

### React Native for Windows and macOS
**Meaning:** Microsoft-maintained extensions of React Native that render React components as native desktop controls on Windows and macOS. Some mobile libraries lack desktop support and need native modules written.
**Usage:** "Check the camera library supports React Native for Windows before we commit."
**Related:** native controls, React in desktop apps (Vue, Svelte front end), single codebase (platform-specific code)
**Plain:** A way to write a program's screens in React and have them appear as real Windows or Mac buttons and lists.
**Simple:** One script read aloud by local actors, who each speak it in their own accent.

### Flutter platform channel (method channel)
**Meaning:** Flutter's message mechanism for calling native code from Dart and back. A desktop app uses a method channel to reach Windows, macOS or Linux APIs that have no Dart package, with a handler written per platform.
**Usage:** "There's no package for that, write a method channel and implement it in C++ and Swift."
**Related:** Flutter desktop plugin support (federated plugin), JavaScript bridge (host object, postMessage), FFI
**Plain:** A way for a Flutter program to ask the computer for something only its own native code can do.
**Simple:** A guest without the local language asks through an interpreter at each hotel.

### Flutter desktop plugin support (federated plugin)
**Meaning:** Whether a Flutter package has implementations for Windows, macOS and Linux. Federated plugins split a shared interface from per-platform packages, so one can support mobile yet lack a desktop implementation.
**Usage:** "It runs on Android, but the plugin has no Linux implementation, so check before adding it."
**Related:** Flutter platform channel (method channel), dependency (runtime dependency), cross-platform app
**Plain:** An add-on may work on phones but not on computers, so developers check which systems it covers.
**Simple:** A charger sold with plug heads: check that the one for your country is actually in the box.

### Kivy (BeeWare, Toga)
**Meaning:** Python options for cross-platform apps. Kivy draws its own widgets with GPU acceleration, while BeeWare is a suite whose Toga toolkit uses each platform's native controls and whose Briefcase tool packages apps.
**Usage:** "Toga if you want it to look native, Kivy if you want the same custom look everywhere."
**Related:** Tkinter mainloop (pack, grid, place), CustomTkinter, native app
**Plain:** Toolkits that let Python programmers make apps with windows for several kinds of devices.
**Simple:** One caterer brings the same tableware everywhere, another uses whatever each venue already has.

### CustomTkinter
**Meaning:** A third-party Python library of restyled widgets built on Tkinter, with rounded controls, themes, light and dark mode and scaling support. It keeps Tkinter's event loop and layout managers.
**Usage:** "Swap the default buttons for CustomTkinter so the tool doesn't look twenty years old."
**Related:** Tkinter mainloop (pack, grid, place), dark mode, theme
**Plain:** An add-on that gives simple Python windows a more modern look.
**Simple:** New paint and handles on the same kitchen cupboards.

### Tkinter mainloop (pack, grid, place)
**Meaning:** mainloop runs the event loop of Python's built-in Tk GUI and keeps the window responsive until it closes. Widgets are positioned with pack, grid or place, and pack and grid must not be mixed in the same container.
**Usage:** "Nothing happens because your sleep call blocks mainloop, use after instead."
**Related:** event loop (main loop), CustomTkinter, UI thread (main thread)
**Plain:** The part of a simple Python window program that waits for your clicks, and the three ways to arrange things in it.
**Simple:** A shop stays open waiting for customers, and goods can be stacked, set in a grid or put at exact spots.

### FXML (Scene Builder)
**Meaning:** An XML format for describing JavaFX interfaces apart from the Java logic, with a controller class handling events. Scene Builder is a visual drag-and-drop editor for these files.
**Usage:** "The fx:id in the FXML doesn't match the controller field, so it's null."
**Related:** JavaFX, Platform.runLater, MVC (Model-View-Controller)
**Plain:** A file that describes what a Java program's window looks like, which can be designed by dragging pieces around.
**Simple:** A floor plan drawn separately from the instructions on what happens in each room.

### Event Dispatch Thread (EDT, SwingUtilities.invokeLater)
**Meaning:** The single thread on which Java Swing handles events and updates components. Other threads hand interface work to it with SwingUtilities.invokeLater, and long tasks belong elsewhere, for example in a SwingWorker.
**Usage:** "You're running the query on the EDT, that's why the window goes gray."
**Related:** UI thread (main thread), Platform.runLater, background thread (worker thread)
**Plain:** The one worker in a Java window program allowed to change what is on screen.
**Simple:** Only the announcer speaks into the microphone; others pass them slips to read out.

### Platform.runLater
**Meaning:** A JavaFX method that queues a piece of code to run on the JavaFX Application Thread. Background work uses it to update controls safely; flooding it with tiny updates can make the interface lag.
**Usage:** "Wrap the label update in Platform.runLater, you're on a worker thread."
**Related:** Event Dispatch Thread (EDT, SwingUtilities.invokeLater), FXML (Scene Builder), UI thread (main thread)
**Plain:** A way for a background helper in a Java program to ask the screen's worker to make a change soon.
**Simple:** Dropping a note in the projectionist's tray: they change the slide when they next get to it.

### FLTK
**Meaning:** The Fast Light Toolkit, a compact cross-platform C++ GUI library that is usually linked statically and starts quickly. It draws its own simple widgets, which suits small utilities more than polished native-looking apps.
**Usage:** "FLTK keeps the utility tiny, no runtime to ship."
**Related:** Dear ImGui, static linking vs dynamic linking, native controls
**Plain:** A small, quick kit for making plain program windows in the C++ language.
**Simple:** A folding bicycle: no frills, light to carry and ready at once.

### Fyne (Gio)
**Meaning:** GUI toolkits for the Go language. Fyne offers ready-made widgets with its own Material-inspired look, while Gio is a lower-level immediate-mode library. Both draw their own interface and target several desktop and mobile platforms.
**Usage:** "Write the little admin tool in Fyne so it stays all Go."
**Related:** Dear ImGui, cross-platform app, native controls
**Plain:** Kits for building windows for programs written in the Go language.
**Simple:** One is a furniture set ready to place, the other is a workshop with wood and tools.

### SDL (GLFW, windowing library)
**Meaning:** Small cross-platform libraries that create windows, graphics contexts and input events for apps that draw everything themselves. SDL also covers audio and controllers, while GLFW focuses on windows, input and OpenGL or Vulkan setup.
**Usage:** "Our CAD viewer uses GLFW for the window and draws the rest itself."
**Related:** winit, Dear ImGui, wgpu (WebGPU on desktop)
**Plain:** A library that gives a program a window and tells it about key presses and mouse moves, leaving the drawing to the program.
**Simple:** You rent an empty stage with a doorbell; the scenery is entirely up to you.

### Skia
**Meaning:** Google's open-source 2D graphics library for drawing shapes, text and images on CPU or GPU. Chrome, Avalonia and Compose for Desktop use it, so they can draw the same interface across platforms without relying on native controls.
**Usage:** "The text looks slightly different from native apps because Skia renders it for us."
**Related:** Chromium (Electron's browser engine), QPainter (paintEvent), native controls
**Plain:** A drawing engine that many programs use to paint buttons, letters and pictures on screen.
**Simple:** The same set of pens used by many illustrators, so their lines look alike on any paper.

### winit
**Meaning:** A Rust library for creating windows and handling input events across platforms. It draws nothing and has no widgets, so apps pair it with a renderer such as wgpu or a GUI library built on top.
**Usage:** "winit gives us the event loop, wgpu does all the drawing."
**Related:** wgpu (WebGPU on desktop), event loop (main loop), SDL (GLFW, windowing library)
**Plain:** A Rust building block that opens a window and reports what you do in it, and nothing more.
**Simple:** An empty picture frame with a button sensor: something else has to supply the picture.

### wgpu (WebGPU on desktop)
**Meaning:** A Rust graphics library following the WebGPU API that runs on Vulkan, Metal, Direct3D 12 and other backends. Desktop apps use it for portable GPU drawing and computing, with bindings available to C and C++.
**Usage:** "Render the waveform with wgpu and the same shader runs on Windows and Mac."
**Related:** winit, shader, SDL (GLFW, windowing library)
**Plain:** A common way for a program to use the graphics chip that works across different computers.
**Simple:** A universal remote: you press the same button and it speaks each television's own signal.

### GraalVM native image (Java desktop)
**Meaning:** Ahead-of-time compilation of a Java application into a native executable that starts quickly and needs no installed JVM. Reflection and GUI libraries need extra configuration, and each target platform is built separately.
**Usage:** "The native image starts instantly, but we had to register the reflection used by the UI."
**Related:** startup time (launch performance), runtime environment (language runtime), JavaFX
**Plain:** Turning a Java program into a ready-to-run program for one kind of computer, so it opens faster and needs nothing extra.
**Simple:** Serving a pre-cooked meal: quick to the table, but everything had to be decided in advance.

### single codebase (platform-specific code)
**Meaning:** Building for several operating systems from one shared source tree, with differences such as menus, paths, notifications and permissions isolated behind small platform-specific modules or conditionals. Each platform still needs its own testing and packaging.
**Usage:** "Keep the platform checks in one module instead of sprinkling them through the UI."
**Related:** cross-platform app, target platform (OS and architecture), native app
**Plain:** One main set of code for all computer types, with small separate parts where they differ.
**Simple:** One basic soup recipe with a short note for each stove on how to set the heat.

### progressive web app (PWA, installable web app)
**Meaning:** A web app that a supporting desktop browser can install with its own icon and window. It may work offline through a service worker, but its access to files and system features is limited by what the browser allows.
**Usage:** "Maybe a PWA is enough, we don't need tray icons or deep file access."
**Related:** web app vs desktop app, Electron vs Tauri, service worker
**Plain:** A website you can add to your computer so it opens like a normal program.
**Simple:** A bookmark that got its own door and name plate, though the house is still the website's.
