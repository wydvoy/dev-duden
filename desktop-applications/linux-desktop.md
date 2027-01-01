# Linux Desktop

Terms for Linux display servers, desktop environments and app packaging.

### desktop environment (DE, GNOME, KDE Plasma)
**Meaning:** On Linux and other Unix-like systems, the complete graphical shell layered on a display server: panels, app launcher, window manager or compositor, file manager, settings and standard apps. GNOME and KDE Plasma are the most common.
**Usage:** "Tray icons behave differently under GNOME than KDE Plasma, so test both."
**Related:** window manager, Wayland, X11 (X Window System)
**Plain:** The overall look and set of basic tools on a Linux computer screen, such as the taskbar, menus, file browser and settings.
**Simple:** Two houses with the same foundation but different furniture and layout: same Linux, different desktop.

### Wayland
**Meaning:** The modern display protocol for Linux desktops, replacing X11: the compositor acts as the display server, and each client renders into its own buffers. It improves security and smoothness but restricts global input capture and screen grabbing.
**Usage:** "Our global hotkey doesn't work on Wayland; we need the desktop portal for that."
**Related:** X11 (X Window System), compositor, desktop environment (DE, GNOME, KDE Plasma)
**Plain:** The newer system Linux computers use to draw program windows on screen and pass along mouse and keyboard input, replacing an older one called X11.
**Simple:** Like a stricter apartment manager: each tenant decorates only their own room and can't peek into others.

### window manager (WM)
**Meaning:** The component of a graphical system that controls where windows are placed, their sizes, stacking order, focus and decorations like title bars. On Linux it can be standalone, such as i3, or built into a Wayland compositor.
**Usage:** "The window manager ignores our requested position, so don't rely on exact coordinates."
**Related:** desktop environment (DE, GNOME, KDE Plasma), compositor, Wayland
**Plain:** The part of a computer's screen system that decides where program windows go, how big they are, and which one is in front.
**Simple:** Like someone arranging papers on a desk, deciding which sits on top and where each goes.

### X11 (X Window System, Xorg)
**Meaning:** The long-standing network-transparent display server protocol for Unix-like systems, where an X server owns the screen and input and clients draw through it. Many Linux desktops have moved to Wayland, using XWayland for older apps.
**Usage:** "The screenshot tool only works on X11; under Wayland it gets a black image."
**Related:** Wayland, window manager (WM), desktop environment (DE, GNOME, KDE Plasma)
**Plain:** The older system Linux and Unix computers used for decades to show program windows on screen and handle mouse and keyboard input.
**Simple:** Like an old switchboard that connects every program to the screen and keyboard, now being replaced.

### XWayland
**Meaning:** An X11 server that runs as a client of a Wayland compositor, letting legacy X11 applications display on a Wayland desktop. Those apps work but miss Wayland features such as proper per-monitor fractional scaling.
**Usage:** "The app is blurry on the laptop because it's running under XWayland, not native Wayland."
**Related:** Wayland, X11 (X Window System, Xorg), compositor (desktop compositor, compositing window manager), HiDPI display (Retina display, high pixel density)
**Plain:** A compatibility helper that lets older Linux programs built for the old display system run on the newer one.
**Simple:** A travel adapter that lets an old plug work in a new kind of socket.

### libadwaita
**Meaning:** A GNOME library built on GTK 4 that provides widgets, styling and adaptive layouts following the GNOME Human Interface Guidelines, including dark mode and accent colours. It is the standard for new GNOME apps.
**Usage:** "Build it with libadwaita so it matches GNOME and adapts to narrow windows."
**Related:** GTK, GNOME, Human Interface Guidelines, dark mode integration
**Plain:** A toolkit of ready-made buttons, panels and styles for Linux apps that should look and feel like the GNOME desktop.
**Simple:** A furniture kit in a store's own house style, so your room matches the rest of the showroom.

### PipeWire
**Meaning:** A Linux multimedia server that handles audio and video streams between apps and devices, replacing PulseAudio and JACK. On Wayland, screen sharing works by a portal granting the app a PipeWire video stream of the screen.
**Usage:** "Screen sharing is black on Wayland; check that the PipeWire portal is running."
**Related:** Wayland, portal (Flatpak portal), screen capture, PulseAudio
**Plain:** Linux software that moves sound and video between programs and devices. On newer Linux desktops it also delivers the picture when you share your screen.
**Simple:** A building's central switchboard that routes every phone and video call to the right room.

### xdg-open
**Meaning:** A Linux command that opens a file or URL with the user's preferred application for its type, according to the desktop environment's settings. Apps call it, or a portal equivalent, instead of hard-coding a specific viewer or browser.
**Usage:** "Don't spawn Firefox directly; call xdg-open on the link."
**Related:** XDG directories (Linux), MIME type, portal (Flatpak portal), default app
**Plain:** A Linux command that opens a file or web link in whatever app you normally use for it.
**Simple:** Telling a receptionist "please pass this to whoever handles invoices" rather than naming a person.

### GObject (GLib)
**Meaning:** The C object system beneath GTK and GNOME, providing classes, properties, signals and reference counting. Introspection data generated from it lets languages such as Python, Rust and JavaScript use the same libraries.
**Usage:** "The Python bindings come from GObject introspection, so nobody writes them by hand."
**Related:** GTK, signal-slot, reference counting, QObject
**Plain:** The foundation that lets GNOME building blocks work together and be used from many programming languages.
**Simple:** A shared set of brick studs, so pieces from different boxes click together.

### GSettings (dconf)
**Meaning:** GNOME's API for app and desktop preferences, based on typed schemas and usually stored in the dconf database. A missing or uncompiled schema makes the app abort at startup.
**Usage:** "It crashes on launch because the GSettings schema wasn't compiled during install."
**Related:** preferences storage, registry key, GTK, defaults
**Plain:** The place where many Linux desktop programs keep their settings, with rules for what each may contain.
**Simple:** A form that accepts only a number in the age box.

### Blueprint (GTK markup compiler)
**Meaning:** A concise markup language for GTK interfaces that compiles to GtkBuilder XML. It is much easier to read and edit by hand than the XML it generates.
**Usage:** "Write the new dialog in Blueprint rather than by hand in GtkBuilder XML."
**Related:** GTK, libadwaita, XAML, QML
**Plain:** A short, readable way to describe windows and buttons for Linux apps.
**Simple:** Writing a shopping list instead of filling in the shop's twenty-field order form.

### GNOME Shell extension
**Meaning:** A JavaScript add-on that changes the GNOME desktop itself, for example by adding panel items. It runs inside the shell process and often needs updating for new GNOME releases.
**Usage:** "The tray icon is only there because the distro ships a GNOME Shell extension for it."
**Related:** desktop environment, appindicator, plugin, compositor
**Plain:** An add-on that changes how the GNOME desktop looks or works.
**Simple:** A custom dashboard fitted in your car that may not fit next year's model.

### Kirigami
**Meaning:** A KDE framework of Qt Quick components for apps that adapt between phone and desktop, following KDE's interface guidelines.
**Usage:** "Kirigami moves the sidebar into a drawer on narrow windows for us."
**Related:** Qt Quick, QML, libadwaita, desktop environment
**Plain:** A set of ready-made parts for KDE apps that fit both small and large screens.
**Simple:** A folding table that suits both a balcony and a dining room.

### layer shell (wlr-layer-shell)
**Meaning:** A Wayland protocol extension that lets panels, docks, wallpapers and overlays attach to screen edges in fixed layers. Support varies: GNOME's compositor does not implement it.
**Usage:** "The launcher uses layer shell, so it won't work on GNOME."
**Related:** Wayland, wlroots, compositor, always on top
**Plain:** A set of rules that lets things like taskbars and wallpapers sit at fixed places on some Linux desktops.
**Simple:** Theatre scenery: the backdrop hangs behind and the curtain in front, whatever the actors do.

### wlroots (Sway, Hyprland)
**Meaning:** A modular C library of building blocks for writing Wayland compositors. Sway is built on it, and Hyprland began with it before moving to its own backend.
**Usage:** "Screen capture works on wlroots compositors through a different protocol than on GNOME."
**Related:** Wayland, compositor, tiling window manager, layer shell
**Plain:** A kit of parts that developers use to build their own Linux desktop window systems.
**Simple:** A car chassis that small workshops buy to build their own models on.

### tiling window manager (i3, Sway, Hyprland)
**Meaning:** A window manager that arranges windows side by side to fill the screen without overlap, mostly controlled from the keyboard. Apps should cope with sudden resizes and sizes they did not ask for.
**Usage:** "Our dialog looks broken in a tiling window manager because it assumes a fixed size."
**Related:** window manager, Wayland, wlroots, window snapping / tiling integration
**Plain:** A desktop that automatically lines up windows like tiles so none cover each other.
**Simple:** A tray with compartments that adjust themselves whenever you add another dish.

### display manager (login manager, GDM, SDDM)
**Meaning:** The Linux service that shows the graphical login screen, authenticates the user and starts the chosen desktop session. Users often pick between desktops or session types there.
**Usage:** "Choose the Plasma session in the display manager before you log in."
**Related:** desktop environment, Wayland, systemd, session lock / unlock handling
**Plain:** The program that shows the login screen on a Linux computer and then starts the desktop.
**Simple:** A hotel receptionist who checks your name and shows you to your chosen room.

### fractional scaling (display scaling at 125 or 150 percent)
**Meaning:** Scaling the interface by a non-integer factor for displays between standard and double density. Apps without proper support are scaled as a bitmap and look blurry.
**Usage:** "The app is blurry at 150 percent because it runs through XWayland without fractional scaling."
**Related:** HiDPI display, DPI awareness, Wayland, XWayland
**Plain:** Makes everything on screen a bit bigger by an in-between amount, such as one and a half times.
**Simple:** Trousers offered in half sizes, because one is too tight and the next too loose.

### glibc compatibility (glibc version mismatch)
**Meaning:** A Linux binary needs a glibc at least as new as the symbol versions it was linked against, so software built on a new distribution fails on older ones. Building on an old base system avoids it.
**Usage:** "Build the AppImage on the oldest supported distro, or users hit a glibc version error."
**Related:** AppImage, Flatpak, ABI, musl
**Plain:** A Linux program built on a new system may refuse to run on an older one.
**Simple:** A document saved in this year's format that last year's program cannot open.

### Linux distribution (distro, Ubuntu, Fedora)
**Meaning:** A complete Linux system with its own package format, library versions, default desktop and release cycle, such as Ubuntu or Fedora. For app developers each is a separate target to package and test.
**Usage:** "Which distro and version is the user on? The bug only shows on Fedora."
**Related:** distro fragmentation (packaging for many distros), package manager (desktop apps), glibc, desktop environment
**Plain:** One of the many editions of Linux, each put together a bit differently.
**Simple:** Cars sharing the same engine design but with different bodies, dashboards and spare parts.

### distro fragmentation (packaging for many distros)
**Meaning:** The differences between Linux systems in libraries, package formats and desktops that force an app to ship several builds or a self-contained format such as Flatpak or AppImage, and to test on more than one.
**Usage:** "To cut distro fragmentation we only support the Flatpak."
**Related:** Linux distribution (distro, Ubuntu, Fedora), Flatpak, AppImage, unmet dependencies (broken packages)
**Plain:** Because there are many kinds of Linux, one program often needs several versions.
**Simple:** Travel plugs: the same hair dryer needs different adapters in different countries.

### Xfce (Cinnamon, MATE)
**Meaning:** Traditional Linux desktop environments with panels and menus, lighter or more classic than GNOME. Many of their users still run X11 sessions, so apps should be tested there for trays, shortcuts and window behavior.
**Usage:** "The tray icon works on Cinnamon but not on stock GNOME."
**Related:** desktop environment, system tray, XDG_SESSION_TYPE (Wayland or X11 check), COSMIC desktop
**Plain:** Alternative looks and controls for Linux with a familiar start menu and taskbar style.
**Simple:** A classic car dashboard: fewer gadgets, and everything where long-time drivers expect it.

### COSMIC desktop
**Meaning:** A Wayland desktop environment written in Rust by System76, used in its Pop!_OS distribution and available elsewhere. Apps see its own compositor and theming, so test portals, decorations and tray behavior there.
**Usage:** "A user on COSMIC reports our window has no title bar."
**Related:** Wayland compositor, desktop environment, server-side decorations (SSD), XDG Desktop Portal
**Plain:** A newer Linux desktop built by a computer maker, with its own look and window handling.
**Simple:** A newly built house layout: familiar rooms, but check that your old furniture fits.

### XDG_SESSION_TYPE (Wayland or X11 check)
**Meaning:** An environment variable reporting the login session type, such as wayland, x11 or tty. It is a quick diagnostic, though an app under a Wayland session may still run through XWayland.
**Usage:** "Run echo $XDG_SESSION_TYPE and tell me whether it says wayland or x11."
**Related:** XWayland, Wayland compositor, DISPLAY variable (cannot open display), environment variable
**Plain:** A setting that tells you which of Linux's two screen systems you are using.
**Simple:** The label on a fuel cap saying gasoline or diesel: check it before choosing the fix.

### DISPLAY variable (cannot open display)
**Meaning:** The environment variable that tells an X11 program which X server and screen to use, such as :0. If it is unset or wrong, as in plain SSH sessions, services or CI, GUI apps fail with "cannot open display".
**Usage:** "The tests need a virtual X server, DISPLAY is empty on the runner."
**Related:** X11, Xvfb, XDG_SESSION_TYPE (Wayland or X11 check), X11 forwarding
**Plain:** A setting telling a Linux program which screen to draw on. Without it, windows can't open.
**Simple:** A parcel with no address: the sender is ready, but doesn't know where to deliver.

### Wayland compositor
**Meaning:** The program in a Wayland session that receives each app's window contents, combines them on screen and routes input. It takes the roles of display server and window manager, so apps can't position windows or read others' input freely.
**Usage:** "You can't set the window position on Wayland, the compositor decides."
**Related:** Mutter (KWin), Wayland protocol (xdg-shell), XWayland, XDG Desktop Portal
**Plain:** The part of Linux that puts all windows together on your screen and hands your clicks to the right one.
**Simple:** A gallery curator who hangs every artist's picture; the artists can't move each other's work.

### Mutter (KWin)
**Meaning:** The window managers and Wayland compositors of GNOME (Mutter) and KDE Plasma (KWin). They differ in supported protocols and window rules, so behavior that works on one may not on the other.
**Usage:** "The overlay relies on a protocol KWin has and Mutter doesn't."
**Related:** Wayland compositor, Wayland protocol (xdg-shell), server-side decorations (SSD), desktop environment
**Plain:** The parts of two popular Linux desktops that draw and arrange your windows.
**Simple:** Two stage managers with their own house rules: the same play may need small changes in each theater.

### Wayland protocol (xdg-shell)
**Meaning:** The defined messages between Wayland apps and the compositor. xdg-shell is the extension that gives surfaces desktop window behavior, such as top-level windows and popups, with resizing, maximizing and states.
**Usage:** "The popup vanishes because we create it without a proper xdg-shell parent."
**Related:** Wayland compositor, Mutter (KWin), server-side decorations (SSD), XWayland
**Plain:** The agreed language a Linux program and the screen system use to talk about windows.
**Simple:** Radio phrases between pilots and the tower: both sides must use the same agreed calls.

### server-side decorations (SSD)
**Meaning:** Title bars and borders drawn by the window manager or compositor instead of the app. On Wayland this is negotiated through an optional protocol that GNOME has long declined to support, so toolkits must also be able to draw client-side decorations.
**Usage:** "We assumed SSD, so on GNOME the window has no title bar."
**Related:** client-side decorations, title bar (caption bar), Mutter (KWin), Wayland protocol (xdg-shell)
**Plain:** The system draws the window's top bar and frame, so the program doesn't have to.
**Simple:** A gallery that frames every picture itself, compared with artists bringing their own frames.

### GtkApplication
**Meaning:** The GTK class that represents an app: it holds the application ID, manages windows, menus and actions, and uses D-Bus so a second launch activates the running instance. Startup code goes in its activate and startup handlers.
**Usage:** "Create the window in the activate handler of the GtkApplication."
**Related:** GIO (GFile, GApplication), D-Bus, single instance, desktop entry file
**Plain:** The starting object of a GTK app (GTK is a toolkit for Linux windows) that manages its windows and stops duplicate launches.
**Simple:** A shop manager who opens the doors, and when someone arrives again, points them to the open shop.

### GtkBuilder (.ui XML)
**Meaning:** The GTK class that creates widgets from XML interface files, usually with a .ui ending, instead of building them in code. Code then looks objects up by ID or binds them through templates.
**Usage:** "Move the preferences layout into a .ui file and load it with GtkBuilder."
**Related:** Glade (Cambalache), GTK CSS, composite template, declarative UI
**Plain:** The window layout is written in a separate file that the program reads to build the screen.
**Simple:** Assembling furniture from a parts diagram instead of deciding each screw as you go.

### GTK4 migration (GTK3 to GTK4)
**Meaning:** Porting an app from GTK 3 to GTK 4, which removes GtkContainer and several widgets, replaces many event signals with event controllers and changes how drawing and menus work. It is usually more than a recompile.
**Usage:** "Before the GTK4 migration, get rid of deprecated calls while still on GTK 3."
**Related:** event controller, libadwaita, GtkBuilder (.ui XML), deprecation
**Plain:** Updating a program to the newer major version of its window toolkit, which takes real changes.
**Simple:** Moving to a new phone system where some old buttons are gone and you relearn a few gestures.

### GTK CSS
**Meaning:** GTK's styling system, which uses CSS-like selectors and properties on widget nodes and style classes. It supports only part of web CSS, and a CSS provider loads the rules.
**Usage:** "Add a style class and set the color in GTK CSS instead of overriding the draw code."
**Related:** theme (app theme, skin), Breeze and Adwaita themes, GtkBuilder (.ui XML), libadwaita
**Plain:** Style rules, borrowed from web design, that change how a Linux app's parts look.
**Simple:** A dress code note: "all name tags blue", applied without remaking the people wearing them.

### Glade (Cambalache)
**Meaning:** Visual editors that create GTK .ui files by placing widgets. Glade targets GTK 3 and is no longer the choice for new work, while Cambalache supports GTK 4.
**Usage:** "Glade can't open the GTK 4 files, use Cambalache."
**Related:** GtkBuilder (.ui XML), GNOME Builder, GTK4 migration (GTK3 to GTK4), XML
**Plain:** Drawing programs for designing a Linux app's windows by dragging parts into place.
**Simple:** Planning a room by moving cut-out furniture on a floor plan instead of writing measurements.

### GNOME Builder
**Meaning:** GNOME's IDE (integrated development environment) for GTK apps, with project templates, building and running inside Flatpak environments, debugging and profiling.
**Usage:** "Open the repo in GNOME Builder and press run, it sets up the Flatpak SDK for you."
**Related:** Flatpak, GtkApplication, Glade (Cambalache), Meson
**Plain:** A programming workbench made for writing apps for the GNOME Linux desktop.
**Simple:** A baking station with the oven, scales and recipes already set up for one kind of cake.

### GIO (GFile, GApplication)
**Meaning:** The input and output part of GLib that GTK apps use for files, streams, settings, app lifecycle and D-Bus. GFile handles local and remote paths uniformly with asynchronous operations.
**Usage:** "Use the async GFile calls so a slow network share doesn't freeze the window."
**Related:** GLib, D-Bus, GtkApplication, GSettings
**Plain:** A library that helps Linux programs read files, save settings and talk to other programs.
**Simple:** A concierge who fetches things from the cellar or across town with the same request.

### GObject Introspection (PyGObject)
**Meaning:** Machine-readable descriptions of C libraries built on GObject that let other languages call them without hand-written bindings. PyGObject uses it for Python, and GJS does the same for JavaScript.
**Usage:** "With PyGObject you import GTK from gi.repository and the introspection data does the rest."
**Related:** GObject, GJS, language bindings, Vala
**Plain:** A system that lets programmers use Linux window libraries from languages like Python or JavaScript.
**Simple:** A phrase book generated from one dictionary, so speakers of many languages can order from the same menu.

### Vala
**Meaning:** A programming language with C#-like syntax made for the GObject world. Its compiler produces C code, so apps call GTK directly and run natively without a virtual machine.
**Usage:** "The app is written in Vala, so the build needs valac before the C compiler."
**Related:** GObject Introspection (PyGObject), GTK4 migration (GTK3 to GTK4), Meson, GNOME Builder
**Plain:** A programming language for building Linux desktop apps that is turned into the C language before running.
**Simple:** Dictating in everyday phrases to a secretary who types it up in formal style for the office.

### GNOME Circle
**Meaning:** A GNOME program that accepts quality third-party apps and libraries meeting its criteria, such as following the design guidelines and being open source, and gives them visibility and project support.
**Usage:** "Fix the HIG issues first, then we apply to GNOME Circle."
**Related:** GNOME HIG (GNOME Human Interface Guidelines), Flathub, libadwaita, GNOME Builder
**Plain:** A showcase for independent apps that fit well with the GNOME desktop.
**Simple:** A local food label that shops can earn by meeting its standards, then get featured.

### GNOME HIG (GNOME Human Interface Guidelines)
**Meaning:** GNOME's design rules for apps: header bars, adaptive layouts, dialogs, wording, icons, keyboard use and accessibility. libadwaita provides widgets that follow them.
**Usage:** "The HIG puts the primary menu at the end of the header bar."
**Related:** libadwaita, Breeze and Adwaita themes, GNOME Circle, platform conventions (OS look and behavior rules)
**Plain:** The style and behavior rules for apps made for the GNOME desktop on Linux.
**Simple:** The shared signposting rules in a train network, so every station feels navigable.

### KDE Frameworks (KF6)
**Meaning:** A collection of libraries on top of Qt for KDE apps and others, covering configuration, notifications, file dialogs, translations and more. KF6 is the generation built for Qt 6, and modules can be used individually.
**Usage:** "Use KConfig from KDE Frameworks for the settings instead of writing our own parser."
**Related:** Qt, KDE Plasma, Kirigami, Breeze and Adwaita themes
**Plain:** A set of ready-made building blocks from the KDE project for making desktop programs.
**Simple:** A shelf of prepared sauces and doughs on top of a well-stocked pantry.

### Breeze and Adwaita themes
**Meaning:** The default visual styles of KDE Plasma (Breeze) and GNOME (Adwaita), covering widgets, colors and icons. A cross-desktop app can look foreign on one of them unless it follows the system style or picks up its colors and dark preference.
**Usage:** "Our icons are invisible on Breeze Dark, we assumed Adwaita light."
**Related:** theme (app theme, skin), GTK CSS, vector icons (SVG icons, icon font), desktop environment
**Plain:** The standard looks of the two best-known Linux desktops.
**Simple:** Two school uniforms: the same pupils look at home in one and out of place in the other.

### D-Bus
**Meaning:** A message bus on which Linux apps and services expose objects with methods and signals under well-known names. Desktop apps use it for notifications, single-instance activation, portals, media keys and talking to system services.
**Usage:** "The second launch just sends a D-Bus message to the running instance."
**Related:** session bus vs system bus, busctl (gdbus, D-Spy), XDG Desktop Portal, inter-process communication
**Plain:** A shared messaging system on Linux that lets programs ask each other to do things.
**Simple:** An office intercom where each department has a name you can call.

### session bus vs system bus
**Meaning:** D-Bus normally has one session bus per logged-in user, for desktop apps talking to each other, and one system bus for the machine, for services such as networking or power. Access on the system bus is restricted by policy.
**Usage:** "NetworkManager is on the system bus, you're looking for it on the session bus."
**Related:** D-Bus, busctl (gdbus, D-Spy), polkit, daemon (background process)
**Plain:** There is a private message channel for your own programs and a shared one for the whole computer.
**Simple:** The walkie-talkie channel for your own team and the one for building security.

### busctl (gdbus, D-Spy)
**Meaning:** Tools for exploring D-Bus: busctl from systemd and gdbus from GLib on the command line, and D-Spy as a graphical browser. They list services and interfaces, call methods and help watch messages.
**Usage:** "Run busctl --user list to check whether our service registered its name."
**Related:** D-Bus, session bus vs system bus, GIO (GFile, GApplication), systemd
**Plain:** Tools that let a developer see which programs are on the message system and try talking to them.
**Simple:** A phone directory for the intercom that also lets you dial an extension to test it.

### StatusNotifierItem (SNI tray icon)
**Meaning:** A D-Bus specification for tray icons on Linux. The app publishes an item with its icon and menu, and the desktop's panel decides how to draw it. It replaces the older X11 system tray method, which does not work under Wayland.
**Usage:** "Our tray library speaks StatusNotifierItem, so the icon shows up in Plasma's panel without any X11 tricks."
**Related:** AppIndicator extension, D-Bus, system tray, Wayland
**Plain:** The modern way a Linux app asks for a small icon near the clock. D-Bus, the message system between programs, carries the request.
**Simple:** Instead of sticking your own note on the notice board, you hand the text to the person in charge, who pins it up their way.

### AppIndicator extension (missing tray icon on GNOME)
**Meaning:** A GNOME Shell extension that shows app tray icons, which plain GNOME does not display. Some distributions ship it preinstalled, Ubuntu among them. Without it, an app that hides to the tray can seem to vanish while still running.
**Usage:** "The user says closing the window loses the app. They're on stock GNOME without the AppIndicator extension."
**Related:** StatusNotifierItem, GNOME Shell, close to tray, system tray
**Plain:** The GNOME desktop has no place for small background icons unless an add-on provides one.
**Simple:** A phone with notification icons switched off: the app still runs, but you see no sign of it at the top.

### notify-send (libnotify)
**Meaning:** A command that shows a desktop notification from a terminal or script. It is built on libnotify, the library apps use to send notifications over D-Bus to whatever notification service the desktop runs.
**Usage:** "Add a notify-send at the end of the export script so I know when it's done."
**Related:** D-Bus, desktop notification, freedesktop standards
**Plain:** A one-line command that makes a small pop-up message appear on a Linux screen.
**Simple:** You start a long video export, go do something else, and a pop-up saying "Done" appears when it finishes.

### desktop-file-validate (update-desktop-database)
**Meaning:** desktop-file-validate checks a .desktop launcher file against the specification and reports mistakes. update-desktop-database rebuilds the cache that records which installed launchers can open which file types. Packaging scripts commonly run both.
**Usage:** "The app is missing from the menu, run desktop-file-validate on the launcher before blaming the desktop."
**Related:** .desktop file, xdg-mime, shared-mime-info
**Plain:** Two helper commands for app shortcuts on Linux: one checks a shortcut file for errors, the other updates the list of which apps open which files.
**Simple:** One proofreads a new entry for a phone directory, the other reprints the index so people can find it.

### StartupWMClass
**Meaning:** A key in a .desktop file that states the window class, or app ID, the app's windows will report. The desktop uses it to connect an open window to its launcher, so the taskbar or dock shows the right icon and does not add a second one.
**Usage:** "We get a second generic icon in the dock, so StartupWMClass doesn't match what the window reports."
**Related:** .desktop file, WM_CLASS, app ID
**Plain:** A line in the app's shortcut file that tells Linux which open windows belong to that shortcut.
**Simple:** A name tag at a coat check: the ticket and the coat carry the same label, so they get matched.

### xdg-mime (mimeapps.list)
**Meaning:** xdg-mime is a command that queries and sets which app opens a given file type or URL scheme. The user's choices are stored in mimeapps.list, which lists default and added applications for each MIME type.
**Usage:** "Check with xdg-mime which app is registered for our URL scheme, I think the browser doesn't find us."
**Related:** shared-mime-info, .desktop file, file association
**Plain:** The tool and the settings file that decide which program opens when you double-click a certain kind of file on Linux.
**Simple:** A note on the fridge saying who handles what: PDFs go to the document viewer, music goes to the player.

### shared-mime-info (MIME database)
**Meaning:** The freedesktop.org database that maps file name patterns and content signatures to MIME types. Desktops use it to recognize files, and an app with its own file format adds an XML definition so its files get the right type and icon.
**Usage:** "Ship a small XML file for shared-mime-info, otherwise our project files are detected as plain zip archives."
**Related:** xdg-mime, MIME type, hicolor icon theme, file association
**Plain:** A shared list that helps Linux work out what kind of file something is, from its name or its first bytes. MIME type means a standard label such as image/png.
**Simple:** A field guide for files: by looking at the name and a few markings, you can tell which species it is.

### hicolor icon theme
**Meaning:** The fallback icon theme every Linux desktop searches when the current theme lacks an icon. Apps install their own icon into it, in folders sorted by size and type, and then refer to it by name in the .desktop file.
**Usage:** "Install the SVG into hicolor under scalable/apps, then Icon= only needs the name."
**Related:** .desktop file, SVG icon, freedesktop standards
**Plain:** The default icon folder on Linux. When the chosen visual style has no picture for your app, the system looks here.
**Simple:** A spare key box everyone knows about: if your own pocket is empty, you check there.

### screen sharing on Wayland
**Meaning:** On Wayland an app cannot simply read the screen. It asks through the XDG desktop portal, the user picks a screen or window in a system dialog, and the frames arrive as a PipeWire stream. Older X11-style capture code shows black or only X11 windows.
**Usage:** "Screen sharing is black for Wayland users because we still grab the X display instead of going through the portal."
**Related:** XDG desktop portal, PipeWire, Wayland, XWayland
**Plain:** On newer Linux desktops, a program may only see your screen after you approve it in a system window.
**Simple:** Instead of walking into any room, a photographer must ask at the front desk, and you choose which room they may photograph.

### PulseAudio
**Meaning:** A user-level sound server that mixes audio from many apps and routes it to devices, with per-app volume. Many distributions now run PipeWire instead, which offers a PulseAudio-compatible service, so apps written for PulseAudio keep working.
**Usage:** "Our app only uses the PulseAudio API, and that's fine because PipeWire answers it."
**Related:** PipeWire, ALSA, JACK
**Plain:** A background program that lets several Linux apps play sound at once and lets you set each one's volume.
**Simple:** A mixing desk between your apps and your speakers: music quieter, call louder, both at the same time.

### ALSA
**Meaning:** Advanced Linux Sound Architecture: the sound drivers in the Linux kernel and the library to talk to them. Sound servers like PipeWire sit on top of it, and desktop apps usually go through them, because opening a device directly can block other apps.
**Usage:** "Don't open the ALSA device directly, go through the sound server or you'll lock everyone else out."
**Related:** PipeWire, PulseAudio, JACK
**Plain:** The lowest layer of sound on Linux, the part that actually talks to the sound hardware.
**Simple:** Like the wiring behind a wall socket: everything uses it, but you normally plug in rather than touch the wires.

### JACK (pro audio server)
**Meaning:** The JACK Audio Connection Kit: a sound server built for low, predictable latency that lets audio programs connect their inputs and outputs freely. Music software on Linux uses it, and PipeWire can provide the same interface.
**Usage:** "The synth shows up as a JACK client, so you can patch it straight into the recorder."
**Related:** PipeWire, ALSA, PulseAudio, audio latency
**Plain:** A sound system for music makers that passes audio between programs with very little delay.
**Simple:** Patch cables in a studio, but in software: plug the drum machine's output into the recorder's input.

### GStreamer
**Meaning:** A media framework where you chain elements, such as a file source, a decoder and an audio output, into a pipeline. Linux desktop apps use it for playback, recording and conversion, and the available formats depend on the installed plugins.
**Usage:** "The video won't play on a fresh install because the GStreamer plugin for that codec is missing."
**Related:** pipeline, PipeWire, codec
**Plain:** A toolkit of building blocks for playing and recording sound and video. You connect the blocks in a row.
**Simple:** An assembly line: one station reads the file, the next unpacks it, the last sends it to your speakers.

### Mesa (Linux graphics drivers)
**Meaning:** The open-source project that provides OpenGL, Vulkan and related drivers on Linux, used for AMD and Intel graphics and others. Desktop apps that draw with the GPU usually run on Mesa, so its version affects rendering bugs and features.
**Usage:** "Ask for the Mesa version in the bug report, this glitch only shows up on older ones."
**Related:** OpenGL, Vulkan, GPU driver
**Plain:** The free software that lets Linux programs use the graphics chip to draw things.
**Simple:** A translator between the app and the graphics card: the app says "draw a triangle", Mesa says it in the card's language.

### NVIDIA on Wayland
**Meaning:** The combination of NVIDIA's graphics driver with a Wayland session, known for problems such as flickering, stutter or blank windows, especially with older drivers and in XWayland or webview apps. Support has improved a lot, so the driver version matters when reproducing a report.
**Usage:** "Blank window on startup? First ask if they're running NVIDIA on Wayland."
**Related:** Wayland, XWayland, Mesa, hardware acceleration
**Plain:** A mix of one graphics card brand's driver and the newer Linux display system that has caused many screen glitches.
**Simple:** Like a new TV with an old remote: most buttons work, a few do odd things until you update.

### libinput
**Meaning:** The library that reads mice, touchpads, keyboards and touchscreens for Wayland compositors and many X11 setups. It handles acceleration, tap to click and gestures, so apps get processed events and not raw device data.
**Usage:** "Scrolling feels too fast on touchpads only, check what libinput sends before you add your own multiplier."
**Related:** evdev, Wayland compositor, gestures
**Plain:** The part of Linux that turns finger and mouse movements into clicks, scrolls and gestures.
**Simple:** You slide two fingers on a touchpad, and it works out that you meant "scroll", not "move the pointer".

### evdev (uinput)
**Meaning:** evdev is the Linux kernel interface that exposes input devices as event files under /dev/input. uinput lets a program create a virtual device and send events. Remapping and automation tools use both, which normally needs extra permissions.
**Usage:** "The hotkey tool reads evdev directly, so it works on Wayland but the user needs access to the device files."
**Related:** libinput, udev rule, global hotkey
**Plain:** The low-level way programs on Linux can watch real keyboards and mice, or pretend to be one.
**Simple:** A remapping tool listens to your real keyboard and types on an invisible second one, swapping Caps Lock for Escape.

### udev rule
**Meaning:** A small configuration line that tells Linux what to do when a matching device appears, such as giving the logged-in user permission to open it. Desktop apps that talk to USB, HID or serial hardware often ship one in their package.
**Usage:** "The app sees the keyboard but gets permission denied, we forgot to install the udev rule."
**Related:** udev, hidapi, serial port access
**Plain:** An instruction for Linux such as: when this gadget is plugged in, let the normal user use it.
**Simple:** A guest list at the door: when your flashing tool's board arrives, you're allowed to talk to it.

### IBus and Fcitx
**Meaning:** Input method frameworks on Linux that turn several key presses into characters such as Chinese, Japanese or Korean text, with a candidate window. Apps must support the toolkit's input method interface, or typing fails or the candidates appear in the wrong place.
**Usage:** "Japanese users can't type in our custom text box, it ignores IBus and Fcitx completely."
**Related:** input method editor (IME), text composition, CJK text
**Plain:** Helpers that let you type languages with thousands of characters on a normal keyboard.
**Simple:** Like word suggestions on a phone: you type the sounds, then pick the right character from a list.

### xkb (XKB keyboard layouts)
**Meaning:** The X Keyboard Extension and its layout files, which define what each physical key produces in each layout. Wayland compositors use the same data through libxkbcommon, so apps should read the resulting symbol and not assume a US keyboard.
**Usage:** "The shortcut breaks on German keyboards because we compare key codes and ignore the XKB layout."
**Related:** key code, keyboard shortcut, Wayland compositor
**Plain:** The tables that tell Linux which letter you get when you press a key, for each language's keyboard.
**Simple:** The same key gives Y on a US keyboard and Z on a German one. The layout table decides.

### Fontconfig
**Meaning:** The Linux library that keeps track of installed fonts and picks the best match for a requested family, style or language, including fallbacks. Most toolkits ask it, so a missing font or an isolated sandbox changes how an app looks.
**Usage:** "Text shows up as boxes in the container because Fontconfig finds no font with those characters."
**Related:** font fallback, FreeType, font rendering
**Plain:** The part of Linux that finds a suitable typeface when an app asks for one.
**Simple:** You ask for a certain font that isn't installed, and it hands you the closest one it has.

### NetworkManager (nmcli)
**Meaning:** The service that manages wired, Wi-Fi and VPN connections on most Linux desktops. Apps can ask it over D-Bus whether the machine is online or on a metered connection, and nmcli is its command-line tool.
**Usage:** "Ask NetworkManager if the connection is metered before downloading a big update."
**Related:** D-Bus, metered connection, VPN
**Plain:** The Linux program that connects you to Wi-Fi or cable and knows whether you're online.
**Simple:** An app checks with it and waits to download a large file until you're off your phone's hotspot.

### UPower
**Meaning:** A D-Bus service that reports power devices: battery charge, charging state and whether the computer runs on wall power or battery. Desktop panels and apps read it to show battery status or reduce background work.
**Usage:** "Subscribe to UPower and pause indexing while the laptop is on battery."
**Related:** D-Bus, power events, battery status
**Plain:** A Linux service that tells programs how full the battery is and whether the charger is plugged in.
**Simple:** Your backup app sees the charger is unplugged and waits until you plug it in again.

### logind (systemd-logind)
**Meaning:** The systemd service that tracks users, sessions and seats, handles suspend and shutdown requests, and manages inhibitor locks. Desktop apps talk to it over D-Bus to learn about locking or sleep, or to delay them briefly.
**Usage:** "Listen for logind's PrepareForSleep signal and close the serial port before the machine suspends."
**Related:** systemd-inhibit, D-Bus, power events
**Plain:** The Linux part that knows who is logged in and coordinates locking, sleeping and shutting down.
**Simple:** A building caretaker: before the lights go out, they tell everyone still inside to save their work.

### inhibit sleep (systemd-inhibit)
**Meaning:** Asking the system not to suspend or idle while something important runs, such as a file transfer or playback. systemd-inhibit wraps a command in such a lock, and desktop apps can request one through logind or the XDG desktop portal.
**Usage:** "Run the render under systemd-inhibit so the laptop doesn't doze off halfway through."
**Related:** logind, XDG desktop portal, power events
**Plain:** Telling the computer to stay awake until a task is finished.
**Simple:** A video player keeps the screen on during a movie, even though you haven't touched the mouse for an hour.

### GNOME Keyring (KWallet)
**Meaning:** The password stores of the GNOME and KDE desktops. They keep secrets encrypted, usually unlocked at login, and apps reach them through the Secret Service D-Bus interface or a library. A system without one leaves an app needing a fallback.
**Usage:** "Store the token in GNOME Keyring or KWallet, not in a plain text config file."
**Related:** Secret Service API, libsecret, credential storage
**Plain:** A locked password box built into the Linux desktop that apps can use.
**Simple:** Your mail app asks for your password once, puts it in the box, and fetches it from there next time.

### ldconfig (shared library path)
**Meaning:** A command that refreshes the cache the dynamic loader uses to find shared libraries in the standard folders and those listed under /etc/ld.so.conf. Installers that add libraries run it so programs can find them.
**Usage:** "You copied the library to /usr/local/lib but didn't run ldconfig, so the loader doesn't see it yet."
**Related:** shared library, LD_LIBRARY_PATH, dynamic loader
**Plain:** A command that updates the system's list of where shared pieces of program code are stored.
**Simple:** After adding new books to the shelves, someone updates the catalog so they can actually be found.

### LD_LIBRARY_PATH
**Meaning:** An environment variable listing extra folders the Linux dynamic loader searches before the standard ones. Launch scripts use it for bundled libraries, but it is inherited by child processes and can make system programs load the wrong versions.
**Usage:** "Our launcher leaks LD_LIBRARY_PATH into the browser we open, and that's why it crashes."
**Related:** ldconfig, shared library, RPATH, AppImage
**Plain:** A setting that tells a Linux program to look in certain folders first for the code files it needs.
**Simple:** "Check my bag before the cupboard." Handy for you, confusing if everyone in the house follows the same rule.

### error while loading shared libraries
**Meaning:** The message the Linux loader prints when a program needs a .so file it cannot find, so it never starts. Usual causes are a missing package, a different library version on that distribution, or a wrong search path.
**Usage:** "It says error while loading shared libraries on their Fedora box, run ldd and see which one is missing."
**Related:** shared library, ldd, ldconfig, package dependency
**Plain:** The program can't start because a file with shared code it depends on is not there.
**Simple:** A recipe that needs yeast you don't have: you can't even begin to bake.

### libfuse2 missing (AppImage won't start)
**Meaning:** AppImages built with the older runtime need the FUSE 2 library to mount themselves, and newer distributions often install only FUSE 3. The AppImage then fails with a FUSE error. Installing the distribution's FUSE 2 package or running with --appimage-extract-and-run gets around it.
**Usage:** "On a fresh Ubuntu the AppImage does nothing, it's the usual missing libfuse2."
**Related:** AppImage, FUSE, shared library
**Plain:** A common reason a portable Linux app won't open: one small system component it relies on is not installed.
**Simple:** A DVD with no DVD player: the content is all there, but nothing can open it.

### apt (apt repository, PPA)
**Meaning:** apt is the package tool of Debian and Ubuntu that installs and updates software from repositories. Vendors add their own apt repository so users get updates automatically, and a PPA is a personal repository hosted on Ubuntu's Launchpad.
**Usage:** "We publish our own apt repository, so users get new versions with their normal system updates."
**Related:** dpkg, deb package, dnf, package repository
**Plain:** The app installer of Ubuntu and similar systems. It downloads programs from trusted online collections and keeps them up to date.
**Simple:** Subscribing to a magazine: add the source once, and new issues arrive with the rest of your mail.

### dnf (Copr)
**Meaning:** dnf is the package manager of Fedora and related distributions, working with RPM packages. Copr is Fedora's service where anyone can build packages and offer them as an extra repository.
**Usage:** "Until it's in the official repos, Fedora users can enable our Copr and install it with dnf."
**Related:** RPM package, apt, pacman, package repository
**Plain:** Fedora's tool for installing programs, plus a site where developers can offer their own packages.
**Simple:** The official shop and a community market stall: the same shopping bag works for both.

### pacman
**Meaning:** The package manager of Arch Linux and distributions based on it. It installs binary packages from repositories and local package files. Community recipes in the AUR are built into packages that pacman then installs.
**Usage:** "On Arch we don't ship a deb, someone maintains a recipe and pacman handles the rest."
**Related:** AUR, PKGBUILD, apt, rolling release
**Plain:** The program that installs and updates software on Arch Linux.
**Simple:** One command updates everything on the machine, from the system itself to your text editor.

### dpkg (apt install ./file.deb)
**Meaning:** dpkg is the low-level tool that installs and removes .deb files but does not download dependencies. Running apt install with a path such as ./file.deb installs the same file and fetches what it needs.
**Usage:** "Don't tell users to run dpkg -i, give them apt install ./app.deb so dependencies come along."
**Related:** apt, deb package, package dependency
**Plain:** The basic installer for downloaded app files on Ubuntu and Debian. The second command also gets the extra parts the app needs.
**Simple:** One helper assembles only what's in the box, the other also goes and buys the missing screws.

### immutable distro (Fedora Silverblue, SteamOS)
**Meaning:** A Linux system whose core files are read-only and updated as a whole image. Users install desktop apps mostly as Flatpaks or AppImages, so an app that expects to write into /usr or add system packages does not fit.
**Usage:** "On immutable distros our install script fails because /usr is read-only, ship a Flatpak."
**Related:** Flatpak, Distrobox, atomic update
**Plain:** A Linux system where the basic parts are locked against changes, which makes it hard to break. Apps are added separately.
**Simple:** A rented furnished apartment: you can't knock down walls, but you can bring your own things in boxes.

### Distrobox (Toolbox)
**Meaning:** Tools that run another distribution in a container closely tied to your desktop, sharing your home folder and display. You can install and start apps from it as if they were local, which helps on read-only systems or for testing packages.
**Usage:** "I test the rpm in a Distrobox, no need for a Fedora virtual machine."
**Related:** container, immutable distro, Podman
**Plain:** A way to use programs made for a different kind of Linux inside your own, without installing a second system.
**Simple:** A guest room with another country's power sockets, inside your own house.

### Wine
**Meaning:** A compatibility layer that lets Windows programs run on Linux, macOS and other systems by implementing the Windows APIs, without emulating a PC. Desktop developers use it to check whether their Windows app works there.
**Usage:** "We don't have a native Linux build, but the installer runs fine under Wine."
**Related:** Proton, Windows API, compatibility layer
**Plain:** Software that lets some Windows programs run on a computer that doesn't have Windows.
**Simple:** An interpreter who answers the program's Windows questions in Linux, so it never notices the difference.

### Proton (Bottles)
**Meaning:** Proton is Valve's Wine-based bundle for running Windows games through Steam. Bottles is a desktop app that manages separate Wine environments, each with its own settings and components, for Windows programs and games.
**Usage:** "Put the old accounting tool in its own Bottles environment, and run the game through Proton."
**Related:** Wine, Steam Deck, DXVK, Wine prefix
**Plain:** Two helpers built on Wine, the Windows compatibility software: one for games in Steam, one for keeping programs neatly apart.
**Simple:** Separate lunch boxes: one program's odd settings can't spill into another's.

### Steam Deck desktop mode
**Meaning:** The KDE Plasma desktop on Valve's handheld, reached from its power menu. It is a normal Linux target with a small touchscreen, a read-only system and Flatpak as the usual way to install apps.
**Usage:** "Check the settings window in Steam Deck desktop mode, the buttons fall off the small screen."
**Related:** KDE Plasma, immutable distro, Flatpak, SteamOS
**Plain:** The handheld game console can also switch to a regular computer desktop where you can run apps.
**Simple:** A game console that turns into a small laptop when you choose "Switch to Desktop".

### xrandr (wlr-randr)
**Meaning:** Command-line tools that list and change monitor settings such as resolution, position and rotation. xrandr works on X11. wlr-randr does a similar job on Wayland compositors based on wlroots, while GNOME and KDE use their own interfaces.
**Usage:** "Send me the xrandr output so I can see how the two monitors are arranged."
**Related:** X11, Wayland compositor, display scaling
**Plain:** Typed commands that show which screens are connected and let you change how they're set up.
**Simple:** The display settings window, but as one line you can put into a script.

### wmctrl and xdotool
**Meaning:** Command-line tools for scripting an X11 desktop: wmctrl lists, moves and focuses windows, and xdotool also simulates typing and clicks. Under Wayland they mostly fail, because apps may not control each other's windows.
**Usage:** "The test script uses xdotool, so it has to run in an X11 session."
**Related:** X11, Wayland, Xvfb, GUI automation
**Plain:** Tools that let a script move windows around and press keys for you on the older Linux display system.
**Simple:** A robot hand that clicks "OK" for you every time the same box appears.

### Xvfb (virtual display, headless GUI testing)
**Meaning:** An X server that draws into memory with no monitor. CI pipelines start it so desktop apps and GUI tests can run on servers, often through the xvfb-run wrapper.
**Usage:** "The UI tests crash in CI with no display, wrap them in xvfb-run."
**Related:** X11, continuous integration, headless testing, xdotool
**Plain:** A pretend screen, so programs with windows can be tested on a computer that has no monitor.
**Simple:** Rehearsing a play in an empty theater: everything happens as usual, just with nobody watching.

### /opt and /usr/local install locations
**Meaning:** Conventional Linux places for software outside the distribution's packages. /opt holds self-contained products in one folder each, and /usr/local holds locally installed files split into bin, lib and share.
**Usage:** "Install the whole bundle under /opt and put a symlink in /usr/local/bin."
**Related:** Filesystem Hierarchy Standard, symlink, .desktop file
**Plain:** Two folders where Linux users expect to find programs that didn't come from the system's own app collection.
**Simple:** /opt is a separate shed for each tool set; /usr/local is your own shelves arranged like the main ones.
