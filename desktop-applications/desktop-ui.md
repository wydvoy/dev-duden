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

### autosave (automatic saving)
**Meaning:** A feature that saves the user's work periodically or after each change without an explicit Save command, often to a recovery file or directly to the document. It protects against crashes and power loss and pairs with crash recovery on next launch.
**Usage:** "Autosave writes a recovery copy every thirty seconds, so a crash loses at most that much."
**Related:** crash recovery (restart recovery), version history, desktop application (desktop app), atomic file write
**Plain:** The app keeps saving your work in the background without you pressing Save, so a crash or power cut doesn't wipe it out.
**Simple:** A video game that quietly saves your progress at every checkpoint so you don't start over.

### combo box (dropdown list)
**Meaning:** A control that shows the current choice and opens a list of options on click; editable variants also let the user type a value that may not be in the list. Native toolkits offer it as a standard widget with keyboard and accessibility support.
**Usage:** "Use an editable combo box for the font size so people can type 13 even though it's not listed."
**Related:** Combobox pattern, list box, GUI (graphical user interface), autocomplete
**Plain:** A box showing one selected option that opens into a list when clicked. Some also let you type your own answer.
**Simple:** The country picker on a form that drops down a list, or lets you start typing "Ger…".

### compositor (desktop compositor, compositing window manager)
**Meaning:** The system component that takes each window's separately rendered buffer and combines them, usually on the GPU, into the final screen image. It enables transparency, shadows, animations and tear-free output, as with DWM on Windows and Wayland compositors on Linux.
**Usage:** "The flicker only happens with the compositor disabled, so it's a tearing issue, not our paint code."
**Related:** window manager (WM), Wayland, compositor stall, vsync (vertical synchronization)
**Plain:** The part of the operating system that stacks all open windows into one final picture on screen, adding effects like shadows and see-through glass.
**Simple:** Layering transparent sheets of drawings on a projector so they show up as one picture.

### custom title bar (client-side decorations, CSD)
**Meaning:** A window title bar drawn by the application itself instead of the operating system, often to place tabs or toolbars in it. The app must then reimplement dragging, snapping, window buttons and double-click behaviour correctly.
**Usage:** "With the custom title bar, make sure the empty tab area is still a drag region."
**Related:** window manager (WM), frameless window, Electron, GTK
**Plain:** A window top bar drawn by the app instead of the standard one from the system, so the app can put its own buttons or tabs there.
**Simple:** Replacing a car's factory dashboard with a custom one that still has to show speed and fuel properly.

### data grid (grid view, DataGridView)
**Meaning:** A table control that displays rows and columns of data with features such as sorting, editing in cells, selection, column resizing and virtualization for large datasets. Most desktop frameworks ship one, for example DataGridView in Windows Forms.
**Usage:** "Turn on row virtualization in the data grid; it chokes on fifty thousand rows."
**Related:** list virtualization, data binding (XAML binding), tree view, GUI (graphical user interface)
**Plain:** A spreadsheet-like table inside an app that shows data in rows and columns, which you can sort, scroll and often edit.
**Simple:** The table of emails in a mail program, sortable by sender, subject or date.

### first-run experience (FRE, onboarding flow)
**Meaning:** The screens and setup an application shows on its first launch, such as a welcome, sign-in, permissions, imports and defaults. A good one gets users productive quickly and asks only what is needed.
**Usage:** "Move the telemetry question into the first-run experience instead of a popup later."
**Related:** empty state, permission prompts (desktop), preferences storage (settings file, registry, plist), splash window (desktop startup screen)
**Plain:** What an app shows you the very first time you open it, like a welcome screen and a few setup questions.
**Simple:** A new phone walking you through language, Wi-Fi and account setup before showing the home screen.

### hardware acceleration (GPU-accelerated rendering)
**Meaning:** Offloading drawing and composition of the interface or video to the GPU instead of the CPU, making scrolling, animation and playback smoother and cheaper. Apps usually offer a switch to disable it when buggy graphics drivers cause glitches or crashes.
**Usage:** "Turning off hardware acceleration fixed the black window, so it's the driver."
**Related:** compositor (desktop compositor, compositing window manager), GPU process, vsync (vertical synchronization), driver
**Plain:** Letting the graphics chip draw the app's screen instead of the main processor, which makes things smoother. It can be switched off if graphics drivers misbehave.
**Simple:** Hiring a professional painter for the walls so you can do other jobs, instead of painting everything yourself.

### HiDPI display (Retina display, high pixel density)
**Meaning:** A screen with many more pixels per inch than traditional displays, where the operating system scales UI by a factor such as 2x or 150% so it stays readable. Apps must provide high-resolution assets and handle scaling to avoid blurry or tiny output.
**Usage:** "The icons look fuzzy on HiDPI displays; ship @2x versions."
**Related:** DPI awareness, scale factor, vector icons, WM_DPICHANGED
**Plain:** A very sharp screen that packs many tiny dots into each inch. Apps need sharper images and must enlarge things so text is not microscopic.
**Simple:** Printing a photo on high-quality paper shows blur from a small low-quality original you'd never notice on cheap paper.

### message box (alert dialog)
**Meaning:** A simple modal dialog that shows a short message, an optional icon and a few standard buttons such as OK, Cancel, Yes or No, and returns which was pressed. Desktop platforms provide it as a native API.
**Usage:** "Don't use a message box for every validation error; show it inline."
**Related:** Dialog pattern (modal dialog), dialog module (Electron), GUI (graphical user interface), confirmation dialog
**Plain:** A small pop-up window with a short message and buttons like OK or Cancel that you must answer before going on.
**Simple:** "Do you want to save changes?" with Save, Don't Save and Cancel when closing a document.

### progress bar (progress indicator)
**Meaning:** A control that shows how much of a long task is complete; determinate bars fill toward 100% while indeterminate ones animate when the total is unknown. Updates must come from the UI thread, with work running elsewhere.
**Usage:** "We don't know the file count up front, so start with an indeterminate progress bar."
**Related:** thumbnail toolbar / taskbar progress, background thread, asynchronous progress, spinner
**Plain:** A bar that fills up as a task proceeds, showing how far along it is. When the total time is unknown it just animates to show work is happening.
**Simple:** The bar that fills during a download or an installation.

### preferences storage (settings file, registry, plist)
**Meaning:** The platform location where a desktop app saves user settings: the Windows registry or a file under AppData, a property list in the macOS preferences domain, or a config file under XDG directories on Linux. Using the native location keeps backups, policies and uninstalls working.
**Usage:** "Store preferences in a JSON file under AppData instead of the registry so they can be exported."
**Related:** configuration persistence (settings storage), XDG directories (Linux), Windows Registry, window state persistence (window placement restore)
**Plain:** Where a desktop app keeps your chosen options, like theme or language, so they're still there next time. Each operating system has its own usual place.
**Simple:** Like a hotel remembering your pillow preference in its guest file so the room's ready next visit.

### status bar
**Meaning:** A strip along the bottom of an application window that shows passive information such as current state, cursor position, progress or hints, sometimes with small clickable indicators.
**Usage:** "Put the line and column number in the status bar like every other editor."
**Related:** toolbar, progress bar (progress indicator), GUI (graphical user interface), window chrome
**Plain:** The thin strip at the bottom of a window showing small bits of info, like page number or whether a file is saved.
**Simple:** The bottom of a word processor showing "Page 3 of 10, 1,204 words".

### tab control (tabbed interface)
**Meaning:** A control that stacks several pages in the same area and lets the user switch between them with labelled tabs. Variants include document tabs that can be reordered, closed or dragged into new windows.
**Usage:** "Let users drag a tab out of the tab control into its own window."
**Related:** MDI (Multiple Document Interface), split view (splitter), panel layout (docking), GUI (graphical user interface)
**Plain:** Labelled tabs along the top of an area that switch between different pages in the same space.
**Simple:** Coloured divider tabs in a ring binder let you flip straight to the right section.

### toolbar
**Meaning:** A row or column of buttons and controls, usually with icons, giving quick access to frequent commands. Toolbars are often customizable and duplicate commands also found in menus.
**Usage:** "The export button is buried in a menu; add it to the toolbar."
**Related:** menu bar (application menu), status bar, tooltip, ribbon
**Plain:** A row of small buttons near the top of a window for things you do often, like save, print or bold.
**Simple:** The row of shortcut buttons on a TV remote for the things you press most.

### tooltip (hover text)
**Meaning:** A small popup that appears when the pointer rests on a control, or it gains keyboard focus, showing a short label or description. Tooltips should not hold essential information because touch users may never see them.
**Usage:** "Icon-only buttons need a tooltip and an accessible name."
**Related:** toolbar, accessible name, status bar, hover state
**Plain:** A small label that pops up when you hold the mouse over a button, explaining what it does.
**Simple:** Hovering over a paintbrush icon and seeing a little note saying "Brush tool".

### tree view (tree control)
**Meaning:** A control that displays hierarchical data as expandable and collapsible nodes, such as folders in a file browser. Large trees load children lazily when a node is expanded.
**Usage:** "Load the tree view children lazily; expanding the root shouldn't scan the whole disk."
**Related:** data grid (grid view, DataGridView), lazy loading, split view (splitter), GUI (graphical user interface)
**Plain:** A list shown as a tree, where you click arrows to open folders and see what's inside them.
**Simple:** A family tree where you open one branch at a time to see children and grandchildren.

### access key (menu mnemonic, accelerator letter)
**Meaning:** An underlined letter in a menu or control label that activates it from the keyboard, typically with Alt on Windows and Linux. Unlike global shortcuts, access keys work only within the visible menu or dialog.
**Usage:** "Two menu items both use Alt+S as an access key; change one."
**Related:** keyboard shortcut (hotkey), menu bar (application menu), keyboard navigation, Focus management
**Plain:** An underlined letter in a menu that you can press with Alt to pick that item without a mouse.
**Simple:** In many apps, pressing Alt and then F opens the File menu because the F is underlined.

### always on top (topmost window)
**Meaning:** A window flag that keeps a window above all normal windows, even when another app has focus. It suits picture-in-picture players, timers and floating tools, but overusing it annoys users.
**Usage:** "Make the mini player always on top, but let users turn it off."
**Related:** window manager (WM), z-order, picture-in-picture, floating panel
**Plain:** A setting that keeps a window floating above all others, even while you work in a different app.
**Simple:** A sticky note on your monitor that stays in front no matter which window you open.

### MDI (Multiple Document Interface)
**Meaning:** A window layout where several child document windows live inside one parent application window and cannot leave it. It was common in older Windows apps and has largely given way to tabs and separate top-level windows.
**Usage:** "The legacy client is MDI; the rewrite uses tabs instead."
**Related:** tab control (tabbed interface), panel layout (docking), SDI (single document interface), window manager (WM)
**Plain:** An older app layout where all your open documents are small windows trapped inside one big main window.
**Simple:** A single desk where all your papers must stay on the desk surface, never spread across the room.

### mouse capture (pointer capture)
**Meaning:** A mechanism that routes all pointer input to one window or control, even when the pointer leaves its bounds, until it is released. It is used during drags, resizes and slider moves so the operation finishes correctly.
**Usage:** "Set mouse capture on button-down, or the slider stops tracking when you drag past its edge."
**Related:** drag and drop, event loop, input handling, focus management
**Plain:** A way for one part of the window to keep receiving mouse movements while you drag, even if the pointer slides outside it.
**Simple:** Holding a kite string: you keep control of the kite even after it flies out of your hand's reach.

### splash window (desktop startup screen)
**Meaning:** A borderless window a desktop app shows immediately at launch, with a logo and often loading progress, while its main window initializes. It reassures users that a slow start is working and closes once the UI is ready.
**Usage:** "Show the splash window first, then load plugins, so the double-click feels instant."
**Related:** first-run experience (FRE, onboarding flow), startup time, progress bar (progress indicator), lazy loading
**Plain:** A simple picture window that pops up right away while a program is still starting, so you know it's loading.
**Simple:** A "be right with you" sign at a shop counter while the clerk fetches things from the back.

### split view (splitter, split pane)
**Meaning:** A layout that divides an area into two or more panes separated by a draggable divider, letting the user resize them. Common for sidebars, editor-preview layouts and master-detail views.
**Usage:** "Remember the splitter position, so the sidebar width survives a restart."
**Related:** panel layout (docking), tab control (tabbed interface), window state persistence, master-detail
**Plain:** A window split into side-by-side areas with a bar between them you can drag to make one bigger.
**Simple:** A sliding divider in a drawer you can move to make one compartment wider.

### text shaping (HarfBuzz)
**Meaning:** The step that turns a sequence of Unicode characters into positioned glyphs using a font's rules, handling ligatures, kerning, combining marks and complex scripts such as Arabic or Devanagari. HarfBuzz is the open-source shaping engine most toolkits and browsers use.
**Usage:** "Arabic looks broken because we draw characters one by one; we need a real text shaping step."
**Related:** Unicode (code point), font fallback integration, font support and glyph coverage (missing character issues), bidirectional text
**Plain:** Working out which letter shapes to draw and exactly where, since letters change form or join depending on neighbours in many languages.
**Simple:** In handwriting, "f" and "i" can join into one stroke, and Arabic letters change shape based on their neighbours.

### window state persistence (window placement restore)
**Meaning:** Saving a window's size, position, maximized state and monitor when it closes and restoring them on next launch, while checking the saved position is still visible on current displays.
**Usage:** "Restore window state, but clamp it if that second monitor isn't connected anymore."
**Related:** preferences storage (settings file, registry, plist), multi-monitor support, window manager (WM), HiDPI display (Retina display, high pixel density)
**Plain:** The app remembers where its window was and how big it was, and opens it the same way next time.
**Simple:** Your car seat sliding back to your saved position when you get in.

### command line launcher (CLI companion, shell command)
**Meaning:** A small command shipped with a desktop app that opens files or folders in it from a terminal, usually passing arguments to the running instance.
**Usage:** "Install the command line launcher so you can open the project from the terminal."
**Related:** single-instance lock, launch arguments, PATH environment variable, second-instance event
**Plain:** A short typed command that opens something in a desktop program.
**Simple:** A side door that leads straight into the workshop without going through the shop.

### modeless dialog (non-modal window)
**Meaning:** A secondary window that stays open while the user keeps working in the main one, such as find and replace. A modal dialog, by contrast, blocks its parent until it is closed.
**Usage:** "Make find and replace a modeless dialog so people can edit while it's open."
**Related:** message box, NSPanel, sheet, child window
**Plain:** An extra window you can leave open while carrying on in the main window.
**Simple:** A recipe card propped on the counter while you keep cooking.

### ribbon (Office-style ribbon)
**Meaning:** A wide, tabbed toolbar that groups commands by task and replaces separate menus and toolbars. It makes commands easier to find but takes vertical space.
**Usage:** "Put the export commands on their own ribbon tab instead of a fourth toolbar."
**Related:** toolbar, tab control, menu bar, command palette
**Plain:** The broad strip of grouped buttons at the top of programs such as word processors.
**Simple:** A toolbox whose trays are sorted by job: painting, plumbing, wiring.

### wizard (setup assistant, step-by-step dialog)
**Meaning:** A sequence of pages that guides the user through a task one decision at a time, with back and next buttons. It helps with rare, complex tasks and slows down frequent ones.
**Usage:** "Use a wizard for the first import, then let regular users skip it."
**Related:** first-run experience, NSIS, message box, progress bar
**Plain:** A series of simple steps that leads you through something complicated.
**Simple:** A recipe with one photo per step instead of a full page of text.

### dirty state (unsaved changes indicator, modified flag)
**Meaning:** A flag recording that a document differs from its saved version, which drives the title bar marker and the save prompt on closing. Undoing back to the saved point should clear it.
**Usage:** "The dirty state isn't cleared after undo, so we ask people to save nothing."
**Related:** autosave, undo/redo stack, document-based app, message box
**Plain:** The program's note to itself that you have changes you have not saved yet.
**Simple:** The raised flag on a mailbox showing there is something still to deal with.

### invalidation (dirty rectangle, InvalidateRect)
**Meaning:** Marking part of a window as needing repaint, so the system redraws only that region later. Invalidating too much wastes time, and too little leaves stale pixels.
**Usage:** "Invalidate just the changed cell, not the whole grid."
**Related:** window message, owner-drawn control, double buffering, compositor
**Plain:** Telling the computer which part of a window is out of date so it redraws only that part.
**Simple:** Repainting the scratched door instead of the whole car.

### hit testing (WM_NCHITTEST)
**Meaning:** Working out which element lies under a point, such as a click. Custom windows must also report title bar and resize edges correctly, or dragging and snapping break.
**Usage:** "Snap layouts don't appear because our hit testing never reports the maximise button."
**Related:** custom title bar, client area, mouse capture, visual tree
**Plain:** Finding out exactly what you clicked on.
**Simple:** A dart lands on the board and someone checks which segment it is in.

### caret (text cursor, insertion point)
**Meaning:** The blinking marker showing where typed text will appear, distinct from the mouse cursor. Custom text controls must report its position so input methods and magnifiers can follow it.
**Usage:** "Report the caret position, or the input method window opens in the corner."
**Related:** IME, NSTextView, accessibility API, text shaping
**Plain:** The blinking line that shows where the next letter will go.
**Simple:** A finger held on the page at the spot where you will continue writing.

### kiosk mode (single-app mode)
**Meaning:** Running one app full screen with system navigation blocked, for terminals, signage and exams. The operating system's assigned access or lock task feature is needed for real enforcement.
**Usage:** "The app's own kiosk mode can be escaped, so configure assigned access as well."
**Related:** full-screen handling, managed app policies, BrowserWindow, Supervised Device
**Plain:** Locks a device to one program, as on a ticket machine.
**Simple:** A TV in a waiting room with the channel buttons taped over.

### FlaUI (Windows UI automation testing)
**Meaning:** An open-source .NET library for testing Windows desktop apps through UI Automation, covering Win32, WinForms, WPF and more. Stable automation IDs make such tests far less brittle.
**Usage:** "The FlaUI tests broke because the buttons have no automation IDs."
**Related:** UI Automation, Appium, Accessibility Insights, end-to-end test
**Plain:** A tool that clicks through Windows programs automatically to check that they work.
**Simple:** A robot diner who orders every dish to check the kitchen still gets it right.
