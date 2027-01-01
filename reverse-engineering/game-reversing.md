# Game Modding and Reversing

Tools and terms for analysing, modding and preserving games.

### BepInEx (Unity plugin framework)
**Meaning:** A widely used framework that loads plugins into Unity games, both Mono and IL2CPP builds. It starts with the game, provides logging and configuration, and includes Harmony for changing game methods.
**Usage:** "Install BepInEx first, then drop the plugin DLL into its plugins folder."
**Related:** Harmony, MelonLoader, Unity game reversing, mod loader support
**Plain:** A helper that lets Unity games load add-ons their makers never planned for.
**Simple:** A power strip plugged in behind the TV so you can connect extra devices.

### MelonLoader
**Meaning:** A mod loader for Unity games that supports both Mono and IL2CPP builds. For IL2CPP it generates managed wrapper assemblies so mods can be written in C#. Mods are usually written for either MelonLoader or BepInEx, not both.
**Usage:** "That mod targets MelonLoader, so it won't show up in a BepInEx install."
**Related:** BepInEx, Harmony, Il2CppDumper, Unity game reversing
**Plain:** A program that loads fan-made changes into games built with Unity.
**Simple:** A games console adapter that accepts cartridges from fans, but only in its own shape.

### Harmony (HarmonyX, .NET method patching)
**Meaning:** A .NET library that changes methods at run time by adding code before (prefix) or after (postfix) them, or by rewriting their instructions (transpiler). Several mods can patch the same method without touching the game's files.
**Usage:** "A postfix is enough here, just multiply the result after the original method ran."
**Related:** BepInEx, detour, inline hook, .NET decompilation
**Plain:** A tool that adds extra steps before or after a game's own functions while it runs.
**Simple:** Asking the postman to ring before and after each delivery, without changing the route.

### UE4SS (Unreal Engine scripting system)
**Meaning:** An open source tool that loads into Unreal Engine 4 and 5 games and exposes their reflection data. It runs Lua and C++ mods, shows live objects and can dump headers and mappings.
**Usage:** "Open the UE4SS live viewer and search for the player pawn to find that property."
**Related:** SDK dump, FModel, BepInEx, mod loader support
**Plain:** A toolkit that lets people inspect and change games made with Unreal Engine while they run.
**Simple:** Opening the bonnet with the engine running and labels on every part.

### SDK dump (SDK generation, class dump of a game)
**Meaning:** Generating headers for a game's classes, fields and functions from the engine's own reflection data, typically for Unreal Engine. It gives names and offsets for analysis or modding, but must be redone when an update changes the layout.
**Usage:** "The update moved everything, so make a fresh SDK dump before you debug the mod."
**Related:** UE4SS, Il2CppDumper, ReClass, class-dump
**Plain:** A tool writes out a list of a game's inner building blocks, using information the game carries with it.
**Simple:** Getting the parts list out of a machine because every part has its name stamped on it.

### FModel (Unreal asset viewer)
**Meaning:** An open source viewer for Unreal Engine archives that shows and exports textures, models, sounds and data tables. Games with stripped type information also need a mappings file (usmap), and encrypted archives need their key.
**Usage:** "Open the paks in FModel and check which data table holds the weapon stats."
**Related:** UE4SS, asset extraction, AssetRipper, IoStore
**Plain:** A program for looking inside the packed data files of Unreal Engine games.
**Simple:** A viewer for sealed photo albums that shows the pictures without tearing the binding.

### IoStore (utoc and ucas files, Unreal containers)
**Meaning:** Unreal Engine's newer container format, which splits cooked assets into a table of contents (.utoc) and data (.ucas) for faster loading. It is used alongside .pak files, and older pak tools cannot read it.
**Usage:** "The pak looks almost empty because the assets are in the ucas file next to it."
**Related:** FModel, asset packaging, container formats
**Plain:** A newer packing format for Unreal games: one file lists the contents, another holds the data.
**Simple:** A warehouse with a catalogue at the desk and the goods in the hall.

### AssetRipper
**Meaning:** An open source tool that extracts assets from Unity builds and can rebuild a Unity project from them. The result is useful for research and modding, but recovered shaders and scripts are often incomplete.
**Usage:** "AssetRipper gave us the prefabs back, but the shaders are only placeholders."
**Related:** asset extraction, Unity game reversing, FModel
**Plain:** A tool that takes a finished Unity game apart into its pictures, models and scenes.
**Simple:** Taking a cake apart into layers: you get most of them back, but not the recipe.

### QuickBMS (BMS script)
**Meaning:** A generic extraction tool that unpacks archives by following a small script describing the format. The modding community shares scripts for many games, so a known archive type often needs no new program.
**Usage:** "Look for an existing QuickBMS script before you write your own unpacker."
**Related:** container formats, asset extraction, 010 Editor binary templates, Kaitai Struct
**Plain:** A universal unpacker that learns each game's file format from a short script.
**Simple:** One sewing machine and a different pattern for every garment.

### swap chain hook (Present hook, in-game overlay hook)
**Meaning:** Intercepting the graphics API call that shows a finished frame, such as DXGI Present, to draw extra content on top or capture the image. Overlays, recorders and mod menus use it, and conflicts between several of them often cause crashes.
**Usage:** "Turn off the other overlays, two programs hooking Present is what crashes it."
**Related:** vtable hook, inline hook, immediate mode GUI, framebuffer
**Plain:** A program steps in just before each picture is shown and adds its own drawing.
**Simple:** Someone who puts a sticker on every newspaper just before it leaves the press.

### file format reverse engineering (format RE)
**Meaning:** Working out the structure of an undocumented file by comparing samples, finding headers, counts, offsets and compression, and checking guesses with a parser. Reading the code that loads the file is often faster than staring at bytes.
**Usage:** "Save the same level twice with one change, then the format RE is mostly a diff."
**Related:** Kaitai Struct, ImHex, magic number, struct layout inference
**Plain:** Finding out how an unknown file is built, so other programs can read it.
**Simple:** Learning a secret code by comparing two letters that differ in only one word.

### game modding
**Meaning:** Changing a game's content, rules or behavior, from swapping textures to adding features through injected code. When there's no official support, modders reverse the file formats and functions, and should respect the game's terms and other players.
**Usage:** "There's no mod API, so game modding here starts with reversing the asset format."
**Related:** mod loader, mod menu, game engine identification
**Plain:** Changing a game to add or alter things, often after studying how it works inside.
**Simple:** Making your own house rules and cards for a board game you already own.

### mod loader
**Meaning:** A program or library that gets loaded with a game and then loads mods, often by using a library the game already searches for. It provides hooks and a common interface so mods don't each patch the game separately.
**Usage:** "Install the mod loader once, then just drop mods into its folder."
**Related:** game modding, mod menu, hook detection
**Plain:** A helper that starts along with a game and brings the add-ons with it.
**Simple:** A power strip: plug it in once, then connect as many extras as you like.

### mod menu
**Meaning:** An in-game overlay, provided by a mod, for switching features and changing values while playing. It usually works by hooking the graphics API to draw and handling input, and belongs in single-player or permitted settings.
**Usage:** "The mod menu opens with a hotkey and lets you toggle freecam."
**Related:** mod loader, freecam and FOV patch, memory editing
**Plain:** A panel added to a game where you can switch extra options on and off.
**Simple:** A remote control for your add-ons, right on the game screen.

### memory editing
**Meaning:** Changing values such as health or money in a running game's memory after locating them. In reversing it is also a way to confirm what an address means. Keep it to single-player or your own projects, since online games forbid it.
**Usage:** "Use memory editing to set health to 1 and confirm you found the right address."
**Related:** memory scanning (value scan), pointer chain, Cheat Engine cheat table (CT file)
**Plain:** Changing a number inside a running game, such as your health or coins.
**Simple:** Erasing the score on a scoreboard and writing a new one while the practice game goes on.

### entity list
**Meaning:** The array or linked structure where a game keeps its characters and objects, usually as pointers. Finding it lets you walk over all entities and, by comparing them, work out fields like position, health and team.
**Usage:** "Once we had the entity list, mapping the health and position fields was easy."
**Related:** local player pointer, watching a structure change (struct view), Unreal Engine reversing (GObjects, GNames)
**Plain:** The game's internal list of everyone and everything currently in the world.
**Simple:** A guest list at a party: find it and you can look up each person there.

### local player pointer
**Meaning:** A pointer, often reachable from a static address, to the object representing the player at this computer. It is a common anchor for finding position, camera and inventory fields, and it changes when levels reload.
**Usage:** "Follow the local player pointer, health is a float a bit further in."
**Related:** pointer chain, entity list, view matrix (camera matrix)
**Plain:** A signpost in a game's memory that leads to your own character's data.
**Simple:** The "you are here" arrow on a mall map, which leads to your own spot first.

### view matrix (camera matrix)
**Meaning:** A set of numbers, usually 4 by 4, that transforms world positions relative to the camera and, combined with projection, to screen coordinates. Reversers find it by scanning for values that change as the camera turns, for freecams or debug overlays.
**Usage:** "Find the view matrix by rotating the camera and filtering for floats that changed."
**Related:** freecam and FOV patch, unknown initial value scan, entity list
**Plain:** The numbers a game uses to work out where a thing in its 3D world appears on your screen.
**Simple:** A camera's settings of where it stands and looks decide where a tree ends up in the photo.

### freecam and FOV patch
**Meaning:** Camera changes made to a game by hooking or editing memory: a freecam detaches the view from the character, and an FOV patch widens or narrows the field of view. Both need the camera's data or update code.
**Usage:** "Hook the camera update for the freecam, otherwise the game resets the position every frame."
**Related:** view matrix (camera matrix), mod menu, live patching during debugging
**Plain:** Mods that let you fly the camera around freely or see a wider slice of the scene (FOV, field of view).
**Simple:** Taking the camera off its tripod, or swapping in a wide-angle lens.

### Cheat Engine cheat table (CT file)
**Meaning:** A file saving addresses, pointer paths and scripts for one game in Cheat Engine, so findings can be reused and shared. Game updates often break entries, and unknown tables can contain scripts, so inspect them before running.
**Usage:** "I saved the pointers in a cheat table, load the CT file and they show up."
**Related:** auto assembler script, pointer chain, memory scanning (value scan)
**Plain:** A saved notebook of the spots found in one game's memory, for a popular memory tool.
**Simple:** A list of bookmarks for one particular book, which may be off after a new edition.

### auto assembler script
**Meaning:** A Cheat Engine script that writes assembly into a running process, typically searching for a byte pattern, redirecting to new code and restoring the original when switched off.
**Usage:** "This auto assembler script stops the ammo from decreasing, disable it to restore the bytes."
**Related:** Cheat Engine cheat table (CT file), live patching during debugging, machine code (opcode bytes)
**Plain:** A small script that changes a game's instructions while it runs and can undo the change.
**Simple:** A sticky note over one line of a recipe, which you can peel off again.

### unknown initial value scan
**Meaning:** A memory search started without knowing the number, then narrowed by whether it increased, decreased, changed or stayed the same. It finds hidden values such as health shown only as a bar.
**Usage:** "There's no number on screen, so start with an unknown initial value scan and take some damage."
**Related:** memory scanning (value scan), memory editing, Cheat Engine cheat table (CT file)
**Plain:** Searching a game's memory for a value you can't see, by noticing how it goes up or down.
**Simple:** Playing "warmer or colder": each clue narrows down where the hidden thing is.

### game engine identification
**Meaning:** Recognizing which engine a game was built with from file names, folder layout, bundled libraries, asset formats and strings. It decides which existing tools and knowledge apply before any manual reversing starts.
**Usage:** "Do engine identification first, if it's Unity there are tools that save us weeks."
**Related:** Unreal Engine reversing (GObjects, GNames), game modding, string encoding in binaries (ASCII, UTF-8, UTF-16)
**Plain:** Working out which ready-made foundation a game is built on.
**Simple:** Recognizing a car's platform tells you which manual and spare parts will fit.

### Unreal Engine reversing (GObjects, GNames)
**Meaning:** Analyzing Unreal games by locating the global object array and name table, often called GObjects and GNames. With them, tools can list classes, properties and offsets, though layouts vary by engine version and game.
**Usage:** "Find GObjects and GNames and the dumper can generate all the class layouts."
**Related:** game engine identification, entity list, pointer chain
**Plain:** Finding the master lists inside games made with Unreal Engine that name everything in the game.
**Simple:** Find a museum's catalog and you can look up every exhibit by name.

### IL2CPP metadata (global-metadata.dat)
**Meaning:** The data file of a Unity game built with IL2CPP that keeps the names of classes, methods and fields, plus string literals. Reversers pair it with the native game binary to put names back onto addresses. Some games encrypt or alter it to block this.
**Usage:** "Feed the game binary and global-metadata.dat to the dumper, then import the names into your disassembler."
**Related:** IL2CPP, Assembly-CSharp.dll, symbol porting (symbol transfer), Unicode strings (UTF-16 strings)
**Plain:** A file shipped with many Unity games that lists what the parts of the program are called. It helps make sense of the otherwise nameless code.
**Simple:** A building has rooms with only numbers on the doors, and this file is the directory saying which number is the kitchen.

### Assembly-CSharp.dll
**Meaning:** The .NET library where a Unity game using the Mono backend keeps most of its own C# code. It usually sits in the game's Managed folder and opens in a .NET decompiler with class and method names intact, so it is the first stop for studying or modding game logic.
**Usage:** "Open Assembly-CSharp.dll in the decompiler and search for the class that handles damage."
**Related:** .NET runtime (CLR), Common Intermediate Language (IL, MSIL), IL2CPP metadata (global-metadata.dat)
**Plain:** A single file holding the rules of many Unity games. It can be turned back into readable code quite easily. DLL means a library of code that a program loads.
**Simple:** Like finding the recipe card inside a cake box: the rules for health and prices can be read almost as written.

### Godot game reversing (PCK extraction)
**Meaning:** Unpacking the PCK archive of a Godot game, a separate file or one appended to the executable, to recover scenes, assets and scripts. Recovery tools can turn compiled scripts back into readable GDScript. Encrypted packs need the key, which is stored somewhere in the game program.
**Usage:** "The PCK is embedded in the exe, so point the recovery tool at the executable itself."
**Related:** archive format of a game (PAK, WAD), model and texture ripping, hard-coded key (embedded key)
**Plain:** Opening the package of a game made with the Godot engine to see its pictures, levels and scripts.
**Simple:** The game is a packed suitcase. The unpacking tool opens it and lays out the sounds, pictures and instructions one by one.

### RPG Maker and Ren'Py unpacking
**Meaning:** Extracting the files of games made with these two engines, such as Ren'Py's RPA archives and compiled RPYC scripts or RPG Maker's encrypted archives and assets. The formats are well documented, so community tools handle most games. It is used for translations, mods and preservation.
**Usage:** "Unpack the RPA first, then decompile the rpyc files so we can work on the translation."
**Related:** archive format of a game (PAK, WAD), Godot game reversing (PCK extraction), save file editing
**Plain:** Opening games built with two popular story and role-playing game makers to get at their text and pictures.
**Simple:** A fan wants to translate a visual novel. They open its bundled files, change the dialogue text and play it in their own language.

### save file editing
**Meaning:** Working out how a game stores progress, then changing values or repairing a damaged file. Typical steps are comparing two saves that differ in one thing, spotting compression or encryption, and finding checksums that must be recalculated. Editing online saves may break the game's rules.
**Usage:** "Save twice with only the gold amount changed, then diff the files to find where it's stored."
**Related:** save checksum, compression identification, data structure recognition (linked list, tree)
**Plain:** Changing what a game remembers about you, such as coins or level, by editing the file it wrote.
**Simple:** You save with 10 coins, then with 25. The spot in the file that changed from 10 to 25 is where your money lives.

### save checksum
**Meaning:** A value stored in a save file, calculated from its contents, that the game checks when loading. After editing, it has to be recalculated with the same algorithm or the game reports a corrupted save. Reversers find the algorithm by tracing the loading code.
**Usage:** "The edited save is rejected, so there's a checksum somewhere in the header we haven't updated."
**Related:** save file editing, XOR checksum, CRC parameters (reveng)
**Plain:** A number the game works out from your saved data to notice whether something changed. Change the data and the number has to match again.
**Simple:** A shopping list says "7 items" at the bottom. Add an eighth without fixing the total and someone notices.

### archive format of a game (PAK, WAD)
**Meaning:** The container a game uses to bundle maps, textures, sounds and other files, usually with an index of names, offsets and sizes. PAK and WAD are common names, but layouts differ between games. Reversing the index, compression and any encryption makes extraction and modding possible.
**Usage:** "The index at the end of the PAK lists offsets and sizes, so writing an extractor is easy."
**Related:** compression identification, model and texture ripping, Godot game reversing (PCK extraction)
**Plain:** One big file in which a game packs many smaller ones, with a list saying where each begins.
**Simple:** A moving box with a contents list taped on top: once you can read the list, you can pull out any single item.

### Noesis
**Meaning:** A Windows tool for previewing and converting 3D models, textures and animations from many game formats, extendable with Python or native plugins. Reversers use it to test their reading of an unknown model format by writing a small plugin and checking the result on screen.
**Usage:** "I wrote a Noesis plugin for their mesh format, and the UVs finally line up."
**Related:** model and texture ripping, archive format of a game (PAK, WAD), Python
**Plain:** A program that can show and convert the 3D characters and images found inside many games.
**Simple:** Like a universal media player for game art: open a strange model file, see the character, save it in a common format.

### model and texture ripping
**Meaning:** Extracting 3D models, textures and animations from a game's files, or capturing them from graphics calls while it runs. It requires understanding vertex layouts and texture compression. The extracted art stays under copyright, so reuse is limited even when extraction works.
**Usage:** "The files are encrypted, so grab the meshes from a frame capture instead."
**Related:** Noesis, archive format of a game (PAK, WAD), shader reversing
**Plain:** Pulling the characters and pictures out of a game so they can be looked at in other programs.
**Simple:** Lifting a figure out of a diorama to study how it was built. You may look closely, but it still isn't yours to sell.

### debug menu (hidden developer menu)
**Meaning:** A test menu that developers left in a released game, often with level select, invincibility or object spawning. Reversers find it through leftover strings and unused functions, then enable it by setting a flag, patching a check or entering a hidden input sequence.
**Usage:** "There's a string called Stage Select with no normal reference, so the debug menu is probably still in there."
**Related:** cut content discovery, debug strings (log messages), binary diff patch
**Plain:** A secret menu the creators used for testing and forgot, or chose not, to remove. It can often be switched back on.
**Simple:** A staff door in a shop that is painted over but not removed: find it, and you can walk into the back room.

### cut content discovery
**Meaning:** Finding material that ships inside a game but is never shown, such as unused levels, dialogue, items or code. The usual methods are browsing extracted files, looking for unreferenced data and forcing the game to load unused identifiers.
**Usage:** "The text table has dialogue for a character who never appears, let's see if the map still exists."
**Related:** debug menu (hidden developer menu), archive format of a game (PAK, WAD), reachability analysis
**Plain:** Digging up things the makers created and then left out of the finished game, which are still in its files.
**Simple:** Deleted scenes that were accidentally left on the disc: they never play on their own, but someone who looks can find them.

### tick rate and game loop hook
**Meaning:** The game loop repeatedly reads input, updates the world and draws, and the tick rate is how often the world updates. Hooking a function in the loop lets added code run once per tick or frame, which mods and analysis tools use to read or change state safely.
**Usage:** "Hook the update function and read the player position there, once per tick."
**Related:** hooking, widescreen and frame rate patch, thread-safe patching (suspend threads)
**Plain:** A game redoes its work many times a second. Attaching your own code to that cycle lets it run again and again alongside the game.
**Simple:** A heartbeat: attach something to it and it happens on every beat, like a step counter that updates with each step.

### widescreen and frame rate patch
**Meaning:** Changes to an older game so it fills modern screens or runs more smoothly, by finding aspect ratio, field of view and frame limit values and altering them. Logic tied to the frame rate, such as physics, may also need fixing or the game runs too fast.
**Usage:** "Unlocking 60 fps was easy, but now the jumps are off because physics counts frames."
**Related:** tick rate and game loop hook, constant lookup (magic constants), binary diff patch
**Plain:** A small fix that makes an old game look right on today's wide screens or move more smoothly.
**Simple:** A flipbook made for a square frame: you redraw the border for a wider one, and must keep the flipping speed right.

### ROM map (RAM map)
**Meaning:** Community-maintained documentation of what sits where in a console game: a ROM map covers code and data in the cartridge or disc image, a RAM map covers variables at run time such as health or position. It saves newcomers from rediscovering addresses.
**Usage:** "Check the RAM map before scanning, someone has probably already found the lives counter."
**Related:** emulator debugger, version-dependent offset, save file editing
**Plain:** A shared list that says which spot in a game's memory or file holds which thing. ROM is the fixed game data, RAM the working memory.
**Simple:** A seating chart for a theater: instead of checking every chair, you look up that the health value sits in seat 12.

### emulator debugger
**Meaning:** Debugging tools built into a console emulator: breakpoints, memory and register views, single stepping and often watchpoints on reads and writes. Because the emulator controls the whole machine, the game cannot easily detect them, which makes it a practical way to analyze console software.
**Usage:** "Set a write watchpoint on the health address in the emulator and see which routine fires."
**Related:** ROM map (RAM map), dynamic analysis, console homebrew
**Plain:** Tools inside a program that imitates a game console, letting you pause a game and look at what it is doing.
**Simple:** Watching a magic trick on a recording you can freeze at any frame, while the magician has no idea you are pausing.

### console homebrew
**Meaning:** Software written by hobbyists to run on game consoles without the official development kit. It depends on reverse-engineered knowledge of hardware, system calls and file formats. Running it usually needs a modification or exploit, which may breach the console's terms of use or local law.
**Usage:** "The homebrew toolchain exists because people documented the graphics chip by experiment."
**Related:** emulator debugger, interoperability, rooting and jailbreaking
**Plain:** Home-made programs and games for consoles, built by people who figured out how the machine works on their own.
**Simple:** Building your own attachment for an appliance that came without a manual, after measuring every socket yourself.
