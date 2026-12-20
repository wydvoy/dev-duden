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
