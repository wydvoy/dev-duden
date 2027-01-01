# App data and storage

Where and how desktop apps keep files, settings and data.

### file system (desktop)
**Meaning:** The part of the operating system that stores an app's documents and settings as files in folders. A desktop app has to follow each system's rules for names, paths, permissions and special folders, which differ between Windows, macOS and Linux.
**Usage:** "It saves fine on my Mac, but the Windows file system rejects that colon in the file name."
**Related:** file permissions (ACL, chmod), known folders (SHGetKnownFolderPath), absolute path vs relative path
**Plain:** It is how a computer keeps your files in folders. Each kind of computer has its own rules, and programs must follow them.
**Simple:** A filing cabinet with house rules: which drawer you may open, what a label may say, and where tax papers belong.

### absolute path vs relative path
**Meaning:** An absolute path gives the full location of a file from the drive or root folder. A relative path starts from the current working directory, which in a desktop app depends on how it was launched, so app files should be located from a known base folder.
**Usage:** "The icon loads from the terminal but not from the shortcut, because we open it with a relative path."
**Related:** working directory (current directory), path separator (backslash vs slash), app.getPath
**Plain:** A full address says exactly where a file is. A short one only makes sense if you already know which folder you start from.
**Simple:** 'Second door on the left' only helps someone standing in the right hallway, while a street address works from anywhere.

### path separator (backslash vs slash)
**Meaning:** The character between folder names in a path. Windows normally shows a backslash and also accepts a forward slash in most APIs, while macOS and Linux use only the forward slash. Path functions such as Node's path.join avoid hard-coding either one.
**Usage:** "Don't glue the path together with backslashes, use path.join or the Mac build won't find the file."
**Related:** absolute path vs relative path, cross-platform app, escape character
**Plain:** Computers write folder addresses with a dividing mark, and Windows uses a different one from Mac and Linux. Programs have to get it right.
**Simple:** Like countries writing dates in different orders: a form filled in the wrong style gets misread.

### known folders (SHGetKnownFolderPath)
**Meaning:** Windows locations such as Documents, Downloads and AppData that have fixed IDs but can be moved or renamed per user. An app asks for the current path with SHGetKnownFolderPath, or a framework wrapper, instead of building it from the user name.
**Usage:** "Don't assume Documents is on C, ask for the known folder, ours is redirected to a network share."
**Related:** app.getPath, Documents folder redirection (OneDrive backup), user data directory (userData)
**Plain:** Windows can tell a program where your Documents or Downloads folder really is, so the program doesn't have to guess.
**Simple:** Instead of assuming the fire exit is by the stairs, you look at the building plan that shows where it is today.

### user data directory (userData)
**Meaning:** The per-user folder where a desktop app keeps settings, local databases and logs, separate from the installed program files. In Electron, app.getPath('userData') returns it. It usually survives updates, and the app can write there without admin rights.
**Usage:** "Put the database in userData, anything next to the executable gets wiped on the next update."
**Related:** app.getPath, cache directory, known folders (SHGetKnownFolderPath)
**Plain:** It is a folder where a program keeps your personal settings and saved information, apart from the program itself.
**Simple:** A gym locker: the gym can replace all its machines and your own things are still where you left them.

### cache directory
**Meaning:** A folder for files the app can download or compute again, such as thumbnails and web responses. Users, cleanup tools or the system may delete it at any time, so the app must rebuild what is missing and never keep the only copy of anything there.
**Usage:** "Thumbnails belong in the cache directory, otherwise they bloat every backup."
**Related:** caching (in-memory cache), cache invalidation, user data directory (userData)
**Plain:** A folder for temporary copies that make a program faster. Deleting it loses nothing important.
**Simple:** Photocopies kept on your desk for quick reading: throw them out and you can copy the originals again.

### case sensitivity (file names)
**Meaning:** Whether the file system treats Report.txt and report.txt as two files. Linux file systems usually do, while Windows and a default macOS volume usually don't, so a desktop app that compares or imports file names must handle both behaviors.
**Usage:** "The Linux build can't find Logo.png because the code asks for logo.png."
**Related:** file system (desktop), reserved file names (CON, NUL), cross-platform app
**Plain:** Some computers see capital and small letters in file names as different, others don't. A program used on both has to be careful.
**Simple:** One doorman lets in 'anna' for a ticket that says 'Anna', another one sends her away.

### reserved file names (CON, NUL)
**Meaning:** Names that Windows keeps for devices, such as CON, NUL, AUX, PRN, COM1 and LPT1, and so refuses as normal file names. Windows also forbids characters like < > : " | ? * and a slash or backslash inside a name, so apps must clean user-typed names.
**Usage:** "Someone named their project 'CON' and the export failed, we need to check for reserved names."
**Related:** file system (desktop), file format (document format), path separator (backslash vs slash)
**Plain:** A few words and symbols may not be used to name files on Windows because the system already uses them for something else.
**Simple:** You can't name your street 'Emergency Exit', because signs with those words already mean something specific.

### file permissions (ACL, chmod)
**Meaning:** Rules saying who may read, change or run a file. Windows uses access control lists (ACLs), macOS and Linux use read, write and execute bits set with chmod, plus further protections. A desktop app should expect 'access denied' and explain it to the user.
**Usage:** "The updater can't overwrite files in Program Files, a normal user has no write permission there."
**Related:** user data directory (userData), file in use error (sharing violation), administrator rights
**Plain:** Every file has rules about who is allowed to open or change it. A program only gets what the signed-in person is allowed to do.
**Simple:** A shared office document: everyone may read the notice board, but only the manager has the key to change what's pinned there.

### file handle (file descriptor)
**Meaning:** The number or object the operating system gives a process for an open file. The app must close it when done, otherwise handles leak, data may stay unflushed, and on Windows other programs can be blocked from renaming or deleting the file.
**Usage:** "We never close the handle after the preview, that's why users can't delete the photo."
**Related:** file in use error (sharing violation), file watcher (FileSystemWatcher, FSEvents, inotify), resource leak
**Plain:** When a program opens a file, the computer gives it a ticket for that file. The program should hand the ticket back when finished.
**Simple:** A coat check token: as long as you hold it, that hook is taken, and forgetting to return tokens fills up the cloakroom.

### file in use error (sharing violation)
**Meaning:** A failure, typical on Windows, when a program tries to delete, move or write a file that another process has open without allowing that kind of sharing. Common culprits are virus scanners, sync clients and the app's own unclosed handles, so retrying briefly often helps.
**Usage:** "The save fails with a sharing violation because the antivirus is still scanning the temp file."
**Related:** file handle (file descriptor), atomic file write (write then rename), background updater service
**Plain:** The computer won't let you change a file because another program is still using it.
**Simple:** You can't repaint a bench while someone is sitting on it. You wait a moment and try again.

### file watcher (FileSystemWatcher, FSEvents, inotify)
**Meaning:** A mechanism that tells an app when files or folders change on disk, such as FileSystemWatcher in .NET, FSEvents on macOS and inotify on Linux. Events can arrive twice, late or be dropped, so the app should recheck the files rather than trust each event.
**Usage:** "The watcher fires three times per save, debounce it before reloading the document."
**Related:** debounce, polling vs events, file handle (file descriptor)
**Plain:** The program asks the computer to tell it when a file changes, so it can show the new version without being asked.
**Simple:** A doorbell for a folder: you don't keep opening the door to look, you check when it rings.

### atomic file write (write then rename)
**Meaning:** Saving by writing the new content to a temporary file in the same folder, flushing it, then renaming it over the old one. A crash or power loss then leaves either the old or the new document, not a half-written file.
**Usage:** "Use write-then-rename for the settings, a crash during save currently leaves an empty file."
**Related:** fsync (flush to disk), backup file (.bak), data corruption (damaged file)
**Plain:** The program writes the new version completely on the side and only then swaps it in, so your file is never left half done.
**Simple:** You cook the replacement dish fully before taking the old one off the table, so the table is never empty.

### fsync (flush to disk)
**Meaning:** A request that the operating system push a file's buffered data to the storage device before continuing. Without it, a document the app reported as saved can be lost in a power cut. It is slow, so call it at save points rather than after every small write.
**Usage:** "Add an fsync before the rename, or a power cut can leave us with a zero-byte document."
**Related:** atomic file write (write then rename), file handle (file descriptor), WAL mode (SQLite write-ahead log)
**Plain:** Computers often hold new data in fast memory for a while. This command tells them to put it on the drive now.
**Simple:** Not just dropping a letter in your outbox, but waiting until the mail carrier has actually taken it.

### file format (document format)
**Meaning:** The layout an app uses to store its documents, such as JSON text, a ZIP package or a SQLite file. Including a version number lets newer releases open old files and lets old releases say clearly that a file is too new.
**Usage:** "Bump the format version before adding layers, so older builds don't silently drop them on save."
**Related:** serialization (saving objects), import and export, data migration on update
**Plain:** It is the agreed way a program arranges information inside a saved file, so it can read it back later.
**Simple:** A recipe card with fixed spots for ingredients and steps: anyone who knows the layout can cook from it.

### package document (document bundle)
**Meaning:** On macOS, a folder that Finder shows and opens as a single document. The app can keep text, images and metadata as separate files inside and update them individually. On other systems, or after careless uploading, it appears as an ordinary folder.
**Usage:** "We'll make the project a package document so autosave only rewrites the changed asset."
**Related:** file format (document format), property list file (.plist format), Finder
**Plain:** A Mac can show a whole folder as if it were one file. The program keeps several pieces inside it.
**Simple:** A lunch box that you carry as one thing, with the sandwich and fruit stored in separate compartments inside.

### import and export
**Meaning:** Reading files made by other programs into the app's own model, and writing the app's content out in formats others understand, such as CSV, PDF or DOCX. Conversion often loses features, so the app should say what will not carry over.
**Usage:** "CSV export drops the formatting, show a warning before the user overwrites the original."
**Related:** file format (document format), export my data (data portability), serialization (saving objects)
**Plain:** Import means bringing in files from another program. Export means saving your work so another program can open it.
**Simple:** Rewriting a measured recipe from cups into grams for a friend: most of it translates, some small details may not.

### serialization (saving objects)
**Meaning:** Turning the objects of an open document into bytes or text that can be saved, and rebuilding them on load. A desktop app has to keep old files readable as its classes change, and should not use deserializers that can run code from untrusted files.
**Usage:** "I renamed a field and old projects load empty, the serializer no longer finds it."
**Related:** file format (document format), JSON settings file, data migration on update
**Plain:** The program writes down what it has in memory so it can close, and later put everything back the way it was.
**Simple:** Packing a built model into a box with labeled bags and a note, so it can be assembled the same way tomorrow.

### JSON settings file
**Meaning:** A text file in the user data folder that stores preferences as JSON, common in Electron and .NET apps. It is easy to read and edit, so the app should fill in missing keys with defaults, cope with invalid content and keep secrets out of it.
**Usage:** "A trailing comma in settings.json stops the app from starting, fall back to defaults instead."
**Related:** config file (INI, JSON, TOML settings), default settings (factory defaults), electron-store
**Plain:** A simple text file where a program writes your choices. JSON is a common, readable way of laying out that text.
**Simple:** A sticky note saying 'theme: dark, font size: 14' that the program reads every morning.

### property list file (.plist format)
**Meaning:** Apple's format for structured key-value data, stored as XML or binary. macOS apps use it for bundle metadata in Info.plist and for stored preferences. Values have types such as string, number, date, array and dictionary.
**Usage:** "The file type isn't registered because the entry is missing from Info.plist."
**Related:** NSUserDefaults (UserDefaults on Mac), package document (document bundle), code signing
**Plain:** A file Apple programs use to note facts and settings as pairs of a name and a value.
**Simple:** A luggage tag with fields like owner and phone number, which the system reads to know what it is holding.

### INI file
**Meaning:** A plain text settings format with sections in square brackets and key=value lines under them. Older and small Windows tools still use it. There is no single strict standard, so quoting, encoding and comment rules vary between parsers.
**Usage:** "The legacy tool still reads its window size from an INI file next to the exe."
**Related:** config file (INI, JSON, TOML settings), JSON settings file, Windows registry
**Plain:** An old and very simple kind of settings file: headings, and under each a list of names with values.
**Simple:** A form with sections like Display and Sound, each with lines such as volume=7 that you can change with any text editor.

### NSUserDefaults (UserDefaults on Mac)
**Meaning:** Apple's API for saving small preferences per user under keys, called UserDefaults in Swift. The system caches and writes the values for the app. It suits flags and window options, not documents, large data or passwords.
**Usage:** "Store the 'show sidebar' flag in UserDefaults, and put the token in the Keychain instead."
**Related:** property list file (.plist format), Keychain, default settings (factory defaults)
**Plain:** A built-in place on Apple computers where a program notes small choices you made, so it remembers them next time.
**Simple:** The barber's card that says 'short on the sides': handy for small preferences, useless for storing your whole photo album.

### QSettings
**Meaning:** A Qt class that reads and writes app settings by key and picks the native store: the registry on Windows, property lists on macOS and INI-style files on Linux. It can also be told to use INI files everywhere.
**Usage:** "Save the window geometry with QSettings and restore it on the next launch."
**Related:** INI file, NSUserDefaults (UserDefaults on Mac), Windows registry
**Plain:** A ready-made helper in the Qt toolkit that remembers your settings in whatever way each kind of computer prefers.
**Simple:** A travel adapter: you plug in the same device and it fits the local socket in every country.

### electron-store
**Meaning:** A small npm package for Electron that saves settings as a JSON file in the user data folder and reads them by key. It supports defaults and schema validation. It is meant for small amounts of data, not as a database.
**Usage:** "Use electron-store for the theme and recent files, and SQLite for the actual notes."
**Related:** JSON settings file, user data directory (userData), default settings (factory defaults)
**Plain:** A free add-on that lets a program remember your preferences without its developers writing that part themselves.
**Simple:** A small notebook by the door for 'lights off, heating low', not a place to keep your whole archive.

### ApplicationData (LocalSettings, LocalFolder)
**Meaning:** The Windows Runtime API that gives a packaged app its own settings container and data folders. LocalSettings holds small values and LocalFolder holds files. The data is kept apart from other apps and is normally removed when the app is uninstalled.
**Usage:** "In the MSIX build, write to ApplicationData.LocalFolder instead of the install directory."
**Related:** MSIX, user data directory (userData), known folders (SHGetKnownFolderPath)
**Plain:** Windows gives some installed apps a private drawer for their settings and files, which is cleared out when the app is removed.
**Simple:** A hotel room safe: it is yours during the stay and emptied when you check out.

### app.config (user.config)
**Meaning:** .NET Framework XML configuration files. The app's config file, deployed next to the executable, holds application-wide values, while user settings changed at run time are saved in a user.config file under the user's AppData folder.
**Usage:** "Changed settings are gone after the update, the new version looks for user.config in a different folder."
**Related:** config file (INI, JSON, TOML settings), known folders (SHGetKnownFolderPath), default settings (factory defaults)
**Plain:** Two settings files in older Windows programs: one shipped with the program for everyone, one for your own changes.
**Simple:** The printed house rules on the wall, and your personal notes in your own drawer.

### SQLite (embedded database)
**Meaning:** A database engine that runs inside the app's own process and stores everything in a single file, with no server to install. Desktop apps use it for notes, mail, libraries and history because it offers SQL, indexes and transactions that survive crashes.
**Usage:** "Move the song library from one huge JSON file into SQLite so search stays fast."
**Related:** WAL mode (SQLite write-ahead log), database is locked (SQLITE_BUSY), data migration on update
**Plain:** A small database built into a program that keeps lots of organized information in one file on your computer.
**Simple:** A card index in a single box that you can search quickly, with no librarian or separate office needed.

### WAL mode (SQLite write-ahead log)
**Meaning:** A SQLite journaling mode that appends changes to a separate -wal file before merging them into the database. Readers can keep reading while one writer writes, which keeps a desktop UI responsive during saves. It is not meant for databases on network drives.
**Usage:** "Turn on WAL mode so the list can still load while the sync writes in the background."
**Related:** SQLite (embedded database), database is locked (SQLITE_BUSY), checkpoint
**Plain:** New changes are first jotted down in a side file, so the program can still read the main data while writing.
**Simple:** A shop notes new sales on a slip pad while customers still browse the price book, and copies the slips in later.

### database is locked (SQLITE_BUSY)
**Meaning:** The SQLite error raised when a connection cannot get the lock it needs because another connection or process is using the database, typically while writing. Short transactions, a busy timeout and routing writes through one place usually fix it.
**Usage:** "We get 'database is locked' whenever a second window saves during import."
**Related:** SQLite (embedded database), WAL mode (SQLite write-ahead log), transaction
**Plain:** One part of the program tried to change the data while another was still busy with it, and gave up.
**Simple:** A single pen for the guest book: if someone holds it too long, the next guest stops waiting.

### better-sqlite3 (native SQLite module)
**Meaning:** A Node.js library that calls SQLite through native code with a synchronous API. Electron apps often use it in the main process or a utility process. It must be built for Electron's version, and long queries block whichever process runs them.
**Usage:** "That report query takes two seconds, move better-sqlite3 into a worker so menus don't freeze."
**Related:** SQLite (embedded database), MODULE_VERSION mismatch (NODE_MODULE_VERSION error), worker threads (Node.js)
**Plain:** An add-on that lets JavaScript programs use a small built-in database. It finishes each request before the program moves on.
**Simple:** A clerk who serves one request at a time at the counter: quick for small jobs, but a huge one holds up the line.

### Core Data (SwiftData on macOS)
**Meaning:** Apple's framework for managing an app's objects and saving them locally, usually into SQLite, with change tracking, relationships and undo support. SwiftData is a newer Swift-first layer for the same job. Objects belong to a context and must be used on its queue.
**Usage:** "The crash comes from passing a Core Data object to a background thread, pass its object ID instead."
**Related:** SQLite (embedded database), data migration on update, Swift concurrency (actors, Sendable)
**Plain:** A ready-made system from Apple that helps a program keep track of its information and save it on your computer.
**Simple:** An assistant who notices every change to your address book, keeps the links between entries and files it all for you.

### Entity Framework Core (local database)
**Meaning:** A .NET object-relational mapper that lets a desktop app query and save a local database, often SQLite, through C# classes. Its migrations update the database on the user's machine, so each release must handle files left by older versions.
**Usage:** "Call Migrate at startup so EF Core upgrades the user's database before the main window loads."
**Related:** SQLite (embedded database), data migration on update, LINQ
**Plain:** A tool for programs written in Microsoft's .NET that turns database records into ordinary objects the code can work with.
**Simple:** An interpreter: the program speaks in its own terms and the interpreter turns that into database language.

### IndexedDB (webview storage)
**Meaning:** The browser's built-in object database, available to pages inside Electron and Tauri windows. It is asynchronous and holds far more than localStorage, but it lives in the webview's profile, so clearing site data or changing the page's origin can make it disappear.
**Usage:** "We switched from file URLs to a custom protocol and IndexedDB looks empty, the origin changed."
**Related:** localStorage (renderer storage), reset app data (clear cache), SQLite (embedded database)
**Plain:** A storage space inside the built-in web page of some desktop programs, used to keep larger amounts of information on your computer.
**Simple:** A stockroom belonging to one shop address: move the shop to a new address and the new one starts with empty shelves.

### localStorage (renderer storage)
**Meaning:** A small, synchronous string key-value store in the webview of an Electron or Tauri window. It is tied to the page's origin, has tight size limits and can be cleared with browser data, so important documents belong in files or a database.
**Usage:** "Keeping the only copy of the user's notes in localStorage is asking for a support ticket."
**Related:** IndexedDB (webview storage), electron-store, reset app data (clear cache)
**Plain:** A tiny notepad inside a program's web page part. It is fine for small choices but not a safe home for your work.
**Simple:** Writing a phone number on a whiteboard: quick and handy, until someone wipes the board.

### full-text search (local search index)
**Meaning:** Searching the words inside notes, mail or documents on the user's machine through a prebuilt index, for example SQLite FTS5, instead of reading every file on each query. The index must be updated as content changes and can be rebuilt if it breaks.
**Usage:** "Search takes five seconds with LIKE, build an FTS5 index over the note bodies."
**Related:** SQLite (embedded database), cache invalidation, background thread (worker thread)
**Plain:** The program keeps a list of which words appear where, so it can find text almost instantly.
**Simple:** The index at the back of a cookbook: look up 'lemon' and go straight to the right pages.

### version history (document versions)
**Meaning:** Keeping earlier saved states of a document so the user can view, compare or restore them. A desktop app may store full copies or only differences, with rules for how long they are kept. macOS offers this to document-based apps through its Versions feature.
**Usage:** "Autosave overwrote their draft, good thing version history still has yesterday's copy."
**Related:** crash recovery (document recovery), backup file (.bak), undo stack
**Plain:** The program keeps older versions of your document, so you can go back if you change or delete something by mistake.
**Simple:** Photos of a puzzle taken each evening let you see how it looked on Tuesday and rebuild that state.

### crash recovery (document recovery)
**Meaning:** Saving unsaved changes to a separate recovery file or journal while the user works, then offering to restore them at the next launch after a crash. The original document stays untouched until the user saves or accepts the recovered version.
**Usage:** "On startup, check for leftover recovery files and ask whether to restore them."
**Related:** atomic file write (write then rename), session restore (reopen windows), version history (document versions)
**Plain:** If a program closes unexpectedly, it can offer you the work you hadn't saved yet when you open it again.
**Simple:** A note-taker keeps a rough copy during a meeting, so a spilled coffee on the neat copy doesn't lose the discussion.

### backup file (.bak)
**Meaning:** A copy of the previous version of a document, kept when the app saves over it, often with a .bak extension. It gives a way back after a bad save or damaged file, but it is not a real backup if it sits on the same drive.
**Usage:** "The main file won't parse, rename the .bak and you get the state from before the last save."
**Related:** atomic file write (write then rename), data corruption (damaged file), version history (document versions)
**Plain:** A spare copy of your file as it was before the last save.
**Simple:** Before repainting a sign you take a photo of it, so you can restore it if the new paint goes wrong.

### data corruption (damaged file)
**Meaning:** User data that is truncated, garbled or inconsistent, for example after a crash during writing, a failing drive or a sync conflict. An app should detect it with parsing checks or checksums, keep the damaged original and offer recovery instead of overwriting it.
**Usage:** "If the settings file is corrupt, rename it for diagnosis and start with defaults."
**Related:** atomic file write (write then rename), backup file (.bak), crash recovery (document recovery)
**Plain:** A saved file got damaged, so the program can no longer read it properly.
**Simple:** A letter that got wet: some words are smeared, and you should keep it while looking for another copy.

### cloud sync (settings and document sync)
**Meaning:** Keeping an app's settings or documents the same on several computers through an online account. The app must work offline, upload changes later and decide what happens when two machines edited the same item, without silently losing either edit.
**Usage:** "Sync overwrote the laptop's changes with an older copy, we need conflict handling."
**Related:** CRDT (conflict-free replicated data type), offline mode, Documents folder redirection (OneDrive backup)
**Plain:** Your work and settings are copied through the internet, so they appear on all your computers.
**Simple:** A family calendar on two phones: an appointment added on one shows up on the other once both are online.

### CRDT (conflict-free replicated data type)
**Meaning:** A data structure designed so that copies edited separately, even offline, can be merged automatically into the same result, without a server picking a winner. Desktop editors use CRDTs for sync and live collaboration, at the cost of extra stored history or metadata.
**Usage:** "With a CRDT for the note text, offline edits from both machines merge when they reconnect."
**Related:** cloud sync (settings and document sync), operational transformation, offline mode
**Plain:** A clever way of storing shared data so changes made on different computers can be combined without one replacing the other.
**Simple:** Two people add stickers to their own copies of a board; combining them keeps every sticker, whatever order you merge in.

### export my data (data portability)
**Meaning:** A feature that lets users take their content out of an app in a documented or widely readable format, such as JSON, CSV or Markdown, including attachments. It protects users from lock-in and can help meet privacy law requirements for data access.
**Usage:** "Add an export option that writes all notes as Markdown plus an attachments folder."
**Related:** import and export, file format (document format), GDPR
**Plain:** A button that gives you a copy of everything you made in a program, in a form other programs can read.
**Simple:** Moving out of an apartment, you get to pack all your own furniture instead of leaving it behind.

### reset app data (clear cache)
**Meaning:** A support step that deletes an app's local state, such as caches, webview storage or settings, so the app rebuilds them on the next start. It can fix stale or broken state, but may sign the user out or erase unsynced work.
**Usage:** "Before you reset the app data, make sure sync has finished or those drafts are gone."
**Related:** cache directory, user data directory (userData), data corruption (damaged file)
**Plain:** Wiping what a program has stored on your computer so it starts fresh, which can cure strange behavior.
**Simple:** Emptying a messy desk drawer to stop it jamming, after first taking out anything you can't replace.

### Documents folder redirection (OneDrive backup)
**Meaning:** A setup where the user's Documents folder points elsewhere, for example into OneDrive through its folder backup feature or to a company file server. Apps that save there may meet sync locks, files that are only online and long or unexpected paths.
**Usage:** "Their Documents is under OneDrive, so the database there gets synced while we write it."
**Related:** known folders (SHGetKnownFolderPath), cloud sync (settings and document sync), file in use error (sharing violation)
**Plain:** The folder called Documents may not be on your computer's drive in the usual place, but in a synced or shared one.
**Simple:** Your mail is forwarded to another address: the mailbox has the same name, but letters really end up somewhere else.

### file size limit (large file handling)
**Meaning:** The point where a desktop app can no longer open a file comfortably, because of memory, 32-bit address space, string size limits or the file system. Reading in chunks, memory mapping and loading only the visible part keep huge files usable.
**Usage:** "Opening a 4 GB log crashes the viewer, stream it line by line instead of reading it all."
**Related:** memory-mapped file, list virtualization (UI virtualization), memory footprint (RAM usage)
**Plain:** Very large files can be too much for a program to hold all at once, so it has to read them in pieces.
**Simple:** You don't memorize a thousand-page book to read page 500. You open it there.

### extended attributes (xattr)
**Meaning:** Extra name-value metadata that a file system stores with a file, apart from its content. macOS uses one to mark downloaded files as quarantined and Finder uses others for tags. Copying, archiving or uploading can drop them.
**Usage:** "macOS says the tool is damaged, check whether the quarantine extended attribute is still set."
**Related:** Gatekeeper, file system (desktop), file permissions (ACL, chmod)
**Plain:** Hidden notes attached to a file, such as where it came from, that are not part of what's written inside it.
**Simple:** A luggage sticker on a suitcase: it says something about the case, without being packed in it.

### network drive (mapped drive, SMB share)
**Meaning:** A folder on another computer that appears like a local drive or path, often over the SMB protocol. It is slower, can disconnect mid-save and handles locks and change notifications less reliably, so file access should run off the UI thread with clear errors.
**Usage:** "The app hangs on launch because a recent file sits on a network drive that's unreachable."
**Related:** timeout, background thread (worker thread), file watcher (FileSystemWatcher, FSEvents, inotify)
**Plain:** A folder that looks like it is on your computer but really lives on another machine, reached over the network.
**Simple:** A shelf in a neighbor's house: you can use it, but it takes longer and fails if their door is locked.
