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
