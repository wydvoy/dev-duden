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
