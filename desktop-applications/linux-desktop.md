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
