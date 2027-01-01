# OS Integration

### file association
**Meaning:** Registration mapping a filename extension or MIME type to the application that opens it by default.
**Usage:** "Claim the file association so double-clicking a project opens our editor."
**Related:** protocol handler, default app, MIME type
**Plain:** A setting that links a file's ending, like .txt, or its type to the app that opens it by default.
**Simple:** You double-click a .psd file and your photo editor opens it, because that ending is linked to it.

### default app
**Meaning:** The application the OS launches for a file type or scheme when the user invokes it.
**Usage:** "Becoming the default app starts as an explicit user choice in Settings."
**Related:** file association, chooser prompt, UserChoice
**Plain:** The app the operating system opens when you open a certain kind of file or link.
**Simple:** You click an email address and your chosen mail app opens, ready to write.

### UserChoice (Windows default app)
**Meaning:** The protected registry record of a user's default-app choice on modern Windows.
**Usage:** "UserChoice is hash-protected; installers cannot silently set it."
**Related:** default app, registry, ProgID
**Plain:** A protected Windows record of which default app the user picked for a file type. Installers can't quietly change it.
**Simple:** You pick your favorite browser in Settings, and a new app's installer can't secretly swap it for itself.

### ProgID (programmatic identifier)
**Meaning:** A Windows registry identifier naming an app's file-type registration and verbs.
**Usage:** "Each extension points at its own ProgID verb open command."
**Related:** file association, registry, verb
**Plain:** A name in the Windows registry (its settings database) that labels an app's file-type setup and the actions it offers, like open or edit.
**Simple:** Every .song file points to a label card saying "Music Player: open, edit, print."

### MIME type association
**Meaning:** Mapping an internet media type such as text/plain or application/pdf to a handling application.
**Usage:** "The MIME type association decides which app the browser hands downloads to."
**Related:** file association, content type, handler
**Plain:** Linking a standard file-type label, like text/plain or application/pdf, to the app that should handle files of that type.
**Simple:** You download a PDF, and the browser hands it straight to your PDF reader because of its type label.

### protocol handler (URL scheme handler)
**Meaning:** Registration of a URL scheme such as mailto: or myapp: so links activate the app.
**Usage:** "Register the myapp protocol handler for passwordless sign-in links."
**Related:** deep link, URL scheme, file association
**Plain:** An app registers a link prefix, like mailto: or myapp:, so clicking a link starting with it opens that app.
**Simple:** You click a "mailto:" link on a website and your mail app opens with the address filled in.

### deep link
**Meaning:** A URL that opens an app at a specific screen or resource, not just its front door.
**Usage:** "The deep link restores the exact document from the shared link preview."
**Related:** protocol handler, URL scheme, activation
**Plain:** A link that opens an app straight to a specific screen or item, not just its home screen.
**Simple:** A friend sends a link; tapping it opens your music app directly on that exact song.

### URL scheme
**Meaning:** The prefix before a colon identifying a protocol, such as https: or tel:.
**Usage:** "Pick a URL scheme unlikely to collide with forty other apps."
**Related:** protocol handler, deep link
**Plain:** The part of a web address before the colon, like https: or tel:, that says which kind of link it is.
**Simple:** Tapping a link starting with "tel:" makes your phone ready to call, while "https:" opens a webpage.

### custom scheme (app scheme)
**Meaning:** A privately claimed URL scheme invoking one's own application.
**Usage:** "The custom scheme is a public namespace: anyone can squat it."
**Related:** URL scheme, protocol handler, verified links
**Plain:** A link prefix an app makes up for itself, like myapp:, so links using it open that app. Any other app could claim the same prefix.
**Simple:** A link starting with "notes:" opens your notes app, but a copycat app could claim "notes:" too.

### verified app links
**Meaning:** OS-checked links (Android App Links, iOS Universal Links, Windows) binding domains to apps cryptographically.
**Usage:** "Verified app links stop any app from intercepting our https links."
**Related:** deep link, universal link, assetlinks
**Plain:** Links the operating system checks against the website's own proof, so only the real app that owns that website can open them.
**Simple:** Tapping a shop's web link opens the shop's own app, because the website confirmed that app belongs to it.

### universal link (iOS/macOS)
**Meaning:** An https link the OS routes to an installed app that proved domain ownership.
**Usage:** "A universal link opens the app to the article, not the browser."
**Related:** verified app links, deep link, AASA
**Plain:** A normal https web link that Apple devices open in an installed app, but only if that app has proven it belongs to the website.
**Simple:** You tap a news article link and it opens in the news app, right on that article.

### shell extension
**Meaning:** A DLL or package plugging custom behavior into Explorer/Finder: icons, menus, preview handlers.
**Usage:** "Our shell extension adds status icons to synced files in Explorer."
**Related:** context menu, icon overlay, COM
**Plain:** Code plugged into the file browser (Explorer or Finder) that adds custom features, like icons on files, menu items or previews.
**Simple:** Your cloud-storage app adds little green checkmarks to synced files right in your folder windows.

### context menu (shell context menu)
**Meaning:** The right-click command list an app contributes verbs to for files and folders.
**Usage:** "The context menu entry must appear fast or Explorer feels sluggish."
**Related:** shell extension, verb, IContextMenu
**Plain:** The list of commands that appears when you right-click a file or folder. Apps can add their own entries to it.
**Simple:** Right-click a photo and see "Edit with Painter" added by the drawing app you installed.

### IContextMenu
**Meaning:** The legacy COM interface a shell extension implements to populate context menus.
**Usage:** "IContextMenu handlers run in Explorer's process, so crashes hang the shell."
**Related:** shell extension, COM, context menu
**Plain:** An older Windows programming interface that a file-browser add-on uses to add items to the right-click menu. It runs inside the file browser itself.
**Simple:** A badly made right-click add-on crashes, and your whole folder window freezes with it.

### context menu handler (modern Windows)
**Meaning:** Packaged app extensions (IExplorerCommand) contributing Windows 11 context-menu entries.
**Usage:** "The modern context menu handler declares sparse-package commands."
**Related:** IExplorerCommand, sparse package, shell extension
**Plain:** Newer Windows 11 add-ons from packaged apps that add entries to the right-click menu, using a modern interface.
**Simple:** Right-click a file in Windows 11 and a neat "Compress with Zipper" option appears in the new menu.

### IExplorerCommand
**Meaning:** The modern COM interface for Explorer commands shown in context menus and toolbars.
**Usage:** "IExplorerCommand lets us add one tidy entry instead of a legacy handler."
**Related:** context menu handler, shell extension
**Plain:** A modern Windows programming interface that lets an app add commands to the file browser's right-click menus and toolbars.
**Simple:** An app adds one clean "Share to Team" option to your right-click menu.

### icon overlay handler
**Meaning:** A shell extension drawing badges (sync state, lock) over file icons.
**Usage:** "The icon overlay handler must answer for thousands of files instantly."
**Related:** shell extension, Explorer, thumbnail handler
**Plain:** A file-browser add-on that draws small badges, like a sync checkmark or a lock, on top of file icons.
**Simple:** Files in your synced folder show a green check, while one still uploading shows blue arrows.

### thumbnail handler
**Meaning:** A shell extension generating preview thumbnails for custom file formats.
**Usage:** "A crashing thumbnail handler blanks the whole folder view."
**Related:** shell extension, preview handler, Explorer
**Plain:** A file-browser add-on that creates preview pictures for an app's own file types.
**Simple:** Your folder of 3D models shows tiny previews of each model instead of plain blank icons.

### preview handler
**Meaning:** A shell extension rendering a file's preview in Explorer's preview pane.
**Usage:** "Our preview handler reuses the document renderer in a surrogate process."
**Related:** thumbnail handler, shell extension, surrogate
**Plain:** A preview handler is an add-on that draws a file’s contents in the preview pane of Windows File Explorer.
**Simple:** You select a PDF in Explorer. Its preview handler draws the first page beside the file list without opening a separate reader.

### property handler (shell)
**Meaning:** A shell extension supplying extra metadata columns for files in Explorer details views.
**Usage:** "The property handler surfaced duration and dimensions for media files."
**Related:** shell extension, metadata, Explorer
**Plain:** A file-browser add-on that supplies extra details about files, like length or size, shown as columns in Explorer's detailed view.
**Simple:** In your video folder, a new column shows each clip's length right next to its name.

### copy hook / drop handler
**Meaning:** Shell extension points notified on copy/move operations or receiving dropped files.
**Usage:** "The copy hook logs the move but must never block the operation."
**Related:** shell extension, drag-drop, Explorer
**Plain:** File-browser add-ons that get notified when files are copied or moved, or that accept files dropped onto them.
**Simple:** You move a file to another folder and a backup app is told about it; drop photos on its icon and it receives them.

### autostart (auto-launch)
**Meaning:** Any mechanism launching an app or helper automatically: login items, Run keys, tasks, LaunchAgents.
**Usage:** "Autostart should launch the tray helper, never the full editor."
**Related:** Run key, login item, scheduled task
**Plain:** Any way the system starts an app or helper program automatically, often when you log in.
**Simple:** You turn on your computer and a small chat icon appears in the corner without you opening anything.

### StartupApproved (Windows)
**Meaning:** Registry state recording whether a startup item is enabled in Task Manager.
**Usage:** "Users disabling us in StartupApproved shows as Disabled in Task Manager."
**Related:** autostart, Task Manager, Run key
**Plain:** A Windows registry record of whether each startup program is turned on or off, as shown in Task Manager.
**Simple:** You switch off a music app in Task Manager's startup list, and Windows remembers it's disabled.

### desktop entry (.desktop file)
**Meaning:** A Linux freedesktop file describing an app's name, icon, exec line, categories, and MIME associations.
**Usage:** "The .desktop file is how Linux menus and launchers discover us."
**Related:** MIME type, autostart, XDG
**Plain:** A Linux text file that describes an app: its name, icon, the command that starts it, its categories and the file types it opens.
**Simple:** You install a game on Linux and it shows up in the app menu with its icon, thanks to a small info card.

### XDG autostart
**Meaning:** The freedesktop autostart spec using .desktop files in ~/.config/autostart.
**Usage:** "XDG autostart launches the helper hidden at session start."
**Related:** desktop entry, autostart, freedesktop
**Plain:** A shared Linux standard: placing an app's description file in a special folder makes it start automatically when you log in.
**Simple:** On Linux, you drop a little app card into a special folder, and the app starts every time you log in.

### clipboard
**Meaning:** The shared transient buffer for text, images, and files exchanged between applications.
**Usage:** "Offer text, HTML, and file contents on the clipboard simultaneously."
**Related:** clipboard format, delayed rendering, ownership
**Plain:** A shared, temporary holding place where apps put copied text, images or files so another app can paste them.
**Simple:** You copy a photo from a website and paste it into a chat message.

### clipboard format
**Meaning:** A typed clipboard payload flavor (plain text, RTF, PNG, file list) an app can offer or accept.
**Usage:** "Paste prefers the richest clipboard format the source offers."
**Related:** clipboard, CF_UNICODETEXT, HTML clipboard
**Plain:** One of the forms copied data is offered in, like plain text, formatted text or an image. Apps offer and accept the forms they understand.
**Simple:** You copy a bold heading; a notes app pastes it bold, while a plain text editor pastes just the words.

### delayed rendering (clipboard)
**Meaning:** Deferring clipboard data production until a consumer requests that format.
**Usage:** "Delayed rendering lets us copy a huge table without serializing it upfront."
**Related:** clipboard, clipboard format, IDataObject
**Plain:** An app announces it has data to paste but only produces it once another app actually asks for it in a specific form.
**Simple:** You copy a huge table, and the app prepares it only when you paste, instead of instantly.

### clipboard ownership
**Meaning:** The rule that clipboard content lives as long as its source process offers it, lost on exit unless persisted.
**Usage:** "Clipboard ownership ends at exit unless we persist the content."
**Related:** clipboard, delayed rendering, persistence
**Plain:** Copied content often stays available only while the app it came from is running. Unless saved elsewhere, it disappears when that app closes.
**Simple:** You copy text, close the app, then try pasting, and nothing appears.

### clipboard history
**Meaning:** OS-retained sequences of clipboard contents (Windows, GNOME) letting users paste older items.
**Usage:** "Clipboard history excludes content we marked exclude-from-history."
**Related:** clipboard, privacy, exclude flag
**Plain:** The operating system keeps a list of recently copied items, so you can paste something you copied earlier, not just the latest.
**Simple:** You open a list of your last few copies and paste a link you copied an hour ago.

### drag and drop (drag-drop)
**Meaning:** Pointer gesture moving data between windows/apps via drag source and drop target protocols.
**Usage:** "Drag and drop must show a valid-copy cursor over the drop target."
**Related:** IDataObject, DnD data formats, NSDragging
**Plain:** Moving data by dragging it with the mouse from one place to another. The starting side and the receiving side follow agreed steps to hand it over.
**Simple:** You drag a photo from a folder and drop it into an email to attach it.

### drag source
**Meaning:** The initiating side packaging dragged data and handling drag end/cancel outcomes.
**Usage:** "The drag source offers file paths and text flavors together."
**Related:** drag and drop, drop target, drag image
**Plain:** The side where a drag begins. It packages the data being dragged and handles what happens when the drag finishes or is canceled.
**Simple:** You start dragging a song from your music app, and it packs the file to hand to whichever app gets it.

### drop target
**Meaning:** A control/window accepting dragged data, validating formats, and performing the drop.
**Usage:** "The drop target rejects folders over the size limit during dragenter."
**Related:** drag and drop, drag source, pasteboard
**Plain:** A window or area that accepts dragged items. It checks whether the data is acceptable and then performs the drop.
**Simple:** You drag a photo over an upload box and it lights up; drag a huge folder and it refuses.

### NSDragging / pasteboard (macOS)
**Meaning:** AppKit's drag protocol using NSPasteboard to carry typed representations between apps.
**Usage:** "Put file URLs on the pasteboard so Finder accepts the drag."
**Related:** drag and drop, drop target, AppKit
**Plain:** The Mac's drag-and-drop system, which carries several labeled versions of the data between apps through a shared holding area called the pasteboard.
**Simple:** On a Mac, you drag a file from an app into a Finder window and the file copies there.

### IDataObject (OLE drag-drop)
**Meaning:** The COM data-transfer interface underpinning Windows drag-and-drop and clipboard sharing.
**Usage:** "IDataObject enumerates the formats offered by the drag source."
**Related:** COM, drag and drop, clipboard
**Plain:** A Windows programming interface for handing data between apps, used by both drag-and-drop and copy-paste.
**Simple:** You drag text from a browser into a word processor, and both apps agree on how to pass it.

### public data formats (drag-drop)
**Meaning:** Standardized drag payload types (file URLs, text, images) recognized across applications.
**Usage:** "Use public data formats so other apps can receive our drags."
**Related:** drag and drop, MIME type, UTI
**Plain:** Standard kinds of dragged data, like file locations, text and images, that most apps understand.
**Simple:** You drag a picture from a design app and drop it into a chat app, which accepts it because it's a normal image.

### UTI (Uniform Type Identifier)
**Meaning:** Apple's reverse-DNS type taxonomy for files and clipboard content, e.g. public.png.
**Usage:** "Declare our documents under a UTI conforming to public.data."
**Related:** MIME type, file association, pasteboard
**Plain:** Apple's naming system for file and data types, written like reversed web addresses, such as public.png.
**Simple:** A Mac labels a screenshot "public.png" and a photo "public.jpeg"; both fall under image, so image apps offer to open either.

### accessibility API
**Meaning:** OS interfaces exposing UI structure and actions to assistive technology and automation.
**Usage:** "Every custom control needs an accessibility API implementation."
**Related:** UI Automation, AT-SPI, NSAccessibility
**Plain:** Operating system features that describe an app's screen layout and actions to helper tools like screen readers and automation programs.
**Simple:** A screen reader reads out "Save button" as you move to it, because the app described that button.

### NSAccessibility
**Meaning:** AppKit's accessibility protocol exposing elements, actions, and notifications to VoiceOver.
**Usage:** "NSAccessibility attributes give VoiceOver the slider's value."
**Related:** accessibility API, AppKit, VoiceOver
**Plain:** The Mac's way for apps to describe their screen elements, actions and changes to VoiceOver, Apple's screen reader.
**Simple:** Moving to a volume slider in a Mac app, VoiceOver says "Volume, halfway."

### AT-SPI (Assistive Technology Service Provider Interface)
**Meaning:** Linux's D-Bus-based accessibility bus connecting apps to screen readers.
**Usage:** "Missing AT-SPI events left Orca silent on our custom widgets."
**Related:** accessibility API, D-Bus, screen reader
**Plain:** Linux's shared message channel that lets apps describe their screen elements to screen readers and other helper tools.
**Simple:** On Linux, a screen reader speaks each menu item aloud because the app reports its menus to it.

### UI Automation patterns
**Meaning:** UIA capability interfaces (Invoke, Toggle, Value, SelectionItem) describing how elements behave.
**Usage:** "Implement the Toggle pattern so the switch reports its state correctly."
**Related:** UI Automation, accessibility API, test automation
**Plain:** Standard Windows descriptions of how a screen element behaves, such as clickable, switchable on and off, or holding a value, so helper tools can use it.
**Simple:** A screen reader says "Wi-Fi switch, on" and can flip it off, because the switch says it can toggle.

### screen reader support
**Meaning:** Making an app operable and understandable through speech/braille output via accessibility APIs.
**Usage:** "Screen reader support is tested with the real narrator, not just labels."
**Related:** accessibility API, VoiceOver, Narrator
**Plain:** Making an app usable and understandable through spoken words or braille, by describing its screen through the system's helper interfaces.
**Simple:** A blind user hears each button's name read aloud and fills out a form using only the keyboard.

### high contrast mode
**Meaning:** An OS theme replacing colors with system high-contrast palette for low-vision users.
**Usage:** "High contrast mode uses system colors; hardcoded hex breaks it."
**Related:** dark mode, system colors, accessibility
**Plain:** An operating system theme that swaps normal colors for a few strongly contrasting ones, making screens easier to read for people with low vision.
**Simple:** You turn on a setting and every app switches to bright yellow text on solid black.

### dark mode integration
**Meaning:** Following the OS light/dark appearance across windows, icons, and web content.
**Usage:** "Dark mode integration includes the title bar and scrollbars, not just background."
**Related:** nativeTheme, system appearance, theme
**Plain:** An app follows the system's light or dark appearance setting in all its windows, icons and web pages.
**Simple:** You switch your computer to dark at night, and the app's windows, icons and help pages all turn dark too.

### system tray / notification area
**Meaning:** The persistent status-icons region (Windows tray, GNOME top bar, macOS menu bar) for background apps.
**Usage:** "The system tray icon exists on Windows; Linux needs appindicator."
**Related:** Tray, NSStatusItem, appindicator
**Plain:** A screen area for small status icons from apps running in the background, like the Windows corner tray or the Mac menu bar.
**Simple:** A tiny cloud icon sits by the clock, showing your files are syncing while the app's window is closed.

### notification area overflow
**Meaning:** Windows' hidden-icons overflow holding tray icons not pinned to the visible tray.
**Usage:** "Most users never find us in the notification area overflow."
**Related:** system tray, tray icon, discoverability
**Plain:** A hidden Windows panel holding tray icons that aren't pinned to the visible area, opened by clicking a small arrow.
**Simple:** You click the little up-arrow by the clock to find your music app's icon tucked away.

### badge (app badge)
**Meaning:** A count or dot shown on Dock/taskbar/launcher icons indicating pending items.
**Usage:** "Clear the badge only after the underlying count is actually read."
**Related:** Dock tile, taskbar overlay, notification
**Plain:** A number or dot on an app's icon in the Dock, taskbar or launcher showing that something is waiting.
**Simple:** Your mail app's icon shows a red "3" for three unread emails.

### taskbar thumbnail toolbar
**Meaning:** Windows taskbar thumbnail buttons offering quick play/pause or mail actions.
**Usage:** "The taskbar thumbnail toolbar controls playback without focusing the window."
**Related:** taskbar, jump list, overlay icon
**Plain:** Small buttons under an app's preview when you hover over it on the Windows taskbar, for quick actions like play or pause.
**Simple:** You hover over your music app on the taskbar and press pause right on the little preview.

### jump list (Windows)
**Meaning:** Taskbar right-click recents and pinned tasks for an app.
**Usage:** "Add jump list destinations for recent documents."
**Related:** taskbar, recent documents, pinned items
**Plain:** A Windows menu that appears when you right-click an app on the taskbar, showing recent files and pinned shortcuts.
**Simple:** You right-click your word processor on the taskbar and reopen yesterday's essay from the list.

### recent documents (OS integration)
**Meaning:** OS-maintained lists (Windows jump lists, macOS recent apps/docs, GNOME recent files) of opened files.
**Usage:** "Register opened files with recent documents so Start shows them."
**Related:** jump list, launcher recents, privacy
**Plain:** Lists the operating system keeps of files you opened recently, so you can quickly reopen them from menus.
**Simple:** You open your computer's recent files list and find the photo you edited this morning.

### thumbnail toolbar / taskbar progress
**Meaning:** Progress bar and state flags drawn on a Windows taskbar button during long work.
**Usage:** "Taskbar progress makes long exports visible without opening the app."
**Related:** jump list, badge, progress
**Plain:** A progress bar and status color drawn on a Windows taskbar button while an app does long work.
**Simple:** While a big download runs, the browser's taskbar button slowly fills with green.

### share target / share extension
**Meaning:** OS-provided sharing pickers ("Share..." sheets/menus) letting apps receive content from others.
**Usage:** "Register as a share target so other apps can send us links."
**Related:** NSSharingService, share intent, Services
**Plain:** System sharing menus that let an app receive content sent from other apps.
**Simple:** You tap Share on a photo and choose your notes app, which receives the picture.

### print-to-app / printer driver integration
**Meaning:** Registering an app or virtual printer path so OS print flows can send jobs to it.
**Usage:** "Print-to-app integration renders the PDF via the standard print pipeline."
**Related:** printing, shell extension, virtual printer
**Plain:** An app registers as a printer or a print path, so choosing Print in any app can send the document to it.
**Simple:** You press Print in a browser, pick "Save to My Notes" as the printer, and the page lands in your notes app.

### shell open verb
**Meaning:** The registry or manifest command the shell runs ("open", "edit", "print") for a file type.
**Usage:** "Point the shell open verb at the single-instance launcher."
**Related:** ProgID, file association, verb
**Plain:** The command the file browser runs for an action like open, edit or print on a file type, as recorded in the system's settings.
**Simple:** You double-click a song, and the system runs the music player's "open" command with that song.

### verb (shell verb)
**Meaning:** A named action on a file type invoked from context menus or double-click.
**Usage:** "Add an Edit verb beside Open in the file's context menu."
**Related:** shell open verb, context menu
**Plain:** A named action available for a file type, like open, edit or print, run from the right-click menu or by double-clicking.
**Simple:** Right-click a photo and choose Edit; double-click it and it opens instead.

### default browser / default handler competition
**Meaning:** The OS-mediated contest among apps claiming a handler role, resolved by user choice prompts.
**Usage:** "Default handler competition is why we show a friendly in-app prompt."
**Related:** default app, protocol handler, chooser
**Plain:** Several apps want to be the default for something, like web links, and the operating system settles it by asking the user.
**Simple:** Two new browsers both ask to open your links, and your computer lets you pick which one wins.

### handler chooser prompt
**Meaning:** The OS dialog asking the user which app should handle a type/scheme.
**Usage:** "Trigger the handler chooser prompt only from a user gesture."
**Related:** default app, file association
**Plain:** A system window asking you which app should open a certain kind of file or link.
**Simple:** You open a new kind of file and a window asks: "Open with Photo Viewer or Paint?"

### app registration (launchers)
**Meaning:** Making an app discoverable: Start menu, Dock, .desktop entries, LaunchServices registration.
**Usage:** "App registration is half install, half discoverability plumbing."
**Related:** desktop entry, Start menu, LaunchServices
**Plain:** Making an installed app findable by the system, for example in the Start menu, the Dock or Linux app menus.
**Simple:** You install a game and its icon appears in the Start menu, ready to click.

### LaunchServices (macOS)
**Meaning:** macOS's registry of installed apps, URL schemes, and document types queried by the OS.
**Usage:** "LaunchServices caches handler mappings; stale entries confuse users."
**Related:** file association, LSRegister, bundle
**Plain:** The macOS registry (a built-in list) of installed apps and the link types and document types each can open. The system checks it to decide which app opens what.
**Simple:** On a Mac, you double-click a document and the system looks up which installed app should open it.

### LSRegister
**Meaning:** The tool forcibly re-registering app bundles with LaunchServices.
**Usage:** "Run LSRegister after moving the dev bundle so Finder sees updates."
**Related:** LaunchServices, registration
**Plain:** A Mac tool that forces the system to re-read app bundles (app folders) and update its list of which apps exist and which files they open.
**Simple:** You move an app to a new folder, but its icon looks stale. Running the tool makes the Mac notice the app again.

### Start menu entry
**Meaning:** The shortcut/documentation registration making a Windows app findable in Start.
**Usage:** "A clean Start menu entry plus uninstall link is table stakes."
**Related:** app registration, shortcut, Programs and Features
**Plain:** The shortcut and registration a Windows app adds so it shows up in the Start menu. Without it, people can't find the app by browsing or searching there.
**Simple:** After installing a game, you open Start, type its name, and its icon pops right up.

### desktop shortcut
**Meaning:** A user-visible shell link to an app or file, placed on the desktop.
**Usage:** "Offer a desktop shortcut opt-in during install, never force it."
**Related:** Start menu entry, shell link, symlink
**Plain:** An icon on the desktop that points to an app or file somewhere else. Double-clicking it opens the real thing; deleting it leaves the original untouched.
**Simple:** You double-click the game icon on your desktop and the game opens. Deleting that icon doesn't uninstall the game.

### shell link (.lnk)
**Meaning:** Windows' binary shortcut format (IShellLink) resolving targets, arguments, and icons.
**Usage:** "Create the shell link with working directory set so relative paths resolve."
**Related:** desktop shortcut, shortcut resolution, .lnk
**Plain:** The file format Windows uses for shortcuts. A shortcut file stores which program or file to open, any extra start settings, and which icon to show.
**Simple:** A small shortcut file on your desktop remembers: open this music player, start in this folder, show the purple note icon.

### symlink / alias integration
**Meaning:** Filesystem references (POSIX symlink, macOS alias) the OS follows for paths and apps.
**Usage:** "Alias integration preserves the target even after the bundle moves."
**Related:** shell link, Finder alias, bookmark
**Plain:** Special filesystem entries that point to another file or folder, which the system follows as if you opened the target. A Mac alias can even find its target after it moves.
**Simple:** A note in one drawer says "the keys are in the kitchen drawer." Opening it sends you straight to the keys.

### Finder / Explorer integration
**Meaning:** Appearing naturally in the native file manager: open-with, previews, columns, context actions.
**Usage:** "Finder integration means our files show Quick Look previews."
**Related:** shell extension, Quick Look, preview handler
**Plain:** An app fitting naturally into the computer's own file browser, such as appearing in "Open with", showing file previews, adding info columns, or offering right-click actions for its files.
**Simple:** You right-click your drawing file in the file browser, see a small preview, and pick "Open with Sketchpad" from the menu.

### Quick Look (macOS preview extension)
**Meaning:** macOS's spacebar preview system powered by app-provided preview extensions.
**Usage:** "Ship a Quick Look extension so culled documents preview in Finder."
**Related:** preview handler, Finder integration, extension
**Plain:** The Mac feature that shows a quick preview of a selected file when you press the spacebar. Apps can add small preview add-ons so their own file types preview too.
**Simple:** You select a song-sheet file, tap the spacebar, and a peek of the sheet music appears without opening any app.

### Spotlight importer (macOS)
**Meaning:** An MDImporter plugin extracting searchable text/metadata from custom files for Spotlight.
**Usage:** "The Spotlight importer makes our binary documents findable by content."
**Related:** indexing, metadata, file association
**Plain:** A Mac add-on that reads an app's own file type and pulls out its text and details, so Spotlight search can find those files by what's inside them.
**Simple:** You search your Mac for "dragon" and a story file shows up, because something read the words inside it.

### search indexing integration
**Meaning:** Feeding file content/metadata to OS indexers (Windows Search, Spotlight, Tracker) for fast find.
**Usage:** "Search indexing integration respects the user's excluded folders."
**Related:** Spotlight importer, Windows Search, metadata
**Plain:** An app handing its files' contents and details to the computer's built-in search catalog, so the system search can find those files quickly.
**Simple:** You type a recipe name in your computer's search bar and the matching cookbook file appears instantly.

### Windows Search protocol handler
**Meaning:** A shell extension (IProtocolHandler) letting Windows Search index custom file formats.
**Usage:** "The protocol handler indexes our project files for Start search."
**Related:** search indexing, shell extension, IFilTer
**Plain:** A Windows add-on that teaches Windows Search how to reach and read an app's own kind of files or storage, so their contents can be catalogued and searched.
**Simple:** Your notes app keeps notes in its own special format. With this add-on, typing a note's words in Start finds it.

### IFilter
**Meaning:** The COM filter interface extracting text from documents for Windows Search indexing.
**Usage:** "An IFilter is still how legacy formats become searchable."
**Related:** Windows Search protocol handler, indexing
**Plain:** A Windows add-on that pulls the plain text out of a particular document type, so Windows Search can catalog and find words inside those documents.
**Simple:** Windows can't read your odd document type, so a helper pulls out its words, and now searching "budget" finds it.

### default terminal / terminal integration
**Meaning:** Registering as a terminal emulator option in OS settings and "Open in Terminal" menus.
**Usage:** "Terminal integration adds us to the Windows Terminal defaults list."
**Related:** protocol handler, shell extension, profile
**Plain:** A terminal app (a text window for typing commands) registering itself with the system so it appears as a choice in settings and in "Open in Terminal" menus.
**Simple:** You right-click a folder, choose "Open in Terminal," and your favorite command window opens right there.

### fonts integration
**Meaning:** Installing fonts machine-wide versus per-user so other apps can use them, with OS registration.
**Usage:** "Per-user font install avoids elevation on Windows 10+."
**Related:** per-user install, font registration, HKLM
**Plain:** Installing fonts so other apps can use them, either for everyone on the computer or just one user.
**Simple:** You install a handwriting font for the whole family computer, and every app's font list shows it for every user.

### keyboard layout / input method integration
**Meaning:** Registering an input method editor (IME) or keyboard layout with the OS text services.
**Usage:** "Input method integration must handle composition events correctly."
**Related:** IME, TSF, text services
**Plain:** Registering a keyboard layout or typing helper with the system's text services, so it can be picked anywhere and turn keypresses into the intended characters.
**Simple:** You add a Greek keyboard in settings, switch to it, and pressing the A key now types α.

### IME (Input Method Editor)
**Meaning:** The OS framework letting users input text beyond the physical keyboard, e.g. CJK composition.
**Usage:** "Our canvas editor needs full IME composition support."
**Related:** keyboard layout, TSF, composition
**Plain:** The system tool that lets people type characters their physical keyboard doesn't have, often by typing sounds and choosing from suggested characters, as with Chinese, Japanese or Korean.
**Simple:** You type "nihao" on a normal keyboard, a small list pops up, and you pick the Chinese characters for hello.

### speech / dictation integration
**Meaning:** Handing text input to OS dictation, or exposing app commands to voice-control systems.
**Usage:** "Voice Control integration names every button for speech navigation."
**Related:** accessibility API, dictation, voice control
**Plain:** An app letting the system's dictation type into its text boxes, or exposing its buttons and commands so voice control can operate them.
**Simple:** You say "tap Save" out loud and the app's Save button gets pressed.

### window snapping / tiling integration
**Meaning:** Behaving well with OS window managers: Snap Assist, Aero Snap, tiling WMs, virtual desktops.
**Usage:** "Tiling integration means honoring size hints instead of fighting the WM."
**Related:** window manager, virtual desktops, geometry hints
**Plain:** An app behaving well when the system arranges windows, such as snapping them to screen halves, tiling them side by side, or moving them between virtual desktops.
**Simple:** You drag a chat window to the screen's edge and it neatly fills the left half, next to your browser.

### virtual desktops (workspaces)
**Meaning:** OS multi-workspace systems letting apps place windows on specific desktops/spaces.
**Usage:** "Virtual desktops broke activation because we hardcoded the current space."
**Related:** window management, spaces, activation
**Plain:** A system feature giving you several separate desktops to switch between. An app can put its windows on a chosen desktop instead of assuming the one you're on.
**Simple:** You keep homework windows on one desktop and games on another, and the chat app opens its window on the games desktop.

### Spaces (macOS virtual desktops)
**Meaning:** macOS full-screen virtual desktop workspaces windows belong to.
**Usage:** "Spaces delayed window activation until the space switch finished."
**Related:** virtual desktops, NSWindow, collection behavior
**Plain:** The Mac's version of virtual desktops. Each Space is a separate workspace, and full-screen apps get a Space of their own; every window belongs to a Space.
**Simple:** You swipe three fingers sideways and slide from your email space to a full-screen movie space.

### full-screen handling
**Meaning:** Joining/Leaving OS full-screen mode, including title-bar reveal and secondary displays.
**Usage:** "Full-screen handling hides chrome until the pointer hits the top edge."
**Related:** Spaces, window modes, presentation options
**Plain:** How an app enters and leaves the system's full-screen mode, including showing the title bar when needed and behaving correctly on second screens.
**Simple:** Your video fills the whole screen. Move the mouse to the top and the title bar slides back down.

### multi-monitor handling
**Meaning:** Correct window placement, DPI, and full-screen behavior across heterogeneous displays.
**Usage:** "Multi-monitor handling remembered which display the window closed on."
**Related:** DPI awareness, WM_DPICHANGED, display affinity
**Plain:** An app placing windows correctly, staying sharp, and going full-screen properly across several screens, even when the screens differ in size and sharpness.
**Simple:** You close a drawing app on your right-hand screen. Next time, it reopens on that same screen, still crisp.

### display affinity (Windows)
**Meaning:** Restricting a window's capture visibility per monitor for DRM/secure-content scenarios.
**Usage:** "Display affinity excluded the video window from screen recordings."
**Related:** multi-monitor, capture protection, SetWindowDisplayAffinity
**Plain:** A Windows setting that controls whether a window's contents can be captured, such as hiding it from screenshots or recordings to protect copy-protected or private content.
**Simple:** Someone records their screen while a movie plays in a protected window. The recording shows only a black box there.

### screen capture exclusion
**Meaning:** Opting windows out of screenshots/recordings to protect sensitive content.
**Usage:** "Screen capture exclusion blurs the password field in shared screenshots."
**Related:** display affinity, privacy, content protection
**Plain:** An app marking certain windows so they don't appear in screenshots or screen recordings, to keep sensitive content private.
**Simple:** You share your screen in a video call, but your password manager window shows up blank to everyone else.

### wallpaper / desktop widget integration
**Meaning:** Placing live content on the desktop surface itself: widgets, live wallpapers, desk accessories.
**Usage:** "Desktop widget integration kept memory use invisible to the task manager."
**Related:** widgets, shell extension, background window
**Plain:** Putting live content directly onto the desktop background itself, such as widgets, moving wallpapers or small desk tools.
**Simple:** Your desktop background shows a live clock and today's weather, updating while you work.

### widgets (OS widgets)
**Meaning:** Small glanceable OS-hosted surfaces (Windows Widgets, macOS Notification Center widgets) fed by apps.
**Usage:** "The widget refreshes every fifteen minutes via a background task."
**Related:** dashboard, background tasks, timeline
**Plain:** Small, glance-at panels that the system hosts and apps supply with fresh info, like the widget areas on Windows and Mac.
**Simple:** You open the widget panel and see your package's delivery status without opening the shopping app.

### ambient / always-on-top window
**Meaning:** A floating utility window staying above others, used for mini-players and palettes.
**Usage:** "Always-on-top mini-player respects full-screen apps by backing off."
**Related:** window levels, floating palette, picture-in-picture
**Plain:** A small floating window that stays above all other windows, often used for mini music players or tool palettes.
**Simple:** A tiny music player floats in the corner and stays visible no matter which window you click.

### picture-in-picture (PiP)
**Meaning:** A compact floating video window managed by the OS (macOS PiP, Android PiP, browser PiP).
**Usage:** "Picture-in-picture kept the call visible over the document editor."
**Related:** floating window, video, OS window management
**Plain:** A small floating video window, managed by the system, that keeps playing while you use other apps.
**Simple:** You leave a video app to answer a message, and the video keeps playing in a small box in the corner.

### notification permission integration
**Meaning:** Requesting, checking, and deep-linking to OS notification authorization per platform rules.
**Usage:** "Notification permission integration sends users to Settings when denied."
**Related:** UserNotifications, TCC, toast notifications
**Plain:** An app asking for, checking, and respecting the system's permission to show notifications, and sending people to the right settings page when it's turned off.
**Simple:** An app asks, "Can we send you alerts?" You said no earlier, so it offers a button that opens your notification settings.

### toast notification (Windows)
**Meaning:** Windows' transient banner notifications delivered via the notification system with actions.
**Usage:** "The toast notification carries Undo so mistakes are fixable from the banner."
**Related:** notification permission, balloons, action buttons
**Plain:** A short-lived pop-up banner that Windows shows for an app's notification. It can include buttons, and it slides away on its own.
**Simple:** A box slides in at the corner: "Download finished — Open folder." You ignore it and it fades away.

### background task registration
**Meaning:** Declaring periodic/deferred work (Windows background tasks, BGAppRefreshTask) with the OS scheduler.
**Usage:** "Background task registration must survive battery saver restrictions."
**Related:** scheduled task, launch agent, power policies
**Plain:** An app telling the system's scheduler about work to run later or on a repeating schedule, so the system can decide when to run it.
**Simple:** Your weather app asks to refresh now and then. The computer later runs that refresh while the app is closed.

### power throttling awareness
**Meaning:** Adapting work to OS efficiency modes (EcoQoS, App Nap, battery saver) that deprioritize background work.
**Usage:** "Power throttling awareness backsoff sync when the OS marks us eco."
**Related:** background tasks, App Nap, battery
**Plain:** An app noticing when the system's power-saving modes slow down background work, and adjusting what it does instead of fighting them.
**Simple:** Your laptop switches to battery saver, so the photo app pauses uploading backups until you plug in.

### App Nap (macOS)
**Meaning:** macOS automatically throttling timers, threads, and timers for backgrounded invisible apps.
**Usage:** "App Nap froze our timers; we opted the encoder out explicitly."
**Related:** power throttling, NSProcessInfo, background
**Plain:** A Mac feature that automatically slows down timers and background work for apps that are hidden or out of view, to save power.
**Simple:** You hide a stopwatch app behind other windows, and its updates start running slower to save battery.

### focus assist / Do Not Disturb integration
**Meaning:** Respecting OS quiet modes that suppress banners, badges, and sounds.
**Usage:** "Focus mode integration silences us like every other well-behaved app."
**Related:** notifications, quiet hours, system focus
**Plain:** An app respecting the system's quiet modes, which hold back pop-up banners, badges and sounds while they're on.
**Simple:** You turn on Do Not Disturb before a test, and your chat app stays silent until you turn it off.

### system appearance change observation
**Meaning:** Listening for OS theme, accent color, contrast, or locale changes and repainting accordingly.
**Usage:** "System appearance change observation re-skins us without a restart."
**Related:** dark mode, WM_SETTINGCHANGE, locale change
**Plain:** An app watching for changes to system settings like dark or light theme, highlight color, contrast or language, and redrawing itself to match.
**Simple:** You switch your computer to dark mode, and the open notes app turns dark immediately, no restart needed.

### locale / region integration
**Meaning:** Honoring OS language, date/number formats, calendars, and first-weekday conventions.
**Usage:** "Locale integration means dates and sorting follow the user's region."
**Related:** i18n, system appearance, formatting
**Plain:** An app following the system's language and regional settings, such as date and number formats, calendar type, and which day starts the week.
**Simple:** In one country the app shows dates as 12/31; on a computer set elsewhere it shows 31.12 instead.

### accent color (system accent)
**Meaning:** The OS-chosen highlight color apps can adopt for controls and selections.
**Usage:** "Paint selections with the system accent color, not a brand hex."
**Related:** theming, system colors, dark mode
**Plain:** The highlight color the user picks in system settings. Apps can use it for buttons, checkboxes and selected items so they match the rest of the computer.
**Simple:** You set your computer's highlight color to green, and the app's selected tabs and checkboxes turn green too.

### cursor themes integration
**Meaning:** Respecting OS cursor shapes/sizes and offering custom cursors only contextually.
**Usage:** "Cursor themes integration returns to the system arrow outside handles."
**Related:** accessibility, custom cursors, pointer
**Plain:** An app using the system's mouse pointer shapes and sizes, and showing its own special pointers only where they make sense.
**Simple:** Your pointer becomes a resize arrow over a picture's corner, then back to your usual big pointer elsewhere.

### touch / pen integration
**Meaning:** Supporting multi-touch gestures, palm rejection, pressure/tilt pen input, and haptics via OS APIs.
**Usage:** "Pen integration uses pressure curves so strokes taper naturally."
**Related:** pointer input, gestures, haptics
**Plain:** An app using the system's support for multi-finger gestures, ignoring a resting palm, reading pen pressure and tilt, and giving small vibration feedback.
**Simple:** You press harder with a stylus and the line gets thicker; your resting hand leaves no marks.

### gesture (OS gesture)
**Meaning:** Standardized touchpad/trackpad gestures (swipe between spaces, pinch zoom, rotate) provided by the OS.
**Usage:** "Honor the OS gesture for back navigation instead of inventing one."
**Related:** touch integration, trackpad, magnify event
**Plain:** Standard touchpad movements the system provides, like swiping between desktops, pinching to zoom, or rotating, which apps should respect rather than replace.
**Simple:** You pinch two fingers on the touchpad and the photo zooms out, just like in every other app.

### haptics integration
**Meaning:** Triggering system haptic patterns (trackpad taps, phone buzz) for confirmations.
**Usage:** "Haptics integration confirms snaps of the slider with a light tap."
**Related:** touch, feedback, force touch
**Plain:** An app triggering the system's built-in vibration or tap patterns, like a trackpad click or phone buzz, to confirm an action.
**Simple:** You drag a slider, and the touchpad gives a tiny tap each time it lands on a mark.

### media transport controls (SMTC)
**Meaning:** Windows' System Media Transport Controls surfacing playback state and buttons system-wide.
**Usage:** "SMTC shows our play/pause in the volume flyout."
**Related:** media keys, now playing, background audio
**Plain:** A Windows feature that shows what's playing and play, pause and skip buttons in system-wide places, so any app's playback can be controlled from there.
**Simple:** You press the volume key, and a small panel shows your podcast's name with a pause button.

### media keys handling
**Meaning:** Responding to hardware play/pause/next keys routed by the OS to the active media session.
**Usage:** "Media keys handling picks the audible session, nobody else's."
**Related:** SMTC, now playing integration, media transport controls
**Plain:** An app responding to the keyboard's play, pause and next buttons, which the system sends to whichever app is currently playing media.
**Simple:** You press the pause key on your keyboard, and the song playing in the background app stops.

### now playing integration (macOS/Linux)
**Meaning:** Publishing playback metadata to the OS media overlay (macOS widgets, GNOME MPRIS).
**Usage:** "Now playing integration exposes title and artwork to the lock screen."
**Related:** MPRIS, media keys, SMTC
**Plain:** An app sharing what's playing, like title, artist and cover art, with the system's media display so it appears outside the app.
**Simple:** Your lock screen shows the song's cover and title, and you skip to the next track from there.

### MPRIS (Linux media player interface)
**Meaning:** The D-Bus spec Linux players implement for desktop media controls.
**Usage:** "Implement MPRIS or GNOME shows no controls for our player."
**Related:** now playing integration, D-Bus, media keys
**Plain:** A shared standard that Linux media players follow over the desktop's messaging system, so the desktop can show their playback info and control them.
**Simple:** A Linux desktop's top bar shows any music player's song and pause button, because each player follows the same rules.

### volume / audio session integration
**Meaning:** Participating in OS audio mixing: per-app volume, ducking, communications mode.
**Usage:** "Audio session integration ducks our alerts during calls."
**Related:** media keys, WASAPI, CoreAudio
**Plain:** An app taking part in the system's sound mixing, such as having its own volume slider, getting quieter during calls, or switching to a call mode.
**Simple:** A video call starts, and your music app automatically turns down so you can hear your friend.

### microphone / camera indicator respect
**Meaning:** Honoring OS privacy indicators and revocation when capturing audio/video devices.
**Usage:** "Camera indicator respect stops capture instantly on revocation."
**Related:** TCC, permissions, device access
**Plain:** An app honoring the system's privacy lights and permission changes while using the camera or microphone, and stopping right away if access is taken back.
**Simple:** You turn off the app's camera permission mid-call, and the camera light goes out immediately.

### device enumeration integration
**Meaning:** Using OS device APIs (camera, mic, MIDI, HID) with hot-plug events and friendly names.
**Usage:** "Device enumeration integration survives unplug mid-recording."
**Related:** hot plug, device notifications, permissions
**Plain:** An app using the system's tools to list connected devices like cameras, microphones and controllers, show their readable names, and react when one is plugged in or removed.
**Simple:** You plug in a headset, and the app's microphone list instantly shows "Blue Headset" as a new choice.

### Bluetooth / USB device integration
**Meaning:** Declaring device-class interests so the OS routes matching hardware to the app.
**Usage:** "USB device integration claims only our controller's VID/PID."
**Related:** device enumeration, driver, permissions
**Plain:** An app declaring which kinds of devices it handles, so the system sends matching hardware to it when connected.
**Simple:** You plug in a drawing tablet, and its drawing app opens and connects to it automatically.

### printing integration
**Meaning:** Using the OS print pipeline (Page Setup, spooler, PDF workflow) rather than drawing pages directly.
**Usage:** "Printing integration via the OS spooler supports every office printer."
**Related:** GDI printing, CUPS, PDF workflow
**Plain:** An app using the system's built-in printing path, with its page setup, print queue and PDF options, instead of talking to printers itself.
**Simple:** You press Print in a small app, and the same familiar print window appears, listing every printer in the house.

### CUPS (Linux/macOS printing)
**Meaning:** The Common Unix Printing System spooler behind macOS and Linux print dialogs.
**Usage:** "CUPS queues the job; the app only renders PDF pages."
**Related:** printing integration, spooler, IPP
**Plain:** The print queue system behind printing on Mac and Linux. Apps prepare the pages, and it holds jobs in line and sends them to printers.
**Simple:** You print three documents quickly; they wait in a line and come out of the printer one after another.

### scanner integration (TWAIN/SANE/WIA)
**Meaning:** Acquiring images through OS scanner frameworks and device drivers.
**Usage:** "Scanner integration tries WIA first, then falls back to TWAIN."
**Related:** TWAIN, SANE, device access
**Plain:** An app getting images from scanners through the system's standard scanner frameworks and the scanner's own driver software.
**Simple:** You click "Scan" inside your photo app, the scanner whirs, and the picture appears in the app.

### color management integration
**Meaning:** Honoring ICC profiles and OS color spaces so colors match across apps and displays.
**Usage:** "Color management integration tagged the canvas with the display profile."
**Related:** ICC profile, wide gamut, rendering intent
**Plain:** An app using color profiles and the system's color settings so colors look the same across different apps and screens.
**Simple:** A sunset photo looks the same orange on your laptop, your big monitor, and in another app.

### ICC profile
**Meaning:** A color profile describing a device's color behavior for correct transforms.
**Usage:** "Embed the ICC profile so the print shop sees the intended colors."
**Related:** color management, display profile
**Plain:** A file describing how a particular device, like a screen or printer, shows color, so colors can be converted to look right on it.
**Simple:** A printed poster comes out the same red you saw on screen, because the printer knew how its colors behave.

### HDR integration
**Meaning:** Detecting HDR displays/content and signaling bit depth for tone-mapped presentation.
**Usage:** "HDR integration lifts highlights only on capable displays."
**Related:** color management, tone mapping, display modes
**Plain:** An app checks whether the screen and video support a wider range of brightness. It adjusts light levels to fit the screen and signals how precisely each color is encoded.
**Simple:** A video player detects an HDR film and compatible TV. It selects 10-bit color and adjusts bright clouds so you can see their detail.

### font fallback integration
**Meaning:** Letting the OS text stack substitute missing glyphs via system fallback fonts.
**Usage:** "Font fallback integration showed emoji instead of tofu boxes."
**Related:** text shaping, system fonts, HarfBuzz
**Plain:** Letting the system's text engine fill in characters a font doesn't have by borrowing them from other installed fonts.
**Simple:** Your chosen font has no emoji, so the smiley face borrows from another font instead of showing an empty box.

### text services integration
**Meaning:** Participating in OS text input frameworks (TSF, NSTextInputClient, IBus) for IME and dictation.
**Usage:** "Text services integration made dead keys work in the editor."
**Related:** IME, input method, composition
**Plain:** An app taking part in the system's text-input frameworks, so typing helpers for other languages and dictation work correctly in its text boxes.
**Simple:** You type an accent key then "e" in a note app, and "é" appears, just like everywhere else.

### spelling / grammar integration
**Meaning:** Using OS spellcheckers and suggestion surfaces rather than shipping a dictionary alone.
**Usage:** "Spelling integration underlines in the user's language automatically."
**Related:** NSSpellChecker, Windows spellcheck, proofing
**Plain:** An app using the system's built-in spell checker and suggestions instead of relying only on a word list of its own.
**Simple:** You misspell "recieve" in a small notes app, and the usual red squiggle and suggestions appear.

### autofill integration
**Meaning:** Cooperating with OS/browser autofill for addresses and credentials via metadata hints.
**Usage:** "Autofill integration labels fields so the OS fills them correctly."
**Related:** credentials, forms, accessibility
**Plain:** An app labeling its form fields so the system or browser knows what each one is and can fill in saved addresses or logins.
**Simple:** You click the email box on a signup form, and your saved address appears as a one-tap suggestion.

### passkey / WebAuthn integration (desktop)
**Meaning:** Platform authenticator flows letting desktop apps sign in with passkeys.
**Usage:** "Passkey integration delegates ceremony to the OS authenticator UI."
**Related:** credentials, FIDO2, CTAP
**Plain:** A desktop app letting people sign in with passkeys (secret keys stored on the device and unlocked with a fingerprint, face or PIN) by using the system's built-in sign-in prompts.
**Simple:** Instead of typing a password, you touch the fingerprint sensor and the app logs you in.

### credential manager integration
**Meaning:** Storing/retrieving secrets via OS vaults (Credential Manager, Keychain, Secret Service).
**Usage:** "Credential manager integration keeps tokens out of plaintext files."
**Related:** DPAPI, Keychain, Secret Service
**Plain:** An app storing and retrieving secrets like passwords and sign-in keys in the system's protected vault instead of in its own files.
**Simple:** A chat app keeps your login in the computer's locked safe, not in a note anyone could open.

### single sign-on integration (OS SSO)
**Meaning:** Using OS enterprise SSO brokers (Windows Hello for Business, Kerberos, config profiles) for auth.
**Usage:** "SSO integration inherits the domain login with zero password prompts."
**Related:** Kerberos, enterprise auth, token broker
**Plain:** An app using the system's company sign-in services, so it can sign people in through their existing computer login.
**Simple:** You log in to your work laptop in the morning, and the company apps open already signed in.

### enterprise roaming integration
**Meaning:** Syncing settings/preferences across managed devices via OS roaming (enterprise state roaming, iCloud KVS).
**Usage:** "Enterprise roaming integration keeps settings under the size quota."
**Related:** RoamingAppData, preferences sync, managed apps
**Plain:** Copying an app's settings across a person's managed devices using the system's built-in syncing services.
**Simple:** You set dark mode in an app on your office computer, and it's already dark on your work laptop.

### managed app policies (MDM)
**Meaning:** Mobile/desktop management policies (Intune, Jamf, Workspace ONE) constraining app behavior.
**Usage:** "MDM policies can pin the update URL to the company mirror."
**Related:** enterprise update control, configuration profiles
**Plain:** Rules that an organization's device-management service sends to computers and phones, limiting or presetting how apps behave.
**Simple:** On a school tablet, a browser's settings are locked because the school's IT team set them remotely.

### configuration profile (macOS managed prefs)
**Meaning:** Administrator-delivered preference payloads that managed apps must honor.
**Usage:** "The configuration profile set our proxy before first launch."
**Related:** managed app policies, defaults domain, MDM
**Plain:** A bundle of settings an administrator sends to a managed Mac. Apps must follow those settings.
**Simple:** A new work laptop arrives, and the email app already knows the company server before you open it.

### accessibility shortcut integration
**Meaning:** Respecting OS toggles (sticky keys, zoom, reduce motion) without app-specific overrides.
**Usage:** "Reduce-motion settings disable our parallax animations automatically."
**Related:** accessibility API, reduce motion, system toggles
**Plain:** An app respecting the system's accessibility switches, like sticky keys, screen zoom or reduce motion, instead of overriding them with its own settings.
**Simple:** Someone turns on sticky keys, and the app still works when they press shortcut keys one at a time.

### reduce motion (OS setting)
**Meaning:** A user preference minimizing animation, honored by well-behaved apps.
**Usage:** "Reduce motion swaps slide transitions for simple fades."
**Related:** accessibility, animations, preferences
**Plain:** A system setting where a person asks for less animation. Apps that respect it tone down or replace their movement effects.
**Simple:** With the setting on, opening a menu simply fades it in instead of swooping it across the screen.

### magnifier / screen zoom integration
**Meaning:** Behaving under OS magnification so localized regions stay sharp and navigable.
**Usage:** "Magnifier integration keeps text crisp at 400 percent zoom."
**Related:** accessibility, DPI, scaling
**Plain:** An app working well while the system enlarges part of the screen, so zoomed content stays sharp and easy to move around.
**Simple:** Someone zooms way into a form, and the letters stay crisp while the view follows their typing.

### narrator / VoiceOver testing integration
**Meaning:** Validating the app end-to-end with platform screen readers as a release gate.
**Usage:** "Narrator testing caught unlabeled icon buttons before release."
**Related:** screen reader support, accessibility API, QA
**Plain:** Checking the whole app with the system's screen readers (tools that read the screen aloud) as a required step before each release.
**Simple:** Before launch, a tester closes their eyes and uses a screen reader; one button just says "button," so it gets fixed.

### switch control / alternative input integration
**Meaning:** Supporting switch devices and scanning interfaces exposed through OS accessibility.
**Usage:** "Switch control integration grouped actions into scannable sets."
**Related:** accessibility API, input methods, scanning
**Plain:** An app supporting switch devices (single big buttons) and the system's step-by-step highlighting, so people can operate it without a keyboard or mouse.
**Simple:** Each option lights up in turn, and a person presses one large button when "Send" is highlighted.

### eye-tracking / gaze integration
**Meaning:** Using OS gaze APIs for dwell activation and hands-free navigation where available.
**Usage:** "Gaze integration pairs dwell timing with the accessibility settings."
**Related:** accessibility, alternative input, dwell
**Plain:** An app using the system's eye-tracking support so people can move around and choose things by looking at them and holding their gaze.
**Simple:** You stare at the "Play" button for a moment, and it clicks on its own.

### remote desktop integration
**Meaning:** Behaving correctly under RDP/VNC: clipboard redirection, drive mapping, session reconnect.
**Usage:** "Remote desktop integration handled clipboard redirection across tunnels."
**Related:** RDP, virtual channels, session
**Plain:** An app behaving correctly when used from another computer over a remote connection, including copy and paste between computers, access to local drives, and reconnecting.
**Simple:** You copy text on your home laptop and paste it into an app running on your office computer far away.

### virtual channel (RDP)
**Meaning:** A plugin data path inside Remote Desktop Protocol sessions for clipboard/devices.
**Usage:** "The virtual channel carries our clipboard formats over RDP."
**Related:** remote desktop integration, clipboard
**Plain:** An extra data lane inside a Windows remote desktop connection that add-ons use to carry things like clipboard contents or device data.
**Simple:** Alongside the picture of the faraway screen, a separate lane carries what you copied so pasting works on both sides.

### session lock / unlock handling
**Meaning:** Reacting to OS session lock, fast user switching, and unlock events gracefully.
**Usage:** "Session lock handling paused capture and wiped sensitive panes."
**Related:** powerMonitor, screen lock, privacy
**Plain:** An app reacting sensibly when the computer locks, unlocks, or switches to another user, such as pausing or hiding private information.
**Simple:** You lock your computer to grab coffee, and the banking app hides your balance until you unlock it.

### fast user switching awareness
**Meaning:** Coping with multiple concurrent user sessions sharing one machine.
**Usage:** "Fast user switching sharing broke our single-instance file lock."
**Related:** multi-session, locks, per-user data
**Plain:** An app coping with several people being logged in to the same computer at the same time, each in their own session.
**Simple:** Your sister logs in while your account stays open, and both of you run the same music app without clashing.

### multi-user machine handling
**Meaning:** Per-user isolation of config, caches, ports, and temp files on shared machines.
**Usage:** "Multi-user handling namespaces IPC endpoints per user."
**Related:** per-user install, temp files, IPC names
**Plain:** On a shared computer, keeping each user's settings, saved data, network connections and temporary files separate from everyone else's.
**Simple:** Two siblings use one family computer, and each sees only their own game saves and settings.

### temp file conventions
**Meaning:** Using OS temp directories with unique names, correct cleanup, and no predictable paths.
**Usage:** "Temp file conventions saved us from the symlink attack in /tmp."
**Related:** secure temp, cleanup, predictable filenames
**Plain:** Rules for scratch files: put them in the system's temporary folder, give them unique, hard-to-guess names, and clean them up afterward.
**Simple:** An app makes a scratch file named with random letters while exporting a video, then deletes it once done.

### secure temp directory
**Meaning:** A private per-user temp location (0700) safe for sensitive scratch files.
**Usage:** "Write secrets only in the secure temp directory, deleted on exit."
**Related:** temp file conventions, permissions, privacy
**Plain:** A private temporary folder that only one user can open, used for scratch files with sensitive contents.
**Simple:** A tax app keeps its working copy in a locked folder only you can open, and empties it when closed.

### XDG directories (Linux)
**Meaning:** Freedesktop basedirs for config, data, cache, and state separating user files by lifetime.
**Usage:** "XDG directories put config in ~/.config and cache in ~/.cache."
**Related:** AppData, desktop entry, freedesktop
**Plain:** A Linux standard naming separate home folders for settings, saved data, throwaway cached files, and app state, so files are sorted by how long they should last.
**Simple:** A Linux game keeps its settings in one folder and throwaway downloads in another you can safely empty.

### freedesktop standards
**Meaning:** The shared Linux desktop specs (.desktop, MIME, icons, autostart, notifications) apps follow.
**Usage:** "Freedesktop standards compliance is our Linux integration checklist."
**Related:** XDG directories, desktop entry, DBus services
**Plain:** Shared rules that Linux desktops agree on, covering app launcher files, file types, icons, starting at login and notifications, so apps work on any of them.
**Simple:** One Linux app shows its icon, opens its files, and pops up alerts correctly on several different desktop styles.

### D-Bus service activation
**Meaning:** Linux services started on demand when another app calls their D-Bus name.
**Usage:** "D-Bus service activation starts our helper only when needed."
**Related:** freedesktop, IPC, systemd user services
**Plain:** On Linux, a background program that isn't running gets started automatically the moment another app sends a message to its name on the desktop's messaging system.
**Simple:** A helper program sleeps until your notes app asks it something; then it wakes up and answers.

### systemd user service
**Meaning:** A per-user Linux service unit managing autostart and lifecycle under the user manager.
**Usage:** "The systemd user service restarts the sync helper on failure."
**Related:** D-Bus service activation, autostart, user manager
**Plain:** A background program set up for one Linux user, which the system's service manager starts at login, watches, and can restart if it crashes.
**Simple:** Your file-sync helper crashes, and a moment later it's quietly running again without you doing anything.

### notification server (Linux)
**Meaning:** The freedesktop Notifications spec daemon (org.freedesktop.Notifications) rendering app notifications.
**Usage:** "The notification server ignored our action buttons: fallback to plain text."
**Related:** toast notification, freedesktop standards
**Plain:** The Linux background program, following a shared standard, that receives apps' notification requests and draws them on screen.
**Simple:** A chat app sends "New message!" and one desktop program draws the pop-up in the corner.

### icon theme integration
**Meaning:** Following the user's icon theme and naming spec so apps blend into the desktop.
**Usage:** "Icon theme integration means symbolic icons in the panel."
**Related:** freedesktop, symbolic icons, theming
**Plain:** An app following the user's chosen icon style and the shared icon naming rules, so its icons blend in with the rest of the desktop.
**Simple:** You switch your desktop to flat cartoon icons, and the app's toolbar icons change to match.

### cursor theme integration
**Meaning:** Following desktop cursor themes and sizes across toolkits.
**Usage:** "Cursor theme integration scaled pointers on the hidpi display."
**Related:** cursor themes, Linux desktop, accessibility
**Plain:** An app following the desktop's chosen mouse pointer style and size, even when apps are built with different toolkits.
**Simple:** You pick a large pointer, and it stays large over every app, not shrinking back in one.

### portal integration (Flatpak portals)
**Meaning:** Using host portals for files, notifications, camera, and settings instead of direct host access.
**Usage:** "Portal integration is the only file access a Flatpak sandbox needs."
**Related:** Flatpak, permission, host services
**Plain:** A boxed-in Linux app asking the system through official gateways (portals) for files, notifications, camera or settings, instead of reaching into the computer directly.
**Simple:** A sandboxed photo app can't browse your folders, so it asks the system's file picker, and you choose one photo to share.

### permission prompts (desktop)
**Meaning:** OS-mediated consent dialogs for camera, mic, location, notifications, and files.
**Usage:** "Permission prompts must explain why before the OS dialog appears."
**Related:** TCC, capability prompts, privacy
**Plain:** Consent windows shown by the system, not the app, asking whether an app may use the camera, microphone, location, notifications or files.
**Simple:** A video app opens, and the computer asks, "Allow this app to use your camera?" You click Allow.

### capability prompt (Windows packaged apps)
**Meaning:** Consent UI for packaged-app capabilities such as webcam or microphone access.
**Usage:** "The capability prompt appears on first use, not at install."
**Related:** AppContainer, capabilities, privacy
**Plain:** The consent window Windows shows when a packaged app wants a declared ability, such as using the webcam or microphone.
**Simple:** A store-installed voice recorder first launches, and Windows asks whether it may use your microphone.

### location services integration
**Meaning:** Requesting coarse/fine location through OS services with accuracy and privacy controls.
**Usage:** "Location integration asks for approximate position by default."
**Related:** permission prompts, privacy, geolocation
**Plain:** An app asking the system for the device's location, either rough or precise, under the system's accuracy and privacy controls.
**Simple:** A weather app asks for your rough area; you allow it, and it shows your city without your exact street.

### sensors integration (desktop)
**Meaning:** Ambient light, orientation, and motion sensors exposed by tablets/convertibles via OS APIs.
**Usage:** "Sensors integration auto-rotates the canvas on convertible laptops."
**Related:** device sensors, orientation, tablets
**Plain:** An app reading sensors on tablets and fold-over laptops, like room light, which way the device is turned, and movement, through the system.
**Simple:** You flip a 2-in-1 laptop sideways, and the reading app turns its page to fit.

### battery status integration
**Meaning:** Reading OS battery level/source to throttle work and warn before shutdown.
**Usage:** "Battery status integration defers the big sync until charging."
**Related:** powerMonitor, power throttling, background tasks
**Plain:** An app reading the battery level and whether the device is plugged in, so it can cut back work and warn before the device shuts down.
**Simple:** Battery drops low, and the editor saves your work and warns you before the laptop dies.

### network status integration
**Meaning:** Reacting to online/offline, metered, and captive-portal states from OS network APIs.
**Usage:** "Network status integration pauses downloads on metered links."
**Related:** connectivity changes, metered connection, offline
**Plain:** An app reacting to the system's network information: online or offline, a pay-per-use connection, or a network that needs you to sign in first.
**Simple:** Wi-Fi drops, and a music app shows "Offline — playing downloaded songs" instead of an error.

### connectivity change notification
**Meaning:** OS events announcing network transitions clients must adapt transfers to.
**Usage:** "Connectivity change notification resumed the queue on the new route."
**Related:** network status, offline handling, retry
**Plain:** Messages from the system announcing that the network changed, such as switching from Wi-Fi to mobile data, so apps can adjust their downloads and uploads.
**Simple:** You walk out of Wi-Fi range onto mobile data, and your photo upload pauses until Wi-Fi returns.

### captive portal awareness
**Meaning:** Detecting hotel/airport sign-in interstitials intercepting connections.
**Usage:** "Captive portal awareness explains why updates stall at airports."
**Related:** network status, connectivity, TLS errors
**Plain:** An app noticing a network sign-in page, like at hotels or airports, that intercepts connections until you accept terms or log in.
**Simple:** At an airport, the app says "Please sign in to the Wi-Fi first" instead of showing a confusing error.

### metered connection handling
**Meaning:** Respecting OS data-cost flags by deferring large/background transfers.
**Usage:** "Metered connection handling postpones the model download."
**Related:** background download, network status
**Plain:** An app noticing when the system marks a connection as costly, and holding off on big or background downloads.
**Simple:** On your phone's hotspot, the game waits to download its big update until you're back on home Wi-Fi.

### offline handling (desktop)
**Meaning:** Graceful degradation, queuing, and conflict resolution when disconnected.
**Usage:** "Offline handling queues edits and syncs on reconnect."
**Related:** sync conflicts, connectivity, queueing
**Plain:** An app keeping working when disconnected: offering what it still can, saving changes to send later, and sorting out clashes when it reconnects.
**Simple:** On a plane, you edit a document; once you land and reconnect, your changes upload by themselves.

### sync conflict handling
**Meaning:** Resolving divergent local/remote copies with user-visible, reversible choices.
**Usage:** "Sync conflict handling never silently overwrites the newer edit."
**Related:** offline handling, versioning, merging
**Plain:** Sorting out the case where a file's copy on this device and the online copy were both changed differently, by letting people choose and undo the choice.
**Simple:** You edited a note on your phone and laptop offline. The app shows both versions and lets you keep either.

### file sync integration
**Meaning:** Cooperating with OS/cloud sync folders: placeholders, selective sync, conflict copies.
**Usage:** "File sync integration marks online-only files instead of downloading folders."
**Related:** cloud files, placeholder files, sync providers
**Plain:** An app working smoothly with cloud sync folders, including files that only exist online until opened, choosing which folders sync, and duplicate copies made when edits clash.
**Simple:** You open a file in a cloud-synced folder; it downloads just then, and the app opens it normally.

### Cloud Files API (Windows CFAPI)
**Meaning:** Windows' placeholder-file API letting apps present cloud content in Explorer without local copies.
**Usage:** "Cloud Files API hydrates placeholders on open and dehydrates on eviction."
**Related:** file sync integration, placeholder, Explorer
**Plain:** A Windows feature that lets sync apps show online files in the file browser as stand-ins, without storing full copies on the computer until they're needed.
**Simple:** Your file browser lists a hundred cloud photos, but only the one you open actually downloads.

### placeholder file
**Meaning:** A synced file's lightweight local stub that materializes content on demand.
**Usage:** "A placeholder file shows size zero until the user pins it offline."
**Related:** Cloud Files API, selective sync, hydration
**Plain:** A small local stand-in for a synced file. It looks like the real file, but its contents download only when someone opens it.
**Simple:** A video file shows up in your folder taking almost no space; double-click it and it downloads, then plays.

### file lock integration
**Meaning:** Cooperating with OS/cloud locking signals (open-file locks, .~lock, sync locks).
**Usage:** "File lock integration warns when the synced copy is open elsewhere."
**Related:** sync conflicts, locking, placeholders
**Plain:** An app respecting and setting the signals that say a file is in use, from the system, office apps or cloud sync, so two edits don't clash.
**Simple:** You open a shared spreadsheet; your coworker tries to edit it and sees "in use by someone else."

### open-with menu integration
**Meaning:** Appearing in "Open with" lists with a correct icon and capability declaration.
**Usage:** "Open-with menu integration needs the file types declared at install."
**Related:** file association, default app, handler
**Plain:** An app appearing in the "Open with" list for the file types it can handle, with its correct icon.
**Simple:** You right-click a photo, choose "Open with," and your new photo editor appears in the list with its icon.

### recent apps / launcher recents
**Meaning:** OS launcher history (GNOME, Windows Start recommended) surfacing recently used apps/files.
**Usage:** "Launcher recents surface our project without a pinned shortcut."
**Related:** recent documents, jump list, app registration
**Plain:** The computer's app launcher keeps a list of apps and files you used lately and shows them first, so you can reopen them without searching or pinning.
**Simple:** You open the Start menu and the photo you edited yesterday is waiting at the top.

### search provider integration
**Meaning:** Becoming a launcher/Start search provider returning in-app results.
**Usage:** "Search provider integration indexes notes right in Start."
**Related:** search indexing, launcher extensions, Spotlight
**Plain:** An app plugs into the computer's main search box, so typing there also shows matching items from inside that app.
**Simple:** You type "grocery" into the Start menu search and your shopping list note appears among the results.

### launcher extension (desktop search)
**Meaning:** Pluggable search actions (GNOME Shell providers, Windows-per-app search) inside the OS launcher.
**Usage:** "The launcher extension returns documents before the app even launches."
**Related:** search provider integration, Spotlight, Start
**Plain:** An app adds its own search results and actions to the computer's launcher, the box you type in to find and start things.
**Simple:** You type a song name in the desktop search box and the music player offers "Play" right there.

### Spotlight extension / Core Spotlight integration
**Meaning:** Indexing app content into macOS Spotlight with custom attributes and result types.
**Usage:** "Core Spotlight integration makes in-app items system-searchable."
**Related:** search indexing, Spotlight importer, CSSearchableItem
**Plain:** An app hands its contents to Spotlight, the Mac's built-in search, with labels and result types, so the system can find items inside the app.
**Simple:** You press Command-Space, type "Paris", and your trip itinerary from a travel app shows up.

### CSSearchableItem
**Meaning:** AppKit/CoreSpotlight's indexable unit with attributes, thumbnail, and deep-link identifier.
**Usage:** "Each CSSearchableItem carries the identifier that reopens its document."
**Related:** Core Spotlight, indexing, deep link
**Plain:** On Apple systems, this is one item an app gives the search index. It carries labels, a small preview picture and a code that reopens the item.
**Simple:** Searching "recipe" shows one card with a cake picture; clicking it opens that exact recipe in your cooking app.

### notification actions (rich notifications)
**Meaning:** Inline buttons in system notifications (Reply, Snooze, Archive) executing without opening the app.
**Usage:** "Notification actions let users snooze reminders from the banner."
**Related:** toast notification, UNNotificationCategory, activation
**Plain:** Buttons inside a pop-up notification, like Reply or Snooze, that do their job right away without opening the app.
**Simple:** A reminder pops up on screen; you tap Snooze and it hides for later, with the app never opening.

### UNNotificationCategory
**Meaning:** macOS/iOS notification action grouping defining buttons and text-input replies.
**Usage:** "Define a UNNotificationCategory per action set the server can trigger."
**Related:** notification actions, UserNotifications framework
**Plain:** On Apple systems, a named group that defines which buttons and typed-reply box a kind of notification shows.
**Simple:** Every chat message notification shows the same two choices: a Reply box and a Mark as Read button.

### activation (app activation)
**Meaning:** The OS bringing an app forward: reopening, focusing window, delivering launch arguments.
**Usage:** "Activation with file arguments opens documents in the running instance."
**Related:** single-instance, second-instance, deep link
**Plain:** The operating system brings an app to the front: reopening it, focusing its window and handing it details about why it was launched.
**Simple:** You double-click a document while the editor is already open, and that editor window jumps forward showing the document.

### launch arguments (activation args)
**Meaning:** Command-line/activation payload distinguishing open-file, protocol, and startup launches.
**Usage:** "Parse launch arguments before showing any window."
**Related:** activation, argv, single-instance lock
**Plain:** Extra information handed to an app as it starts, telling it whether it was opened normally, to open a file, or through a special link.
**Simple:** Double-clicking a song file starts the player and tells it which song to play first.

### argv handling (desktop)
**Meaning:** Parsing process command-line arguments for files, URLs, flags, and second-instance forwarding.
**Usage:** "argv handling stops flags being mistaken for filenames."
**Related:** second-instance event, activation, deep link
**Plain:** A desktop app reads the words passed to it when started, sorting them into file names, web addresses and option switches, and may pass them to a copy already running.
**Simple:** You drag two photos onto the editor icon; it opens both, and doesn't mistake a setting like "fullscreen" for a photo.

### window activation / focus policies
**Meaning:** OS rules governing which window may steal focus and how apps request attention.
**Usage:** "Window activation policies flash the taskbar instead of stealing focus."
**Related:** attention APIs, focus, activation
**Plain:** Rules the operating system uses to decide which window may jump to the front and how a background app can politely ask for your notice.
**Simple:** While you type an email, a finished download can't grab your keyboard; its taskbar button blinks instead.

### attention APIs (request attention)
**Meaning:** OS mechanisms (bounce Dock icon, flash taskbar, urgent flag) asking for user attention politely.
**Usage:** "Attention APIs bounce the Dock icon until the download finishes."
**Related:** window activation, Dock tile, badge
**Plain:** Ways an app asks the operating system to get your notice gently, like bouncing its icon or flashing its taskbar button, without taking over the screen.
**Simple:** Your file finishes copying in the background and its icon starts hopping in the Mac's Dock.

### Dock bounce / taskbar flash
**Meaning:** The visible attention signals each OS provides instead of forcible focus theft.
**Usage:** "Dock bounce is charming once and annoying forever."
**Related:** attention APIs, NSApp, taskbar
**Plain:** The visible signals a system offers to get your notice: a Mac icon that hops, or a Windows taskbar button that flashes, instead of forcing a window forward.
**Simple:** A chat app gets a message while you watch a video; its taskbar button glows orange instead of covering your movie.

### taskbar progress integration
**Meaning:** Showing progress and state on the taskbar button so long work is visible without focusing the window.
**Usage:** "Taskbar progress integration mirrors the export percentage on the icon."
**Related:** jump list, badge, thumbnail toolbar
**Plain:** An app shows its progress and status on its taskbar button, so you can watch long work without switching to its window.
**Simple:** While a video exports, its taskbar button slowly fills green, and you keep browsing in another window.

### PATH environment variable
**Meaning:** An environment variable listing directories that the shell and operating system search, in order, to find an executable when a command is typed without a full path. Order matters: the first match wins.
**Usage:** "Python resolves to the old version because that folder comes first in PATH."
**Related:** environment variable, shell, executable
**Plain:** A setting that tells the computer which folders to look in when you type a program's name, so you don't have to give its full location.
**Simple:** Like a list of drawers you always check, in order, when hunting for your keys.

### WSL (Windows Subsystem for Linux)
**Meaning:** A Windows feature that runs Linux distributions alongside Windows; WSL 2 uses a lightweight VM with a real Linux kernel, file sharing with Windows and support for Linux GUI apps.
**Usage:** "Build the Linux package in WSL so you don't need a separate VM."
**Related:** virtual machine, Linux, Docker, cross-platform
**Plain:** A Windows feature that lets you run Linux and its programs on a Windows computer without a separate machine.
**Simple:** Like having a second kitchen inside your house for a different cuisine, sharing the same front door.

### Group Policy (ADMX templates)
**Meaning:** The Windows mechanism for centrally configuring computers and users in a managed organisation; apps publish ADMX/ADML templates so administrators can set their options, which land in policy registry keys the app reads and enforces.
**Usage:** "Ship an ADMX template so IT can disable auto-update through Group Policy."
**Related:** registry, enterprise deployment, MDM, configuration management
**Plain:** A way for company IT staff to set rules and settings for all work computers at once, including what a particular program may do.
**Simple:** Like a school setting the rules for every classroom from the head office.

### pen input (Windows Ink, stylus input)
**Meaning:** Windows APIs for pen and stylus input that deliver pressure, tilt, eraser and barrel-button data via pointer messages, and offer ink rendering and recognition through Windows Ink controls.
**Usage:** "Read pressure from the pointer events so brush width follows the stylus."
**Related:** pointer events, touch input, digitizer, low-latency input
**Plain:** Windows support for drawing with a digital pen, including how hard you press and how you tilt it.
**Simple:** Like a pencil that draws darker when you press harder.

### precision touchpad (high-resolution scrolling)
**Meaning:** Touchpads that report raw multi-finger contacts to the OS, which handles gestures and sends fine-grained scroll deltas; apps must handle fractional or small wheel deltas instead of assuming fixed 120-unit notches.
**Usage:** "Scrolling jumps on laptops because we round wheel deltas to whole notches."
**Related:** pointer events, gesture recognition, inertial scrolling, mouse wheel
**Plain:** Modern laptop touchpads that send smooth, small scrolling movements and multi-finger gestures, which programs must handle without jerky jumps.
**Simple:** Like a dimmer that slides smoothly instead of a switch with three fixed settings.

### taskbar (Windows taskbar)
**Meaning:** The Windows bar with Start, pinned and running apps and the notification area. Apps integrate with it through jump lists, progress and overlay icons, thumbnail buttons and the AppUserModelID that groups their windows.
**Usage:** "Show export progress on the taskbar button so users can switch away."
**Related:** AppUserModelID, jump list, system tray, thumbnail toolbar
**Plain:** The strip, usually at the bottom of a Windows screen, showing what's open and your favorite apps.
**Simple:** A download fills the app's icon with a green bar, so you see progress without opening the window.

### pinned app (pin to taskbar, Keep in Dock)
**Meaning:** An app icon the user fixes on the taskbar or Dock so it stays there when not running. The app must keep a stable identity and path, or updates can leave a broken pin or a duplicate icon.
**Usage:** "After the update the pinned app opens a second icon, our AppUserModelID changed."
**Related:** taskbar, Dock, AppUserModelID, StartupWMClass
**Plain:** An app you keep permanently in the bar at the edge of the screen for quick access.
**Simple:** Keeping your favorite mug on the desk instead of fetching it from the cupboard each time.

### power events (sleep and resume)
**Meaning:** Notifications the operating system sends when the computer is about to suspend or has woken up. Desktop apps use them to save state, then reconnect sockets and devices and catch up on missed timers afterwards.
**Usage:** "The sync stalls after the lid closes, reconnect on the resume event."
**Related:** inhibit sleep, logind, reconnect logic
**Plain:** Warnings to apps that the computer is going to sleep or has just woken up.
**Simple:** After a nap, a chat app checks for messages it missed instead of assuming the line is still open.

### screenshot (screen capture API)
**Meaning:** Taking an image of a window or display through the operating system's capture APIs. Modern systems restrict it: macOS asks for Screen Recording permission, Wayland goes through a portal, and Windows apps can exclude their own windows.
**Usage:** "On Mac the screenshot shows only the wallpaper, we don't have the permission yet."
**Related:** Windows.Graphics.Capture, ScreenCaptureKit, XDG desktop portal
**Plain:** A picture of what's on the screen, which apps often need your permission to take.
**Simple:** A screen annotation tool grabs the picture, then lets you draw an arrow on it.

### native messaging host (browser extension bridge)
**Meaning:** A local program a browser starts so an extension can exchange JSON messages with it over standard input and output. The app registers a manifest naming the program and the extensions allowed to connect.
**Usage:** "The extension can't reach the desktop app, the native messaging host manifest has the wrong path."
**Related:** browser extension, stdin and stdout, Safari Web Extension
**Plain:** A go-between that lets a browser add-on talk to a program installed on your computer.
**Simple:** The password button in your browser asks the password app for your login through a small hatch.

### hidapi (USB HID access)
**Meaning:** A small cross-platform C library for sending and reading reports to USB and Bluetooth HID devices from an app, without writing a driver. Used for configuring keyboards, mice and custom controllers; Linux needs access permissions.
**Usage:** "The config tool uses hidapi to send the new key map to the keyboard."
**Related:** USB HID, udev rule, firmware
**Plain:** Ready-made code for talking to gadgets like custom keyboards. HID means human interface device, such as a keyboard or mouse.
**Simple:** An app changes your keyboard's light colors by sending it short messages over the cable.

### serial port access (COM port)
**Meaning:** Reading and writing a serial device from a desktop app, named like COM3 on Windows or /dev/ttyUSB0 on Linux. The app sets the baud rate and other line settings and must handle unplugging and ports already in use.
**Usage:** "Close the other serial monitor, only one program can hold the COM port."
**Related:** baud rate, udev rule, USB-to-serial adapter
**Plain:** A simple cable connection that programs use to send text or data to devices such as hobby electronics boards.
**Simple:** A phone line to your board: one caller at a time, and both sides must talk at the same speed.

### text-to-speech (system voices)
**Meaning:** Using the operating system's speech engine and installed voices to read text aloud from an app. Voices and languages differ per machine, so apps list what is available. It does not replace proper screen reader support.
**Usage:** "Use the system voices for reading the alert aloud, no need to ship our own."
**Related:** screen reader, accessibility, speech synthesis
**Plain:** The computer reading written words out loud with its built-in voices.
**Simple:** A proofreading app reads your letter to you, and you hear the missing word.

### system proxy settings
**Meaning:** The network proxy configured in the operating system, possibly through an automatic configuration script. Desktop apps in company networks must read and follow it, or their updates and API calls fail while the browser works.
**Usage:** "Works at home, times out at the office: we ignore the system proxy settings."
**Related:** proxy server, PAC file, environment variables, TLS inspection
**Plain:** A computer setting that says all internet traffic should go through a middleman server. Apps need to respect it.
**Simple:** In an office where all mail goes through the front desk, a letter posted elsewhere never leaves.

### WebDAV and FUSE mounts (virtual drive)
**Meaning:** Ways to show remote or generated content as a drive in the file manager. WebDAV is an HTTP-based file protocol the system can mount, and FUSE lets a user program implement a file system itself.
**Usage:** "Expose the project storage as a virtual drive so any editor can open the files."
**Related:** FUSE, cloud sync client, File Provider, network drive
**Plain:** Making files that live somewhere else look like a normal disk on your computer.
**Simple:** A folder on your desktop that actually shows files stored on a server far away.
