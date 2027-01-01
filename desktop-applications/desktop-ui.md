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

### window (application window)
**Meaning:** A rectangular area managed by the operating system or window manager in which a desktop app draws its interface and receives input. It can be moved, resized, minimized and stacked, and one app can own several.
**Usage:** "Remember the window size and position so it opens the same way next time."
**Related:** title bar (caption bar), z-order (window stacking), focus (input focus), window manager
**Plain:** The framed box on your screen in which a program shows its stuff.
**Simple:** Sheets of paper on a desk: you can shuffle them, pile them up and write on the one on top.

### UI control (UI element, GUI widget)
**Meaning:** A reusable interface building block such as a button, list or text box, with its own look, behavior, keyboard handling and accessibility information. Native controls follow the system's style, and toolkits also draw their own.
**Usage:** "Use the standard control, a hand-drawn one won't work with screen readers out of the box."
**Related:** custom control (user control), widget tree, layout (layout manager), event handler
**Plain:** One of the parts you click or type into, such as a button or a checkbox.
**Simple:** The knobs and switches on a washing machine, each made for one kind of adjustment.

### button (push button)
**Meaning:** A control that runs one command when clicked or activated from the keyboard. Desktop conventions give it a short verb label, an ellipsis when it opens a dialog for more input, and a disabled state when unavailable.
**Usage:** "Rename the button from OK to Delete so people know what they're agreeing to."
**Related:** default button (Enter key action), command, toggle switch, ghosting (disabled control, grayed out)
**Plain:** Something on screen you press to make the program do one thing.
**Simple:** An elevator call button: one press, one action.

### default button (Enter key action)
**Meaning:** The button in a dialog that Enter activates even when focus is elsewhere, usually drawn with an accent. It should be the safe, expected choice and not a destructive one.
**Usage:** "Make Cancel the default button on the delete prompt, people hit Enter without reading."
**Related:** button (push button), confirmation dialog (are you sure), modal dialog, dialog result (OK, Cancel)
**Plain:** The highlighted button that gets pressed if you just hit the Enter key.
**Simple:** The answer a waiter assumes if you just nod: it had better be the harmless one.

### text box (text field, input field)
**Meaning:** A control for entering and editing text, single-line or multiline. Using the system's text box gives selection, clipboard, undo, spell checking and input methods for languages such as Japanese, which are hard to rebuild.
**Usage:** "Make the notes text box multiline and let it grow with the window."
**Related:** label (static text), autocomplete (type-ahead), input validation (form validation), password box (masked input)
**Plain:** A box you click into and type, for a name, a search or a note.
**Simple:** The blank line on a paper form where you write your answer.

### label (static text)
**Meaning:** A control that displays non-editable text, usually naming a neighboring field or showing a value. Linking it to its field gives screen readers the field's name and lets an Alt mnemonic move focus there.
**Usage:** "Associate the label with the text box, otherwise Narrator just says 'edit'."
**Related:** text box (text field, input field), accessible name (control name for screen readers), access key (menu mnemonic, accelerator letter), text truncation (ellipsis)
**Plain:** Fixed words on screen that tell you what a box or number is for. You can't type in them.
**Simple:** The little sign under a museum exhibit that tells you what you're looking at.

### check box (tri-state checkbox)
**Meaning:** A control for an option that is on or off, independent of others. A third, mixed state shows that only some of a group are selected, for example a parent item in a list of components to install.
**Usage:** "The parent check box should show the mixed state when only two of the five features are ticked."
**Related:** radio button (option button), toggle switch, custom install (feature selection), Apply button
**Plain:** A small square you tick or untick. A dash in it means some items below are ticked and some aren't.
**Simple:** A packing list where you tick each thing, and the heading shows a dash until everything under it is packed.

### radio button (option button)
**Meaning:** One of a group of options of which exactly one can be selected, with all choices visible at once. Arrow keys move within the group. Long lists are better served by a drop-down.
**Usage:** "These three export modes exclude each other, so use radio buttons instead of check boxes."
**Related:** check box (tri-state checkbox), drop-down list, group box (frame), list box (list view)
**Plain:** Round dots where picking one automatically unpicks the others.
**Simple:** Old car radio preset keys: pushing one in makes the other pop out.

### toggle switch
**Meaning:** An on/off control drawn as a sliding switch, used for settings that take effect as soon as it is flipped. If a change only applies after OK or Apply, a check box fits better.
**Usage:** "Use a toggle switch for dark mode since it changes right away."
**Related:** check box (tri-state checkbox), settings window (preferences window, options dialog), Apply button, theme switching at runtime
**Plain:** A switch on screen that turns something on or off at once.
**Simple:** A light switch: flip it and the room changes immediately, with no button to confirm.

### slider (track bar)
**Meaning:** A control for choosing a value within a range by dragging a thumb along a track, also operable with arrow keys. It suits settings judged by feel, such as volume or brush size, and pairs with a number field when precision matters.
**Usage:** "Put a number box next to the slider for people who want exactly 35."
**Related:** spin box (numeric up-down, stepper), drag handle (resize grip, splitter thumb), range, zoom (canvas zoom, UI zoom)
**Plain:** A knob you drag along a line to set more or less of something.
**Simple:** The dimmer on a lamp that slides from dark to bright, where you stop when it looks right.

### spin box (numeric up-down, stepper)
**Meaning:** A number field with small buttons or arrow keys that raise or lower the value in fixed steps, within set limits. Users can also type the number directly.
**Usage:** "Set the spin box minimum to one so nobody can enter zero copies."
**Related:** text box (text field, input field), slider (track bar), input validation (form validation), print dialog
**Plain:** A small number box with up and down arrows to count higher or lower.
**Simple:** The plus and minus buttons that set how many minutes a microwave runs.

### list box (list view)
**Meaning:** A control showing items in a scrollable list with single or multiple selection. Richer list views add columns, sorting and icons, and virtualization keeps very long lists fast by creating only the visible rows.
**Usage:** "Turn on virtualization, the list box chokes on fifty thousand files."
**Related:** icon view (large icons view), selection (multi-select, Shift and Ctrl click), UI virtualization, scroll bar
**Plain:** A scrollable list on screen from which you pick one or several entries.
**Simple:** A menu board too long to see at once, which you scroll through and point at what you want.

### icon view (large icons view)
**Meaning:** A grid layout of items shown as pictures or thumbnails with names below, as in file managers. It helps people recognize files by sight, while a details view is better for comparing dates and sizes.
**Usage:** "Default the photo folder to icon view so people see thumbnails."
**Related:** list box (list view), thumbnail, master-detail (list-detail view), rubber band selection (marquee selection)
**Plain:** Files shown as a grid of little pictures with their names.
**Simple:** Photos spread out on a table instead of a written list of their titles.

### group box (frame)
**Meaning:** A bordered, titled container that visually groups related controls in a dialog. Screen readers can announce its title as context. Modern designs often use headings and spacing instead.
**Usage:** "Put the three proxy fields in a group box titled Network."
**Related:** radio button (option button), settings window (preferences window, options dialog), layout (layout manager), margin and padding (control spacing)
**Plain:** A frame with a heading around settings that belong together.
**Simple:** The compartments of a toolbox, each labeled, so screws and drill bits don't mix.

### scroll bar
**Meaning:** A control beside content larger than its view, with a thumb showing the current position and often the visible share. Users drag the thumb or click the track to move.
**Usage:** "The horizontal scroll bar appears because one column is wider than the window."
**Related:** overlay scroll bar (auto-hiding scroll bar), scroll view, drag handle (resize grip, splitter thumb), UI virtualization
**Plain:** The strip at the edge that shows where you are in a long page and lets you move.
**Simple:** A bookmark's position in a thick book: you see at a glance how far in you are.

### overlay scroll bar (auto-hiding scroll bar)
**Meaning:** A thin scroll bar drawn over the content that appears while scrolling or on hover and then fades. It saves space but can hide that more content exists, and systems let users keep scroll bars always visible.
**Usage:** "The overlay scroll bar covers the delete icon on the last column, add some padding."
**Related:** scroll bar, hover state (mouse over), platform conventions (OS look and behavior rules), accessibility testing (keyboard and screen reader pass)
**Plain:** A slim scroll strip that only shows up when you need it.
**Simple:** A car's turn signal arrow: invisible until you're turning, then right there.

### date picker (calendar control)
**Meaning:** A control for choosing a date from a pop-up calendar, usually also accepting typed input. It should follow the user's regional format and first day of the week, and block dates outside the allowed range.
**Usage:** "Let people type the birth date, paging back decades in the date picker is painful."
**Related:** flyout (popover, popup), input validation (form validation), localization testing, locale
**Plain:** A little calendar that pops up so you can click the day you mean.
**Simple:** Circling a day on a wall calendar instead of writing it out and risking day and month swapped.

### color picker (eyedropper)
**Meaning:** A control or dialog for choosing a color by palette, sliders or hex value. An eyedropper picks the color of any pixel, which on macOS and Wayland must go through a system-provided picker or screen capture permission.
**Usage:** "The eyedropper doesn't work on Wayland, call the portal's color picker there."
**Related:** font dialog (font picker), XDG Desktop Portal, permission (OS permission), color contrast (contrast ratio)
**Plain:** A tool for choosing a color from a palette or copying one you see on screen.
**Simple:** Taking a paint sample card to the shop, or holding it against the wall to match the shade.

### font dialog (font picker)
**Meaning:** A standard window or control for choosing typeface, style and size from the installed fonts, often with a preview. Using the system one gives users a familiar list and handles font families correctly.
**Usage:** "Open the system font dialog instead of building our own list of every installed font."
**Related:** font rendering (text antialiasing), color picker (eyedropper), modal dialog, typeface
**Plain:** The window where you choose how letters look and how big they are.
**Simple:** Flipping through a sign painter's lettering samples before ordering a shop sign.

### print dialog
**Meaning:** The system-provided window where the user chooses a printer, page range, copies and paper settings before printing. Apps hand it the document and layout, and use the returned choices to render pages.
**Usage:** "Use the native print dialog so the driver's duplex options show up."
**Related:** print preview, print spooler, modal dialog, printer driver
**Plain:** The window that asks which printer, which pages and how many copies.
**Simple:** The order slip at a copy shop where you mark how many copies and which pages before handing it over.

### print preview
**Meaning:** A view that renders pages as they will print on the chosen paper and printer, showing margins, page breaks and scaling. It uses the same rendering code as printing, so the two stay consistent.
**Usage:** "Print preview shows the table splitting across pages, set a repeat for the header row."
**Related:** print dialog, What You See Is What You Get (WYSIWYG), pagination, page setup
**Plain:** A look at the pages on screen before you waste paper on them.
**Simple:** Holding a dress pattern against the fabric to see where the pieces fall before cutting.

### folder picker (browse for folder)
**Meaning:** A system dialog for choosing a directory instead of a file, used for things such as an export destination or project root. In sandboxed apps, the user's choice there is also what grants access to the folder.
**Usage:** "Let them set the output path with the folder picker, not by typing it."
**Related:** file filter (file type filter), Save As (save a copy), sandbox, XDG Desktop Portal
**Plain:** A window where you point at a folder to tell the program where to put or find things.
**Simple:** Showing a mover which room the boxes go in by pointing at the door.

### Save As (save a copy)
**Meaning:** A command that writes the current document to a new name, location or format. Save As switches further editing to the new file, whereas Save a Copy or Export leaves the original as the active document.
**Usage:** "After Save As the title bar should show the new file name."
**Related:** folder picker (browse for folder), file filter (file type filter), autosave, export
**Plain:** Saving your work under a different name, so the old file stays as it was.
**Simple:** Photocopying a filled form and carrying on writing on the copy while the first goes back in the drawer.

### file filter (file type filter)
**Meaning:** The drop-down in an open or save dialog that limits the list to certain extensions or content types. On save it also commonly decides the format and default extension.
**Usage:** "Add an 'All supported images' entry at the top of the file filter."
**Related:** file association, Save As (save a copy), file extension, uniform type identifier
**Plain:** A setting in the file window that shows only the kinds of files the program can use.
**Simple:** Sorting laundry so that only the whites are in front of you when you load a white wash.

### modal dialog
**Meaning:** A secondary window that blocks input to its parent, or on some systems the whole app, until it is closed. It suits decisions that must be made now, and becomes annoying when used for mere information.
**Usage:** "Don't use a modal dialog for 'Saved successfully', show it in the status bar."
**Related:** confirmation dialog (are you sure), dialog result (OK, Cancel), toast (in-app snackbar), sheet
**Plain:** A pop-up window you have to answer before you can go on with the program.
**Simple:** A cashier who waits for you to choose cash or card before anything else can happen.

### confirmation dialog (are you sure)
**Meaning:** A dialog asking the user to confirm a destructive or irreversible action, naming what will be affected and labeling buttons with the action. Shown too often, people click through it without reading.
**Usage:** "The confirmation dialog should say 'Delete 12 files?', not just 'Are you sure?'"
**Related:** undoable delete (trash instead of confirm), default button (Enter key action), modal dialog, error message (error dialog text)
**Plain:** A last check before the program does something you can't take back.
**Simple:** A friend asking "the whole folder, really?" just before you drop it into the shredder.

### input dialog (prompt box)
**Meaning:** A small modal window that asks for a single value, such as a new name or a page number, with OK and Cancel. It should prefill a sensible value, select it and reject invalid entries before closing.
**Usage:** "Rename inline in the list instead of popping an input dialog."
**Related:** modal dialog, text box (text field, input field), dialog result (OK, Cancel), input validation (form validation)
**Plain:** A tiny window that asks you to type one thing.
**Simple:** A barista asking for the name to write on your cup.

### dialog result (OK, Cancel)
**Meaning:** The value a dialog returns to the code that opened it, showing how it was closed, such as OK, Cancel, Yes or No. Escape and the close button should map to the harmless result.
**Usage:** "Check the dialog result before saving, right now Cancel saves too."
**Related:** modal dialog, Apply button, default button (Enter key action), confirmation dialog (are you sure)
**Plain:** The answer the pop-up hands back to the program: go ahead, or never mind.
**Simple:** A friend returns from asking the boss and reports "yes" or "no" so you know what to do next.

### Apply button
**Meaning:** A dialog button that puts changes into effect while keeping the dialog open, so the user can see the result and adjust. It is enabled only when there are unapplied changes.
**Usage:** "Apply is still enabled after clicking it, we aren't resetting the dirty flag."
**Related:** settings window (preferences window, options dialog), dialog result (OK, Cancel), dirty flag, theme switching at runtime
**Plain:** A button that uses your new settings right away without closing the window.
**Simple:** Trying a new mirror angle and checking the view while your hand is still on it.

### settings window (preferences window, options dialog)
**Meaning:** The window where users change how the app behaves, grouped into pages or sections. Windows apps often call it Settings or Options and Mac apps open it from the app menu, where changes usually take effect at once.
**Usage:** "Don't add a checkbox to the settings window for every argument we have, pick a good default."
**Related:** Apply button, toggle switch, sidebar (navigation pane, source list), user preferences
**Plain:** The place in a program where you change how it works for you.
**Simple:** The seat, mirror and radio adjustments you make in a car so it suits you.

### property grid (properties panel, inspector)
**Meaning:** A panel listing the attributes of the selected object as name and value pairs, each with a suitable editor such as a number field or color picker. It is common in design tools and IDEs.
**Usage:** "Select the rectangle and change its corner radius in the inspector."
**Related:** selection (multi-select, Shift and Ctrl click), panel layout (docking windows), color picker (eyedropper), master-detail (list-detail view)
**Plain:** A side panel that shows every detail of whatever you clicked and lets you change it.
**Simple:** The tag on a garment listing size, color and fabric, except that you can rewrite each line.

### sidebar (navigation pane, source list)
**Meaning:** A column, usually on the left, for switching between sections, folders or sources, with the chosen content shown beside it. Users expect to resize or collapse it.
**Usage:** "Remember whether the sidebar was collapsed between launches."
**Related:** master-detail (list-detail view), breadcrumb bar, panel layout (docking windows), hamburger menu (collapsed menu)
**Plain:** A strip at the side of a window for jumping between the parts of a program.
**Simple:** The tabs down the edge of a binder that take you straight to a section.

### breadcrumb bar
**Meaning:** A row showing the path from the top level to the current location, each step clickable to jump back. It appears in file managers, settings apps and document hierarchies.
**Usage:** "Add a breadcrumb bar so users can get from the subfolder back to the project root."
**Related:** address bar (path bar), sidebar (navigation pane, source list), navigation, folder picker (browse for folder)
**Plain:** A trail at the top showing where you are, such as Home, Photos, Vacation, where you can click any step.
**Simple:** A "you are here" chain: country, town, street, and you can step back to any of them.

### address bar (path bar)
**Meaning:** A field showing the current folder, location or URL that can be edited or pasted into to go there directly. File managers often display it as breadcrumbs until clicked.
**Usage:** "Paste the network path into the address bar and hit Enter."
**Related:** breadcrumb bar, autocomplete (type-ahead), file path, keyboard navigation (full keyboard access)
**Plain:** The line at the top that says where you are, and where you can type to go somewhere else.
**Simple:** The destination field on a ticket machine: it shows your stop, and you can type a different one.

### toolbox (tool palette)
**Meaning:** A panel of selectable tools, such as pointer, brush, text and shapes. The active tool changes what clicking and dragging on the canvas does, so it must be clearly marked and usually has a one-key shortcut.
**Usage:** "Add the crop tool to the toolbox and bind it to C."
**Related:** canvas (custom drawing surface), floating window (tool window, palette), cursor (mouse pointer, wait cursor), toolbar
**Plain:** A set of tool icons where the one you pick decides what your mouse does.
**Simple:** A carpenter's belt: whichever tool is in your hand decides whether you cut or hammer.

### panel layout (docking windows)
**Meaning:** An interface of panels that users can drag, dock to edges, group as tabs or float as separate windows, with the arrangement saved. Apps need a way to reset it when a panel gets lost.
**Usage:** "Save the panel layout per user and add a Reset Layout command."
**Related:** floating window (tool window, palette), sidebar (navigation pane, source list), tear-off tab (tab dragging), off-screen window (lost window)
**Plain:** The parts of a program's window can be moved around and arranged the way you like.
**Simple:** Arranging your own desk: phone on the left, notebook in front, and it stays that way overnight.

### floating window (tool window, palette)
**Meaning:** A small secondary window that stays above its app's main window and holds tools or properties. It usually has a slim title bar, no taskbar entry and hides when the app loses focus.
**Usage:** "The color palette floating window should not steal focus from the canvas."
**Related:** z-order (window stacking), panel layout (docking windows), toolbox (tool palette), focus (input focus)
**Plain:** A little extra window that hovers over the main one so its tools are always within reach.
**Simple:** A painter's palette held above the canvas, moved wherever it's out of the way.

### layout (layout manager)
**Meaning:** The rules and toolkit objects that decide the position and size of controls from their content and the window size, replacing fixed coordinates. Good layouts survive resizing, translation and text scaling.
**Usage:** "Don't hard-code x and y, put the buttons in a layout manager."
**Related:** grid layout (Grid panel), stack panel (stack layout), anchor and dock (WinForms layout), resizable window (window resize)
**Plain:** The part that arranges things in a window and rearranges them when its size changes.
**Simple:** Text in a narrow column wraps onto new lines by itself, without anyone moving each word.

### grid layout (Grid panel)
**Meaning:** A layout that places controls in rows and columns with fixed, content-sized or proportional sizes, and lets an element span several cells. It is the workhorse for forms in WPF and WinUI.
**Usage:** "Set the label column to Auto and give the input column the remaining space."
**Related:** layout (layout manager), stack panel (stack layout), margin and padding (control spacing), XAML
**Plain:** Things are arranged in an invisible table, so labels and boxes line up.
**Simple:** A muffin tin with some wells wider than others: everything has its own slot and stays in line.

### stack panel (stack layout)
**Meaning:** A layout that places child controls one after another, vertically or horizontally. It is simple, but it doesn't share out leftover space, and in WPF it can stop a list inside it from scrolling because it offers unlimited length.
**Usage:** "The list won't scroll because it sits in a stack panel, move it into a grid row."
**Related:** grid layout (Grid panel), layout (layout manager), scroll bar, UI virtualization
**Plain:** Items are simply lined up in a row or column, one after the next.
**Simple:** Books added to a pile: each goes on top of the last, however tall the pile gets.

### anchor and dock (WinForms layout)
**Meaning:** Two WinForms layout properties. Anchor keeps a control's distance to chosen edges of its container, so it moves or stretches on resize. Dock attaches it to one side or fills the remaining area.
**Usage:** "Anchor the OK button bottom right and dock the grid to fill."
**Related:** layout (layout manager), resizable window (window resize), WinForms, margin and padding (control spacing)
**Plain:** Settings that pin parts of a window to its edges, so they stay in place when you resize it.
**Simple:** A poster pinned at all four corners of a stretching board grows with it; pinned at one corner, it only follows.

### margin and padding (control spacing)
**Meaning:** Margin is space outside a control's border that separates it from neighbors. Padding is space inside, between border and content. Consistent values in scaled units keep dialogs tidy on every display.
**Usage:** "Increase the padding inside the button, the text touches the edges."
**Related:** layout (layout manager), logical pixels (device-independent pixels, DIP, points), design tokens (color and spacing variables), grid layout (Grid panel)
**Plain:** Breathing room: one kind around an item, the other kind inside it.
**Simple:** With a framed photo, padding is the white mat inside the frame and margin is the wall space to the next picture.

### minimum window size
**Meaning:** A lower limit set on a window so users can't shrink it until controls overlap or vanish. It should still fit small screens at high scaling, or the window ends up larger than the display.
**Usage:** "The minimum window size is too tall for a laptop at 200 percent, lower it or add scrolling."
**Related:** resizable window (window resize), scale factor (device pixel ratio), layout (layout manager), scroll bar
**Plain:** The smallest the program's window will let you make it.
**Simple:** A folding chair only folds so far before the parts get in each other's way.

### resizable window (window resize)
**Meaning:** A window whose size the user can change, requiring the layout to adapt and redraw smoothly. Apps have to avoid expensive work on every resize event and restore a size that fits the current screen.
**Usage:** "Resizing lags because we reload thumbnails on every size change, debounce it."
**Related:** layout (layout manager), minimum window size, paint event (repaint, OnPaint), drag handle (resize grip, splitter thumb)
**Plain:** You can drag the window bigger or smaller, and its contents rearrange to fit.
**Simple:** An expanding table: pull it out and the place settings are spread to use the room.

### maximize, minimize, restore
**Meaning:** The standard window states: maximized fills the screen's work area, minimized hides the window to the taskbar or Dock, and restore returns it to its previous size and position. Apps should remember these correctly between runs.
**Usage:** "We save the maximized bounds, so restore does nothing after a restart."
**Related:** window buttons (caption buttons, traffic lights), title bar (caption bar), off-screen window (lost window), work area
**Plain:** Make a window big, tuck it away, or put it back how it was.
**Simple:** A map: unfold it across the table, put it in your pocket, or open it to the size you had before.

### title bar (caption bar)
**Meaning:** The strip at the top of a window showing its title or document name and the window buttons, and used to drag the window. Apps that draw their own must recreate double-click, snapping and accessibility behavior.
**Usage:** "Show the file name and an unsaved marker in the title bar."
**Related:** window buttons (caption buttons, traffic lights), drag region (app-region: drag), server-side decorations (SSD), window (application window)
**Plain:** The top edge of a window with its name, which you grab to move it.
**Simple:** The handle and name tag of a suitcase in one: it tells you which it is and is where you pull.

### window buttons (caption buttons, traffic lights)
**Meaning:** The controls in the title bar that close, minimize and maximize or zoom a window. Windows puts them at the top right, while macOS shows three colored circles at the top left, nicknamed traffic lights.
**Usage:** "Leave room on the left of our custom title bar for the traffic lights on macOS."
**Related:** title bar (caption bar), z-order (window stacking), platform conventions (OS look and behavior rules), drag region (app-region: drag)
**Plain:** The little buttons in a window's corner that close it, hide it or make it bigger.
**Simple:** The stop, pause and enlarge buttons of a player, always in the same corner so your hand finds them.

### drag region (app-region: drag)
**Meaning:** An area of a custom title bar marked so that dragging it moves the window, set in Electron with the CSS property app-region: drag. Buttons inside it must be marked no-drag or they won't receive clicks.
**Usage:** "The search box doesn't click because it's inside the drag region, set it to no-drag."
**Related:** title bar (caption bar), Electron, frameless window, window buttons (caption buttons, traffic lights)
**Plain:** The part of a homemade window top that you can grab to move the window.
**Simple:** The grip on a tray: you carry it there, while the cups on it are for picking up individually.

### z-order (window stacking)
**Meaning:** The front-to-back order of overlapping windows or controls. The window manager controls it, apps can ask for always-on-top or owned windows, and owned dialogs stay above their parent.
**Usage:** "Set the owner on that dialog, otherwise it drops behind the main window in the z-order."
**Related:** floating window (tool window, palette), modal dialog, focus (input focus), window manager
**Plain:** Which window is in front and which is hidden behind.
**Simple:** A stack of photos on a table: the one laid down last covers the others where they overlap.

### focus (input focus)
**Meaning:** The state that decides which window and control receives keyboard input. Only one has it at a time, and apps should place it sensibly when a window opens and return it after a dialog closes.
**Usage:** "Put focus in the search field when the window opens."
**Related:** tab order (Tab key navigation), focus ring (focus indicator), focus stealing, keyboard navigation (full keyboard access)
**Plain:** The one spot on screen where your typing goes right now.
**Simple:** A microphone passed around a room: only the person holding it is heard.

### focus stealing
**Meaning:** A window jumping to the front and taking keyboard input while the user is typing elsewhere, so keystrokes land in the wrong place. Operating systems restrict it, and apps should flash the taskbar or send a notification instead.
**Usage:** "The update prompt is stealing focus and someone confirmed it by hitting space."
**Related:** focus (input focus), z-order (window stacking), toast (in-app snackbar), system notification
**Plain:** A program suddenly pops up and grabs your typing without being asked.
**Simple:** Someone snatching the pen from your hand mid-sentence to get a signature.

### tab order (Tab key navigation)
**Meaning:** The sequence in which Tab and Shift+Tab move focus between controls. It should follow the visual reading order, and it often breaks when controls are added to a form later.
**Usage:** "Fix the tab order, it jumps from Name straight to Cancel."
**Related:** focus (input focus), keyboard navigation (full keyboard access), focus ring (focus indicator), accessibility testing (keyboard and screen reader pass)
**Plain:** The order in which the Tab key hops from one box or button to the next.
**Simple:** Numbered stops on a walking tour: go in order and you don't zigzag across town.

### focus ring (focus indicator)
**Meaning:** The outline or highlight showing which control has keyboard focus. Custom styles must keep it visible with enough contrast, since keyboard users are lost without it.
**Usage:** "Our custom buttons have no focus ring, I can't tell where I am."
**Related:** focus (input focus), tab order (Tab key navigation), color contrast (contrast ratio), custom control (user control)
**Plain:** A visible frame around the item your keyboard will act on.
**Simple:** The spotlight on a stage that shows who has the turn to speak.

### keyboard navigation (full keyboard access)
**Meaning:** Being able to reach and operate every feature with the keyboard: Tab between controls, arrows within lists and menus, Enter and Escape in dialogs, plus shortcuts. It matters for accessibility and for fast desktop users.
**Usage:** "Check keyboard navigation in the new tree view, arrows should expand and collapse nodes."
**Related:** tab order (Tab key navigation), focus ring (focus indicator), key binding (keymap, shortcut customization), access key (menu mnemonic, accelerator letter)
**Plain:** You can do everything in the program without touching the mouse.
**Simple:** Running a TV entirely with the arrow and OK buttons on the remote, never having to get up and touch the screen.

### key binding (keymap, shortcut customization)
**Meaning:** The assignment of a key combination to a command, collected in a keymap that may depend on context. Letting users rebind keys requires conflict detection, a reset option and per-platform defaults.
**Usage:** "Move the key bindings into a keymap file so users can override them."
**Related:** chord shortcut (key sequence), shortcut conflict, command palette (quick open), keyboard shortcut overlay (cheat sheet)
**Plain:** Which keys do what in a program, sometimes changeable to your liking.
**Simple:** Choosing which contact each speed dial number on a phone should call.

### chord shortcut (key sequence)
**Meaning:** A shortcut made of key presses in sequence, such as Ctrl+K followed by Ctrl+S. The first stroke acts as a prefix, which multiplies the available shortcuts, and the app should show that it is waiting for the next key.
**Usage:** "Bind it to the chord Ctrl+K, Ctrl+T since the single combinations are all taken."
**Related:** key binding (keymap, shortcut customization), shortcut conflict, command palette (quick open), status bar
**Plain:** A shortcut you type in two steps, one combination after the other.
**Simple:** Dialing an area code first and then the number: the first part says which group you mean.

### shortcut conflict
**Meaning:** Two commands, apps or the system claiming the same key combination, so one never receives it. Global hotkeys are the usual trouble, since registering one can fail and input methods or keyboard layouts may already use it.
**Usage:** "Our global hotkey silently fails because another app registered it, tell the user and let them pick another."
**Related:** key binding (keymap, shortcut customization), global hotkey, chord shortcut (key sequence), keyboard layout
**Plain:** Two things want the same keys, and only one of them reacts.
**Simple:** Two people with the same name in one class: call it out and only one answers, maybe not the one you meant.

### command palette (quick open)
**Meaning:** A search box, often opened with Ctrl+Shift+P or a similar shortcut, that finds and runs any command by typing part of its name and shows its shortcut. A quick open variant does the same for files.
**Usage:** "Register the new action so it shows up in the command palette."
**Related:** key binding (keymap, shortcut customization), fuzzy search, autocomplete (type-ahead), menu bar
**Plain:** One box where you type what you want to do instead of hunting through menus.
**Simple:** Asking a shop assistant "batteries?" rather than walking every aisle.

### context-sensitive menu (right-click popup in app)
**Meaning:** A menu whose entries depend on what was clicked or selected, opened by right-click, the menu key or a touch long press. Commands in it should also be reachable elsewhere.
**Usage:** "Add 'Reveal in folder' to the context menu of the file list."
**Related:** submenu (cascading menu), selection (multi-select, Shift and Ctrl click), command palette (quick open), menu bar
**Plain:** The small list of actions that appears when you right-click something, matching that thing.
**Simple:** A mechanic offers different jobs when you point at a tire than when you point at the windshield.

### submenu (cascading menu)
**Meaning:** A menu that opens to the side from an entry in another menu, marked by an arrow. Deep nesting is hard to steer with a mouse, so one level is usually enough.
**Usage:** "Put the export formats in a submenu under Export."
**Related:** context-sensitive menu (right-click popup in app), menu bar, hamburger menu (collapsed menu), hover state (mouse over)
**Plain:** A menu inside a menu that slides out beside it.
**Simple:** Opening a drawer and finding a small box inside with its own choices.

### hamburger menu (collapsed menu)
**Meaning:** A button with three stacked lines that opens hidden commands or navigation. It saves space in compact desktop windows, but commands behind it are found less easily than in a visible menu bar.
**Usage:** "On Windows we fold the menu bar into a hamburger menu in the title bar, macOS keeps the system menu."
**Related:** menu bar, sidebar (navigation pane, source list), command palette (quick open), flyout (popover, popup)
**Plain:** A three-line icon that hides a menu until you click it.
**Simple:** A closed cupboard instead of open shelves: tidier, but you have to open it to see what's in there.

### empty state
**Meaning:** What a window or panel shows when there is nothing to display yet, such as a new project list or a search without results. A good one says why and offers the next step, like opening a file.
**Usage:** "Don't show a blank grid on first launch, add an empty state with an Open Folder button."
**Related:** dashboard window (home screen, start page), tour (coach marks, feature callouts), info bar (banner, InfoBar), master-detail (list-detail view)
**Plain:** The screen you see before there is any content, ideally telling you how to begin.
**Simple:** A new photo album with a note on page one: "stick your first picture here".

### placeholder text (hint text, cue banner)
**Meaning:** Faded text inside an empty field suggesting what to type, which disappears once there is input. It does not replace a label, because it vanishes just when people need to check what the field was for.
**Usage:** "Add a hint like 'Search files' to the box, and keep a real label on the form fields."
**Related:** label (static text), text box (text field, input field), input validation (form validation), color contrast (contrast ratio)
**Plain:** Light gray words in an empty box that show what belongs there.
**Simple:** The faint example name printed on a form that you write over.

### input validation (form validation)
**Meaning:** Checking what the user typed before accepting it, for format, range and consistency, and explaining errors next to the field. Desktop apps often validate on focus loss or submit, so users aren't scolded mid-typing.
**Usage:** "Validate the port number and show the error under the field, not in a pop-up."
**Related:** error message (error dialog text), spin box (numeric up-down, stepper), data binding, default button (Enter key action)
**Plain:** The program checks your entries and tells you kindly what needs fixing.
**Simple:** A vending machine that returns a bent coin right away rather than failing later.

### autocomplete (type-ahead)
**Meaning:** Suggestions that appear as the user types in a field, such as file paths, recent searches or names, which can be accepted with the keyboard. Lookups must run without blocking typing and discard stale results.
**Usage:** "Old autocomplete results keep overwriting new ones, cancel the previous query on each keystroke."
**Related:** text box (text field, input field), debouncing, command palette (quick open), fuzzy search
**Plain:** The box guesses what you are typing and offers to finish it.
**Simple:** A friend who knows you well finishing your sentence so you can just nod.

### find and replace (search bar)
**Meaning:** A feature that locates text in a document, highlights matches and optionally changes them one at a time or all at once, with options such as match case and regular expressions. Replace all should be a single undo step.
**Usage:** "Ctrl+F should open the search bar and prefill it with the selected text."
**Related:** undo and redo (undo stack, command pattern), regular expression, selection (multi-select, Shift and Ctrl click), key binding (keymap, shortcut customization)
**Plain:** Search your document for a word and, if you like, swap it for another everywhere.
**Simple:** Going through a guest list to change one misspelled surname wherever it appears.

### undo and redo (undo stack, command pattern)
**Meaning:** Letting users step back and forward through their changes. Each edit is recorded as a command that knows how to reverse itself, or as a snapshot, on an undo stack, and a new edit clears the redo stack.
**Usage:** "Dragging should create one undo entry, not one per mouse move."
**Related:** command pattern, data model (app model layer), autosave, undoable delete (trash instead of confirm)
**Plain:** A way to take back what you just did, and to do it again if you change your mind.
**Simple:** Removing the last bricks you added to a toy tower, one by one, with each set aside to put back.

### selection (multi-select, Shift and Ctrl click)
**Meaning:** The items or text that the next command acts on. By convention a click picks one, Shift extends a range and Ctrl, or Command on macOS, adds or removes individual items.
**Usage:** "Delete only removes the focused row, it should act on the whole selection."
**Related:** rubber band selection (marquee selection), list box (list view), focus (input focus), cut, copy and paste commands
**Plain:** Marking what you want to work with before telling the program what to do.
**Simple:** Putting the apples you want into your basket before going to the checkout.

### cut, copy and paste commands
**Meaning:** The standard edit commands that move or duplicate the selection through the clipboard, bound to Ctrl+X, C and V, or Command on macOS. Apps often offer several formats so pasting elsewhere keeps what it can.
**Usage:** "Copy should put both plain text and HTML on the clipboard."
**Related:** clipboard, selection (multi-select, Shift and Ctrl click), undo and redo (undo stack, command pattern), drag and drop
**Plain:** Take something out or duplicate it, then put it somewhere else.
**Simple:** Snipping a coupon from a flyer, or photocopying it, and sticking it in your wallet.

### double-click
**Meaning:** Two clicks in quick succession on nearly the same spot, which by desktop convention opens an item or selects a word. The system defines the timing and distance, and users can change them.
**Usage:** "Use the system double-click time instead of our own 300 milliseconds."
**Related:** selection (multi-select, Shift and Ctrl click), context-sensitive menu (right-click popup in app), drag and drop, platform conventions (OS look and behavior rules)
**Plain:** Clicking twice fast, usually to open something.
**Simple:** Two quick knocks mean "open up", while two slow ones sound like two separate knocks.

### hover state (mouse over)
**Meaning:** The appearance a control takes while the pointer is over it, showing it can be clicked, sometimes with a tooltip. Touch and keyboard users never hover, so nothing important may depend on it.
**Usage:** "The delete icon only appears in the hover state, keyboard users can't get to it."
**Related:** tooltip, cursor (mouse pointer, wait cursor), focus ring (focus indicator), touch target size (touch-friendly controls)
**Plain:** What happens to a button when the mouse rests on it, before any click.
**Simple:** A porch light that comes on as you approach, telling you this is the door.

### cursor (mouse pointer, wait cursor)
**Meaning:** The on-screen pointer, whose shape signals what a click or drag will do: text beam, hand, resize arrows or a busy indicator. Apps set it per region and must restore it after long work.
**Usage:** "The wait cursor stays on after an error, reset it in a finally block."
**Related:** spinner (activity indicator, busy indicator), drag handle (resize grip, splitter thumb), hover state (mouse over), toolbox (tool palette)
**Plain:** The arrow you move with the mouse. It changes shape to hint at what you can do.
**Simple:** A guide's gesture that changes from pointing to "please wait" so you know what's coming.

### drag handle (resize grip, splitter thumb)
**Meaning:** A small region the user grabs to move, reorder or resize something, such as the corner grip of a window or the divider between two panes. Its hit area should be larger than its visible line.
**Usage:** "The splitter thumb is one pixel wide, make the grab area bigger."
**Related:** cursor (mouse pointer, wait cursor), resizable window (window resize), panel layout (docking windows), touch target size (touch-friendly controls)
**Plain:** A spot you grab with the mouse to drag something bigger, smaller or elsewhere.
**Simple:** The tab on a zipper: a small piece you pull to move the boundary.

### rubber band selection (marquee selection)
**Meaning:** Selecting several objects by dragging a rectangle across them from empty space. The app decides whether touching or fully enclosing counts, and usually lets Shift or Ctrl add to the selection.
**Usage:** "Rubber band selection should pick up shapes it touches when dragged right to left."
**Related:** selection (multi-select, Shift and Ctrl click), canvas (custom drawing surface), icon view (large icons view), drag and drop
**Plain:** Drawing a box with the mouse to grab everything inside it.
**Simple:** Throwing a lasso around a few chairs to move them together.

### zoom (canvas zoom, UI zoom)
**Meaning:** Canvas zoom enlarges the document or drawing being edited, ideally around the pointer. UI zoom scales the whole interface. Apps keep the two separate and offer a reset to the normal size.
**Usage:** "Ctrl plus scroll should zoom toward the cursor, not the corner."
**Related:** pan (canvas panning), scale factor (device pixel ratio), text scaling (large text setting), canvas (custom drawing surface)
**Plain:** Making things look bigger or smaller, either your work or the whole program.
**Simple:** A magnifying glass over one map, compared with printing the whole booklet in a larger size.

### pan (canvas panning)
**Meaning:** Moving the visible area across a canvas larger than the window, typically by dragging with the space bar or middle button held, or by trackpad scrolling. The content itself doesn't move in the document.
**Usage:** "Add space-drag to pan, designers expect it."
**Related:** zoom (canvas zoom, UI zoom), canvas (custom drawing surface), scroll bar, toolbox (tool palette)
**Plain:** Sliding your view around to see another part of a large picture.
**Simple:** Moving a window frame over a huge poster: the poster stays put and you see a different piece.

### spinner (activity indicator, busy indicator)
**Meaning:** An animation showing that work is running when its length or progress is unknown. It only turns if the UI thread stays free, and for long tasks a progress bar or status text with a cancel option is better.
**Usage:** "The spinner freezes because we load the file on the UI thread."
**Related:** progress bar, UI thread, cursor (mouse pointer, wait cursor), info bar (banner, InfoBar)
**Plain:** A turning symbol that means "still working, please wait".
**Simple:** The dots on a phone line while someone looks something up: you know they haven't hung up.

### toast (in-app snackbar)
**Meaning:** A short message shown inside the app window that disappears by itself, used for minor results such as "Copied". It should not carry information that must not be missed or the only way to act.
**Usage:** "Show a toast with an Undo button after archiving."
**Related:** info bar (banner, InfoBar), system notification, live region (accessibility announcement), undoable delete (trash instead of confirm)
**Plain:** A small note that pops up briefly inside the program and fades away.
**Simple:** A colleague calling "sent!" over their shoulder: you hear it, and no reply is needed.

### info bar (banner, InfoBar)
**Meaning:** A strip inside a window, usually at the top, showing a message that stays until resolved or dismissed, often with an action. WinUI provides it as the InfoBar control.
**Usage:** "Show an info bar saying the file is read-only, with a Save a Copy button."
**Related:** toast (in-app snackbar), modal dialog, error message (error dialog text), live region (accessibility announcement)
**Plain:** A message strip that informs you without stopping your work.
**Simple:** A "elevator out of order" sign in a hallway: you notice it and carry on until you need the elevator.

### tear-off tab (tab dragging)
**Meaning:** Dragging a tab out of a window to make it a window of its own, or into another window to join it. The app has to move the document's live state, not reload it.
**Usage:** "Tear-off tabs lose the undo history because we recreate the view model."
**Related:** tabbed document interface (TDI), window grouping (tabbed windows, native tabs), drag and drop, panel layout (docking windows)
**Plain:** Pulling a tab away to turn it into a separate window.
**Simple:** Unclipping one page from a folder and laying it on the desk beside it.

### tabbed document interface (TDI)
**Meaning:** A design that holds several documents in one application window, each selectable by a tab. It saves taskbar and screen space, and needs per-tab unsaved markers, closing behavior and shortcuts for switching.
**Usage:** "We went from one window per file to a tabbed document interface."
**Related:** SDI (single document interface), tear-off tab (tab dragging), window grouping (tabbed windows, native tabs), MDI
**Plain:** Several open files in one window, switched with tabs at the top.
**Simple:** A ring binder with dividers: one cover, many documents, flip to the one you need.

### SDI (single document interface)
**Meaning:** A design in which each open document gets its own top-level window with its own menus or toolbar. The operating system's window switching then handles moving between documents.
**Usage:** "The old editor is SDI, so opening ten files gives you ten taskbar entries."
**Related:** tabbed document interface (TDI), MDI, window (application window), single instance
**Plain:** Every file you open appears in its own separate window.
**Simple:** Each letter on its own sheet on the table, instead of all of them clipped into one folder.

### master-detail (list-detail view)
**Meaning:** A layout with a list of items on one side and the details of the selected item on the other, as in mail clients. Both panes usually bind to the same selected-item property.
**Usage:** "Make it master-detail so editing a contact doesn't open a new window."
**Related:** list box (list view), sidebar (navigation pane, source list), data binding, empty state
**Plain:** Pick something from a list and see everything about it next to the list.
**Simple:** A phone book on the left and one open page on the right: point at a name, and that person's page appears.

### dashboard window (home screen, start page)
**Meaning:** The first view an app shows before a document is open, with recent files, templates and quick actions. It should get out of the way when the app is launched by opening a file.
**Usage:** "If someone double-clicks a project file, skip the start page."
**Related:** empty state, recent files list, file association, what's new dialog (release notes window)
**Plain:** The welcome screen with your recent work and buttons to begin.
**Simple:** A hotel reception desk: from there you go back to your room or start something new.

### What You See Is What You Get (WYSIWYG)
**Meaning:** Editing in a view that looks like the printed or exported result, including fonts, layout and page breaks, instead of editing markup. Matching screen and output takes consistent text measurement.
**Usage:** "It's not really WYSIWYG, the PDF export breaks lines differently."
**Related:** print preview, rich text editor (RichTextBox, contenteditable), text measurement (string width), export
**Plain:** What you see while editing is how it will come out.
**Simple:** Icing a cake directly, rather than writing instructions for someone else to decorate it.

### rich text editor (RichTextBox, contenteditable)
**Meaning:** A text control that supports formatting such as bold, lists, links and images. Desktop toolkits offer controls like RichTextBox, and web-based apps build on contenteditable, usually through an editor library because raw behavior is inconsistent.
**Usage:** "Don't build the rich text editor on bare contenteditable, use a library."
**Related:** What You See Is What You Get (WYSIWYG), code editor component (Scintilla, Monaco), clipboard, text box (text field, input field)
**Plain:** A writing box where you can make words bold or add lists and pictures.
**Simple:** A notebook with colored pens and stickers instead of a single pencil.

### code editor component (Scintilla, Monaco)
**Meaning:** A ready-made editing control for source code that an app can embed, with line numbers, highlighting, folding and large-file handling. Scintilla is a native component, and Monaco is the web editor behind Visual Studio Code.
**Usage:** "Embed Monaco for the script tab instead of styling a text box."
**Related:** syntax highlighting, scripting support (embedded scripting, Lua, Python), autocomplete (type-ahead), web view
**Plain:** A ready-built typing area made for writing program code, which developers can drop into their app.
**Simple:** Installing a finished fitted oven in your kitchen instead of building one from bricks.

### syntax highlighting
**Meaning:** Coloring text in an editor control by its role, such as keywords, strings and comments, from a grammar or parser. Desktop editors only restyle changed or visible ranges so typing stays fast, and themes supply the colors.
**Usage:** "Highlighting the whole file on each keystroke makes typing lag, only redo the visible lines."
**Related:** code editor component (Scintilla, Monaco), theme (app theme, skin), tokenizer, color contrast (contrast ratio)
**Plain:** The editor colors different kinds of words in code so it's easier to read.
**Simple:** Marking a play script with one color per character so you find your lines at a glance.

### canvas (custom drawing surface)
**Meaning:** A control that gives the app a blank area to draw shapes, text and images itself. Hit testing, selection, scaling and accessibility for what is drawn there are then the app's job.
**Usage:** "The timeline is drawn on a canvas, so screen readers can't see the clips."
**Related:** paint event (repaint, OnPaint), custom control (user control), hit testing, zoom (canvas zoom, UI zoom)
**Plain:** An empty area where the program paints whatever it likes.
**Simple:** A blank chalkboard instead of a printed form: total freedom, but you draw every line yourself.

### custom control (user control)
**Meaning:** A control the team builds when standard ones don't suffice. A user control combines existing controls into a reusable unit, while a custom control draws or templates itself and must handle keyboard, focus, scaling and accessibility.
**Usage:** "Wrap the label and slider into a user control, we use that pair five times."
**Related:** UI control (UI element, GUI widget), canvas (custom drawing surface), accessible name (control name for screen readers), third-party control suite (Telerik, DevExpress)
**Plain:** A screen part made by the developers themselves because the ready-made ones don't fit.
**Simple:** Building a shelf to fit an odd corner when no shop sells that shape.

### third-party control suite (Telerik, DevExpress)
**Meaning:** A commercial library of extra UI controls such as data grids, charts, ribbons and schedulers for .NET and other platforms. It saves development time but adds license costs, binary size and dependence on the vendor's upgrades.
**Usage:** "Upgrading .NET is blocked until the control suite ships a compatible release."
**Related:** custom control (user control), charting control (plot widget), per-seat license (volume license), NuGet
**Plain:** A bought box of ready-made screen parts for things like big tables and calendars.
**Simple:** Buying prefabricated stairs and windows for a house instead of making each one.

### paint event (repaint, OnPaint)
**Meaning:** The request that tells a control to draw itself, sent when it is first shown, invalidated or resized. In WinForms you override OnPaint and call Invalidate to ask for a redraw. Drawing code should be fast and not change state.
**Usage:** "Call Invalidate after changing the data, don't draw outside the paint event."
**Related:** flicker (window flicker), canvas (custom drawing surface), double buffering, UI thread
**Plain:** The system tells a part of the window "draw yourself now".
**Simple:** A sign painter called back whenever the board gets wiped or changes size.

### flicker (window flicker)
**Meaning:** Visible flashing when a window area is cleared and then redrawn on screen in separate steps, common during resizing or frequent updates. Double buffering and redrawing only changed regions reduce it.
**Usage:** "Enable double buffering on the chart, it flickers on every refresh."
**Related:** paint event (repaint, OnPaint), double buffering, resizable window (window resize), dirty region
**Plain:** The screen blinks because it is wiped and drawn again where you can see it.
**Simple:** Changing a stage set with the curtain open: the audience sees the bare floor for a moment.

### font rendering (text antialiasing)
**Meaning:** Turning font outlines into pixels, using smoothing and hinting. Windows, macOS and Linux do it differently, so the same text can look and measure differently, and custom drawing surfaces can lose the system's settings.
**Usage:** "Text looks blurry because we render it into a bitmap and then scale it."
**Related:** text measurement (string width), scale factor (device pixel ratio), screenshot test (visual regression test), hinting
**Plain:** How the computer draws letters out of tiny dots and softens their edges.
**Simple:** Making curved letters from square mosaic tiles, with lighter tiles at the edges so curves look smooth.

### text measurement (string width)
**Meaning:** Asking the text system how large a string will be in a given font before drawing it, for sizing, wrapping and truncation. Character counts are a poor guess because glyph widths, shaping and languages differ.
**Usage:** "Measure the string instead of multiplying its length by eight pixels."
**Related:** text truncation (ellipsis), font rendering (text antialiasing), layout (layout manager), localization testing
**Plain:** Working out how much room some words will take on screen.
**Simple:** Laying letter tiles in a row to see whether a name fits on the sign before painting it.

### text truncation (ellipsis)
**Meaning:** Cutting text that doesn't fit and marking the cut with an ellipsis, at the end or, for file paths, often in the middle. The full value should still be available through a tooltip or resizing.
**Usage:** "Truncate long paths in the middle so the file name stays visible."
**Related:** text measurement (string width), tooltip, localization testing, label (static text)
**Plain:** When words don't fit, the program shortens them and adds three dots.
**Simple:** A luggage tag too small for a long address, so you write the start and a few dots.

### bidirectional text (bidi)
**Meaning:** Text mixing right-to-left scripts such as Arabic or Hebrew with left-to-right parts like numbers or English names. The platform's text engine reorders it for display, and custom editors must map cursor and selection positions correctly.
**Usage:** "The cursor jumps oddly in bidi text because we assume logical order equals screen order."
**Related:** localization testing, Unicode, text measurement (string width), right-to-left layout
**Plain:** Writing where some parts read right to left and others left to right on the same line.
**Simple:** An Arabic sentence containing a phone number: you read leftward, then the digits run rightward.

### logical pixels (device-independent pixels, DIP, points)
**Meaning:** Size units that don't depend on a screen's physical pixel density. The system multiplies them by the display's scale factor, so a button specified this way has about the same apparent size on a dense laptop screen and an ordinary monitor.
**Usage:** "Specify the sizes in DIPs and stop reading raw pixel values from the mouse."
**Related:** scale factor (device pixel ratio), DPI awareness, blurry app (bitmap scaling), layout (layout manager)
**Plain:** A measuring unit for screens that keeps things a similar size however fine the display is.
**Simple:** A recipe saying "one cup of rice": the amount stays the same whether the grains are big or small.

### scale factor (device pixel ratio)
**Meaning:** The number of physical pixels used per logical pixel on a display, such as 1, 1.5 or 2. It can differ between monitors and change while the app runs, so apps must react and supply sharp images.
**Usage:** "The icons go soft when you drag the window to the monitor with a 1.5 scale factor."
**Related:** logical pixels (device-independent pixels, DIP, points), DPI awareness, vector icons (SVG icons, icon font), multi-monitor setup
**Plain:** How much the computer enlarges things so they stay readable on very fine screens.
**Simple:** A photocopier set to 150 percent: the same page, drawn with more room for each letter.

### blurry app (bitmap scaling)
**Meaning:** An app that doesn't declare DPI awareness is drawn at normal density and then stretched by Windows on a scaled display, making text and lines fuzzy. Declaring awareness, usually in the manifest, and scaling the layout fixes it.
**Usage:** "It's a blurry app because it isn't DPI aware, Windows is just stretching a bitmap."
**Related:** DPI awareness, scale factor (device pixel ratio), manifest (package manifest), logical pixels (device-independent pixels, DIP, points)
**Plain:** An older program looks fuzzy because the computer enlarges its picture instead of redrawing it.
**Simple:** Blowing up a small photo to poster size: same picture, soft edges.

### vector icons (SVG icons, icon font)
**Meaning:** Icons stored as shapes, as SVG files, path data or glyphs in a font, so they render sharply at any size and scale factor and can be recolored for themes. Very small sizes may still need simplified artwork.
**Usage:** "Replace the PNG toolbar icons with SVG so they follow dark mode."
**Related:** icon file (.ico / .icns), scale factor (device pixel ratio), theme (app theme, skin), accessible name (control name for screen readers)
**Plain:** Pictures described as lines and curves, so they stay crisp however big you make them.
**Simple:** Directions for drawing a circle work at any size, while a printed dot gets ragged when enlarged.

### theme (app theme, skin)
**Meaning:** A named set of colors, fonts and control styles applied across the app, such as light, dark or high contrast. Controls should read theme resources, not hard-coded colors, and follow the system setting by default.
**Usage:** "This panel stays white in the dark theme, someone hard-coded the background."
**Related:** theme switching at runtime, design tokens (color and spacing variables), dark mode, color contrast (contrast ratio)
**Plain:** The overall color scheme and style of a program, which you can often change.
**Simple:** Switching a phone case: the same phone inside with a different look all over.

### theme switching at runtime
**Meaning:** Changing colors and styles of open windows while the app runs, when the user picks a theme or the system switches between light and dark. It needs dynamic resources and redrawing of anything cached, such as custom-drawn charts.
**Usage:** "Use dynamic resources, static ones won't update when the theme switches."
**Related:** theme (app theme, skin), dark mode, paint event (repaint, OnPaint), design tokens (color and spacing variables)
**Plain:** The program changes its colors on the spot, without being closed and reopened.
**Simple:** Stage lights changing from day to night while the actors keep playing.

### design tokens (color and spacing variables)
**Meaning:** Named values for colors, spacing, type sizes and corner radii that all windows use instead of literal numbers. In desktop toolkits they map to resource dictionaries, CSS variables or palette entries, so a theme change happens in one place.
**Usage:** "Don't type the hex value, use the accent color token."
**Related:** theme (app theme, skin), Fluent Design System, margin and padding (control spacing), resource dictionary
**Plain:** Style values with names, such as "warning color", defined once and used everywhere.
**Simple:** A painter labeling cans "wall" and "trim": change what's in the can and every job uses the new shade.

### animation (UI transitions)
**Meaning:** Short movement or fading that shows how the interface changed, such as a panel sliding open. It should be quick, not block input and be reduced or skipped when the system's reduced motion setting is on.
**Usage:** "Skip the slide transition if the user turned on reduced motion."
**Related:** UI thread, easing, reduced motion, flyout (popover, popup)
**Plain:** Small movements on screen that help you follow what just changed.
**Simple:** Watching a drawer slide shut tells you where your things went.

### accessible name (control name for screen readers)
**Meaning:** The text the accessibility system reports as a control's name and a screen reader speaks. It usually comes from the caption or linked label, and icon-only buttons need one set explicitly.
**Usage:** "The gear button has no accessible name, Narrator just says 'button'."
**Related:** label (static text), accessibility testing (keyboard and screen reader pass), test automation ID (AutomationId, accessibilityIdentifier), tooltip
**Plain:** The spoken name of a button or field for people who can't see the screen.
**Simple:** Braille next to an elevator button: without it, every button feels the same.

### live region (accessibility announcement)
**Meaning:** A part of the interface marked so screen readers announce its changes even without focus, such as a search result count or a save status. Web-based apps use aria-live, and native toolkits have their own announcement APIs.
**Usage:** "Make the status text a live region so people hear when the export finishes."
**Related:** accessible name (control name for screen readers), toast (in-app snackbar), ARIA, focus (input focus)
**Plain:** An area whose updates are read aloud automatically for people using a screen reader.
**Simple:** A station loudspeaker announcing a platform change, so you needn't stare at the board.

### color contrast (contrast ratio)
**Meaning:** The difference in brightness between text or controls and their background, expressed as a ratio. The WCAG guideline asks for at least 4.5 to 1 for normal text and 3 to 1 for large text, and high contrast themes must be honored.
**Usage:** "The gray hint text fails contrast on the dark theme."
**Related:** theme (app theme, skin), WCAG, accessibility testing (keyboard and screen reader pass), focus ring (focus indicator)
**Plain:** How clearly text stands out from what is behind it.
**Simple:** Black marker on white paper is easy to read, yellow marker on white is not.

### text scaling (large text setting)
**Meaning:** Honoring the system or app setting that enlarges text, separately from display scaling. Layouts must let controls grow, wrap and scroll instead of clipping at fixed heights.
**Usage:** "With text size at 150 percent the dialog buttons are cut off."
**Related:** scale factor (device pixel ratio), layout (layout manager), text truncation (ellipsis), accessibility testing (keyboard and screen reader pass)
**Plain:** Bigger letters for people who need them, without things getting chopped off.
**Simple:** A large-print book adds pages instead of letting words run off the edge.

### touch target size (touch-friendly controls)
**Meaning:** The clickable area of a control, which must be large and spaced enough for a fingertip on touchscreens and 2-in-1 devices. Platform guidelines give minimum sizes, and the area can be larger than the visible icon.
**Usage:** "The tab close icons are too small to hit with a finger, pad the touch target."
**Related:** logical pixels (device-independent pixels, DIP, points), margin and padding (control spacing), hover state (mouse over), drag handle (resize grip, splitter thumb)
**Plain:** Buttons need to be big enough to tap without hitting the neighbor.
**Simple:** Piano keys are wide enough for a finger, so you don't strike two by accident.

### tour (coach marks, feature callouts)
**Meaning:** Overlay hints that point at parts of the interface to introduce them, shown at first run or after an update. They should be short, skippable and not repeat once dismissed.
**Usage:** "Replace the seven-step tour with one callout when someone first opens the feature."
**Related:** what's new dialog (release notes window), empty state, flyout (popover, popup), onboarding
**Plain:** Little bubbles that show a new user what things are for.
**Simple:** A host pointing out the coat hook and the bathroom as you walk in, then leaving you be.

### what's new dialog (release notes window)
**Meaning:** A window shown after an update that summarizes changes users will notice. It should appear once per version, be easy to close, stay available from the Help menu and not interrupt opening a file.
**Usage:** "Only show the what's new dialog for releases with visible changes."
**Related:** auto-update, release notes, tour (coach marks, feature callouts), about dialog (version info)
**Plain:** A short note after an update telling you what changed.
**Simple:** A sign at a shop entrance saying the bread counter has moved.

### keyboard shortcut overlay (cheat sheet)
**Meaning:** A screen or panel listing the available shortcuts, often opened with a key such as a question mark or from Help. Generating it from the actual keymap keeps it correct after users rebind keys.
**Usage:** "Build the cheat sheet from the keymap so it never goes stale."
**Related:** key binding (keymap, shortcut customization), command palette (quick open), chord shortcut (key sequence), tour (coach marks, feature callouts)
**Plain:** A list you can pull up that shows which keys do what.
**Simple:** The card of moves taped to a game cabinet.

### zen mode (distraction-free mode)
**Meaning:** A view that hides toolbars, panels and notifications and often goes full screen, leaving only the content. There must be an obvious way out, usually Escape, and the previous layout should return intact.
**Usage:** "Leaving zen mode should restore the panels exactly as they were."
**Related:** panel layout (docking windows), full screen mode, sidebar (navigation pane, source list), key binding (keymap, shortcut customization)
**Plain:** A setting that clears everything away except what you're working on.
**Simple:** Clearing your desk of everything but the page you're writing.

### second screen (presenter window)
**Meaning:** An additional window placed on another display, such as slides on a projector while notes and controls stay on the laptop. The app has to pick the monitor and cope when it is unplugged.
**Usage:** "Open the presenter window on the laptop and push the slides to the second screen."
**Related:** multi-monitor setup, off-screen window (lost window), full screen mode, scale factor (device pixel ratio)
**Plain:** The program uses two screens at once, showing different things on each.
**Simple:** A speaker reads notes on a lectern while the audience sees only the big pictures.

### window grouping (tabbed windows, native tabs)
**Meaning:** Merging several top-level windows into one tabbed frame using the system's or window manager's support, such as native window tabbing on macOS. Each tab remains a window to the app.
**Usage:** "Enable native tabs on macOS and let users use Merge All Windows."
**Related:** tabbed document interface (TDI), tear-off tab (tab dragging), SDI (single document interface), window manager
**Plain:** Separate windows can be stacked into one with tabs, so they take up less room.
**Simple:** Clipping loose sheets together at the top, with each one still able to be taken out.

### off-screen window (lost window)
**Meaning:** A window restored to coordinates no display covers, typically after a monitor is unplugged or resolution changes. Apps should check saved bounds against current screens and move the window into view.
**Usage:** "The app runs but nothing shows, it restored the window to the monitor at the office."
**Related:** multi-monitor setup, window (application window), scale factor (device pixel ratio), work area
**Plain:** The window is open but sits where no screen can show it.
**Simple:** A picture hung past the end of the wall: it exists, but there's nowhere to see it.

### ghosting (disabled control, grayed out)
**Meaning:** Showing a command as unavailable by dimming it instead of removing it, so users learn it exists and positions stay stable. Not to be confused with the ghost window Windows shows for a hung app. It helps to explain why it is disabled, for example in a tooltip.
**Usage:** "Gray out Paste when the clipboard is empty instead of hiding it."
**Related:** button (push button), command, tooltip, input validation (form validation)
**Plain:** A faded button shows something you could do, but not right now.
**Simple:** A dish still on the menu board with a line through it because it's sold out today.

### password box (masked input)
**Meaning:** A text field that shows dots instead of the typed characters, usually with an option to reveal them. The system control also blocks copying, and the app should avoid keeping or logging the value longer than needed.
**Usage:** "Use the password box control, a text box with a dot font leaks on copy."
**Related:** text box (text field, input field), credential storage, logging (app log file), password manager
**Plain:** A box that hides your password as you type so people nearby can't read it.
**Simple:** Shielding the keypad with your hand at an ATM.

### terminal user interface (TUI)
**Meaning:** An interactive interface drawn with text characters inside a terminal, with panes, menus and keyboard control. It runs well over SSH and needs no windowing system, but depends on the terminal's size and capabilities.
**Usage:** "A TUI is enough here, the admins only reach these boxes over SSH."
**Related:** command-line interface, terminal emulator, ncurses, ANSI escape codes
**Plain:** A program with menus and panels made from letters and symbols, inside the black text window.
**Simple:** A seating plan drawn with typewriter characters: plain, but you can still see where everything is.

### charting control (plot widget)
**Meaning:** A component that draws graphs from data, with axes, legends, zooming and tooltips. Large or live data sets need downsampling and efficient redraws so the window stays responsive.
**Usage:** "The plot widget stalls with a million points, downsample to the visible width."
**Related:** third-party control suite (Telerik, DevExpress), canvas (custom drawing surface), downsampling, flicker (window flicker)
**Plain:** A ready-made part that turns numbers into graphs inside a program.
**Simple:** A heart monitor drawing the line for you as the readings arrive.

### video player control (media element)
**Meaning:** A control that decodes and displays video or audio with play, pause and seek. Supported formats depend on the platform's media framework or a bundled library, which also affects licensing and package size.
**Usage:** "The media element can't play this file on a clean Windows install, the codec is missing."
**Related:** codec, hardware acceleration, libVLC, PDF viewer component
**Plain:** A built-in part of a program that plays videos, with the usual buttons.
**Simple:** A TV set built into a shop display: plug in the right kind of disc and it plays, the wrong kind stays black.

### PDF viewer component
**Meaning:** A library or control embedded in an app to render PDF pages with zoom, search and text selection. Since PDFs can be hostile input, keep the engine updated and restrict scripts and external links.
**Usage:** "Embed a PDF viewer component for invoices instead of launching the external reader."
**Related:** web view, print preview, video player control (media element), threat model (desktop app)
**Plain:** A part inside a program that shows PDF documents without opening another app.
**Simple:** A picture frame made to hold one kind of print, so you can look at it without leaving the room.

### carousel (page flipper, FlipView)
**Meaning:** A control showing one item at a time with next and previous navigation, such as FlipView in WinUI. It suits image browsing, but hides the other items, so important content shouldn't sit only there.
**Usage:** "Use a FlipView for the screenshots and add arrow key support."
**Related:** tabbed document interface (TDI), tour (coach marks, feature callouts), keyboard navigation (full keyboard access), UI virtualization
**Plain:** A viewer where you flip through pictures or pages one by one.
**Simple:** A stack of postcards: you look at the top one and move it to the back to see the next.

### expander (collapsible section, accordion)
**Meaning:** A section with a header that shows or hides its content, used to keep advanced options out of the way. An accordion is a group of them where opening one may close the others.
**Usage:** "Put the proxy settings in an expander labeled Advanced."
**Related:** settings window (preferences window, options dialog), progressive disclosure, scroll bar, flyout (popover, popup)
**Plain:** A heading you click to unfold more details and click again to fold them away.
**Simple:** A sewing box with a lift-out tray: the spare bits are there when you raise the lid.

### flyout (popover, popup)
**Meaning:** A small transient panel attached to a control, closed by clicking elsewhere or pressing Escape. It suits quick options without a full dialog, and must move focus in and back for keyboard users.
**Usage:** "Open the filter options in a flyout under the button instead of a dialog."
**Related:** modal dialog, context-sensitive menu (right-click popup in app), focus (input focus), tooltip
**Plain:** A little box that pops out next to a button and goes away when you click somewhere else.
**Simple:** A sticky flap in a pop-up book: lift it for a detail, let go and it closes.

### gallery control (ribbon gallery)
**Meaning:** A grid of visual choices, such as text styles or shapes, usually in a ribbon or drop-down. Some apps preview the effect on the document while hovering, which must be undone cleanly if nothing is chosen.
**Usage:** "Add the chart styles to the ribbon gallery with live preview."
**Related:** ribbon, hover state (mouse over), icon view (large icons view), flyout (popover, popup)
**Plain:** A panel of small pictures showing your options, so you pick by sight.
**Simple:** A paint shop's wall of color chips: you point at the one you like rather than reading names.

### undoable delete (trash instead of confirm)
**Meaning:** Deleting at once but keeping the item recoverable, through Undo or a trash folder, instead of asking for confirmation first. It interrupts less and protects against the reflex click on a prompt.
**Usage:** "Drop the confirmation and move deleted notes to a trash that empties after a while."
**Related:** confirmation dialog (are you sure), undo and redo (undo stack, command pattern), recycle bin, toast (in-app snackbar)
**Plain:** The program removes it right away but lets you get it back.
**Simple:** Tossing paper into the wastebasket under your desk, where you can still fish it out, not into a fire.
