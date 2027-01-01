# Desktop basics

Basic words every desktop developer meets.

### program (application program)
**Meaning:** Software installed or copied onto a computer that a user launches to do something, such as an editor or media player. Unlike a website, it lives on the machine and can run with the user's local permissions.
**Usage:** "Support asked which program opens the file, not which website."
**Related:** executable (.exe, binary), process (app process), web app vs desktop app
**Plain:** An app you install on your computer and start to get something done.
**Simple:** A toaster in your own kitchen, compared with ordering toast from a café each time.

### process (app process)
**Meaning:** A running instance of a program with its own memory, handles and at least one thread. One desktop app may run several processes, and closing its window does not necessarily end them.
**Usage:** "The app looks closed, but there's still a process in Task Manager holding the file."
**Related:** thread, child process (subprocess), multi-process architecture
**Plain:** A program while it is actually running. The installed file is one thing; the running copy is the process.
**Simple:** A recipe in a book is the program; someone cooking it right now in a kitchen is the process.

### child process (subprocess)
**Meaning:** A process that your app starts, such as a converter or language server. The app must handle its input, output and exit status, deal with crashes and end it on quit so it does not linger.
**Usage:** "Kill the ffmpeg child process on quit, users find orphans still eating CPU."
**Related:** process (app process), exit code (process exit status), standard streams (stdin, stdout, stderr)
**Plain:** A helper program started by another program to do one job.
**Simple:** A contractor you hire for the plumbing: you give instructions, check the result and make sure they leave.

### multi-process architecture
**Meaning:** Splitting an app into separate processes, for example interface, renderers and background workers. A crash or hang in one need not take down the others, and each can have fewer privileges, at the price of memory and message passing.
**Usage:** "Run plugins in their own process so a bad one can't crash the editor."
**Related:** process (app process), IPC overhead (serialization cost), sandbox
**Plain:** A program built as several cooperating parts that run separately, so one failing part doesn't bring down the rest.
**Simple:** A ship with sealed compartments: a leak in one doesn't sink the whole vessel.

### executable (.exe, binary)
**Meaning:** The file the operating system loads to start a program, such as an .exe on Windows, the binary inside a macOS app bundle or an ELF file on Linux. It is built for a processor architecture and is often signed.
**Usage:** "Double-clicking the exe works, but the shortcut points to the old version."
**Related:** code signing, shared library (.so, .dll, .dylib), target platform (OS and architecture)
**Plain:** The file you open to start a program.
**Simple:** The ignition key slot of a car: that one spot is where the whole machine gets started.

### native app
**Meaning:** An app built for a particular operating system using its own APIs and controls, not running inside a browser. It usually integrates closely with system features, but supporting more platforms means more platform work.
**Usage:** "A native Mac app would get the menu bar and shortcuts right without hacks."
**Related:** cross-platform app, web app vs desktop app, app framework
**Plain:** A program made specifically for your kind of computer, using its own building parts.
**Simple:** A suit tailored to one person fits well, but you need another one for someone else.

### web app vs desktop app
**Meaning:** A web app runs in the browser and updates on the server, reaching users without installation. A desktop app is installed, can use local files, hardware and offline features more freely, and needs packaging, signing and updates.
**Usage:** "Go web unless users really need offline work and direct access to the serial port."
**Related:** progressive web app (PWA, installable web app), native app, cross-platform app
**Plain:** Either you visit a program through your internet browser, or you install it on your computer.
**Simple:** Streaming a film versus owning the disc: one needs no setup, the other works without a connection.

### cross-platform app
**Meaning:** An app released for Windows, macOS and Linux from largely shared code. The team still handles differences in installers, signing, shortcuts, file locations and interface conventions on each system.
**Usage:** "It's cross-platform, but someone has to actually test the Linux package."
**Related:** single codebase (platform-specific code), target platform (OS and architecture), Electron vs Tauri
**Plain:** A program that works on several kinds of computers.
**Simple:** A board game sold in several countries: same rules, but each box needs its own language and label.

### app lifecycle
**Meaning:** The states a desktop app passes through: launch, initialization, active use, background or tray, sleep and resume, and quit. Each change is a chance to save, reconnect or release resources, and the system can end the app unexpectedly.
**Usage:** "After the laptop sleeps, our socket is dead, handle the resume event in the lifecycle."
**Related:** app startup (launch sequence), app shutdown (graceful exit), session restore (reopen windows)
**Plain:** The stages of a program's life, from opening to closing, including waiting quietly in the background.
**Simple:** A shop opens, serves, pauses for lunch and locks up, and each moment has its own small tasks.

### app startup (launch sequence)
**Meaning:** The steps between launching and a usable window: the OS loads the executable and libraries, the runtime starts, settings are read, instance checks run and the first window is created. Failures here often show as nothing happening.
**Usage:** "Log each step of startup, some users click the icon and see nothing."
**Related:** startup time (launch performance), cold start vs warm start, app lifecycle
**Plain:** Everything a program does after you open it and before you can use it.
**Simple:** A morning routine: wake up, get dressed, find the keys, and only then leave the house.

### cold start vs warm start
**Meaning:** A cold start launches an app whose files are not in the system's cache, for example right after a reboot. A warm start finds much of it still cached in memory and is noticeably faster, so measure both separately.
**Usage:** "It feels fine on relaunch, but the cold start after boot takes eight seconds."
**Related:** startup time (launch performance), app startup (launch sequence), performance budget (regression gate)
**Plain:** Opening a program for the first time since turning on the computer is often slower than opening it again.
**Simple:** The first cup of coffee waits for the machine to heat; the second comes quickly.

### app shutdown (graceful exit)
**Meaning:** Closing in an orderly way: saving or asking about unsaved work, stopping background tasks and child processes, closing files and databases, then exiting. It should also cope with logoff and system restart, where time is limited.
**Usage:** "Wait for the write to finish before exit, otherwise a graceful shutdown isn't graceful."
**Related:** app lifecycle, before-quit and will-quit, crash recovery (document recovery)
**Plain:** The program saves and tidies up before closing, and doesn't just vanish.
**Simple:** Before leaving the house you turn off the stove, shut the windows and lock the door.

### exit code (process exit status)
**Meaning:** A number a process returns when it ends, where zero conventionally means success. Installers, scripts and parent apps read it to decide what to do, and some Windows installers use special codes such as 3010 for 'restart required'.
**Usage:** "The silent install returns 3010, so our deployment script shouldn't treat it as a failure."
**Related:** child process (subprocess), installer, unhandled exception
**Plain:** A short number a program leaves behind when it closes, saying whether things went well.
**Simple:** A delivery driver's final report: 0 for delivered, another number for what went wrong.

### session (user login session)
**Meaning:** The environment of one signed-in user, with its own desktop, processes and settings, starting at login and ending at logoff. Several can exist on one machine, and Windows services run in a separate session from users' windows.
**Usage:** "The service can't show a dialog, it isn't in the user's session."
**Related:** process (app process), named mutex (single-instance mutex), background updater service
**Plain:** The time and space belonging to one person from signing in on a computer until signing out.
**Simple:** Each hotel guest has their own room from check-in to check-out, though the building is shared.

### session restore (reopen windows)
**Meaning:** Saving which windows, documents, tabs and positions were open and bringing them back after a restart. The app should tolerate missing files and disconnected monitors, and let users turn it off.
**Usage:** "Session restore puts the window off screen when the second monitor is gone."
**Related:** crash recovery (document recovery), state (app state), app lifecycle
**Plain:** The program reopens things the way you left them.
**Simple:** A bookmark that remembers not only the page but which books were lying open on your desk.

### state (app state)
**Meaning:** Everything the app currently knows that affects what it shows and does: the open document, selection, unsaved changes, connection status and settings. Some of it lives only in memory and some must be saved to survive a restart.
**Usage:** "The Save button is grayed out because the dirty flag in our state never flips."
**Related:** state management (desktop), session restore (reopen windows), serialization (saving objects)
**Plain:** What the program currently remembers about what is going on.
**Simple:** A paused chess game: where every piece stands and whose turn it is.

### state management (desktop)
**Meaning:** Organizing where application state lives, who may change it and how views learn of changes. With several windows or processes, a single owner that broadcasts updates keeps them from showing different truths.
**Usage:** "Keep the document in one store in main and push changes to both windows."
**Related:** state (app state), data binding, MVC (Model-View-Controller)
**Plain:** Keeping all parts of a program agreed on the current information.
**Simple:** One shared scoreboard that every screen copies, instead of each screen keeping its own count.

### event (UI event)
**Meaning:** A notification that something happened, such as a click, key press, window resize, file drop or timer tick. The system and toolkit queue events and deliver them to the code that handles them, usually on the UI thread.
**Usage:** "The resize event fires constantly while dragging, don't redo the layout data each time."
**Related:** event handler (event listener), event loop (main loop), event-driven programming
**Plain:** A message telling the program that something just happened, like a click.
**Simple:** A doorbell ring: it announces that someone is there and lets you decide what to do.

### event handler (event listener)
**Meaning:** A function registered to run when a particular control or object raises an event. Handlers on the UI thread should return quickly, and long-lived subscriptions should be removed, or they can keep closed windows in memory.
**Usage:** "The click fires twice because you attach the handler every time the dialog opens."
**Related:** event (UI event), callback (completion handler), memory leak
**Plain:** The piece of code that answers when something happens, such as a button being pressed.
**Simple:** The person whose job is to answer when that particular phone rings.

### event loop (main loop)
**Meaning:** The loop that waits for the next event and dispatches it to the right window or handler, over and over until the app quits. While one handler runs, no other event is processed, so long work freezes the window.
**Usage:** "Your while loop never returns to the event loop, so nothing repaints."
**Related:** event (UI event), UI thread (main thread), re-entrancy (DoEvents problem)
**Plain:** The program's endless round of waiting for something to happen and then dealing with it.
**Simple:** A doctor calls patients from the waiting room one at a time; a very long visit delays everyone.

### event-driven programming
**Meaning:** A style where code reacts to events instead of running from top to bottom. A desktop program sets up its windows and handlers, then waits in the event loop, so its logic is spread across small responses and shared state.
**Usage:** "Think event-driven: don't wait for the click in a loop, subscribe to it."
**Related:** event loop (main loop), event handler (event listener), callback (completion handler)
**Plain:** The program sits ready and acts only when you or the computer does something.
**Simple:** A shop assistant doesn't follow a fixed script; they respond to whoever walks in.

### callback (completion handler)
**Meaning:** A function you pass to an OS or framework call to be run later, for example when a file dialog closes or a download finishes. It may arrive on a different thread, so check before touching the interface.
**Usage:** "Update the UI from the completion handler only after hopping back to the main queue."
**Related:** event handler (event listener), async/await (desktop), Grand Central Dispatch (GCD, DispatchQueue)
**Plain:** Instructions you leave behind saying what to do once something is finished.
**Simple:** Leaving your number at the repair shop so they can call you when the bike is ready.

### app command (command system, action)
**Meaning:** A single named action, such as Save, that menus, shortcuts, toolbar buttons and a command palette all trigger. Its enabled state and handler live in one place, so they stay consistent. WPF ICommand and Qt QAction follow this idea.
**Usage:** "Make it a command so the menu item and the shortcut disable together."
**Related:** keyboard accelerator, command palette, Menu.buildFromTemplate (Menu and MenuItem roles)
**Plain:** One action in a program that can be started in several ways but always does the same thing.
**Simple:** A room's light controlled by the wall switch, a remote and a voice command.

### config file (INI, JSON, TOML settings)
**Meaning:** A file from which an app reads options, often in INI, JSON, TOML or YAML, and sometimes meant for users to edit. The app should validate it, report the faulty line and document where it is and which value wins.
**Usage:** "Users can override the proxy in the config file, log which path we actually loaded."
**Related:** default settings (factory defaults), JSON settings file, INI file
**Plain:** A text file holding choices that change how a program behaves.
**Simple:** The card by a thermostat listing the chosen temperatures, which anyone allowed can rewrite.

### default settings (factory defaults)
**Meaning:** The values an app uses until the user changes them. Storing only the user's changes lets a new version improve defaults without overwriting choices, and a reset option returns to them.
**Usage:** "Telemetry is off by default, and reset should keep it that way."
**Related:** config file (INI, JSON, TOML settings), reset app data (clear cache), state (app state)
**Plain:** The choices a program starts with before you change anything.
**Simple:** A new phone arrives with a standard ringtone, which stays until you pick another.

### environment variable (desktop process)
**Meaning:** A name-value setting a process inherits from whatever started it. Apps launched from a desktop icon or the macOS Dock may not see variables set in shell startup files, so tools found in the terminal can seem missing.
**Usage:** "It can't find git only when launched from the Dock, the PATH is different."
**Related:** argv handling (desktop), working directory (current directory), child process (subprocess)
**Plain:** A small setting handed to a program when it starts. How you start it can change what it receives.
**Simple:** A briefing note given to a new worker: one hired through another office may get a shorter note.

### working directory (current directory)
**Meaning:** The folder against which a process resolves relative paths. It depends on how the app was started, and may be a system folder or the user's home, so locate your own files relative to the application or a known folder.
**Usage:** "Autostart sets the working directory to System32, so our relative config path fails."
**Related:** absolute path vs relative path, app.getPath, environment variable (desktop process)
**Plain:** The folder a program considers 'here' when a file is named without a full address.
**Simple:** 'Put it on the shelf' means a different shelf depending on which room you are standing in.

### standard streams (stdin, stdout, stderr)
**Meaning:** A process's channels for input, normal output and errors. Windows GUI apps usually have no console attached, so printed messages vanish unless redirected, and apps should write logs to files. Helper processes often communicate over these streams.
**Usage:** "Your print statements go nowhere in the packaged app, write to the log file."
**Related:** child process (subprocess), pipe (named pipe, anonymous pipe), JSON-RPC (stdio helper protocol)
**Plain:** Three text lines into and out of a program: what comes in, what goes out and what went wrong.
**Simple:** A speaker talking in an empty room: the words were said, but nobody was there to hear them.

### shared library (.so, .dll, .dylib)
**Meaning:** A file of compiled code that programs load when they run: .dll on Windows, .dylib on macOS and .so on Linux. It enables reuse and plugins, but a missing or wrong version stops the app from starting or a feature from working.
**Usage:** "The app fails on a clean PC because we didn't ship that DLL."
**Related:** static linking vs dynamic linking, dependency (runtime dependency), executable (.exe, binary)
**Plain:** A separate file of ready-made functions that programs borrow while running.
**Simple:** A toolbox kept in the hallway that several apartments use; if it's gone, their repair jobs stop.

### static linking vs dynamic linking
**Meaning:** Static linking copies library code into the executable at build time, giving a self-contained but larger file that needs rebuilding for library fixes. Dynamic linking loads separate library files at run time, which can be shared and updated but must be present.
**Usage:** "Link the runtime statically so users don't need to install a redistributable."
**Related:** shared library (.so, .dll, .dylib), dependency (runtime dependency), executable (.exe, binary)
**Plain:** Either pack the borrowed code inside your program, or keep it in separate files the program fetches when running.
**Simple:** Printing a recipe's sauce instructions on the page versus writing 'see the sauce booklet'.

### dependency (runtime dependency)
**Meaning:** A library, runtime or system component that must be present on the user's computer for the app to run. The installer can bundle it, install it or require it, and clean-machine testing reveals ones developers forgot.
**Usage:** "Test the installer on a fresh VM, your dev box already has every dependency."
**Related:** shared library (.so, .dll, .dylib), runtime environment (language runtime), installer
**Plain:** Something else your program needs before it can work.
**Simple:** A lamp that needs a certain bulb: without it in the house, the lamp stays dark.

### runtime environment (language runtime)
**Meaning:** The software that executes a program written for it, such as .NET, a Java virtual machine or Node.js. A desktop app either bundles the runtime, which is larger but predictable, or relies on a compatible installed one.
**Usage:** "Publish it self-contained so users don't have to install the .NET runtime first."
**Related:** dependency (runtime dependency), GraalVM native image (Java desktop), bundle size (app download size)
**Plain:** A supporting program that some programs need in order to run at all.
**Simple:** A music record needs a record player; you either ship one with it or hope there's one at home.

### app framework
**Meaning:** A reusable structure for building desktop apps that provides the event loop, windows, controls and conventions, and calls your code at the right moments. Examples include WPF, AppKit, Qt and Electron.
**Usage:** "Pick the framework based on the platforms we must ship, not the nicest demo."
**Related:** native app, event loop (main loop), SDK (software development kit)
**Plain:** A ready-made skeleton for a program, so developers only add what makes theirs different.
**Simple:** A prebuilt house frame with walls and wiring planned, where you choose the rooms' contents.

### SDK (software development kit)
**Meaning:** The headers, libraries, tools and documentation used to build against a platform, such as the Windows SDK or the macOS SDK in Xcode. The SDK version decides which APIs you can compile against, separately from the oldest system you support.
**Usage:** "That API only exists in the newer SDK, guard it for older Windows at run time."
**Related:** minimum OS version (deployment target), API (operating system API), IDE (integrated development environment)
**Plain:** A kit of tools and instructions for making programs for a particular system.
**Simple:** A model-building set with the parts list, special tools and manual for that one model.

### API (operating system API)
**Meaning:** The functions and objects an operating system offers programs for windows, files, devices, notifications and more, such as Win32, Cocoa or the Linux system libraries. Frameworks wrap them, and some features require calling them directly.
**Usage:** "Electron doesn't expose it, we need a small native module that calls the Win32 API."
**Related:** SDK (software development kit), system call, app framework
**Plain:** API means application programming interface: the list of things a program can ask the computer's system to do for it.
**Simple:** A hotel's service menu: you request towels by the listed name, without knowing where they are stored.

### system call
**Meaning:** A request from a process to the operating system kernel to do something it cannot do directly, such as open a file or start a process. Desktop code usually reaches system calls through libraries and framework functions.
**Usage:** "Trace the system calls and you'll see which config file it's really opening."
**Related:** user mode vs kernel mode, API (operating system API), process (app process)
**Plain:** The moment a program asks the core of the operating system to do something on its behalf.
**Simple:** A library visitor can't enter the archive, so they fill in a slip and staff fetch the item.

### user mode vs kernel mode
**Meaning:** Two processor privilege levels. Apps run in user mode with restricted access, while the kernel and most drivers run in kernel mode with control of hardware and memory. A crashing app usually dies alone; a kernel fault can take down the system.
**Usage:** "We stay in user mode, a driver would be overkill and a blue screen risk."
**Related:** system call, process (app process), device driver
**Plain:** Ordinary programs have limited rights, while the heart of the system has full control.
**Simple:** Passengers stay in the cabin; only the crew in the cockpit can touch the flight controls.

### target platform (OS and architecture)
**Meaning:** The combination of operating system and processor architecture a build is made for, such as Windows x64 or macOS ARM64. It determines which binaries, native libraries and installer format the release needs.
**Usage:** "CI needs a separate job for each target platform, the native modules differ."
**Related:** x64 and ARM64 builds (processor architecture), minimum OS version (deployment target), cross-platform app
**Plain:** The kind of computer and system a particular version of a program is built for.
**Simple:** Shoes come in a style and a size: both must match the wearer.

### x64 and ARM64 builds (processor architecture)
**Meaning:** Separate versions of an app compiled for Intel and AMD 64-bit processors or for 64-bit ARM processors, found in Apple silicon Macs and some Windows PCs. Native libraries must match, and macOS can combine both in a universal binary.
**Usage:** "The ARM64 build crashes on load because one plugin only ships an x64 DLL."
**Related:** emulation (x64 on ARM, Rosetta 2, Prism), target platform (OS and architecture), universal binary
**Plain:** Computers have different kinds of processor chips, and a program is often built once for each.
**Simple:** The same book printed in two alphabets, each readable by a different group.

### 32-bit vs 64-bit app
**Meaning:** A 32-bit process has at most a few gigabytes of address space, while a 64-bit one can use far more. A process can only load DLLs and in-process plugins of its own bitness, and current macOS no longer runs 32-bit apps.
**Usage:** "The old scanner component is 32-bit, so our 64-bit app can't load it directly."
**Related:** x64 and ARM64 builds (processor architecture), shared library (.so, .dll, .dylib), memory footprint (RAM usage)
**Plain:** An older and a newer size of program. The newer one can use much more memory, and the two kinds of parts don't mix.
**Simple:** A small phone directory runs out of numbers, while a longer format has room for far more.

### emulation (x64 on ARM, Rosetta 2, Prism)
**Meaning:** Running software built for one processor on another by translating its instructions, as Rosetta 2 does on Apple silicon Macs and Prism on Windows on ARM. Most apps work but can be slower, and kernel drivers are not emulated.
**Usage:** "It runs under emulation for now, but the video export is far slower than a native build."
**Related:** x64 and ARM64 builds (processor architecture), target platform (OS and architecture), device driver
**Plain:** The computer translates a program made for a different chip so it can still run.
**Simple:** Watching a foreign film with a live interpreter: you follow it, but it takes a bit more effort.

### minimum OS version (deployment target)
**Meaning:** The oldest operating system release an app promises to run on, set in build settings and installer checks. Newer APIs must be guarded with availability or version checks, otherwise the app fails on older machines.
**Usage:** "Raising the deployment target would drop some customers, check the usage numbers first."
**Related:** SDK (software development kit), LTS release (Windows LTSC, Ubuntu LTS), target platform (OS and architecture)
**Plain:** The oldest version of a computer system on which the program is still meant to work.
**Simple:** A height marker at a ride: anything below it isn't allowed on.

### LTS release (Windows LTSC, Ubuntu LTS)
**Meaning:** An operating system edition supported for years with few feature changes, such as Windows LTSC or Ubuntu LTS. Businesses often stay on them, so desktop apps may need to run with older libraries and without recent system features.
**Usage:** "Build on the older Ubuntu LTS so the binary works with their glibc."
**Related:** minimum OS version (deployment target), dependency (runtime dependency), version fragmentation (old versions in use)
**Plain:** A long-lasting version of a computer system that gets fixes but changes little.
**Simple:** A company car model kept for years: serviced regularly, but without the newest gadgets.

### debug build vs release build
**Meaning:** A debug build keeps debugging information and extra checks and is not optimized. A release build is optimized and is what users get. Timing bugs and memory errors may appear in only one, so test the shipped build.
**Usage:** "Works in debug, crashes in release, smells like an uninitialized variable or a race."
**Related:** app.isPackaged (development vs production mode), build number, crash dump
**Plain:** One version of a program is for finding mistakes, the other is the finished one people use.
**Simple:** A rehearsal with the director stopping to check things, compared with the actual performance.

### IDE (integrated development environment)
**Meaning:** A program combining a code editor, build tools, debugger and often a visual UI designer. Desktop developers use ones such as Visual Studio, Xcode or Qt Creator.
**Usage:** "The designer in the IDE rewrites that file, don't edit it by hand."
**Related:** SDK (software development kit), build system (MSBuild), debugger
**Plain:** One program where developers write, test and fix other programs.
**Simple:** A workshop bench with the saw, drill and measuring tape all within reach.

### build system (MSBuild)
**Meaning:** The tool that turns sources, resources and project settings into the app by running compilers and other steps in order. MSBuild builds .NET and Visual Studio projects, and can run both in the IDE and on a build server.
**Usage:** "Add the resource to the project file or MSBuild won't copy it into the output."
**Related:** CMake (desktop builds), IDE (integrated development environment), continuous integration
**Plain:** A tool that follows a list of steps to turn a developer's files into a finished program.
**Simple:** An assembly line: parts go in at one end and each station does its step in turn.

### CMake (desktop builds)
**Meaning:** A cross-platform tool that reads CMakeLists.txt and generates build files for Visual Studio, Ninja, Xcode or Make. It is common for C++ desktop apps, including Qt projects, and also supports testing and packaging.
**Usage:** "Use a CMake preset so Windows and Linux developers configure the same way."
**Related:** build system (MSBuild), qmake (.pro file), dependency (runtime dependency)
**Plain:** A tool that writes the building instructions for each kind of computer from one description.
**Simple:** One master plan from which each local builder gets instructions in their own style.

### build number
**Meaning:** A number that increases with each build, distinguishing builds that share a version such as 2.4.0. Installers and updaters may compare it, and it links a crash report to the exact binary and source.
**Usage:** "Which build number are you on? The fix went in after the beta was cut."
**Related:** semantic versioning (app version number), release (new version), debug symbols
**Plain:** A counter that tells apart two copies of a program that carry the same version name.
**Simple:** Two print runs of one book edition, each stamped with its own batch number.

### semantic versioning (app version number)
**Meaning:** A version scheme of major.minor.patch, where the parts signal breaking changes, new compatible features and fixes. Apps show it in the About box, and updaters must compare it numerically, since 1.10 is newer than 1.9.
**Usage:** "The updater compares versions as text, so it thinks 1.9 beats 1.10."
**Related:** build number, release (new version), changelog (release notes)
**Plain:** A three-part version number that hints at how big the change is.
**Simple:** A building address with block, floor and door: the first number signals the biggest difference.

### resource (embedded resource)
**Meaning:** Data such as icons, images, strings or dialog layouts packed into an executable or library and loaded by name or ID at run time. It travels with the binary, so changing it means shipping a new build.
**Usage:** "Embed the default template as a resource so nobody can delete it by accident."
**Related:** asset (bundled asset), Qt resource system (.qrc), string table (localized strings file)
**Plain:** Pictures, words and other bits stored inside the program file itself.
**Simple:** A toy with its sound recording built in: nothing separate to lose.

### asset (bundled asset)
**Meaning:** A non-code file such as an image, font or sound shipped with the app, either beside the executable or inside its package. The app should resolve its path from the installation, and check that its license allows redistribution.
**Usage:** "The fonts aren't in the packaged app, add the assets folder to the build config."
**Related:** resource (embedded resource), process.resourcesPath (extraResources), bundle size (app download size)
**Plain:** An extra file, such as a picture or sound, that comes with a program.
**Simple:** The photos and music packed along with a slideshow so it plays anywhere.

### localization (l10n, translated UI)
**Meaning:** Adapting a desktop app to a language and region: translated menus and messages, local date and number formats, suitable shortcuts and layouts that fit longer text. The installer and system dialogs' language matter too.
**Usage:** "The German strings overflow the dialog, widen it before the localization release."
**Related:** internationalization (i18n, desktop), string table (localized strings file), pseudo-localization
**Plain:** Making a program feel at home in another language and country.
**Simple:** A restaurant menu abroad changes the words, the currency and the way prices are written.

### internationalization (i18n, desktop)
**Meaning:** Designing the app so it can be localized without code changes: text kept in resources, flexible layouts, locale-aware formatting, plural rules and full Unicode support.
**Usage:** "Don't build sentences from fragments, that breaks i18n for other languages."
**Related:** localization (l10n, translated UI), string table (localized strings file), right-to-left layout (RTL mirroring)
**Plain:** Preparing a program ahead of time so translating it later is easy. The short form i18n stands for the 18 letters between i and n.
**Simple:** Building a house with standard sockets and swappable signs before knowing who will move in.

### string table (localized strings file)
**Meaning:** A file or resource mapping keys to interface texts, one per language, such as .resx files, Apple string catalogs or Qt .ts files. The app loads the matching set and falls back to a default when a text is missing.
**Usage:** "Add the key to the string table, don't hard-code the label in the view."
**Related:** localization (l10n, translated UI), Qt Linguist (tr(), .ts files), resource (embedded resource)
**Plain:** A list of all the words a program shows, kept separately for each language.
**Simple:** Numbered phrase cards: pick the deck in your language and card 12 still means 'Save'.

### right-to-left layout (RTL mirroring)
**Meaning:** Displaying the interface mirrored for languages such as Arabic and Hebrew: menus, sidebars, alignment and directional icons flip, while numbers, media controls and some content keep their direction. Toolkits help but custom drawing needs attention.
**Usage:** "In RTL the back arrow has to point right, our custom icon doesn't flip."
**Related:** localization (l10n, translated UI), internationalization (i18n, desktop), bidirectional text
**Plain:** For languages read from right to left, the whole screen arrangement is flipped to match.
**Simple:** A comic read from right to left needs its panels in the opposite order, not just new words.

### pseudo-localization
**Meaning:** A test language made by altering the original text, for example adding accents, padding and brackets. It exposes clipped labels, hard-coded strings and encoding problems before any real translation exists.
**Usage:** "Run the pseudo-locale, anything still in plain English is hard-coded."
**Related:** internationalization (i18n, desktop), localization (l10n, translated UI), string table (localized strings file)
**Plain:** Fake translated text used to check that a program is ready for other languages.
**Simple:** Trying on a coat over a thick sweater to see whether there is room for bulkier days.

### Unicode (UTF-8 and UTF-16 on desktop)
**Meaning:** The standard giving characters code numbers, stored as UTF-8 or UTF-16. Windows APIs, .NET and Qt strings use UTF-16, while files are mostly UTF-8, so conversions at boundaries must be explicit or names and text get garbled.
**Usage:** "Call the wide Win32 functions, or file names with emoji will break."
**Related:** code page (legacy Windows encoding), line endings (CRLF, LF), internationalization (i18n, desktop)
**Plain:** A worldwide numbering of letters and symbols, so text in any language can be stored and shown.
**Simple:** A shared catalog number for every symbol, which can be written down in a short or a long notation.

### code page (legacy Windows encoding)
**Meaning:** A table mapping bytes to characters for a region or language, such as Windows-1252. Files or APIs using the wrong code page show garbled letters, so apps should prefer Unicode and detect or ask for the encoding of old files.
**Usage:** "The accented names turn into junk because the CSV was saved in the old code page."
**Related:** Unicode (UTF-8 and UTF-16 on desktop), import and export, mojibake
**Plain:** An older, regional way of turning stored numbers into letters. Reading with the wrong one gives nonsense characters.
**Simple:** A secret code book: use the edition from another country and the message comes out scrambled.

### line endings (CRLF, LF)
**Meaning:** The characters that mark the end of a text line: carriage return plus line feed (CRLF) on Windows, line feed (LF) on Linux and macOS. Editors and importers should accept both and preserve a file's existing style on save.
**Usage:** "Saving the file flipped every LF to CRLF and now the diff shows all lines changed."
**Related:** Unicode (UTF-8 and UTF-16 on desktop), code page (legacy Windows encoding), version control
**Plain:** Computers mark 'new line' with invisible characters, and Windows does it differently from Mac and Linux.
**Simple:** Two people end telegrams differently, one writing 'STOP' and one 'END OF LINE'; a good reader accepts both.

### MVC (Model-View-Controller)
**Meaning:** A pattern that splits an interface into a model holding data and rules, views displaying it and controllers turning user input into changes. Cocoa is built around a variant where controllers mediate between model and view.
**Usage:** "The view controller is doing file parsing, move that into the model."
**Related:** MVVM, data binding, state management (desktop)
**Plain:** A way of organizing a program into three parts: the information, what you see, and what reacts to your actions.
**Simple:** A sports match has the score itself, the scoreboard showing it and the official who records each goal.

### MVVM (Model-View-ViewModel)
**Meaning:** A way to structure desktop apps in which the window (view) binds its controls to a view model, which exposes data and commands taken from the model. It is the usual pattern in WPF and WinUI, where data binding keeps screen and view model in step.
**Usage:** "There's almost no code-behind in this window, it's proper MVVM, so we can test the view model on its own."
**Related:** view model (ViewModel class), data binding, MVP (Model-View-Presenter), data model (app model layer)
**Plain:** MVVM splits an app into the screen, the data, and a go-between that prepares the data for the screen. The screen updates itself when the go-between changes.
**Simple:** A scoreboard wired to the referee's tablet. The referee changes the tablet, and the board shows it without anyone painting numbers.

### MVP (Model-View-Presenter)
**Meaning:** A desktop app pattern where a presenter handles the events of a deliberately passive view and sets what it shows through an interface. It suits WinForms, where data binding is limited and logic otherwise piles up in form event handlers.
**Usage:** "Pull the logic out of the button click handler into a presenter, then we can test it with a fake view."
**Related:** MVVM (Model-View-ViewModel), code-behind, mock (fake file system, fake dialog), data model (app model layer)
**Plain:** The screen only shows things and reports clicks. A separate part, the presenter, decides what happens and tells the screen what to display.
**Simple:** A puppet and its puppeteer. The puppet is what you see, and every move it makes is decided by the person holding the strings.

### view model (ViewModel class)
**Meaning:** A class that holds the state of one window or panel, such as the selected file and whether Save is allowed, and exposes commands for its buttons. It announces property changes and refers to no UI controls, so it can be tested without opening a window.
**Usage:** "Add an IsBusy property to the view model and bind the spinner to it."
**Related:** MVVM (Model-View-ViewModel), data binding, INotifyPropertyChanged, command
**Plain:** A view model is the part of the program that remembers what a screen should show and what its buttons do. It doesn't draw anything itself.
**Simple:** The notes a waiter carries for one table: what was ordered and what is still open, written down apart from the table itself.

### data model (app model layer)
**Meaning:** The classes that represent what the app works on, such as documents, projects or customer records, together with their rules. They know nothing about windows, so the same model can be saved to disk, shown in several views and changed by undo or scripts.
**Usage:** "The track list belongs in the data model, not inside the list control."
**Related:** MVVM (Model-View-ViewModel), serialization, undo and redo (undo stack, command pattern), persistence
**Plain:** The data model is the app's own picture of your stuff, such as a playlist or an invoice. It exists even when no window shows it.
**Simple:** A recipe stays the same recipe whether you read it on a card, on your phone or hear it read aloud.

### declarative UI
**Meaning:** Building a desktop interface by stating what it should look like for the current data, as with XAML bindings, SwiftUI, QML or React in Electron. The framework works out which controls to create or change when the data changes.
**Usage:** "With declarative UI you don't hide the button by hand, you just say it is visible only when a file is open."
**Related:** imperative UI, data binding, XAML, SwiftUI
**Plain:** You describe how the screen should look, and the toolkit does the work of getting it there and keeping it up to date.
**Simple:** Setting a thermostat to 20 degrees instead of switching the heater on and off yourself all day.

### imperative UI
**Meaning:** Building an interface by creating widgets in code and changing them step by step, such as adding a row or disabling a button when something happens. Classic Win32, WinForms and Qt Widgets code often works this way, and the programmer must keep the screen matching the data.
**Usage:** "The old dialog is imperative UI, and half the bugs are places where we forgot to re-enable a button."
**Related:** declarative UI, event handler, WinForms, Qt Widgets
**Plain:** The programmer gives the computer one instruction after another for each change on screen. Forget one and the screen shows something out of date.
**Simple:** Rearranging furniture by telling helpers each move: lift the chair, turn it, put it by the window.

### retained mode vs immediate mode GUI
**Meaning:** In a retained mode GUI the framework keeps a tree of widgets and redraws them as needed, as WPF, Qt and GTK do. In an immediate mode GUI, such as Dear ImGui, the app describes the whole interface again every frame and reads input from those same calls.
**Usage:** "For the debug overlay immediate mode is perfect, but the main app needs retained mode for accessibility and text input."
**Related:** widget tree, Dear ImGui, paint event (repaint, OnPaint), render loop
**Plain:** One approach builds the screen once and remembers all its parts. The other draws everything from scratch many times a second.
**Simple:** A magnetic board where pieces stay until you move them, compared with a whiteboard that is wiped and redrawn over and over.

### dependency injection (DI container in desktop apps)
**Meaning:** Handing windows and view models the services they need, such as settings, file access or dialogs, through their constructors, usually from a container set up at app start. In desktop apps this also lets tests replace real dialogs and disk access with fakes.
**Usage:** "Register a dialog service in the DI container so the view model never opens a message box directly."
**Related:** view model (ViewModel class), service, mock (fake file system, fake dialog), composition root
**Plain:** Parts of the app don't build their own helpers. They receive them from one central setup, which makes helpers easy to swap.
**Simple:** A stage actor gets the props handed to them instead of shopping for them, so rehearsal can use a rubber sword.

### add-in (add-on, extension module)
**Meaning:** A separately installed module that adds features to a desktop application, such as a toolbar in a spreadsheet or a filter in an image editor. The host app loads it and offers it a defined interface.
**Usage:** "The crash only happens with the PDF add-in enabled, so ask the user to start without add-ins."
**Related:** plugin host (extension host), extension API (plugin API), safe mode
**Plain:** An add-in is an extra piece you install into a program to give it a new ability.
**Simple:** Screwing a new attachment onto a power drill: the drill stays the same but can now sand as well.

### plugin host (extension host)
**Meaning:** The part of an application that finds, loads, runs and unloads plugins. Some apps run it as a separate process, so a slow or crashing plugin doesn't freeze or take down the main window.
**Usage:** "The extension host is pegging a CPU core, so one of the extensions must be stuck in a loop."
**Related:** add-in (add-on, extension module), extension API (plugin API), process isolation, sandbox
**Plain:** It is the caretaker for a program's add-ons. It starts them, keeps an eye on them and can keep their problems away from the rest of the app.
**Simple:** A market hall manager who assigns stalls to traders, and can close one noisy stall while the market stays open.

### extension API (plugin API)
**Meaning:** The functions, events and data types a host application offers to plugins and promises to keep stable across versions. Anything not in it counts as internal and may change, which is why plugins that reach past it tend to break after updates.
**Usage:** "We can't rename that method, it's part of the public extension API and third-party plugins call it."
**Related:** plugin host (extension host), backward compatibility, semantic versioning, deprecation
**Plain:** An API (application programming interface) for extensions is the official list of things an add-on may ask the program to do.
**Simple:** The wall socket in your house: any maker can build a lamp for it, as long as the socket's shape doesn't change.

### macro (recorded macro)
**Meaning:** A saved sequence of actions in a desktop app that can be replayed with one command, either recorded while the user works or written as a script. In office programs such as Excel, macros are real code (VBA), so files containing them can carry malware.
**Usage:** "I recorded a macro that formats the monthly report, now it takes one click."
**Related:** scripting support (embedded scripting, Lua, Python), VBA, automation, keyboard shortcut
**Plain:** A macro records steps you do often so the program can repeat them for you. Only run macros from people you trust.
**Simple:** A speed dial button: one press carries out the whole string of presses you saved earlier.

### scripting support (embedded scripting, Lua, Python)
**Meaning:** Building a script interpreter such as Lua or Python into an app and exposing its objects, so users can automate tasks and add commands without compiling anything. The exposed script interface has to be documented, limited and kept compatible.
**Usage:** "Expose the layer list to Python and users can write their own batch export."
**Related:** macro (recorded macro), extension API (plugin API), embedded interpreter, sandbox
**Plain:** The program lets you write small instructions that tell it what to do, so boring work can run by itself.
**Simple:** A music box that also accepts your own punched paper strips, so it can play tunes the maker never included.

### feature flag (remote config)
**Meaning:** A switch read at runtime, often from a server, that turns a feature on or off in installed desktop apps without shipping a new build. The app needs a sensible default for when it is offline or the fetch fails, since old versions stay in use for long periods.
**Usage:** "Keep the new sync engine behind a feature flag and enable it for beta users first."
**Related:** staged rollout, A/B test, kill switch, auto-update
**Plain:** A feature flag lets the makers switch a feature on or off after you installed the app, without you downloading anything.
**Simple:** Theater lighting wired to a control desk: the lamps are already hanging, and someone decides later which ones light up.

### telemetry (usage analytics)
**Meaning:** Data an installed app sends back about how it is used and where it fails, such as feature counts, startup time and crash rates. Desktop users expect clear consent, an off switch and no file names, document content or other personal data.
**Usage:** "Telemetry shows almost nobody opens that panel, so let's hide it by default."
**Related:** crash reporting, opt-in consent, logging (app log file), anonymization
**Plain:** Telemetry is the app telling its makers, ideally only with your permission, which parts get used and what breaks.
**Simple:** A car workshop reading the trip counter: it shows how the car was driven, not who sat in it or what they talked about.

### logging (app log file)
**Meaning:** Writing timestamped events and errors to a file in the user's app data folder, so problems on a machine you can't see can be reconstructed. Desktop logs need rotation to limit size, and must not contain passwords, tokens or private content.
**Usage:** "Ask the user to attach the log file, it's under Help, Open log folder."
**Related:** log rotation, log level, crash dump, bug report template (steps to reproduce)
**Plain:** The app keeps a diary of what it did. When something goes wrong, support can read back what happened just before.
**Simple:** A ship's logbook: short dated entries that let someone work out later what led to the trouble.

### error handling (desktop errors)
**Meaning:** Catching failures a desktop app should expect, such as a locked file, a full disk or an unplugged drive, and turning them into a message, retry or fallback. A global handler for the rest should log the error and protect unsaved work.
**Usage:** "Saving to a network share can fail at any moment, so keep the document in memory and offer a retry."
**Related:** exception, error message (error dialog text), crash reporting, autosave
**Plain:** The program plans for things going wrong and reacts calmly instead of closing and losing your work.
**Simple:** When a printer runs out of paper it pauses and asks for more, and doesn't throw away the rest of the job.

### error message (error dialog text)
**Meaning:** The text an app shows when an action fails. A good one says what happened in the user's terms, why if known, and what to do next, with technical details tucked behind an expander or copy button.
**Usage:** "'Error 0x80070005' means nothing to users, say that we can't write to this folder and offer another one."
**Related:** error handling (desktop errors), modal dialog, info bar (banner, InfoBar), logging (app log file)
**Plain:** It is the note a program shows when something didn't work. It should tell you what went wrong and how to get further.
**Simple:** A road sign saying "bridge closed, detour to the left" helps more than one that only says "stop".

### offline-first app
**Meaning:** An app designed to do its work against data stored on the device, treating the network as optional. Changes are saved locally at once and queued for syncing when a connection returns, which means conflicts must be handled.
**Usage:** "It's offline-first, so saving never waits for the server."
**Related:** local-first software, data synchronization, conflict resolution, local database
**Plain:** The app works fully without internet. When you're back online, it sends your changes along.
**Simple:** Writing postcards on a train with no signal: you keep writing and drop them in a mailbox when you arrive.

### local-first software
**Meaning:** Software in which the user's device holds the primary copy of the data and servers only help with sync, sharing and backup. The app keeps working, and the files stay yours, even if the vendor's service goes away. CRDTs are often used to merge edits.
**Usage:** "We want local-first, so if our sync service shuts down, people still have all their notes."
**Related:** offline-first app, CRDT, data synchronization, data ownership
**Plain:** Your data lives on your own computer first. The online part is only a helper for sharing it between devices.
**Simple:** A paper diary you keep at home and photocopy for a friend, compared with a diary that only exists in someone else's safe.

### thick client vs thin client
**Meaning:** A thick (or fat) client is an installed app that does much of the processing and stores data on the PC. A thin client mostly displays what a server computes and sends input back, so it is easy to update but depends on the connection.
**Usage:** "The video editor has to be a thick client, but the admin tool can stay thin."
**Related:** client-server desktop app, web app, remote desktop, offline-first app
**Plain:** Either your computer does most of the work itself, or it mainly shows results that a distant computer worked out.
**Simple:** Cooking a meal in your own kitchen compared with ordering delivery, where your table only holds the finished dish.

### client-server desktop app
**Meaning:** An installed program that provides the interface and talks over the network to a shared server or database. Because users update at different times, the server has to accept older client versions or force an update, and logic that protects data belongs on the server.
**Usage:** "It's a client-server desktop app, so don't ship the database password in the client, go through the API."
**Related:** thick client vs thin client, API, backward compatibility, embedded secrets (API key in app)
**Plain:** The program on your computer is the front counter, and the shared information lives on a central computer that everyone connects to.
**Simple:** Several cash registers in one shop, all looking up prices and stock in the same central system.

### localhost (loopback, 127.0.0.1)
**Meaning:** The network address that means this same computer. Desktop apps use it to talk to a bundled helper process or local server, or to receive a sign-in redirect. Other programs on the machine can reach it too, so such ports still need authentication.
**Usage:** "The UI talks to the Python backend over localhost on a random port."
**Related:** port already in use (EADDRINUSE), inter-process communication, OAuth in desktop apps (loopback redirect, PKCE), named pipe
**Plain:** Localhost is a computer's name for itself. Messages sent there never leave the machine.
**Simple:** Leaving a note on your own desk: it uses the same paper as a letter but never goes out of the room.

### port already in use (EADDRINUSE)
**Meaning:** The error a desktop app gets when its local server or helper tries to listen on a port another process already holds, often a leftover or second instance of the app itself. Letting the system pick a free port avoids it.
**Usage:** "The backend didn't start, port already in use, probably the old process never exited."
**Related:** localhost (loopback, 127.0.0.1), single instance, zombie process, ephemeral port
**Plain:** Two programs want the same numbered door on your computer, and only one can have it.
**Simple:** Two shops can't share one house number for their mail, so the second one has to take another.

### system requirements
**Meaning:** The published minimum and recommended operating system version, processor type, memory, graphics and disk space needed to run an app. Installers often check some of them, and they define what support will and will not handle.
**Usage:** "Raising the minimum to Windows 11 changes the system requirements, so put it in the release notes."
**Related:** test matrix (OS version matrix), end of support (Windows 10 end of life), installer, CPU architecture
**Plain:** A list of what your computer needs to run the program. If it has less, the app may be slow or not start at all.
**Simple:** The sign at a ride saying how tall you must be: check it before you get in line.

### about dialog (version info)
**Meaning:** A small window, usually under Help or the app menu on macOS, showing the app's name, version, build number, license details and third-party notices. Support asks for it first, so a copy button for the details is useful.
**Usage:** "Open the about dialog and paste me the exact build number."
**Related:** version number, build number, open source license compliance (third-party notices), bug report template (steps to reproduce)
**Plain:** The box that tells you which version of a program you have. People helping you with a problem often ask for it.
**Simple:** The label inside a jacket: size, maker and care details, looked up only when someone needs them.

### end of support (Windows 10 end of life)
**Meaning:** The date after which a system or product gets no regular fixes, including security updates. Windows 10 reached it in October 2025, though enrolled PCs can still get extended security updates for a limited time. App makers then decide how long to keep building and testing for the old system.
**Usage:** "Windows 10 is past end of support, so we'll keep it working for now but stop treating it as a target."
**Related:** system requirements, test matrix (OS version matrix), extended security updates, deprecation
**Plain:** The maker stops repairing an old version. It still runs, but newly found security holes normally stay open.
**Simple:** A car model for which the factory no longer sends out recall repairs: you can drive it, but faults are on you.

### dogfooding
**Meaning:** A desktop team using its own daily or beta builds for real work before customers get them. Problems with installing, updating, data migration and everyday annoyances show up early, though developer machines don't cover what ordinary users have.
**Usage:** "We've been dogfooding the new updater for a week and it broke on two laptops, good that we caught it."
**Related:** beta tester (beta program), nightly build, clean machine test (fresh VM), release channel
**Plain:** The makers use their own product every day, so they feel its problems before you do.
**Simple:** A chef eating from their own menu all week notices the dish that gets boring or arrives cold.

### daemon (background process)
**Meaning:** A program without a window that keeps running to do work for a desktop app, such as syncing files or watching folders. It is started at login or by the system (launchd on macOS, systemd on Linux), and Windows calls the system-wide kind a service.
**Usage:** "Closing the window doesn't stop syncing, the daemon keeps running."
**Related:** Windows service, launch agent, systemd, inter-process communication
**Plain:** A daemon is a helper program that works quietly in the background, with nothing to see on screen.
**Simple:** A fridge keeps cooling day and night while nobody looks at it or presses anything.

### legacy app modernization
**Meaning:** Moving an old desktop application, for example one built with WinForms or MFC, to newer runtimes and UI technology while it stays in use. It is usually done step by step, by separating logic from the screens and replacing one part at a time.
**Usage:** "Don't rewrite the whole MFC app, start the modernization by moving the business logic into a library."
**Related:** rewrite, refactoring, XAML Islands, technical debt
**Plain:** Bringing an old but still needed program up to date, piece by piece, without taking it away from its users.
**Simple:** Renovating a house one room at a time while the family keeps living in it.

### platform conventions (OS look and behavior rules)
**Meaning:** The habits users expect on a given system, such as where the menu bar sits, the order of OK and Cancel, Command versus Ctrl shortcuts and what closing a window does. Cross-platform apps need to adapt these per OS.
**Usage:** "On macOS the app should stay open after the last window closes, that's the platform convention."
**Related:** human interface guidelines (Apple HIG), cross-platform, keyboard shortcut, native look and feel
**Plain:** Each computer system has its own usual way of doing things, and a program feels odd if it ignores it.
**Simple:** Driving on the other side of the road in another country: the car is similar, but you follow the local rule.

### human interface guidelines (Apple HIG)
**Meaning:** Apple's published design guidance for its platforms. For Mac apps it covers the menu bar, window behavior, toolbars, shortcuts, controls and accessibility, and following it makes an app behave like the rest of the system.
**Usage:** "The HIG says Settings belongs in the app menu with Command-Comma, not in a toolbar button."
**Related:** platform conventions (OS look and behavior rules), GNOME HIG (GNOME Human Interface Guidelines), Fluent Design System, app review
**Plain:** A rulebook from Apple about how apps should look and act, so that different programs feel familiar.
**Simple:** A style guide for a street of shop signs: each shop is different, yet you always know where to find the door.

### Fluent Design System
**Meaning:** Microsoft's design language for its products, covering layout, typography, color, motion, icons and materials such as Mica and Acrylic. On Windows it is what WinUI controls and the Windows 11 look follow.
**Usage:** "Switching to WinUI controls gets us most of the Fluent look without custom styling."
**Related:** WinUI, Mica, Acrylic, design tokens (color and spacing variables)
**Plain:** Microsoft's set of style rules and ready-made parts that make Windows programs look alike and modern.
**Simple:** A furniture range where the chairs, tables and shelves share the same wood and handles, so any mix fits together.
