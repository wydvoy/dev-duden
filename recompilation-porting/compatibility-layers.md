# Compatibility Layers

The parts of Wine, Proton and related tools that let programs run on systems they were not built for.

### wineserver (Wine server)
**Meaning:** The background process in Wine that manages state shared between Windows processes, such as handles, synchronisation objects, windows and the registry. Every call that needs it costs a round trip, which is why faster synchronisation paths bypass it.
**Usage:** "One core sits at 100 percent in the wineserver, so check whether fast sync is active."
**Related:** Wine, ntsync, esync and fsync, Wine prefix
**Plain:** A helper program inside Wine that keeps track of everything several Windows programs share.
**Simple:** A single caretaker holding every key in the building: reliable, but there is a queue at the door.

### esync and fsync (eventfd sync, futex sync)
**Meaning:** Two out-of-tree Wine patch sets, long used by Proton, that implement Windows synchronisation objects with Linux eventfds or futexes instead of wineserver calls. They speed up heavily threaded games but do not match every Windows edge case, which the newer ntsync driver aims to do.
**Usage:** "Turn off fsync for this title and see whether the deadlock goes away."
**Related:** ntsync, wineserver, Proton
**Plain:** Two shortcuts that let Windows games on Linux coordinate their parallel tasks faster.
**Simple:** Colleagues agreeing by hand signals instead of sending every question through the office manager.

### ntsync (NT synchronization driver, /dev/ntsync)
**Meaning:** A Linux kernel driver, usable since kernel 6.14, that provides Windows NT synchronisation primitives such as mutexes, semaphores and events directly. Wine 11 uses it when available, which gives correct behaviour with far fewer wineserver round trips.
**Usage:** "Load the ntsync module before benchmarking, or Wine falls back to the slower path."
**Related:** esync and fsync, wineserver, Wine, Proton
**Plain:** A part of Linux that copies the Windows way of making parallel tasks wait for each other.
**Simple:** Installing the same traffic lights as in the neighbouring country so its drivers need no translation.

### WoW64 (Windows 32-bit on Windows 64-bit)
**Meaning:** The Windows subsystem that runs 32-bit programs on 64-bit Windows, with separate system folders and registry views. Wine's newer WoW64 mode does the same without 32-bit Unix libraries and has been fully supported since Wine 11.
**Usage:** "The installer writes to the WoW64 registry view, so the 64-bit tool never sees the key."
**Related:** Wine, thunk, 32-to-64-bit porting, word size differences
**Plain:** The part of Windows that lets older 32-bit programs run on today's 64-bit systems.
**Simple:** An adapter plate that lets old narrow-gauge wagons ride on modern wide tracks.

### DLL override (WINEDLLOVERRIDES, native and builtin DLLs)
**Meaning:** A Wine setting that decides per DLL whether the program loads Wine's builtin version or a native Windows file, for instance one shipped by a mod. A wrong choice causes missing features or crashes that look like game bugs.
**Usage:** "The mod needs a DLL override for dinput8, otherwise Wine loads its own copy."
**Related:** Wine, Wine prefix, Winetricks, dynamic linking
**Plain:** A setting that chooses which of two versions of a program part is used.
**Simple:** Telling the kitchen to use the sauce you brought instead of the house sauce.

### Winelib (Wine library)
**Meaning:** A Wine development toolkit for compiling Windows source code against Wine's headers and libraries, producing a program that can mix Win32 calls with native Unix APIs. It can be a halfway step in a port, but the result still depends on Wine.
**Usage:** "Build the plugin bridge with Winelib so it can call both Win32 and native Linux audio."
**Related:** Wine, Win32-to-POSIX mapping, source port, MinGW-w64
**Plain:** Tools for building Windows program code so that it works more closely with Linux.
**Simple:** Renovating a house room by room while still living in it.

### Winetricks (Wine helper script)
**Meaning:** A community script that installs redistributable runtimes, fonts and settings into a Wine prefix. It solves many missing-library errors, but stacking fixes at random makes a prefix hard to reproduce.
**Usage:** "Start with a clean prefix and add one Winetricks component at a time."
**Related:** Wine prefix, DLL override, Wine, Proton
**Plain:** A script that adds missing Windows parts to Wine so that more programs work.
**Simple:** A handyman's box of spare fuses: useful, as long as you note which one you changed.

### CrossOver (CodeWeavers CrossOver)
**Meaning:** A commercial product by CodeWeavers, based on Wine, that runs Windows applications and games on macOS and Linux with managed bottles and support. The company also contributes much of its work to Wine and to Valve's Proton.
**Usage:** "It works in CrossOver on the Mac, so the missing piece is probably in our plain Wine setup."
**Related:** Wine, D3DMetal, Proton, Wine prefix
**Plain:** A paid, easier version of Wine for running Windows programs on a Mac or Linux.
**Simple:** Hiring a tour guide in a country you could also explore alone with a phrase book.

### GE-Proton (GloriousEggroll Proton)
**Meaning:** A community build of Proton that adds newer components, media codec handling and game-specific fixes ahead of Valve's releases. It is handy for players and for diagnosis, but a game should be verified against the official Proton version.
**Usage:** "If GE-Proton plays the intro video, we have a codec problem, not a rendering problem."
**Related:** Proton, ProtonDB, DXVK, Wine
**Plain:** A version of Proton maintained by volunteers that contains extra fixes for certain games.
**Simple:** A fan-edited walking map with shortcuts the official one doesn't show yet.

### ProtonDB (Proton compatibility reports)
**Meaning:** A community website that collects player reports on how well Windows games run on Linux through Proton. The reports help find workarounds and affected hardware, but they are not a substitute for testing and are separate from Valve's Verified rating.
**Usage:** "ProtonDB reports crashes only on one GPU vendor, so start with that driver."
**Related:** Proton, GE-Proton, Steam Deck Verified, compatibility matrix
**Plain:** A website where players tell each other how well Windows games run on Linux.
**Simple:** Hikers' notes in a mountain hut about which path is currently washed out.

### Steam Linux Runtime (pressure-vessel, Steam container runtime)
**Meaning:** A set of fixed Linux library versions that Steam uses to run native games and Proton in a container, set up by the tool pressure-vessel. Developers build against one stable environment, while graphics drivers still come from the host.
**Usage:** "Build inside the Steam Linux Runtime SDK so the binary doesn't pick up your distro's glibc."
**Related:** Proton, SteamOS, sysroot, container
**Plain:** Steam supplies the same basic Linux parts on every computer so games find what they expect.
**Simple:** A touring band that brings its own sound desk to every venue and borrows only the electricity.

### anti-cheat support under Proton (EAC and BattlEye on Linux)
**Meaning:** Easy Anti-Cheat and BattlEye can run under Proton, but each game's developer has to enable it. Kernel-level components are not supported, so an otherwise working game may still be locked out of its online mode.
**Usage:** "The game runs perfectly on Deck; only anti-cheat support under Proton was never enabled."
**Related:** Proton, kernel-level anti-cheat, Steam Deck Verified, SteamOS
**Plain:** Some online games refuse Linux players until the studio switches on support in its cheat protection.
**Simple:** You have a valid ticket, but the bouncer has no instructions for your kind of passport.

### shader pre-caching (Steam shader pre-caching)
**Meaning:** Delivering or compiling the shaders a game will need before it starts, using pipeline data recorded from other systems. On Steam for Linux it reduces the stutter that arises when a translation layer compiles pipelines during play.
**Usage:** "The first run stutters because shader pre-caching was disabled on that machine."
**Related:** shader cache, DXVK, pipeline cache, stutter
**Plain:** The computer prepares graphics programs before the game starts so that it does not pause during play.
**Simple:** Chopping all the vegetables before the guests arrive instead of while they wait.

### Game Porting Toolkit (GPTK)
**Meaning:** Apple's collection of tools for bringing Windows games to its platforms. It includes an evaluation environment that runs an unmodified Windows build on a Mac to estimate the effort, plus shader conversion tools and sample code for the native port.
**Usage:** "Run the Windows build in the Game Porting Toolkit first; then we know which features are missing."
**Related:** D3DMetal, Metal Shader Converter, Wine, native PC port
**Plain:** Apple's tools for checking and moving Windows games to the Mac, iPhone and iPad.
**Simple:** Trying on the suit in the shop before the tailor cuts the final one.

### D3DMetal (Direct3D to Metal translation)
**Meaning:** Apple's translation layer in the Game Porting Toolkit that maps Direct3D 11 and 12 calls to Metal. It is mainly for evaluating Windows games on a Mac and is also used by products such as CrossOver.
**Usage:** "The black shadows appear only with D3DMetal, so capture the frame and compare the depth state."
**Related:** Game Porting Toolkit, DXMT, MoltenVK, API translation layer
**Plain:** Apple's translator between the graphics language of Windows games and that of the Mac.
**Simple:** A simultaneous interpreter whispering a foreign play into the audience's headphones.

### DXMT (Direct3D 11 on Metal)
**Meaning:** An open-source implementation of Direct3D 11, and 10 on top of it, that targets Apple's Metal directly for use with Wine. It avoids the double translation from Direct3D to Vulkan and from Vulkan to Metal.
**Usage:** "Compare DXMT with DXVK on MoltenVK and look at the CPU time per draw."
**Related:** D3DMetal, DXVK, MoltenVK, Wine
**Plain:** A free translator that lets some Windows games use the Mac's own graphics system without a detour.
**Simple:** Flying direct instead of changing planes in a third country.

### dgVoodoo2 (Glide and old DirectX wrapper)
**Meaning:** A Windows wrapper that translates 3dfx Glide and old DirectDraw and Direct3D versions into modern Direct3D. It gets old games running on current GPUs and allows higher resolutions, often without touching the game binary.
**Usage:** "Drop the dgVoodoo2 DLLs next to the executable and the menu colours are right again."
**Related:** Glide wrapper, DXVK, emulation wrapper, fixed-function to shader conversion
**Plain:** A small add-on that lets very old Windows games use modern graphics cards.
**Simple:** A plug adapter for a grandmother's lamp in a newly wired house.

### Glide wrapper (3dfx Glide emulation, nGlide)
**Meaning:** A library that implements 3dfx's discontinued Glide graphics API on top of Direct3D, OpenGL or Vulkan. Late 1990s games written only for Voodoo cards need one to show hardware-accelerated graphics today.
**Usage:** "The software renderer works, but the coloured lighting exists only in the Glide path, so add a Glide wrapper."
**Related:** dgVoodoo2, API translation layer, legacy lighting model
**Plain:** Software that pretends to be a graphics card brand from the 1990s so that old games look right.
**Simple:** A player piano that performs rolls made for a company that closed decades ago.

### DOSBox (DOS emulator)
**Meaning:** An emulator of an x86 PC with DOS, including sound and graphics cards of the period, made mainly for games. Stores often package old titles with it, and the configured CPU cycles matter because many programs relied on machine speed.
**Usage:** "The re-release is DOSBox plus a config file; the intro only syncs at the right cycle count."
**Related:** emulation wrapper, full-system emulation, timing model mapping
**Plain:** A program that imitates an old computer so that games from the 1980s and 1990s run again.
**Simple:** A museum room with the original furniture, lamp and radio, built inside a modern house.

### Ruffle (Flash Player emulator)
**Meaning:** An open-source Flash Player replacement written in Rust that runs SWF files on the desktop and, through WebAssembly, in browsers. Support for the newer ActionScript 3 is less complete than for older content, so test each file.
**Usage:** "Most of the archive runs in Ruffle; the ActionScript 3 titles need checking one by one."
**Related:** WebAssembly, compatibility layer, emulation wrapper
**Plain:** A program that brings old Flash games and animations back to life now that Flash Player is gone.
**Simple:** A new projector built to show reels from a cinema that shut down.

### binfmt_misc (miscellaneous binary formats)
**Meaning:** A Linux kernel feature that registers an interpreter for executables by their magic bytes or file extension. It lets programs for another architecture start as if they were native by handing them to QEMU, FEX or box64, for example in cross-architecture containers.
**Usage:** "The ARM container starts on the x86 host because binfmt_misc passes it to QEMU."
**Related:** user-mode emulation, box64 / box86, FEX-Emu, cross-compilation
**Plain:** A list in Linux that says which helper should open which kind of foreign program.
**Simple:** A receptionist who recognises the language of a letter and passes it to the right translator.

### library thunking (host library forwarding, wrapped libraries)
**Meaning:** Replacing calls from an emulated program into common libraries with calls to the host's native versions, for example for graphics or C library functions. It avoids translating heavy code, but every function signature and structure must be converted correctly.
**Usage:** "With library thunking for Vulkan enabled, only the game logic is still emulated."
**Related:** thunk, FEX-Emu, box64 / box86, structure layout
**Plain:** A translated program borrows the computer's own fast parts instead of translating its slow copies.
**Simple:** Cooking from a foreign recipe but using local flour instead of importing it.

### Proton
**Meaning:** Valve's compatibility tool for running Windows games on Linux through Steam, based on Wine and bundled with graphics translation layers such as DXVK and VKD3D-Proton.
**Usage:** "It runs fine under Proton, so a native Linux port isn't our top priority."
**Related:** Wine, DXVK, Steam Deck, ProtonDB
**Plain:** A tool inside Steam that lets many Windows games run on Linux.
**Simple:** A travel adapter bundle: the Windows game plugs in as usual while the adapter deals with the foreign sockets.

### Steam Deck
**Meaning:** Valve's handheld gaming PC running SteamOS, a Linux system. Because most of its games are Windows builds run through Proton, it made compatibility testing a normal part of game releases.
**Usage:** "Test the launcher on the Steam Deck, the small screen and gamepad input expose problems."
**Related:** SteamOS, Proton, Gamescope, compatibility list
**Plain:** A handheld game computer that runs Linux and plays many games made for Windows.
**Simple:** A portable player that accepts discs from another region because it has a converter built in.

### SteamOS
**Meaning:** Valve's Linux-based operating system for the Steam Deck and other devices, with a console-like interface. Windows games run on it through Proton, so porters treat it as a target for compatibility testing.
**Usage:** "On SteamOS the system partition is read-only, so don't install files there."
**Related:** Steam Deck, Proton, Gamescope, Flatpak
**Plain:** A Linux system from Valve built for playing games, including many made for Windows.
**Simple:** A game room set up like a console, with an interpreter on hand for games that speak Windows.

### compatibility mode (Windows compatibility mode)
**Meaning:** Per-program Windows settings that imitate behavior of an older release, such as reported version number, display scaling or reduced color. It helps some old software run but can't fix every dependency.
**Usage:** "Set the installer to compatibility mode for an older Windows and it stops refusing to run."
**Related:** Application Compatibility Toolkit (shim database), shim, backward compatibility, DirectDraw wrapper
**Plain:** A Windows option that makes a newer system act like an older one for a particular program.
**Simple:** A modern hotel offering an old-style key to a guest who can't work the card reader.

### Application Compatibility Toolkit (shim database)
**Meaning:** Microsoft tooling, now part of the Windows Assessment and Deployment Kit, for creating compatibility fixes. A shim database tells Windows which interception code to apply to a specific executable, changing API behavior without modifying the program.
**Usage:** "Make a shim database entry that fakes the Windows version for that one executable."
**Related:** compatibility mode (Windows compatibility mode), shim, Win32 API (Windows API), game-specific patch
**Plain:** A Microsoft tool for attaching small fixes to old programs so they keep working.
**Simple:** A doctor's notes on one patient's file, telling every nurse to handle that patient a particular way.

### Windows Subsystem for Linux (WSL)
**Meaning:** A Windows feature that runs Linux distributions and their programs. WSL 1 translates Linux system calls, while WSL 2 runs a real Linux kernel in a lightweight virtual machine. Developers often build and test Linux ports there.
**Usage:** "Build the Linux target in WSL before pushing, it catches case sensitivity mistakes."
**Related:** virtual machine, system call (syscall), compatibility layer, cross-compilation (cross-compiler)
**Plain:** It lets you run Linux programs on a Windows computer without restarting into another system.
**Simple:** A guest apartment inside your house where another household's rules apply, sharing the same roof.

### Windows Subsystem for Android (WSA)
**Meaning:** A Windows 11 component that ran Android apps in a virtual machine. Microsoft has discontinued it, so projects that relied on it need another route such as an emulator or a native build.
**Usage:** "We can't target WSA anymore, point Windows users to the desktop build."
**Related:** Waydroid, Android emulator, virtual machine, compatibility layer
**Plain:** A former Windows feature for running phone apps made for Android.
**Simple:** A ferry line that used to connect two islands and has stopped running, so travelers need another way across.

### Waydroid
**Meaning:** A Linux project that runs a full Android system in a container using the host kernel, with apps shown in a Wayland session. No processor emulation is involved, so ARM-only apps on x86 need an extra translator.
**Usage:** "Install the APK in Waydroid to check the Android build on your Linux box."
**Related:** Anbox, container, Wayland, libhoudini
**Plain:** Software that lets Android phone apps run on a Linux computer.
**Simple:** A room in your house furnished like a phone's world, sharing the same plumbing and power.

### Anbox
**Meaning:** An older project that ran Android in a container on Linux, sharing the host kernel. It is no longer actively developed, and Waydroid has largely taken its place.
**Usage:** "That guide still mentions Anbox, use Waydroid instead."
**Related:** Waydroid, container, compatibility layer, Android emulator
**Plain:** An earlier way to run Android apps on Linux that is no longer maintained.
**Simple:** An old bridge that showed the route was possible, now closed in favor of a newer one nearby.

### Darling
**Meaning:** An open source compatibility layer that runs macOS software on Linux by implementing the Mach-O loading, system interfaces and libraries. It mainly handles command line programs; graphical application support is very limited.
**Usage:** "We tried running the macOS build tool under Darling so CI could stay on Linux."
**Related:** Wine, Mach-O, system call (syscall), compatibility layer
**Plain:** A tool that lets some Mac programs, mostly text-based ones, run on Linux.
**Simple:** An interpreter who can handle a visitor's phone calls well but can't yet help with face-to-face meetings.

### Bottles
**Meaning:** A Linux desktop application for creating and managing separate Wine environments, called bottles, each with its own settings, runner and dependencies. It offers a graphical alternative to configuring prefixes by hand.
**Usage:** "Put the old tool in its own bottle so its DLL overrides don't affect anything else."
**Related:** Wine prefix, Wine, Lutris, DXVK
**Plain:** An app that makes it easier to set up and run Windows programs on Linux.
**Simple:** Separate lunch boxes for each meal, so the soup never leaks into the dessert.

### Lutris
**Meaning:** An open source Linux game launcher that manages games from many sources and sets up the needed Wine or Proton versions or emulators, often using community install scripts.
**Usage:** "There's a Lutris script that sets up the prefix and patches for that old game."
**Related:** Wine prefix, Proton, Heroic Games Launcher, emulator frontend
**Plain:** A program that gathers your games in one place on Linux and configures what each needs to run.
**Simple:** A host who knows which guest needs which chair and sets the table accordingly.

### Heroic Games Launcher
**Meaning:** An open source launcher for games from the Epic Games Store, GOG and Amazon Prime Gaming, available on Linux, Windows and macOS. On Linux and macOS it runs Windows games through Wine-based tools, including Proton on Linux.
**Usage:** "Launch the GOG copy through Heroic and pick a Proton version for it."
**Related:** Proton, Wine, Lutris, umu-launcher
**Plain:** An app for installing and starting games bought in stores other than Steam, including on Linux.
**Simple:** A single key ring for doors from several landlords, with an adapter for the awkward locks.

### umu-launcher
**Meaning:** A tool that runs Proton outside Steam, inside the Steam Linux Runtime, and applies title-specific fixes. Other launchers use it so non-Steam games get an environment close to Steam's.
**Usage:** "Lutris can start it through umu, so you get Proton without adding it to Steam."
**Related:** Proton, Steam Linux Runtime, Heroic Games Launcher, Lutris
**Plain:** It lets you use Steam's Windows compatibility tool for games that don't come from Steam.
**Simple:** Borrowing a hotel's excellent laundry service without booking a room there.

### Whisky (Mac Wine frontend)
**Meaning:** A macOS app that offered a simple graphical way to run Windows programs with Wine and Apple's game porting components. Its development has ended, so users are advised to move to maintained alternatives.
**Usage:** "That tutorial uses Whisky, which isn't maintained anymore, so expect breakage."
**Related:** Wine, CrossOver, Game Porting Toolkit, Bottles
**Plain:** A former easy-to-use Mac app for running Windows software, no longer updated.
**Simple:** A friendly shop counter that has closed, although the warehouse behind it still supplies other shops.

### WINEDEBUG
**Meaning:** An environment variable that selects which Wine diagnostic messages are printed, by channel and class, such as errors, warnings or traces of one subsystem. Narrowing it keeps logs readable and fast.
**Usage:** "Run it with WINEDEBUG=+loaddll to see which DLLs actually load."
**Related:** fixme message, PROTON_LOG, environment variable, Wine
**Plain:** A switch that controls how much detail Wine reports while running a program.
**Simple:** A mixing desk for a noisy room: turn up the one voice you want to hear and mute the rest.

### Wine staging
**Meaning:** A variant of Wine carrying experimental patches not yet accepted into the main project, some fixing particular games or adding features. Patches may later move upstream or be dropped.
**Usage:** "It only works on Wine staging, so one of the extra patches must fix it."
**Related:** Wine, Proton, upstream, patch set
**Plain:** A test version of Wine with newer fixes that aren't yet considered finished.
**Simple:** A café's trial menu: dishes that may join the regular one later, or quietly disappear.

### PROTON_LOG
**Meaning:** An environment variable that, set to 1, makes Proton write a detailed log of the game's run to a file, by default in the home directory. It is the usual first step when troubleshooting.
**Usage:** "Add PROTON_LOG=1 %command% to the launch options and attach the log."
**Related:** Proton, launch options, WINEDEBUG, crash log
**Plain:** A setting that tells Proton to keep a diary of what happens, so problems can be traced.
**Simple:** Switching on a car's trip recorder before driving to the spot where the noise occurs.

### launch options
**Meaning:** Per-game text set in Steam that adds command line arguments, environment variables or wrapper programs when the game starts, with %command% marking the game's own command. Linux users set Proton fixes this way.
**Usage:** "Put the variable before %command% in the launch options."
**Related:** environment variable, PROTON_LOG, Proton, Gamescope
**Plain:** Extra instructions you can give a game each time it starts.
**Simple:** A note clipped to an order ticket: "no onions, serve in a bowl" applies to that dish every time.

### wined3d
**Meaning:** Wine's built-in implementation of Direct3D and DirectDraw, translating calls to OpenGL or, optionally, Vulkan. It is the default in plain Wine and a fallback in Proton when DXVK doesn't suit a game or GPU.
**Usage:** "DXVK crashes on that old card, so force wined3d and compare."
**Related:** DXVK, Direct3D, Wine, OpenGL
**Plain:** The part of Wine that turns Windows graphics commands into ones Linux understands.
**Simple:** A sign language interpreter employed in-house, used when the specialist isn't available.

### Wine Mono and Wine Gecko
**Meaning:** Add-on components Wine installs into a prefix: Wine Mono replaces Microsoft's .NET Framework using the Mono project, and Wine Gecko stands in for the Internet Explorer engine that some programs embed.
**Usage:** "The installer shows a blank window because Wine Gecko isn't installed in that prefix."
**Related:** Wine prefix, winetricks, .NET Framework, Wine
**Plain:** Stand-ins for two Microsoft components that many Windows programs expect to find.
**Simple:** Compatible spare parts fitted in place of the originals, so the appliance still switches on.

### winecfg
**Meaning:** Wine's graphical configuration tool for a prefix: reported Windows version, DLL overrides, per-application settings, drive mappings, graphics and audio options.
**Usage:** "Open winecfg and set that DLL to native before builtin."
**Related:** Wine prefix, DLL override, winetricks, Wine
**Plain:** The settings window where you adjust how Wine behaves.
**Simple:** The control panel of a stage set, choosing which pretend scenery the program sees.

### fixme message
**Meaning:** A Wine log line starting with "fixme:" that reports a function or option that is missing or only partly implemented. Many are harmless, so it isn't proof of why a program failed.
**Usage:** "Ignore most fixme lines, look for the first err line before the crash."
**Related:** WINEDEBUG, unimplemented import, import stub (stubbed function), Wine
**Plain:** A note from Wine saying "this part isn't finished yet", which often does no harm.
**Simple:** A sticky note reading "still to paint" in a house: usually you can live there anyway.

### Gamescope
**Meaning:** A small Wayland compositor from Valve that runs a game in its own nested display, controlling resolution, upscaling, frame limits and window behavior. SteamOS uses it, and desktop users add it through launch options.
**Usage:** "Run it through Gamescope to force a lower resolution and upscale to the screen."
**Related:** launch options, XWayland, Steam Deck, compositor
**Plain:** A helper that gives a game its own screen space and resizes the picture to fit yours.
**Simple:** A picture frame with a built-in magnifier: the painting stays small inside while you see it large.

### Visual C++ redistributable (vcredist)
**Meaning:** Microsoft's installer for the C and C++ runtime libraries that programs built with Visual Studio need. Missing or wrong versions cause start failures, on Windows and inside Wine prefixes alike.
**Usage:** "It complains about a missing runtime DLL, install the matching vcredist into the prefix."
**Related:** MSVC, winetricks, DLL, Wine prefix
**Plain:** A small package of shared parts many Windows programs need before they can start.
**Simple:** Batteries sold separately: the toy is fine, but nothing happens until the right size is in.

### Winlator
**Meaning:** An Android app that runs Windows x86 programs by combining Wine with processor translators such as Box86 and Box64 inside a Linux environment. Performance and compatibility depend heavily on the device's graphics driver.
**Usage:** "Someone got it running in Winlator on a phone, but only with a different driver."
**Related:** Wine, Box64, DXVK, binary translation
**Plain:** An app for running Windows programs on an Android phone.
**Simple:** A traveler with two helpers, one translating the language and one converting the currency, on a very small budget.

### muvm
**Meaning:** A tool that runs programs in a lightweight virtual machine, used on ARM Linux such as Asahi to provide the 4K memory pages x86 translators and games expect when the host uses larger pages.
**Usage:** "On Asahi the game runs inside muvm with FEX doing the x86 translation."
**Related:** FEX-Emu, page size, virtual machine, binary translation
**Plain:** A very small virtual computer that helps games made for other chips run on some ARM Linux machines.
**Simple:** A tray with small compartments placed inside a drawer with large ones, so items made for small slots fit.

### DOSBox Staging and DOSBox-X
**Meaning:** Two maintained forks of the DOSBox DOS emulator. DOSBox Staging modernizes playing DOS games with better audio, video and defaults; DOSBox-X aims at broader hardware and software emulation, including old Windows versions and applications.
**Usage:** "Use DOSBox Staging for the game and DOSBox-X for that old business program."
**Related:** DOSBox, 86Box (PCem), emulator, source port
**Plain:** Two updated versions of a popular program that runs software from the DOS era.
**Simple:** Two restorers of the same classic car: one tunes it for pleasant driving, the other rebuilds every odd feature.

### Hangover
**Meaning:** A project that runs x86 and x86-64 Windows programs on ARM64 Linux by running Wine natively and emulating only the application's own code, using translators such as FEX or Box64. This avoids emulating all of Wine.
**Usage:** "Hangover is faster there because Wine itself runs natively on the ARM board."
**Related:** Wine, FEX-Emu, Box64, WOW64
**Plain:** A way to run Windows programs on ARM Linux computers, translating only what really has to be translated.
**Simple:** Only the foreign guest gets an interpreter, while the local staff simply work in their own language.

### XWayland
**Meaning:** An X server running as a client of a Wayland compositor, so programs written for X11 keep working in Wayland sessions. Many old games and Wine builds reach the screen through it, with occasional scaling or input quirks.
**Usage:** "Mouse capture acts up under XWayland, try the native Wayland backend."
**Related:** X11, Wayland, Gamescope, compatibility layer
**Plain:** A go-between that lets older Linux programs show their windows on the newer display system.
**Simple:** An adapter that lets an old monitor cable plug into a new computer's port.

### sdl12-compat and sdl2-compat
**Meaning:** Replacement libraries that provide the old SDL 1.2 interface on top of SDL 2, and the SDL 2 interface on top of SDL 3. Existing programs get newer backends without being rebuilt.
**Usage:** "Drop in sdl12-compat and the old game gets proper Wayland and audio support."
**Related:** SDL, shim, dynamic linking, backward compatibility
**Plain:** Stand-in libraries that let old programs use newer versions of a common game toolkit without changes.
**Simple:** A new engine fitted with the old dashboard, so the driver uses the same knobs as before.

### PipeWire and PulseAudio compatibility
**Meaning:** Linux sound servers keep older programs working through compatibility interfaces. PipeWire offers a PulseAudio-compatible service and plugins for ALSA and JACK, so software written for those usually plays without changes.
**Usage:** "The game only knows PulseAudio, and PipeWire's compatibility service handles it fine."
**Related:** ALSA, PulseAudio, PipeWire, audio backend
**Plain:** The newer Linux sound system also understands programs written for the older ones.
**Simple:** A new receptionist who still answers to the old phone extensions, so callers don't need new numbers.
