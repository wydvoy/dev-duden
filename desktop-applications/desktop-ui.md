# Desktop UI

Everyday terms for windows, menus, dialogs and other desktop interface building blocks.

### desktop application (desktop app)
**Meaning:** A program installed and run locally on a desktop operating system such as Windows, macOS or Linux, with its own windows and direct access to local files and hardware. It may be native or built with cross-platform frameworks like Electron.
**Usage:** "The web version covers most users, but the desktop app is what works offline."
**Related:** GUI (graphical user interface), installer, Electron
**Plain:** A program you install and run on your own computer, in its own window, rather than inside a web browser.
**Simple:** A word processor you install on your laptop versus one you open in a browser tab.

### file dialog (open/save dialog, file picker)
**Meaning:** A standard operating-system dialog that lets the user browse and pick files or folders to open or a location to save. Apps call it through platform APIs, and sandboxed apps get access only to what the user picks.
**Usage:** "Use the native file dialog instead of our custom one; it supports cloud folders and recent files."
**Related:** sandbox, desktop application (desktop app), common controls
**Plain:** The familiar pop-up window where you choose which file to open or where to save one.
**Simple:** Clicking "Save as", browsing to Documents, typing a name and pressing Save.

### GUI (graphical user interface)
**Meaning:** A user interface built from windows, icons, menus, buttons and other visual controls operated with a mouse, keyboard, touch or pen, as opposed to a text-based command line. GUIs are event-driven: code reacts to user input.
**Usage:** "The tool started as a CLI; the GUI is just a thin layer that calls the same commands."
**Related:** widget toolkit (GUI toolkit), event loop, CLI (command-line interface)
**Plain:** The visual part of a program you use with buttons, menus and windows, instead of typing text commands.
**Simple:** Dragging a file to the trash icon instead of typing a delete command.

### keyboard accelerator (shortcut key)
**Meaning:** A key combination, such as Ctrl+S or Cmd+Z, bound to an application command so it runs without opening menus. Frameworks register them in accelerator tables or key binding maps and show them next to menu items.
**Usage:** "Wire Ctrl+Shift+P as an accelerator and show it in the menu so people discover it."
**Related:** keybinding (shortcut system), menu bar (application menu), command palette
**Plain:** A combination of keys that runs a command instantly, like pressing Ctrl and S together to save.
**Simple:** Pressing Ctrl+C and Ctrl+V to copy and paste instead of using the menu.

### menu bar (application menu)
**Meaning:** The horizontal bar of top-level menus such as File, Edit, View and Help in a desktop app; on macOS it sits at the top of the screen and belongs to the active app, while Windows and Linux usually show it in each window.
**Usage:** "On macOS the Quit item must live in the app menu, not under File."
**Related:** keyboard accelerator (shortcut key), context menu, menu bar extra (NSStatusItem)
**Plain:** The row of words like File, Edit and View at the top of a program that open lists of commands.
**Simple:** Clicking File at the top of a window to find Open, Save and Print.
