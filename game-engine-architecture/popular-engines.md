# Popular engines

Well-known engines, frameworks and libraries.

### Unity
**Meaning:** A game engine with an editor, where scenes are made of GameObjects with components and behavior is scripted in C#. One project can be built for mobile, desktop, web, console and XR, with platform settings and licensed modules.
**Usage:** "We prototype it in Unity, then the same project goes to phones and consoles."
**Related:** MonoBehaviour (Unity component script), Unity DOTS (Data-Oriented Technology Stack), IL2CPP (Intermediate Language To C++), Unity URP and HDRP (render pipelines)
**Plain:** A program for making games. You arrange things on screen, write code for how they behave, and export to many devices.
**Simple:** A film set where you place actors and props, then hand each one a script saying what to do.

### Unreal Engine (UE5, UE)
**Meaning:** Epic Games' C++ game engine and editor, where levels are built from actors and components and logic is written in C++ or Blueprints. It is known for high-end rendering and is also used in film and visualization, with source code available to licensees.
**Usage:** "The designers work in Blueprints, and we move the hot paths to C++ in Unreal."
**Related:** Blueprint (Blueprint visual scripting), Nanite (virtualized geometry), Lumen (Unreal global illumination), UObject (Unreal object)
**Plain:** A large program for building games and 3D scenes, known for very realistic pictures.
**Simple:** A fully equipped movie studio: lights, cameras and stunt gear are ready, and you bring the story.

### Godot (Godot Engine)
**Meaning:** A free, open-source game engine under the MIT license, where everything is a tree of nodes saved as reusable scenes. It is scripted in GDScript or C#, with native extensions for C++ and other languages.
**Usage:** "For the game jam we picked Godot, it's a small download and the scenes are quick to wire up."
**Related:** Godot node (Node class), PackedScene (Godot scene file, .tscn), GDScript, GDExtension
**Plain:** A free program for making games that anyone can use and change. You build the game from small linked parts.
**Simple:** Building with blocks: a wheel block and a seat block make a cart, and you can reuse the whole cart elsewhere.

### Bevy
**Meaning:** An open-source game engine written in Rust and built around an entity component system: data lives in components, and plain Rust functions run as systems, in parallel where their data access allows.
**Usage:** "In Bevy you don't subclass an enemy, you add components and write a system that queries them."
**Related:** Rust in game engines, Rapier (Rust physics engine), Unity DOTS (Data-Oriented Technology Stack)
**Plain:** A free toolkit for making games in the Rust language, which keeps the data about things separate from the code that acts on them.
**Simple:** A clinic where patient cards hold the facts, and each nurse handles one task for every card that needs it.

### GameMaker
**Meaning:** A game engine and editor focused on 2D games, with rooms, objects and events. Logic is written in GameMaker Language (GML) or a visual code option.
**Usage:** "Put the movement code in the Step event of the player object in GameMaker."
**Related:** RPG Maker, Defold, 2D renderer (sprite batcher)
**Plain:** A beginner-friendly program for making flat, two-dimensional games, with its own simple programming language.
**Simple:** A craft kit with paper figures and backdrops: you place them and write down what each does when something happens.

### CryEngine
**Meaning:** Crytek's C++ game engine, known for detailed outdoor scenes, vegetation and real-time lighting in its Sandbox editor. Its source is available under Crytek's own license terms.
**Usage:** "The level team liked the CryEngine terrain tools for the jungle map."
**Related:** Unreal Engine (UE5, UE), Open 3D Engine (O3DE), global illumination (GI)
**Plain:** A game engine, the base software for building games, known for good-looking landscapes.
**Simple:** A landscape painter's studio: it is especially good at forests, water and sunlight.

### Open 3D Engine (O3DE)
**Meaning:** An open-source 3D engine under the Linux Foundation that grew out of Amazon Lumberyard. It is modular, with features added as Gems, and scripted in C++, Lua or a visual tool.
**Usage:** "We only enable the Gems we need, so the O3DE build stays manageable."
**Related:** CryEngine, plugin (extension, add-on), visual scripting (node scripting)
**Plain:** A free engine for building 3D games and simulations that many organizations can improve together. Extra features come as add-on packs.
**Simple:** A shared community workshop where you pick only the tools your project needs off the wall.

### Source engine (Source 2)
**Meaning:** Valve's family of game engines, the original Source and its successor Source 2, used for Valve's own games and a large modding scene with tools such as the Hammer level editor.
**Usage:** "The map was built in Hammer, so porting it from Source to Source 2 means fixing the materials."
**Related:** game mod (modification), mod support (modding API), light baking (lightmap)
**Plain:** The software Valve's games are built on. Fans often use its tools to make their own levels and changes.
**Simple:** A house design that comes with the builder's tools, so residents can add their own rooms.

### RPG Maker
**Meaning:** A series of tools for building role-playing games with ready-made maps, turn-based battles, menus and an event editor. Little code is needed, and some versions accept script plugins for custom behavior.
**Usage:** "Do the quest as an event in RPG Maker and only add a plugin if the battle system needs it."
**Related:** GameMaker, visual scripting (node scripting), plugin (extension, add-on)
**Plain:** A program for making adventure games with heroes, monsters and dialogue, mostly by choosing options instead of programming.
**Simple:** A board game construction set: the map tiles, character cards and battle rules are in the box, and you write the story.

### Defold
**Meaning:** A small, free-to-use game engine with source available, mainly for 2D games on mobile, web and desktop. Games are built from game objects and components that communicate by messages and are scripted in Lua.
**Usage:** "Defold keeps the web build tiny, which matters for instant play."
**Related:** Lua, Cocos2d-x and Cocos Creator, GameMaker
**Plain:** A lightweight program for making games that run well on phones and in web browsers.
**Simple:** A compact travel sewing kit: small, quick to open and enough for most jobs.

### Cocos2d-x and Cocos Creator
**Meaning:** A family of open-source game tools: Cocos2d-x is a C++ framework for 2D games, and Cocos Creator is the newer editor-based engine for 2D and 3D, scripted in TypeScript.
**Usage:** "The old game is on Cocos2d-x, but the sequel starts in Cocos Creator."
**Related:** Defold, Phaser, libGDX
**Plain:** Free software for making games, used a lot for phone games. One is a code library, the other comes with a visual editor.
**Simple:** The first is a box of parts you assemble in code, the second is a workbench with the parts laid out in front of you.

### Phaser
**Meaning:** An open-source JavaScript and TypeScript framework for 2D browser games, with scenes, sprites, input, audio and simple physics, drawing through WebGL or Canvas.
**Usage:** "It's a browser minigame, Phaser gives us scenes and sprite loading out of the box."
**Related:** 2D renderer (sprite batcher), Cocos2d-x and Cocos Creator, LÖVE (Love2D)
**Plain:** A free set of building tools for games that run directly in a web page, with nothing to install.
**Simple:** A ready puppet theater for the browser: stage, curtain and lights exist, and you add the puppets and the play.

### raylib
**Meaning:** A small C library for windows, input, 2D and 3D drawing and audio, with no editor. It is popular for learning and prototypes because a working program takes only a few lines.
**Usage:** "Use raylib for the teaching project, students see the whole game loop in one file."
**Related:** SDL (Simple DirectMedia Layer), SFML (Simple and Fast Multimedia Library), GLFW
**Plain:** A simple toolbox for programmers who want to write a game in code from the ground up without a big editor.
**Simple:** Learning to cook with a single pan and stove instead of a full industrial kitchen.

### SDL (Simple DirectMedia Layer)
**Meaning:** A cross-platform C library that gives a custom engine windows, input, gamepads, audio and graphics access through one interface, so platform code stays small.
**Usage:** "Use SDL for the window and controllers and write the renderer ourselves."
**Related:** GLFW, SFML (Simple and Fast Multimedia Library), raylib, graphics API
**Plain:** A library that handles the basics every game needs, such as the window, sound and controller, on different kinds of computers.
**Simple:** A travel adapter: your device stays the same and the adapter fits it to each country's sockets.

### GLFW
**Meaning:** A small C library that creates windows and OpenGL contexts or Vulkan surfaces and delivers keyboard, mouse and gamepad input on desktop systems. It does not do audio or drawing itself.
**Usage:** "GLFW opens the window, then our Vulkan code takes over."
**Related:** SDL (Simple DirectMedia Layer), graphics API, software renderer (WARP, CPU rasterizer)
**Plain:** A helper that opens a window and listens to the keyboard and mouse, so a graphics program can concentrate on drawing.
**Simple:** A picture frame with buttons on it: it gives you a place to paint and tells you what was pressed, but paints nothing.

### SFML (Simple and Fast Multimedia Library)
**Meaning:** An object-oriented C++ library for windows, input, 2D graphics, audio and networking on desktop and mobile, often used for small games and teaching.
**Usage:** "SFML gives us sprites and sound classes, which beats wrapping the C calls ourselves."
**Related:** SDL (Simple DirectMedia Layer), raylib, 2D renderer (sprite batcher)
**Plain:** A ready-made set of C++ building parts for drawing pictures, playing sounds and reading controls.
**Simple:** A starter art box with labeled drawers for paint, music and buttons.

### MonoGame (XNA successor)
**Meaning:** An open-source C# framework that keeps Microsoft's discontinued XNA programming model, with a game loop, sprite drawing and a content pipeline, and runs on desktop, mobile and consoles.
**Usage:** "The old XNA prototype ported to MonoGame with only a few content changes."
**Related:** C# scripting, libGDX, 2D renderer (sprite batcher)
**Plain:** A free toolkit for writing games in the C# language. It continues an older Microsoft toolkit that is no longer developed.
**Simple:** When a favorite tool is no longer made, someone builds a compatible one so your old habits still work.

### LÖVE (Love2D)
**Meaning:** A free, open-source framework for 2D games written in Lua. You fill in callbacks such as love.load, love.update and love.draw, and it handles the window, graphics, sound and physics.
**Usage:** "Draw the debug text in love.draw, not in love.update."
**Related:** Lua, Box2D, Phaser
**Plain:** A small free program for making flat games with short, readable code.
**Simple:** A notebook with three headed pages: set up, what changes and what to show. You just write under each heading.

### libGDX
**Meaning:** A Java framework for 2D and 3D games that shares one code base across desktop, Android, iOS and web backends. You write the game loop and screens yourself, without a scene editor.
**Usage:** "We test on desktop with libGDX and only build for Android at the end of the day."
**Related:** MonoGame (XNA successor), Box2D, LÖVE (Love2D)
**Plain:** A toolkit for programmers who write games in Java and want them to run on computers and phones.
**Simple:** One recipe that can be baked in several kinds of oven with only small adjustments.

### MonoBehaviour (Unity component script)
**Meaning:** The base class for Unity scripts that can be attached to a GameObject. Unity creates the instances, shows their serialized fields in the Inspector and calls their event methods such as Start and Update.
**Usage:** "Make the health logic its own MonoBehaviour so enemies and crates can both use it."
**Related:** Unity event functions (Awake, Start, Update), ScriptableObject, script
**Plain:** A piece of code you stick onto an object in Unity to give it behavior, such as following the player.
**Simple:** Clip a motor onto a toy and it starts moving. Take it off and the toy is just a shape again.

### Unity event functions (Awake, Start, Update)
**Meaning:** Methods Unity calls by name at set moments: Awake when the object is loaded, Start before its first update, Update every frame, FixedUpdate every physics step and OnDestroy on removal. Order between different scripts is not guaranteed unless configured.
**Usage:** "Grab your own components in Awake and talk to other objects in Start."
**Related:** MonoBehaviour (Unity component script), lifecycle callback (ready, update, destroy hooks), physics tick (fixed update, physics process), domain reload (Unity script reload)
**Plain:** Specially named pieces of code that Unity runs automatically at certain times, such as when something appears or on every new picture.
**Simple:** A school day with bells: one thing happens on arrival, another at every lesson, another when going home.

### ScriptableObject
**Meaning:** A Unity object that is saved as its own asset and holds data not tied to a scene object, such as weapon stats. Many objects can point to one asset, and changes made in play mode in the editor stay in it.
**Usage:** "Put the weapon values in a ScriptableObject so designers can tune them without opening the prefab."
**Related:** MonoBehaviour (Unity component script), Unity meta file (.meta), rules in spreadsheets (data tables, CSV import)
**Plain:** A data card in a Unity project that many game objects can share, such as the stats of a sword.
**Simple:** One price list on the wall that every cashier reads, instead of each writing their own copy.

### Unity DOTS (Data-Oriented Technology Stack)
**Meaning:** Unity's set of technologies for processing large numbers of objects efficiently: the Entities package (an entity component system), the C# Job System for multithreading and the Burst compiler for fast native code.
**Usage:** "Ten thousand units are too many for MonoBehaviours, move them to DOTS."
**Related:** MonoBehaviour (Unity component script), Unreal Mass (MassEntity), Bevy, C# scripting
**Plain:** A different way of building things in Unity that handles huge crowds quickly by keeping data tidy and using all processor cores.
**Simple:** Stamping a thousand envelopes goes faster when they sit in one neat stack and several people share it.

### IL2CPP (Intermediate Language To C++)
**Meaning:** Unity's scripting backend that converts compiled C# intermediate code into C++ and builds it into native machine code ahead of time. Platforms that forbid JIT need it, and unused code may be stripped, which can break reflection.
**Usage:** "It works in the editor but crashes under IL2CPP, stripping removed the class we create by reflection."
**Related:** ahead-of-time compilation (AOT), JIT compilation ban (no-JIT platforms), native code and managed code, C# scripting
**Plain:** A Unity build step that turns your C# code into another language, C++, and then into code the device runs directly.
**Simple:** A book is translated completely before it is sent out, so readers don't need an interpreter sitting beside them.

### Addressables (Unity Addressable Assets)
**Meaning:** A Unity package that loads assets by an address or label instead of a direct reference, whether they ship with the game or sit on a server. It builds the bundles, tracks dependencies and counts references for releasing.
**Usage:** "Put the seasonal skins in a remote Addressables group so we don't need a new app release."
**Related:** AssetBundle, Unity meta file (.meta), ScriptableObject
**Plain:** A way for a Unity game to ask for a picture or model by name, and fetch it from the device or from the internet.
**Simple:** You order a song by title and the player finds it, whether it's stored on your phone or online.

### AssetBundle
**Meaning:** A Unity archive file of assets built for one platform and loaded while the game runs, used for downloadable content and smaller installs. Dependencies between bundles must be loaded too, or materials and textures go missing.
**Usage:** "The pink models mean the shader bundle wasn't loaded before the character AssetBundle."
**Related:** Addressables (Unity Addressable Assets), Unity meta file (.meta), ScriptableObject
**Plain:** A packed box of game content that can be downloaded or opened later instead of shipping with the game.
**Simple:** An expansion pack for a board game: a separate box of extra pieces you open when you need them.

### Unity URP and HDRP (render pipelines)
**Meaning:** Unity's two scriptable render pipelines. The Universal Render Pipeline (URP) scales from phones to desktops, while the High Definition Render Pipeline (HDRP) targets high-end hardware. Their shaders and materials are not directly interchangeable.
**Usage:** "That asset pack is made for HDRP, so its materials turn pink in our URP project."
**Related:** renderer (rendering engine), material, forward rendering (Forward+), deferred shading (deferred rendering)
**Plain:** Two ways Unity can draw a game: one light enough for many devices, one for very detailed graphics on strong machines.
**Simple:** A bicycle and a sports car both get you there, but a part made for one doesn't fit the other.

### assembly definition (asmdef)
**Meaning:** A Unity file that groups the scripts in a folder into their own assembly with declared references. Only changed assemblies and those depending on them recompile, which shortens iteration and enforces boundaries between modules.
**Usage:** "Give the networking code its own asmdef so a UI tweak doesn't recompile it."
**Related:** domain reload (Unity script reload), Unreal Build Tool (UBT, Build.cs), C# scripting
**Plain:** A small file that splits a project's code into separate packets, so only the changed parts are rebuilt.
**Simple:** A report bound in chapters: fixing a typo means reprinting one chapter, not the whole thing.

### domain reload (Unity script reload)
**Meaning:** Unity throwing away and rebuilding the managed scripting state after scripts compile and, if the project is set that way, when entering play mode. It resets static fields. With it off for play mode, which starts faster, code must reset them itself.
**Usage:** "The score carries over between plays because domain reload on play is off and we never reset the static."
**Related:** assembly definition (asmdef), Unity event functions (Awake, Start, Update), Live Coding (Live++)
**Plain:** Unity restarts the code part of the editor so changes take effect and old values are cleared.
**Simple:** Wiping the whiteboard before a new round of a game. If you skip it, last round's scores are still there.

### Unity meta file (.meta)
**Meaning:** A small text file Unity keeps next to every asset and folder, storing its unique ID and import settings. References use that ID, so meta files must be committed and moved together with their assets.
**Usage:** "All the prefabs lost their scripts because someone didn't commit the .meta files."
**Related:** AssetBundle, Addressables (Unity Addressable Assets), ScriptableObject
**Plain:** A little companion file that gives each item in a Unity project its identity card. Lose it and links to the item break.
**Simple:** The tag on a checked suitcase: without it the airline has the bag but no longer knows whose it is.

### UObject (Unreal object)
**Meaning:** The base class of Unreal's object system, providing reflection, serialization, editor integration and garbage collection. A UObject stays alive only while something tracked, such as a UPROPERTY pointer or the root set, references it.
**Usage:** "That pointer dangles because the UObject isn't held by a UPROPERTY, so the garbage collector removed it."
**Related:** UPROPERTY and UFUNCTION (UCLASS macros), class default object (CDO), Actor component (UActorComponent)
**Plain:** The basic kind of thing in Unreal. The engine can inspect it, save it and clean it up when nothing uses it anymore.
**Simple:** A library card system for objects: as long as someone is registered as holding an item, nobody throws it away.

### UPROPERTY and UFUNCTION (UCLASS macros)
**Meaning:** Macros that register C++ classes, members and functions with Unreal's reflection system. Their specifiers control editing in the editor, access from Blueprints, replication and more, and UPROPERTY also lets the garbage collector see object references.
**Usage:** "Mark it BlueprintCallable in the UFUNCTION or the designers won't find it."
**Related:** UObject (Unreal object), Unreal Header Tool (UHT), Blueprint (Blueprint visual scripting)
**Plain:** Labels written above code that tell Unreal to show it in the editor and let visual scripts use it.
**Simple:** Putting a label and a button on the outside of a machine part so people can use it without opening the case.

### Unreal Header Tool (UHT)
**Meaning:** A code generator that runs before the C++ compiler, reads headers for UCLASS, USTRUCT, UPROPERTY and UFUNCTION markup and writes the generated reflection code, included through the .generated.h files.
**Usage:** "UHT fails because the .generated.h include isn't the last one in that header."
**Related:** UPROPERTY and UFUNCTION (UCLASS macros), Unreal Build Tool (UBT, Build.cs), UObject (Unreal object)
**Plain:** A helper program that reads Unreal's code labels and writes the extra code the engine needs before the real build.
**Simple:** Someone reads the sticky notes on your draft and types up the index before it goes to print.

### Unreal Build Tool (UBT, Build.cs)
**Meaning:** Unreal's build system, which reads C# rule files (Build.cs per module, Target.cs per target), runs the header tool and drives the platform's compiler and linker.
**Usage:** "You get unresolved symbols until you add that module to the dependencies in Build.cs."
**Related:** Unreal Header Tool (UHT), assembly definition (asmdef), Live Coding (Live++)
**Plain:** The program that turns an Unreal project's code into something that runs, following small recipe files.
**Simple:** A site foreman reading each trade's work list and making sure they arrive in the right order.

### Blueprint (Blueprint visual scripting)
**Meaning:** Unreal's visual scripting system, where classes and logic are built by connecting nodes with execution and data wires. Blueprints can extend C++ classes and are quick to iterate, but heavy per-frame math runs faster in C++.
**Usage:** "Keep the core in C++ and let the designers script the door sequence in Blueprint."
**Related:** visual scripting (node scripting), UPROPERTY and UFUNCTION (UCLASS macros), class default object (CDO), Unreal Engine (UE5, UE)
**Plain:** A way to program in Unreal by drawing boxes and lines instead of typing code.
**Simple:** A flowchart that actually runs: when the player steps here, follow the arrow and open the door.

### class default object (CDO)
**Meaning:** The single template instance Unreal creates for every UObject class, holding its default property values. New instances start from it, and the C++ constructor runs for it even when no game is playing, so gameplay logic does not belong there.
**Usage:** "Don't spawn things in the constructor, it also runs for the CDO when the editor loads."
**Related:** UObject (Unreal object), UPROPERTY and UFUNCTION (UCLASS macros), Blueprint (Blueprint visual scripting)
**Plain:** A master copy of each kind of object that holds its starting settings. New ones are made to match it.
**Simple:** A stamp: every print starts out identical to it, and changing one print doesn't change the stamp.

### Actor component (UActorComponent)
**Meaning:** A reusable unit of behavior or data attached to an Unreal actor, such as health or inventory. Subclasses of USceneComponent also have a position in the world, and plain actor components do not.
**Usage:** "Move the inventory into an actor component so chests and players can share it."
**Related:** UObject (Unreal object), Gameplay Ability System (GAS), Blueprint (Blueprint visual scripting)
**Plain:** A building part you add to an object in Unreal to give it one ability, such as carrying items.
**Simple:** A bike rack that can be fitted to different cars: each car gains the same ability without being rebuilt.

### Live Coding (Live++)
**Meaning:** Recompiling changed C++ and patching it into the running Unreal editor or game without a restart; Unreal's Live Coding builds on Live++. It suits changes inside function bodies, while layout changes to classes often still need a restart.
**Usage:** "Live Coding is fine for tweaking that function, but restart the editor after adding a new property."
**Related:** Unreal Build Tool (UBT, Build.cs), domain reload (Unity script reload), Unreal Engine (UE5, UE)
**Plain:** Changing the program's code while it is still running and seeing the effect right away.
**Simple:** Swapping a light bulb while the room stays in use is fine. Moving a wall means everyone has to leave.

### Nanite (virtualized geometry)
**Meaning:** Unreal Engine 5's system that splits meshes into clusters of triangles with built-in detail levels, and streams and draws only what the current view needs. It allows very detailed assets without hand-made LODs, with some limits on materials and mesh types.
**Usage:** "Enable Nanite on the rock meshes and drop the manual LOD chain."
**Related:** level of detail (LOD), mesh shader (meshlet, task shader), virtual texturing (sparse texture streaming), Lumen (Unreal global illumination)
**Plain:** An Unreal feature that shows extremely detailed objects by only drawing as much detail as your screen can actually show.
**Simple:** An online map loads street detail only where you zoom in, not for the whole world at once.

### Lumen (Unreal global illumination)
**Meaning:** Unreal Engine 5's dynamic global illumination and reflection system, which updates bounced light as lights and geometry change, so no lightmap baking is needed. It can trace rays in software or use ray tracing hardware.
**Usage:** "With Lumen the designer can move the sun and see the bounce light update at once."
**Related:** global illumination (GI), light baking (lightmap), Nanite (virtualized geometry), denoiser
**Plain:** An Unreal feature that makes light bounce around a scene realistically while you play, so a red wall tints the floor nearby.
**Simple:** Open a curtain and the whole room brightens, including corners the sun never touches directly.

### World Partition (Unreal)
**Meaning:** Unreal Engine 5's system for large worlds: one map is divided into grid cells that stream in and out around players, and actors are saved as separate files so several people can work on it at once.
**Usage:** "The bridge pops in late because its cell loading range is too small in World Partition."
**Related:** level of detail (LOD), virtual texturing (sparse texture streaming), Unreal Engine (UE5, UE)
**Plain:** A way to handle a huge game map by only keeping the area around you loaded.
**Simple:** On a long train ride you only ever see the stretch outside your window, though the whole route exists.

### Unreal Mass (MassEntity)
**Meaning:** Unreal's data-oriented entity framework for simulating very large numbers of agents, such as crowds and traffic. Data sits in compact fragments, and processors update many entities in one pass instead of ticking actors.
**Usage:** "The crowd can't be ten thousand actors, drive them with Mass and swap in actors up close."
**Related:** Unity DOTS (Data-Oriented Technology Stack), Actor component (UActorComponent), level of detail (LOD)
**Plain:** An Unreal tool for moving huge crowds cheaply by treating them as rows of data rather than full game characters.
**Simple:** A coach moving a whole stadium section with one announcement instead of phoning every fan.

### Gameplay Ability System (GAS)
**Meaning:** An Unreal plugin framework for abilities, attributes such as health and mana, and timed effects like buffs and damage, with gameplay tags and multiplayer prediction support.
**Usage:** "Make the poison a gameplay effect in GAS instead of writing another timer."
**Related:** Actor component (UActorComponent), Blueprint (Blueprint visual scripting), expression evaluator (formula field)
**Plain:** A ready-made Unreal system for skills and spells: what a character can do, what it costs and what it does to others.
**Simple:** The rulebook of a card game that tracks who has how many points and how long each spell lasts.

### Unreal Slate and UMG
**Meaning:** Slate is Unreal's C++ UI framework, used for the editor itself. UMG (Unreal Motion Graphics) builds on it with a visual widget designer and Blueprint support for in-game menus and HUDs.
**Usage:** "Build the HUD in UMG, and only drop to Slate for the custom editor panel."
**Related:** Blueprint (Blueprint visual scripting), text rendering (glyph atlas, SDF fonts), Unreal Engine (UE5, UE)
**Plain:** Two layers in Unreal for making buttons and menus: one written in code, and an easier drag-and-drop editor on top of it.
**Simple:** The wiring behind a control panel, and the front plate where you arrange the buttons by hand.

### Godot node (Node class)
**Meaning:** The basic building block in Godot. Each node has a name, a type with specific features, optional children and a script, and freeing a node also frees its children.
**Usage:** "Add a Timer node as a child instead of counting delta yourself."
**Related:** SceneTree (Godot scene tree), PackedScene (Godot scene file, .tscn), Godot process callbacks (_process, _physics_process)
**Plain:** One part of a Godot game, such as a picture, a sound or a timer. You combine them like a family tree.
**Simple:** A desk lamp made of a base, an arm and a bulb: remove the arm and the bulb goes with it.

### SceneTree (Godot scene tree)
**Meaning:** The object that runs a Godot game's main loop and holds the tree of active nodes under the root. It delivers process callbacks and input, handles pausing and changes scenes.
**Usage:** "Call get_tree().paused for the pause menu and set the menu to keep processing."
**Related:** Godot node (Node class), Godot process callbacks (_process, _physics_process), Godot autoload (autoload singleton)
**Plain:** The manager of everything currently in a Godot game. It tells each part when to act.
**Simple:** A stage manager with the full cast list who cues each actor and can freeze the whole show.

### Godot process callbacks (_process, _physics_process)
**Meaning:** Two functions a node can override: _process runs every rendered frame, and _physics_process runs at the fixed physics rate. Both receive delta, the time step, so movement does not depend on frame rate.
**Usage:** "Move the character in _physics_process and keep the UI animation in _process."
**Related:** physics tick (fixed update, physics process), SceneTree (Godot scene tree), lifecycle callback (ready, update, destroy hooks)
**Plain:** Two places in Godot code that run over and over: one each time a picture is drawn, one at a steady beat for physics.
**Simple:** You glance around whenever something catches your eye, but your heart keeps a steady beat of its own.

### Godot servers (RenderingServer, PhysicsServer)
**Meaning:** Low-level singletons that do the actual rendering, physics and audio work behind Godot's nodes. Code can call them directly with resource IDs (RIDs) to handle very many objects without the overhead of nodes.
**Usage:** "Spawn the ten thousand bullets through RenderingServer instead of creating a sprite node for each."
**Related:** Godot node (Node class), renderer (rendering engine), physics engine (simulation engine)
**Plain:** The behind-the-scenes workers in Godot that draw and calculate. Advanced code can give them orders directly.
**Simple:** Normally you order through the waiter, but for a banquet you hand one long list straight to the cooks.

### Godot Resource (.tres, .res)
**Meaning:** A data object such as a texture, material or custom stats class that can be saved as text (.tres) or binary (.res). A loaded resource is shared by everything that uses it, so changing it affects all users unless duplicated.
**Usage:** "Duplicate the material resource, or every enemy flashes red when one gets hit."
**Related:** PackedScene (Godot scene file, .tscn), Godot node (Node class), Godot autoload (autoload singleton)
**Plain:** A saved piece of game data, such as a picture or a list of stats, that many parts of a Godot game can share.
**Simple:** A shared family calendar: if one person changes an entry, everyone sees the change.

### Godot autoload (autoload singleton)
**Meaning:** A script or scene listed in the project settings that Godot adds under the root at startup, before the main scene. It survives scene changes and is typically used for global state such as settings or save data.
**Usage:** "Keep the score in an autoload so it survives when we change levels."
**Related:** SceneTree (Godot scene tree), Godot node (Node class), Godot Resource (.tres, .res)
**Plain:** A part of a Godot game that is always there, no matter which level you are on, so it can remember things.
**Simple:** The backpack you carry from room to room, while the furniture in each room changes.

### GDScript
**Meaning:** Godot's built-in scripting language with indentation-based syntax similar to Python and optional static typing. It is tightly integrated with nodes, signals and the editor.
**Usage:** "Add type hints to that GDScript function so the editor catches the mistake."
**Related:** Godot node (Node class), C# scripting, GDExtension, Godot Variant
**Plain:** The easy programming language made specially for Godot, used to tell game objects what to do.
**Simple:** A short-hand made for one workplace: quick to learn there, with words for exactly the things on site.

### GDExtension
**Meaning:** Godot's interface for loading native shared libraries that add classes and functions at runtime, without recompiling the engine. It is used with C++ bindings (godot-cpp) and community bindings for other languages such as Rust.
**Usage:** "Write the pathfinder as a GDExtension in C++, the GDScript version is too slow."
**Related:** native plugin (GDNative, DLL plugin), GDScript, plugin version mismatch (incompatible engine version)
**Plain:** A way to plug very fast code written in another language into Godot without rebuilding Godot itself.
**Simple:** Adding a trailer to a car: it gains new carrying power through the hitch, without reopening the engine.

### Godot Variant
**Meaning:** The tagged value type that can hold any Godot data, from numbers and vectors to arrays and object references. Untyped GDScript variables, signals and the scripting interface pass values as Variants, with a little runtime overhead.
**Usage:** "The function gets a Variant, so check the type before you treat it as a Vector2."
**Related:** GDScript, GDExtension, Godot Resource (.tres, .res)
**Plain:** A container in Godot that can hold any kind of value and remembers what kind it is.
**Simple:** A lunch box that can hold soup, fruit or a sandwich, with a label saying which is inside.

### Godot export template
**Meaning:** A precompiled build of the engine for one platform, without the editor, that Godot combines with your project data when you export. The templates must match the editor version, and custom ones can be compiled from source.
**Usage:** "Export fails because the export templates for this version aren't installed."
**Related:** Godot (Godot Engine), plugin version mismatch (incompatible engine version), PackedScene (Godot scene file, .tscn)
**Plain:** A ready-made player program for each kind of device. Godot packs your game into it to make something others can run.
**Simple:** A blank cake base for each size of tin: you add your own filling and it is ready to serve.

### PackedScene (Godot scene file, .tscn)
**Meaning:** A resource storing a tree of nodes with their properties, saved as .tscn text or a binary form. Code loads it and calls instantiate to create as many copies as needed, which can be nested inside other scenes.
**Usage:** "Preload the bullet PackedScene and instantiate it when the player fires."
**Related:** Godot node (Node class), SceneTree (Godot scene tree), Godot Resource (.tres, .res)
**Plain:** A saved blueprint of an object or level in Godot that you can place in the game again and again.
**Simple:** A cookie cutter: make the shape once, then stamp out as many as you need.
