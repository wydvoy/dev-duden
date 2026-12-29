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
