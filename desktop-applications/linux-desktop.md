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
