# Godot

Everyday terms from the Godot engine.

### Godot Engine (Godot)
**Meaning:** A free, open-source, MIT-licensed game engine for 2D and 3D games, organised around a tree of nodes grouped into reusable scenes, scripted mainly with GDScript or C#, and running its editor on the engine itself.
**Usage:** "We picked Godot for the 2D game because there are no royalties and the editor exports to all our target platforms."
**Related:** GDScript, SceneTree, game engine, scene (level, map)
**Plain:** A free game-making program anyone can use and change, where games are built from small building blocks arranged in a tree.
**Simple:** A free set of building bricks where any bricks you snap together can be saved as a new, reusable brick.

### GDScript
**Meaning:** Godot's built-in scripting language, with Python-like indentation syntax, optional static typing, and tight integration with the engine's nodes, signals and editor. Typed GDScript is faster and catches errors earlier.
**Usage:** "Add type hints to the GDScript so the editor catches the wrong node type before we run the scene."
**Related:** Godot Engine, signals (Godot), scripting language integration
**Plain:** The simple programming language built into the Godot game engine, designed to look like Python and to work closely with the engine's tools.
**Simple:** A kitchen's own shorthand for orders that every cook there instantly understands.

### signals (Godot signals)
**Meaning:** Godot's built-in observer mechanism: a node emits a named signal, and any connected functions are called, letting nodes react to events like a button press or a body entering an area without holding direct references.
**Usage:** "Emit a died signal from the enemy and connect it in the level, so the enemy doesn't need to know the score UI exists."
**Related:** observer pattern, event bus, Godot Engine, SceneTree
**Plain:** A way for one part of a Godot game to announce "this just happened" so other parts that care can respond, without them being tightly linked.
**Simple:** A doorbell rings and whoever is listening goes to answer; the bell doesn't need to know who's home.

### SceneTree (Godot scene tree)
**Meaning:** The running hierarchy of all active nodes in a Godot game, managed by the SceneTree object, which drives processing callbacks, input propagation, groups, pausing and switching the current scene.
**Usage:** "Call get_tree().paused = true and mark the menu nodes as always process so they keep running."
**Related:** Godot Engine, scene graph, node groups (Godot groups), PackedScene
**Plain:** The live family tree of every object in a running Godot game, which the engine walks through to update everything each frame.
**Simple:** An organisation chart where messages pass from the boss down to every team member.

### autoload (Godot singleton)
**Meaning:** A scene or script that Godot loads automatically at startup and keeps under the root, reachable by name from anywhere, used for global state, audio managers or scene switching. Overuse creates hidden coupling.
**Usage:** "Put the save manager in an autoload so it survives scene changes."
**Related:** Singleton, global state, SceneTree, Godot Engine
**Plain:** A part of a Godot game that is loaded at start and stays around the whole time, so any other part can reach it by name.
**Simple:** The front desk of a hotel: always there, whichever floor you are on.

### PackedScene (Godot scene instancing)
**Meaning:** A saved Godot scene resource that can be instantiated any number of times at runtime or nested in other scenes, serving the same role as prefabs. Instances can override properties of the original.
**Usage:** "Preload the bullet PackedScene and call instantiate() for each shot, then add it to the level."
**Related:** prefab, Godot Engine, Resource (Godot), entity spawning (spawn)
**Plain:** A saved Godot building block, like an enemy, that the game can copy as many times as it needs while running.
**Simple:** A cookie cutter you can press into the dough again and again.

### Resource (Godot Resource, .tres)
**Meaning:** A Godot data object such as a texture, material or custom data class, saved as a file (text .tres or binary .res) and shared by reference between nodes. Custom resources are a common way to store game data.
**Usage:** "Make the weapon stats a custom Resource so designers can edit them in the Inspector and reuse them."
**Related:** data-driven design, @export (Godot exported properties), Godot Engine
**Plain:** A saved bundle of data in Godot, like an item's stats or a colour setting, that many parts of the game can share.
**Simple:** A recipe card stored in a box that any cook in the kitchen can pull out and use.

### @export (Godot exported properties)
**Meaning:** A GDScript annotation that exposes a script variable in the Godot Inspector so it can be edited per instance and saved with the scene, with variants for ranges, enums, files and node references.
**Usage:** "Mark move speed with @export_range(0, 20) so designers can tune it per enemy in the Inspector."
**Related:** GDScript, Resource (Godot), data-driven design
**Plain:** A label in Godot code that makes a setting show up in the editor's side panel, so it can be adjusted without touching code.
**Simple:** Putting a knob on the outside of a radio so anyone can change the volume without opening it.

### _process and _physics_process (Godot callbacks)
**Meaning:** Godot's per-node callbacks: _process runs every rendered frame with a variable delta, while _physics_process runs at a fixed rate in sync with the physics engine and is where movement and collision code belongs.
**Usage:** "Move the CharacterBody in _physics_process, not _process, or it jitters at high frame rates."
**Related:** Update, FixedUpdate and LateUpdate (per-frame callbacks), fixed timestep, delta time
**Plain:** Two functions Godot calls repeatedly: one every time the screen redraws, and one at a steady fixed pace used for movement and physics.
**Simple:** A painter who touches up the picture whenever possible, and a metronome that ticks at exactly the same pace.

### GDExtension
**Meaning:** Godot's API for adding native code, usually C++ through godot-cpp, or other languages via bindings, as shared libraries loaded without recompiling the engine. Used for performance-critical code and third-party integrations.
**Usage:** "Port the pathfinding to a GDExtension in C++; the GDScript version is too slow for 500 units."
**Related:** Godot Engine, FFI (foreign function interface), plugin, shared library
**Plain:** A way to add fast, compiled code written in other programming languages to a Godot game, without rebuilding the engine itself.
**Simple:** Plugging a turbocharger into a car without having to rebuild the whole engine.

### node groups (Godot groups)
**Meaning:** Named tags that nodes can join in Godot, used to find, count or call a method on every member at once through the SceneTree, such as all enemies or everything that should be saved.
**Usage:** "Put every saveable node in the persist group and loop over it when writing the save file."
**Related:** SceneTree, tags, Godot Engine
**Plain:** Labels you can stick on objects in a Godot game so you can find or command all objects with that label at once.
**Simple:** A teacher calling "everyone wearing a red badge, line up" instead of naming each child.
